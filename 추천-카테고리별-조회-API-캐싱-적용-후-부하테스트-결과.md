# 추천 카테고리별 조회 API 캐싱 적용 후 부하테스트 결과

작성일: 2026-05-07

이 문서는 추천 Redis 캐싱 적용 후 배포 서버에서 `recommendation-category-benchmark.js`로 측정한 결과를 정리한다.

기존 캐싱 적용 전 기준선은 같은 폴더의 `RECOMMENDATION_CACHE_BENCHMARK_RESULT.md`를 참고했다.

---

## 1. 측정 목적

추천 카테고리 API에 Redis 캐싱을 적용한 뒤, 카테고리별 추천 후보 ID 캐싱이 실제 부하 상황에서 응답시간과 처리량을 개선하는지 확인한다.

측정 대상 API:

```text
GET /api/v1/recommendations?category={category}&size=10
```

캐싱 적용 전에는 카테고리 추천 요청마다 Elasticsearch vector search가 반복됐다.

캐싱 적용 후에는 카테고리별 추천 후보 UserLink ID 목록을 Redis에 저장하고, 같은 카테고리 요청에서는 캐시된 후보 ID를 재사용한다.

---

## 2. 측정 대상

테스트 스크립트:

```text
k6-scripts/recommendation-category-benchmark.js
```

테스트 대상 카테고리:

```text
경제/시사
뷰티/패션
요리/식품
운동/건강
인문/지식
직장/자기개발
홈/리빙
기타
```

각 iteration은 위 8개 카테고리 중 하나를 랜덤으로 선택해 요청한다.

---

## 3. 측정 환경

캐싱 상태:

```text
추천 Redis 캐싱 적용 후
```

측정 대상:

```text
캐싱 적용 코드가 배포된 개발 서버
```

인증 여부:

```text
USE_AUTH=false
```

카테고리 추천 조회 API는 익명 접근이 허용되어 있어 로그인 없이 측정했다.

처음에는 `USE_AUTH=true`로 실행했으나 로그인 API가 `401`을 반환해 setup 단계에서 실패했다. 추천 API 자체의 부하테스트 목적에 맞춰 이후 테스트는 `USE_AUTH=false`로 진행했다.

---

## 4. 실행 조건

| 항목 | 값 |
|---|---:|
| VUs | 20 |
| steady duration | 60s |
| ramp-up | 15s |
| ramp-down | 10s |
| size | 10 |
| 인증 | false |

이번 측정은 두 가지 조건으로 수행했다.

| 조건 | 설명 |
|---|---|
| 워밍업 없음 | `WARMUP_REQUESTS=0`으로 본 테스트를 바로 시작 |
| 워밍업 후 | setup 단계에서 8개 카테고리를 1회씩 호출한 뒤 본 테스트 시작 |

실행 명령:

```bash
K6_WEB_DASHBOARD=false k6 run \
  --env BASE_URL="$BASE_URL" \
  --env USE_AUTH=false \
  --env WARMUP_REQUESTS=0 \
  --env VUS=20 \
  --env DURATION=60s \
  k6-scripts/recommendation-category-benchmark.js
```

```bash
K6_WEB_DASHBOARD=false k6 run \
  --env BASE_URL="$BASE_URL" \
  --env USE_AUTH=false \
  --env WARMUP_REQUESTS=1 \
  --env VUS=20 \
  --env DURATION=60s \
  k6-scripts/recommendation-category-benchmark.js
```

---

## 5. 측정 제한사항

`run-cache-benchmark.sh both`로 cold/warm 테스트를 자동 실행하려 했으나, 원격 Redis 캐시 초기화를 위한 SSH 접속이 실패했다.

```text
Permission denied (publickey)
```

따라서 이번 측정에서는 Redis 캐시를 명령으로 강제 삭제하지 못했다.

다만 캐싱 적용 전에는 원격 Redis 추천 캐시를 사용하지 않았기 때문에, 캐싱 적용 후 첫 실행은 Redis 추천 캐시가 비어 있었을 가능성이 높다. 이 경우 첫 번째 실행은 다음 성격을 가진다.

```text
초반 일부 요청: cold cache
이후 대부분 요청: 테스트 중 채워진 warm cache
```

즉 `WARMUP_REQUESTS=0` 결과는 순수 cold cache 결과가 아니라, cold-start와 warm cache가 섞인 결과로 해석해야 한다.

`WARMUP_REQUESTS=1` 결과는 본 테스트 전에 8개 카테고리를 미리 호출했기 때문에, 본 부하 구간 대부분이 warm cache 상태였다고 볼 수 있다.

---

## 6. 캐싱 적용 후 측정 결과

