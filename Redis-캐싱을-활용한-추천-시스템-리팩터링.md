# 추천 시스템 2단계 캐싱 설계와 이벤트 기반 정합성 확보
## 1. 작업 개요

이번 작업은 추천 시스템의 두 조회 기능에 Redis 캐싱을 적용하고, 캐시 정합성을 유지하기 위해 추천 인덱싱 자동화와 캐시 무효화 흐름까지 연결한 리팩터링이다.

대상 기능은 다음 두 가지다.

- `GET /api/v1/recommendations/categories`
- `GET /api/v1/recommendations?category=경제/시사`

핵심 목표는 아래와 같았다.

- 같은 카테고리 요청이 반복될 때 매번 DB/Elasticsearch/OpenAI 경로를 다시 타지 않도록 개선
- 사용자 링크 변경, 폴더 공개 여부 변경 시 추천 결과가 stale 되지 않도록 정합성 확보
- 캐싱 적용 전후를 같은 코드베이스에서 비교 측정할 수 있도록 성능 측정 자산 준비

---

## 2. 문제 상황

### 2.1 캐싱 적용 전 카테고리별 추천 조회 흐름

`GET /api/v1/recommendations?category=경제/시사`는 같은 카테고리를 여러 사용자가 반복 조회하더라도 매 요청마다 추천 계산 경로를 다시 수행했다.

<img width="837" height="464" alt="image" src="https://github.com/user-attachments/assets/06563665-d20f-458d-a62e-6a3b4a971e21" />


이 구조의 문제는 명확했다.

- 같은 카테고리 요청이어도 매번 Elasticsearch 검색을 다시 수행
- 벡터 검색 과정에서 OpenAI 임베딩 호출 비용과 지연이 반복 발생
- 사용자 저장 링크 ID를 매번 DB에서 다시 조회
- 다중 사용자 트래픽이 몰릴수록 동일 연산이 중복 수행

### 2.2 카테고리 목록 API의 실제 상태

문서상으로는 `GET /recommendations/categories`가 “DB 조회 제거” 대상처럼 설명될 수 있었지만, 실제 코드상 이 API는 DB를 읽지 않고 enum 고정값을 반환하고 있었다.

즉 이 API에 Redis를 적용한 효과는 아래에 가깝다.

- 큰 성능 개선보다는 응답 일관성 확보
- 다중 서버 환경에서 캐시 공유
- 추후 카테고리 소스가 바뀌더라도 Spring Cache 구조를 재사용 가능

반면 **실질적인 성능 이득의 대부분은 카테고리별 추천 API**에서 발생한다.

---

## 3. 설계 판단

### 3.1 읽기 전략

현재 추천 캐싱은 아래 조합으로 설계했다.

- 읽기: `Cache Aside`
- 쓰기: `Write Around + 명시적 무효화`
- 보조 전략: `TTL`

즉 흐름은 다음과 같다.

1. 읽기 시 캐시를 먼저 확인한다.
2. miss가 나면 원본 저장소(DB 또는 Elasticsearch)에서 읽는다.
3. 읽은 결과를 Redis에 저장한다.
4. 쓰기/인덱싱 변경이 발생하면 관련 캐시를 명시적으로 비운다.
5. 다음 읽기에서 최신 값이 다시 캐시된다.

### 3.2 왜 단순 `@Cacheable` 하나로 끝내지 않았는가

추천 결과는 사용자별로 “내가 이미 저장한 링크 제외” 조건이 붙는다.  
`user + category` 단위로 캐싱하면 캐시 키 수가 급증하고 hit rate가 낮아진다.

그래서 아래처럼 2단계로 나눴다.

- 사용자와 무관한 추천 후보 목록만 캐싱
- 사용자별 필터링은 캐시 조회 후 메모리에서 처리

즉, 구체적으로는 2단계로 나눠 캐싱한다.

- 1단계: 카테고리별 추천 후보 ID 목록 (사용자와 무관한 공통 데이터)

- 2단계: 사용자가 이미 저장한 링크 ID (사용자별 필터 재료)

캐시에서 두 값을 꺼낸 뒤 메모리에서 차집합을 계산해
"내가 저장한 링크 제외" 조건을 처리한다.

이 방식이 hit rate와 정합성 사이의 균형이 가장 좋았다.

---

## 4. 최종 적용 구조