| 조건 | 요청 수 | 실패율 | RPS | avg | p50 | p90 | p95 | max |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 워밍업 없음 | 10,920 | 0.00% | 128.42 | 132.95ms | 118.63ms | 193.82ms | 226.16ms | 6.03s |
| 워밍업 후 | 14,635 | 0.00% | 171.43 | 99.14ms | 90.68ms | 150.90ms | 181.30ms | 532.94ms |

워밍업 없음 원본 k6 요약:

```text
http_reqs: 10,920
http_req_failed: 0.00%

rec_category_duration_ms:
  avg: 132.95ms
  min: 24.27ms
  med: 118.63ms
  max: 6.03s
  p90: 193.82ms
  p95: 226.16ms
```

워밍업 후 원본 k6 요약:

```text
http_reqs: 14,635
http_req_failed: 0.00%

rec_category_duration_ms:
  avg: 99.14ms
  min: 20.90ms
  med: 90.68ms
  max: 532.94ms
  p90: 150.90ms
  p95: 181.30ms
```

---

## 7. 워밍업 전후 비교

| 항목 | 워밍업 없음 | 워밍업 후 | 변화 |
|---|---:|---:|---:|
| 요청 수 | 10,920 | 14,635 | +34.0% |
| RPS | 128.42 | 171.43 | +33.5% |
| avg | 132.95ms | 99.14ms | -25.4% |
| p90 | 193.82ms | 150.90ms | -22.1% |
| p95 | 226.16ms | 181.30ms | -19.8% |
| max | 6.03s | 532.94ms | tail latency 크게 감소 |
| 실패율 | 0.00% | 0.00% | 동일 |

워밍업 후에는 동일한 20 VUs 조건에서 처리량이 약 `33.5%` 증가했고, p95는 약 `19.8%` 감소했다.

특히 워밍업 없음 실행에서는 최대 응답시간이 `6.03s`까지 증가했으나, 워밍업 후에는 최대 응답시간이 `532.94ms`로 안정화됐다. 이는 초기 cache miss 또는 Elasticsearch 경로에서 발생할 수 있는 tail latency가 warm cache 상태에서 크게 줄어든 것으로 해석할 수 있다.

---

## 8. 캐싱 적용 전후 비교

캐싱 적용 전 기준선은 `RECOMMENDATION_CACHE_BENCHMARK_RESULT.md`의 develop 측정 결과를 사용했다.

| 조건 | 요청 수 | 실패율 | RPS | avg | p50 | p90 | p95 | max |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 캐싱 전 develop | 2,206 | 0.00% | 25.93 | 661.30ms | 684.91ms | 844.73ms | 934.19ms | 1.44s |
| 캐싱 후 워밍업 없음 | 10,920 | 0.00% | 128.42 | 132.95ms | 118.63ms | 193.82ms | 226.16ms | 6.03s |
| 캐싱 후 워밍업 | 14,635 | 0.00% | 171.43 | 99.14ms | 90.68ms | 150.90ms | 181.30ms | 532.94ms |

캐싱 전 대비 개선율:

| 항목 | 캐싱 후 워밍업 없음 | 캐싱 후 워밍업 |
|---|---:|---:|
| RPS | +395.3% | +561.1% |
| avg | -79.9% | -85.0% |
| p90 | -77.1% | -82.1% |
| p95 | -75.8% | -80.6% |
| 실패율 | 0.00% 유지 | 0.00% 유지 |

계산식:

```text
응답시간 개선율 = (캐싱 전 응답시간 - 캐싱 후 응답시간) / 캐싱 전 응답시간 * 100
RPS 증가율 = (캐싱 후 RPS - 캐싱 전 RPS) / 캐싱 전 RPS * 100
```

캐싱 전 p95는 `934.19ms`였고, 캐싱 후 warm cache p95는 `181.30ms`였다.

```text
(934.19 - 181.30) / 934.19 * 100 = 80.6%
```

따라서 같은 부하 조건에서 p95 응답시간은 약 `80.6%` 감소했다.

---

## 9. 결과 해석

캐싱 적용 후 추천 카테고리 API는 캐싱 전 기준선 대비 평균 응답시간, p90, p95, 처리량 모두 크게 개선됐다.

가장 의미 있는 비교는 캐싱 전 develop 결과와 캐싱 후 warm cache 결과다.

```text
캐싱 전:
  avg: 661.30ms
  p95: 934.19ms
  RPS: 25.93

캐싱 후 warm cache:
  avg: 99.14ms
  p95: 181.30ms
  RPS: 171.43
```

이는 카테고리별 추천 후보 ID를 Redis에 저장함으로써 반복적인 Elasticsearch vector search 비용이 줄어든 결과로 볼 수 있다.