### 4.1 캐싱 적용 후 카테고리별 추천 조회 흐름
<img width="2504" height="452" alt="image" src="https://github.com/user-attachments/assets/721cda19-d26d-4fa8-bc36-e691192081ec" />


### 4.2 정합성 보장을 위한 이벤트 기반 후처리 흐름
<img width="466" height="740" alt="image" src="https://github.com/user-attachments/assets/ed9037c3-6ae8-4bc8-9034-adcfa6411446" />

이 구조에서 중요한 점은 **추천 캐시 무효화 시점을 인덱싱 성공 후로 옮겼다**는 것이다.  
캐시를 먼저 비우면, 다음 요청이 아직 갱신되지 않은 Elasticsearch 인덱스를 다시 읽을 수 있기 때문이다.

### 이 구조를 "이벤트 기반"이라고 부르는 이유
변경 로직이 직접 캐시나 인덱스를 건드리지 않고
이벤트를 발행하면 리스너가 후처리하는 형태로 관심사가 분리되기 때문이다.

---

## 5. 실제 변경 내용

## 5.1 Redis 캐시 설정 추가

파일:

- [RedisConfig.java](/Users/whitejh/project/SWYP-Web/server/src/main/java/swyp12/team9/server/global/config/RedisConfig.java)

적용 내용:

- `@EnableCaching` 활성화
- `RedisCacheManager` Bean 추가
- 캐시별 TTL 분리

캐시 구성은 아래와 같다.

- `recommendationCategories`: 24시간
- `categoryRecommendationIds`: 10분
- `userLinkIds`: 5분

### 5.2 추천 캐시 전용 서비스 분리

파일:

- [RecommendationCacheService.java](/Users/whitejh/project/SWYP-Web/server/src/main/java/swyp12/team9/server/domain/recommendation/service/RecommendationCacheService.java)

분리 이유:

- 자기 자신 내부 호출로는 Spring Cache AOP 프록시가 적용되지 않을 수 있음
- 캐시 대상 메서드를 별도 빈으로 분리해 `@Cacheable`, `@CacheEvict`를 안정적으로 사용

담당 역할:

- 카테고리 목록 캐싱
- 카테고리 추천 후보 ID 캐싱
- 사용자 저장 링크 ID 캐싱
- 캐시 무효화 메서드 제공
- 원본 소스 호출 카운터 메트릭 기록

### 5.3 추천 조회 로직 변경

파일:

- [RecommendationService.java](/Users/whitejh/project/SWYP-Web/server/src/main/java/swyp12/team9/server/domain/recommendation/service/RecommendationService.java)
- [RecommendationController.java](/Users/whitejh/project/SWYP-Web/server/src/main/java/swyp12/team9/server/domain/recommendation/controller/RecommendationController.java)

주요 변경:

- `getCategories()`가 캐시 서비스 경유로 동작
- 카테고리별 추천 조회 시 사용자별 pre-filtering 대신
  1. 카테고리 추천 후보 캐시 조회
  2. 사용자 링크 ID 캐시 조회
  3. 메모리 필터링
  4. 상세 조회
  순서로 변경

추가로 성능 비교 실험을 위해 아래 토글을 넣었다.

- `app.cache.recommendation.enabled`
- 환경변수: `APP_CACHE_RECOMMENDATION_ENABLED`

즉 같은 코드베이스에서 아래 비교가 가능하다.

- 캐시 OFF
- 캐시 ON

### 5.4 사용자 링크 변경 시 사용자 캐시 무효화

파일:

- [UserLinkService.java](/Users/whitejh/project/SWYP-Web/server/src/main/java/swyp12/team9/server/domain/userlink/service/UserLinkService.java)

적용 내용:

- 링크 생성 시 `userLinkIds` 캐시 무효화
- 링크 수정 시 `userLinkIds` 캐시 무효화
- 링크 삭제 시 `userLinkIds` 캐시 무효화

이렇게 하지 않으면 “내가 저장한 링크 제외” 조건이 stale 될 수 있다.

### 5.5 추천 인덱싱 자동화

파일:

- [IndexingEventListener.java](/Users/whitejh/project/SWYP-Web/server/src/main/java/swyp12/team9/server/global/event/IndexingEventListener.java)
- [LinkIndexingService.java](/Users/whitejh/project/SWYP-Web/server/src/main/java/swyp12/team9/server/domain/recommendation/service/LinkIndexingService.java)

변경 전:

- 챗봇 인덱스만 이벤트 기반 자동 갱신
- 추천 인덱스는 관리자 재색인 API에 더 의존

변경 후:

- `UserLinkCreatedEvent` -> 추천 인덱스 추가
- `UserLinkUpdatedEvent` -> 추천 인덱스 재색인
- `UserLinkDeletedEvent` -> 추천 인덱스 삭제
- 인덱싱 성공 후 추천 캐시 전체 무효화

### 5.6 Reference 공개 상태 변경까지 자동 처리

파일:

- [ReferenceVisibilityChangedEvent.java](/Users/whitejh/project/SWYP-Web/server/src/main/java/swyp12/team9/server/domain/reference/event/ReferenceVisibilityChangedEvent.java)
- [ReferenceService.java](/Users/whitejh/project/SWYP-Web/server/src/main/java/swyp12/team9/server/domain/reference/service/ReferenceService.java)
- [ReferenceUserLinkRepository.java](/Users/whitejh/project/SWYP-Web/server/src/main/java/swyp12/team9/server/domain/reference/relation/repository/ReferenceUserLinkRepository.java)

문제:

- 추천 노출 여부는 `Reference.isPublic`에 직접 영향을 받음
- 따라서 `UserLink` 변경 이벤트만 잡아서는 완전하지 않음

해결:

- `Reference.isPublic`이 실제로 바뀌는 경우에만 `ReferenceVisibilityChangedEvent` 발행
- 해당 Reference에 속한 모든 `UserLink`를 조회
- 각 `UserLink`를 추천 인덱스 기준으로 재처리

즉 아래 상태 변화가 모두 자동 반영된다.

- 비공개 -> 공개
- 공개 -> 비공개

---

## 6. 성능 측정 가능하도록 추가한 자산

이번 작업은 “캐싱을 넣는 것”에서 끝내지 않고, **적용 전후를 실제로 비교할 수 있도록 측정 자산**까지 포함했다.

### 6.1 추천 API 전용 k6 스크립트

파일:

- [recommendation-category-benchmark.js](/Users/whitejh/project/SWYP-Web/server/k6-scripts/recommendation-category-benchmark.js)

특징:

- `GET /recommendations?category=경제/시사`만 단독 측정
- 기존 `load-test.js`처럼 쓰기 API를 섞지 않음
- `WARMUP_REQUESTS`로 cold / warm cache 분리 가능

### 6.2 성능 측정 가이드 문서

파일:

- [RECOMMENDATION_CACHE_BENCHMARK_GUIDE.md](/Users/whitejh/project/SWYP-Web/server/docs/RECOMMENDATION_CACHE_BENCHMARK_GUIDE.md)

정리 내용:

- 캐시 OFF / ON cold / ON warm 비교 절차
- 실행 커맨드
- Actuator 메트릭 수집 방법
- 결과 표 템플릿

### 6.3 Actuator 메트릭 카운터

코드 위치:

- [RecommendationService.java](/Users/whitejh/project/SWYP-Web/server/src/main/java/swyp12/team9/server/domain/recommendation/service/RecommendationService.java)
- [RecommendationCacheService.java](/Users/whitejh/project/SWYP-Web/server/src/main/java/swyp12/team9/server/domain/recommendation/service/RecommendationCacheService.java)

추가 메트릭:

- `recommendation.category.cache.requests`
- `recommendation.user_link_ids.cache.requests`
- `recommendation.category.source.calls`
- `recommendation.user_link_ids.source.calls`

이를 통해 단순 응답시간뿐 아니라 아래도 같이 본다.

- cache hit / miss / bypass
- 실제 Elasticsearch 호출 수
- 실제 DB 조회 수

---

## 7. 테스트 전략

기능 추가 후에는 캐시/이벤트/인덱싱 정합성을 검증하는 테스트를 추가했다.

### 7.1 단위 테스트

- [ReferenceServiceTest.java](/Users/whitejh/project/SWYP-Web/server/src/test/java/swyp12/team9/server/domain/reference/service/ReferenceServiceTest.java)
  - 공개 상태 변경 시에만 이벤트가 발행되는지 검증