워밍업 없음 실행에서도 캐싱 전 대비 성능이 크게 개선됐다. 다만 해당 실행은 테스트 도중 캐시가 점진적으로 채워지는 cold-start 성격이므로, 순수 cold cache 결과로 보기는 어렵다.

---

## 10. 결론

추천 Redis 캐싱 적용 후 부하테스트 결과, warm cache 기준으로 다음 개선을 확인했다.

```text
p95: 934.19ms -> 181.30ms (-80.6%)
avg: 661.30ms -> 99.14ms (-85.0%)
RPS: 25.93 -> 171.43 (+561.1%)
실패율: 0.00% 유지
```

따라서 `categoryRecommendationIds` 캐싱은 추천 카테고리 API의 반복 조회 성능을 유의미하게 개선했다.

추가로 원격 Redis 캐시를 테스트 전에 명령으로 비울 수 있는 SSH 권한이 준비되면, 순수 cold cache와 warm cache를 더 명확히 분리한 재측정이 가능하다. 다만 이번 측정에서도 캐싱 적용 전 대비 warm cache 성능 개선 폭은 충분히 확인됐다.

---

## 11. Redis serializer 수정 후 추가 부하테스트

추천 ID 목록 캐시의 Redis 역직렬화 오류를 수정한 뒤, 동일 API에 대해 추가 부하테스트를 수행했다.

이번 추가 측정의 목적은 두 가지였다.

```text
1. 기존 성능 측정 스크립트에서 HTTP 오류율과 응답시간이 안정적인지 확인
2. 새 회귀 검증 스크립트에서 "카테고리 이동 후 재조회 시 빈 배열" 문제가 재발하는지 확인
```

추가 측정 대상 스크립트:

```text
k6-scripts/recommendation-category-benchmark.js
k6-scripts/recommendation-category-cache-regression.js
```

측정 대상 API:

```text
GET /api/v1/recommendations?category={category}&size=10
```

인증 여부:

```text
USE_AUTH=false
```

처음에는 `USE_AUTH=true`로 실행했으나 로그인 setup 단계에서 다음 응답을 받아 실패했다.

```text
POST /api/v1/auth/login
401 ATH001 인증이 필요합니다
```

따라서 추천 API 자체의 성능 및 응답 검증을 위해 인증 없이 측정했다.

### 11.1 기존 성능 측정 결과

실행 스크립트:

```text
k6-scripts/recommendation-category-benchmark.js
```

실행 조건:

| 항목 | 값 |
|---|---:|
| VUs | 20 |
| steady duration | 60s |
| ramp-up | 15s |
| ramp-down | 10s |
| 인증 | false |
| 워밍업 | 8개 카테고리 1회 |

측정 결과:

| 항목 | 값 |
|---|---:|
| 요청 수 | 1,855 |
| 실패율 | 0.00% |
| checks 성공률 | 100.00% |
| avg | 788.32ms |
| p50 | 800.77ms |
| p90 | 990.23ms |
| p95 | 1.08s |
| max | 6.21s |

원본 k6 요약:

```text
http_reqs: 1,855
http_req_failed: 0.00%

rec_category_duration_ms:
  avg: 788.94ms
  min: 132.35ms
  med: 801.07ms
  max: 6.21s
  p90: 989.57ms
  p95: 1.07s
```

이 결과만 보면 HTTP 오류 없이 API가 안정적으로 응답했다.

다만 기존 `recommendation-category-benchmark.js`는 `data.contents` 필드가 존재하는지만 확인한다.

```javascript
JSON.parse(r.body)?.data?.contents !== undefined
```

따라서 다음 응답도 성공으로 처리된다.

```json
{
  "status": 200,
  "message": "요청 성공",
  "data": {
    "contents": [],
    "nextCursor": null,
    "hasNext": false
  }
}
```

즉 기존 성능 측정 스크립트는 응답시간과 HTTP 실패율 확인에는 사용할 수 있지만,
추천 링크가 실제로 반환됐는지까지 검증하기에는 부족하다.

### 11.2 카테고리 캐시 회귀 검증 결과

기존 스크립트의 한계를 보완하기 위해 별도 회귀 검증 스크립트를 추가했다.

실행 스크립트:

```text
k6-scripts/recommendation-category-cache-regression.js
```

검증 흐름:

```text
경제/시사 조회
→ 다른 카테고리 조회
→ 경제/시사 재조회
```

이 흐름은 실제 장애 증상이었던 다음 패턴을 검증하기 위한 것이다.

```text
첫 카테고리 조회는 정상
다른 카테고리 이동
기존 카테고리로 돌아오면 빈 배열 반환
```

실행 조건:

| 항목 | 값 |
|---|---:|
| VUs | 10 |
| steady duration | 60s |
| ramp-up | 10s |
| ramp-down | 10s |
| 인증 | false |
| PRIMARY_CATEGORY | 경제/시사 |
| ALT_CATEGORIES | 뷰티/패션, 요리/식품, 운동/건강, 인문/지식 |
| EXPECT_NON_EMPTY | true |

측정 결과:

| 항목 | 값 |
|---|---:|
| 요청 수 | 1,575 |
| HTTP 실패율 | 0.00% |
| p95 | 629.71ms |
| empty responses | 1,575 |
| invalid responses | 1,575 |
| non-empty rate | 0.00% |

원본 k6 요약:

```text
http_reqs: 1,575
http_req_failed: 0.00%

rec_cache_regression_duration_ms:
  avg: 451.65ms
  min: 121.65ms
  med: 410.02ms
  max: 5.93s
  p90: 563.22ms
  p95: 629.71ms

rec_cache_regression_empty_responses: 1,575
rec_cache_regression_invalid_responses: 1,575
rec_cache_regression_non_empty_rate: 0.00%
```

실패한 check:

```text
primary_first: contents non-empty
  0% — ✓ 0 / ✗ 525

alternate: contents non-empty
  0% — ✓ 0 / ✗ 525

primary_return: contents non-empty
  0% — ✓ 0 / ✗ 525
```

대표 응답:

```json
{
  "status": 200,
  "message": "요청 성공",
  "data": {
    "contents": [],
    "nextCursor": null,
    "hasNext": false
  }
}
```

### 11.3 추가 측정 해석

기존 성능 측정에서는 HTTP 실패율이 `0.00%`였고 p95도 임계값인 `3s` 안에 들어왔다.
따라서 API 서버가 부하를 받아 처리하는 과정 자체는 안정적이었다.

하지만 회귀 검증 스크립트에서는 모든 요청이 빈 배열을 반환했다.

중요한 점은 빈 배열이 `primary_return`에서만 발생한 것이 아니라는 점이다.

```text
primary_first: 빈 배열
alternate: 빈 배열
primary_return: 빈 배열
```

따라서 이 결과는 "카테고리 이동 후 재조회 시 캐시가 깨지는 문제"라기보다,
추가 측정 당시 테스트 대상 환경에서 추천 API가 첫 조회부터 추천 콘텐츠를 반환하지 못한 상태였다고 해석하는 것이 더 타당하다.

가능성이 높은 원인은 다음과 같다.

```text
1. 테스트 대상 환경의 Elasticsearch 추천 색인이 비어 있거나 최신 상태가 아님
2. 테스트 대상 환경의 Redis 추천 캐시가 빈 결과 또는 오래된 값으로 남아 있음
3. 테스트 대상 BASE_URL이 기대한 운영/개발 환경과 다름
4. 해당 환경에서 카테고리별 추천 후보는 있으나 응답 생성 단계에서 모두 제외됨
```

이번 회귀 검증 결과만으로 Redis serializer 수정이 실패했다고 단정하기는 어렵다.
그 이유는 첫 조회부터 빈 배열이었기 때문이다.
serializer 문제가 재조회 시점의 cache hit에서만 나타난다면 보통 다음 패턴이 더 자연스럽다.

```text
primary_first: 정상
alternate: 정상 또는 빈 결과
primary_return: 빈 배열
```

반면 이번 측정은 모든 단계가 빈 배열이었다.

### 11.4 다음 검증 순서

회귀 검증 부하테스트를 다시 수행하기 전에 테스트 대상 환경의 데이터 상태를 먼저 맞춰야 한다.

권장 순서:

```text
1. BASE_URL이 의도한 환경인지 확인
2. 관리자 전체 색인 실행
3. Redis 추천 ID 캐시 삭제
   - categoryRecommendationIds*
   - userLinkIds*
4. 단건 API 조회로 경제/시사 contents가 비어 있지 않은지 확인
5. recommendation-category-cache-regression.js 재실행
6. 서버 로그에서 Redis 역직렬화 에러가 재발하지 않는지 확인
```

Redis 캐시 삭제 예시:

```redis
EVAL "for _,p in ipairs(ARGV) do for _,k in ipairs(redis.call('keys', p)) do redis.call('del', k) end end" 0 "categoryRecommendationIds*" "userLinkIds*"
```

단건 확인 예시:

```bash
curl "$BASE_URL/api/v1/recommendations?category=%EA%B2%BD%EC%A0%9C%2F%EC%8B%9C%EC%82%AC&size=10"
```

단건 조회에서 `contents`가 비어 있지 않은 것을 확인한 뒤 회귀 검증을 실행해야,
부하테스트 실패 원인을 캐시 재조회 문제로 해석할 수 있다.