- [IndexingEventListenerTest.java](/Users/whitejh/project/SWYP-Web/server/src/test/java/swyp12/team9/server/global/event/IndexingEventListenerTest.java)
  - Reference 공개 상태 변경 시 연결된 모든 `UserLink`가 재인덱싱 대상이 되는지 검증

- [LinkIndexingServiceTest.java](/Users/whitejh/project/SWYP-Web/server/src/test/java/swyp12/team9/server/domain/recommendation/service/LinkIndexingServiceTest.java)
  - 인덱싱 성공 후 캐시 무효화가 실행되는지 검증
  - 삭제 경로에서도 캐시 무효화가 실행되는지 검증

### 7.2 통합 테스트

- [ReferenceVisibilityIntegrationTest.java](/Users/whitejh/project/SWYP-Web/server/src/test/java/swyp12/team9/server/domain/reference/service/ReferenceVisibilityIntegrationTest.java)

검증 내용:

- 비공개 폴더를 공개로 바꾸면 커밋 후 추천 인덱싱이 실제로 호출되는지
- 공개 폴더를 비공개로 바꾸면 추천 인덱스 삭제와 캐시 무효화가 실제로 호출되는지

### 7.3 검증 결과

다음 테스트 묶음을 실행해 통과 확인했다.

- `ReferenceServiceTest`
- `IndexingEventListenerTest`
- `LinkIndexingServiceTest`
- `ReferenceVisibilityIntegrationTest`

즉 이번 작업 범위인 “캐싱 + 자동 인덱싱 + 캐시 무효화” 관련 경로는 테스트로 검증됐다.

---

## 8. 기대 효과

### 8.1 응답시간 개선

카테고리별 추천 API는 warm cache 상태에서 다음 효과를 기대할 수 있다.

- p50 / p95 응답시간 감소
- 일부 롱테일 감소
- 동시 사용자 증가 시에도 반복 연산 감소

### 8.2 외부 의존성 호출 감소

- Elasticsearch similarity search 호출 감소
- OpenAI 임베딩 호출 감소
- 사용자 링크 ID 조회 DB 호출 감소

### 8.3 정합성 개선

이전에는 추천 인덱스 최신성 관리가 수동 재색인 흐름에 더 가까웠다.  
이번 작업으로 아래 변화가 생겼다.

- `UserLink` 생성/수정/삭제 -> 자동 반영
- `Reference.isPublic` 변경 -> 자동 반영
- 추천 캐시 무효화 시점도 인덱싱 성공 후로 정렬

즉 “빨라지기만 한 캐시”가 아니라, **정합성을 고려한 캐시**로 발전시켰다.

### 8.4 다중 서버 환경 대응

Redis를 사용했기 때문에 로컬 메모리 캐시 대비 아래 이점이 있다.

- 서버 간 캐시 공유
- 서버 재시작 후 캐시 유지
- 캐시 무효화 일관성 확보

---

## 9. 트레이드오프와 한계

이번 작업으로 해결한 것과 별개로, 아래는 여전히 고려 대상이다.

### 9.1 카테고리 목록 API의 체감 개선 폭은 작음

이 API는 원래 DB를 읽지 않고 enum 고정값을 반환하고 있었다.  
따라서 Redis 적용의 체감 성능 개선은 사실상 작다.

### 9.2 카테고리 추천 캐시는 전체 무효화 전략

현재 `categoryRecommendationIds`는 추천 인덱스 변경 시 전체 비우는 방식이다.

장점:

- 단순하고 안전함
- 카테고리 수가 적어서 비용이 크지 않음

단점:

- 특정 카테고리만 바뀌어도 전체 추천 캐시가 초기화됨

현재는 카테고리 종류가 적고 TTL도 짧아 합리적인 선택으로 판단했다.

### 9.3 성능 수치화는 아직 “도구 준비 완료” 상태

이번 작업으로 측정 가능한 상태는 만들었지만, 실제 수치는 환경에서 k6를 돌려 수집해야 한다.  
즉 문서와 코드가 실험 준비까지 담당했고, 최종 성능 표는 실제 측정 후 채워 넣어야 한다.

---

## 10. 포트폴리오 관점에서 강조할 수 있는 포인트

이 작업은 단순히 `@Cacheable` 몇 줄 추가한 수준이 아니었다.

강조 포인트는 아래와 같다.

- 읽기 성능 문제를 캐시 전략 관점에서 분석
- 사용자별 필터링 때문에 단순 캐싱이 어려운 구조를 2단계 캐싱으로 해결
- 캐시 정합성을 위해 인덱싱 자동화와 이벤트 기반 후처리까지 확장
- `Reference.isPublic` 같은 간접 변경 요인까지 추적
- 캐시 ON/OFF 비교가 가능하도록 실험 토글과 메트릭 추가
- k6 스크립트, Actuator 메트릭, 결과 표 템플릿까지 포함해 “측정 가능한 개선”으로 마무리

즉 이 작업은 다음을 함께 보여준다.

- 백엔드 성능 최적화
- Redis 캐시 설계
- Elasticsearch 인덱싱 정합성 관리
- Spring 이벤트 기반 아키텍처
- 테스트/벤치마크까지 포함한 엔지니어링 마감 능력

---

## 11. 관련 파일 정리

### 주요 구현 파일

- [RedisConfig.java](/Users/whitejh/project/SWYP-Web/server/src/main/java/swyp12/team9/server/global/config/RedisConfig.java)
- [RecommendationCacheService.java](/Users/whitejh/project/SWYP-Web/server/src/main/java/swyp12/team9/server/domain/recommendation/service/RecommendationCacheService.java)
- [RecommendationService.java](/Users/whitejh/project/SWYP-Web/server/src/main/java/swyp12/team9/server/domain/recommendation/service/RecommendationService.java)
- [RecommendationController.java](/Users/whitejh/project/SWYP-Web/server/src/main/java/swyp12/team9/server/domain/recommendation/controller/RecommendationController.java)
- [UserLinkService.java](/Users/whitejh/project/SWYP-Web/server/src/main/java/swyp12/team9/server/domain/userlink/service/UserLinkService.java)
- [LinkIndexingService.java](/Users/whitejh/project/SWYP-Web/server/src/main/java/swyp12/team9/server/domain/recommendation/service/LinkIndexingService.java)
- [IndexingEventListener.java](/Users/whitejh/project/SWYP-Web/server/src/main/java/swyp12/team9/server/global/event/IndexingEventListener.java)
- [ReferenceService.java](/Users/whitejh/project/SWYP-Web/server/src/main/java/swyp12/team9/server/domain/reference/service/ReferenceService.java)
- [ReferenceVisibilityChangedEvent.java](/Users/whitejh/project/SWYP-Web/server/src/main/java/swyp12/team9/server/domain/reference/event/ReferenceVisibilityChangedEvent.java)
- [ReferenceUserLinkRepository.java](/Users/whitejh/project/SWYP-Web/server/src/main/java/swyp12/team9/server/domain/reference/relation/repository/ReferenceUserLinkRepository.java)

### 테스트 파일

- [ReferenceServiceTest.java](/Users/whitejh/project/SWYP-Web/server/src/test/java/swyp12/team9/server/domain/reference/service/ReferenceServiceTest.java)
- [IndexingEventListenerTest.java](/Users/whitejh/project/SWYP-Web/server/src/test/java/swyp12/team9/server/global/event/IndexingEventListenerTest.java)
- [LinkIndexingServiceTest.java](/Users/whitejh/project/SWYP-Web/server/src/test/java/swyp12/team9/server/domain/recommendation/service/LinkIndexingServiceTest.java)
- [ReferenceVisibilityIntegrationTest.java](/Users/whitejh/project/SWYP-Web/server/src/test/java/swyp12/team9/server/domain/reference/service/ReferenceVisibilityIntegrationTest.java)

### 성능 측정 자산

- [recommendation-category-benchmark.js](/Users/whitejh/project/SWYP-Web/server/k6-scripts/recommendation-category-benchmark.js)
- [RECOMMENDATION_CACHE_BENCHMARK_GUIDE.md](/Users/whitejh/project/SWYP-Web/server/docs/RECOMMENDATION_CACHE_BENCHMARK_GUIDE.md)

---

## 12. 한 줄 요약

추천 시스템에 Redis 캐싱을 도입하면서, 단순 조회 성능 개선에 그치지 않고 **추천 인덱싱 자동화, 이벤트 기반 정합성 확보, 캐시 무효화 설계, 성능 측정 자산 구축까지 end-to-end로 정리한 리팩터링**이다.
