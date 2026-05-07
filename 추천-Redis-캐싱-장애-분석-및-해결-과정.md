# 추천 Redis 캐싱 장애 분석 및 해결 과정

작성일: 2026-05-07

이 문서는 추천 카테고리 조회 API에 Redis 캐싱을 적용한 뒤 발생한 화면 미노출 문제와 그 원인 분석, 해결 과정을 정리한다.

대상 API:

```text
GET /api/v1/recommendations?category={category}&size={size}&cursor={cursor}
```

관련 주요 코드:

```text
src/main/java/swyp12/team9/server/domain/recommendation/service/RecommendationService.java
src/main/java/swyp12/team9/server/domain/recommendation/service/RecommendationCacheService.java
src/main/java/swyp12/team9/server/domain/recommendation/service/LinkIndexingService.java
src/main/java/swyp12/team9/server/domain/recommendation/event/RecommendationIndexingEventListener.java
src/main/java/swyp12/team9/server/global/config/RedisConfig.java
src/main/java/swyp12/team9/server/ServerApplication.java
```

---

## 1. 문제 상황

추천 Redis 캐싱 코드가 배포된 뒤 탐색 화면에서 카테고리별 링크가 보이지 않는 문제가 발생했다.

관찰된 증상은 두 가지였다.

```text
1. 관리자 전체 색인 전에는 카테고리를 눌러도 "찾는 링크가 없어요" 화면이 표시됨
2. 관리자 전체 색인 후에는 링크가 보이지만, 다른 카테고리를 눌렀다가 원래 카테고리로 돌아오면 다시 링크가 사라짐
```

두 번째 증상이 특히 Redis 캐싱 문제를 의심하게 만든 핵심 단서였다.

```text
첫 조회: 정상
다시 조회: 빈 결과
```

이 패턴은 첫 조회는 Elasticsearch/DB에서 직접 가져온 결과를 사용하고, 두 번째 조회는 Redis cache hit 결과를 사용하는 흐름에서 자주 발생한다.

---

## 2. 추천 카테고리 조회 흐름

캐싱 적용 후 카테고리 추천 조회 흐름은 다음과 같다.

```text
카테고리 선택
→ category 값 전처리
→ Redis categoryRecommendationIds 캐시 조회
→ 캐시 miss면 Elasticsearch vector search 수행
→ 검색 결과에서 UserLink ID 목록 추출
→ UserLink ID 목록을 Redis에 저장
→ 사용자 저장 Link ID 목록(userLinkIds) 캐시 조회
→ 이미 저장한 링크 제외
→ UserLink ID로 DB 조회
→ RecommendationResponse 생성
→ cursor 기반 응답 반환
```

카테고리명 전처리는 다음과 같이 수행된다.

```java
String processedCategory = category.contains("/")
        ? category.replace("/", " ")
        : category;
```

예를 들어 `경제/시사`는 Redis 캐시 및 Elasticsearch 검색 요청에서 `경제 시사`로 사용된다.

```text
경제/시사 → 경제 시사
```

이 처리는 `/` 문자가 임베딩 검색 품질에 불필요한 영향을 주지 않도록 하기 위한 전처리이며, 이번 장애의 직접 원인은 아니라고 판단했다.

---

## 3. 관리자 전체 색인이 필요한 이유

추천 카테고리 API는 DB의 링크를 직접 카테고리 조건으로 조회하지 않는다.

카테고리 추천은 Elasticsearch vector search 기반으로 동작한다. 따라서 DB에 링크가 있어도 추천용 Elasticsearch 인덱스에 문서가 없으면 추천 결과가 나오지 않는다.

관리자 전체 색인 API:

```text
POST /api/v1/recommendations/index
```

색인 대상 조건:

```text
1. 공개 Reference에 연결된 UserLink
2. Link processingStatus = READY
3. Link title 존재
4. Link aiSummary 존재
```

관련 코드:

```java
private boolean hasValidContent(Link link) {
    return link.getProcessingStatus() == LinkProcessingStatus.READY
            && link.getTitle() != null && !link.getTitle().trim().isEmpty()
            && link.getAiSummary() != null && !link.getAiSummary().trim().isEmpty();
}
```

따라서 관리자 색인을 실행했는데도 결과가 없다면 먼저 색인 가능한 데이터가 실제로 있는지 확인해야 한다.

색인 가능 UserLink 수 확인 SQL:

```sql
SELECT COUNT(DISTINCT ul.user_link_id) AS indexable_count
FROM user_links ul
JOIN links l ON l.link_id = ul.link_id
JOIN reference_user_links rul ON rul.user_link_id = ul.user_link_id
JOIN reference r ON r.reference_id = rul.reference_id
WHERE r.is_public = true
  AND l.processing_status = 'READY'
  AND l.title IS NOT NULL
  AND TRIM(l.title) <> ''
  AND l.ai_summary IS NOT NULL
  AND TRIM(l.ai_summary) <> '';
```

상태별 분포 확인 SQL:

```sql
SELECT
  l.processing_status,
  r.is_public,
  COUNT(DISTINCT ul.user_link_id) AS cnt
FROM user_links ul
JOIN links l ON l.link_id = ul.link_id
JOIN reference_user_links rul ON rul.user_link_id = ul.user_link_id
JOIN reference r ON r.reference_id = rul.reference_id
GROUP BY l.processing_status, r.is_public;
```

---

## 4. 원인 후보

문제 분석 과정에서 다음 원인 후보를 검토했다.

```text
1. 추천용 Elasticsearch 인덱스가 비어 있음
2. 공개 Reference에 연결된 READY 링크가 없음
3. title 또는 aiSummary가 비어 있어 색인에서 제외됨
4. Redis에 빈 추천 결과가 캐시됨
5. Redis 역직렬화 후 ID 타입이 Long으로 복원되지 않음
6. 로그인 사용자가 이미 저장한 링크라 추천 결과에서 제외됨
7. 프론트에서 카테고리 변경 시 cursor를 초기화하지 않음
```

이 중 실제 증상과 가장 잘 맞는 것은 4번과 5번이었다.

---

## 5. 빈 결과 캐시 문제

기존 캐싱 코드는 Elasticsearch 검색 결과가 빈 리스트여도 그대로 Redis에 저장할 수 있었다.

예를 들어 색인 전에 사용자가 `경제/시사` 카테고리를 조회하면 다음과 같은 값이 Redis에 저장될 수 있다.

```text
categoryRecommendationIds::경제 시사 = []
```

이후 관리자 전체 색인을 통해 Elasticsearch에 문서가 들어가도, Redis에 이미 빈 리스트가 남아 있으면 TTL 동안 계속 빈 결과를 반환할 수 있다.

현재 `categoryRecommendationIds` TTL은 30분이다.

```java
cacheConfigurations.put("categoryRecommendationIds", defaultConfig.entryTtl(Duration.ofMinutes(30)));
```

즉 색인 전 조회로 만들어진 빈 캐시가 최대 30분 동안 화면에 영향을 줄 수 있다.

해결:

```java
@Cacheable(
        value = "categoryRecommendationIds",
        key = "#category",
        unless = "#result == null || #result.isEmpty()"
)
public List<Long> getCategoryRecommendationUserLinkIds(String category) {
    return loadCategoryRecommendationUserLinkIds(category);
}
```

빈 추천 후보는 캐시하지 않도록 변경했다.

이렇게 하면 색인 전이나 Elasticsearch 일시 장애 등으로 빈 결과가 발생해도 그 빈 결과가 Redis에 고정되지 않는다.

---

## 6. Redis 역직렬화와 ID 타입 문제

두 번째 증상은 다음 패턴이었다.

```text
관리자 전체 색인 직후 첫 조회는 정상
다른 카테고리 이동 후 원래 카테고리 재조회 시 빈 결과
```

이 패턴은 Redis cache hit 시점에만 문제가 생긴다는 의미다.

캐시 miss 때는 `RecommendationCacheService`가 Elasticsearch에서 직접 검색하고 `List<Long>`을 반환한다.

```java
return results.stream()
        .map(doc -> getLongFromMetadata(doc.getMetadata(), "userLinkId"))
        .filter(Objects::nonNull)
        .toList();
```

하지만 이 값이 Redis에 저장되면 자바 객체 그대로 저장되는 것이 아니라 JSON/바이트 형태로 직렬화된다.

예시:

```java
List<Long> ids = List.of(1L, 2L, 3L);
```

Redis 저장 형태는 개념적으로 다음과 비슷하다.

```json
[1, 2, 3]
```

이를 다시 역직렬화할 때 JSON 숫자 값은 항상 `Long`으로 복원된다고 보장하기 어렵다. 값이 작으면 `Integer` 등으로 복원될 수 있다.

```java
List<?> idsFromRedis = List.of(1, 2, 3); // Integer일 수 있음
```

겉보기에는 같은 숫자지만 타입은 다르다.

```text
1L = Long
1  = Integer
```

이 값이 그대로 JPA repository의 `findAllById()`로 들어가면, repository ID 타입이 `Long`인데 실제 컬렉션 내부 값이 `Integer`라 조회가 비정상적으로 동작하거나 결과가 비어 보일 수 있다.

그래서 다음 현상이 발생할 수 있다.

```text
첫 조회: ES 결과 List<Long> 사용 → 정상
재조회: Redis 결과 List<Integer> 사용 → DB 조회 실패 또는 빈 결과
```

해결:

Redis에서 꺼낸 ID 목록은 사용 전에 반드시 `Long`으로 정규화한다.

```java
private List<Long> normalizeIds(List<?> ids) {
    return ids.stream()
            .map(this::toLong)
            .filter(Objects::nonNull)
            .toList();
}

private Long toLong(Object value) {
    if (value == null) {
        return null;
    }
    if (value instanceof Long longValue) {
        return longValue;
    }
    if (value instanceof Number number) {
        return number.longValue();
    }
    try {
        return Long.parseLong(value.toString());
    } catch (NumberFormatException e) {
        return null;
    }
}
```

적용 위치:

```java
List<Long> categoryUserLinkIds =
        normalizeIds(cacheService.getCategoryRecommendationUserLinkIds(processedCategory));

Set<Long> myLinkIds = userId != null
        ? new HashSet<>(normalizeIds(cacheService.getUserLinkIds(userId)))
        : Collections.emptySet();
```

이렇게 하면 Redis가 `Integer`, `Long`, `String` 중 어떤 형태로 숫자 ID를 복원해도 DB 조회 전에는 `Long`으로 통일된다.

### 6.1 운영 Redis에서 확인된 typed JSON wrapper 문제

추가 운영 확인 과정에서 `categoryRecommendationIds::경제 시사` 키가 빈 리스트가 아니라 다음과 같은 형태로 저장되어 있음을 확인했다.

```text
categoryRecommendationIds::경제 시사
= [["java.lang.Long",108], ["java.lang.Long",75], ["java.lang.Long",58], ...]
```

즉 캐시 자체는 비어 있지 않았고, 추천 후보 UserLink ID도 충분히 존재했다.

하지만 인증 없이 API를 호출해도 응답은 비어 있었다.

```json
{
  "contents": [],
  "nextCursor": null,
  "hasNext": false
}
```

이로 인해 원인을 다음처럼 좁힐 수 있었다.

```text
1. 로그인 사용자 필터링 문제 아님
   - 인증 없이 호출해도 빈 배열이었기 때문

2. Redis 빈 캐시 문제 아님
   - categoryRecommendationIds 값에 후보 ID가 존재했기 때문

3. Redis 역직렬화 결과를 Long ID로 정규화하지 못하는 문제 가능성이 높음
   - Redis 값이 단순 [108, 75]가 아니라 [["java.lang.Long", 108], ...] 형태였기 때문
```

기존 `toLong()`은 `Long`, `Number`, `String` 정도만 처리했다. 따라서 Redis에서 꺼낸 원소가 다음처럼 역직렬화되면 정상 변환하지 못할 수 있었다.

```java
List.of("java.lang.Long", 108)
```

이 경우 `normalizeIds()` 이후 후보 ID가 사라지고, 결과적으로 API 응답이 빈 배열이 될 수 있다.

해결은 typed JSON wrapper 형태를 처리하는 것이다.

```java
if (value instanceof List<?> list && isTypedValueWrapper(list.get(0), list.size())) {
    return toLong(list.get(1));
}
if (value.getClass().isArray() && isTypedValueWrapper(Array.get(value, 0), Array.getLength(value))) {
    return toLong(Array.get(value, 1));
}
```

단, 길이가 2인 모든 `List`/배열을 typed wrapper로 간주하면 안 된다.

예를 들어 일반 값이 다음처럼 들어왔을 때:

```json
[1, 2]
```

이를 typed wrapper로 오해하면 `2L`로 변환하는 오동작이 발생할 수 있다.

따라서 첫 번째 원소가 타입 마커 문자열인 경우에만 typed wrapper로 간주하도록 조건을 좁혔다.

```java
private boolean isTypedValueWrapper(Object typeMarker, int size) {
    return size == 2
            && typeMarker instanceof String marker
            && marker.startsWith("java.");
}
```

이렇게 하면 다음 변환만 허용된다.

```text
["java.lang.Long", 108] → 108L
```

반면 일반 배열/리스트는 typed wrapper로 오해하지 않는다.

```text
[1, 2] → typed wrapper 아님
```

### 6.2 운영 로그로 확인한 Spring Cache 역직렬화 실패

typed JSON wrapper 보정 코드를 배포한 뒤에도 운영 환경에서 다음 증상이 다시 확인됐다.

```text
관리자 전체 색인 직후 카테고리별 추천 링크는 정상 노출됨
다른 카테고리로 이동했다가 기존 카테고리로 돌아오면 다시 빈 배열 응답
```

이때 운영 서버 로그에는 다음 에러가 반복적으로 찍혔다.

```text
카테고리 추천 캐시 조회 실패:
Could not read JSON:
Unexpected token (START_ARRAY), expected VALUE_STRING:
need String, Number of Boolean value that contains type id
(for subtype of java.lang.Object)
```

같은 시간대에 관리자 전체 색인은 정상 완료됐다.

```text
총 251 개의 UserLink를 Elasticsearch에 인덱싱 완료
```

또한 일부 요청에서는 캐시 후보 ID 수가 정상적으로 조회됐다.

```text
[카테고리 추천] 캐시 조회 결과: 246개
```

이 로그를 통해 문제를 더 정확히 좁힐 수 있었다.

```text
1. Elasticsearch 색인 실패가 아님
   - 관리자 전체 색인 완료 로그가 존재함

2. Redis에 후보 ID가 없는 문제가 아님
   - categoryRecommendationIds 캐시에 246개 수준의 후보가 존재함

3. normalizeIds() 내부 변환 실패만의 문제가 아님
   - Spring Cache가 Redis 값을 읽어 자바 객체로 반환하기 전에 JSON 역직렬화 예외가 발생함
```

즉 기존 보정 로직은 다음 단계에서만 동작할 수 있다.

```java
List<?> rawCategoryUserLinkIds =
        cacheService.getCategoryRecommendationUserLinkIds(processedCategory);

List<Long> categoryUserLinkIds = normalizeIds(rawCategoryUserLinkIds);
```

하지만 운영 로그의 에러는 `getCategoryRecommendationUserLinkIds()` 호출 내부에서 발생했다.
따라서 `normalizeIds()`까지 도달하지 못하고 catch 블록으로 빠지는 상황이었다.

문제의 핵심은 `categoryRecommendationIds`처럼 단순한 `List<Long>` ID 목록 캐시에도
`GenericJackson2JsonRedisSerializer`가 적용되면서 Jackson 타입 메타데이터가 Redis 값에 섞인 것이다.

운영 Redis에서 확인한 값은 다음과 같았다.

```text
categoryRecommendationIds::경제 시사
= [["java.lang.Long",108], ["java.lang.Long",75], ["java.lang.Long",58], ...]
```

이 형태는 사람이 보기에는 JSON 배열이지만, Spring Cache가 `Object` 타입으로 역직렬화할 때
타입 ID 위치를 기대한 구조와 실제 구조가 어긋나면 다음 에러가 발생할 수 있다.

```text
Unexpected token (START_ARRAY), expected VALUE_STRING
```

결론적으로 이 단계의 문제는 "Redis에서 꺼낸 ID를 Long으로 바꾸지 못함"보다 앞선 문제였다.

```text
Redis bytes
→ Redis value serializer 역직렬화 실패
→ cacheService 메서드가 값을 반환하지 못함
→ normalizeIds() 실행 불가
→ fallback 경로로 이동
→ 빈 배열 응답
```

---

## 7. 기존 Redis 키 삭제가 필요한 이유

배포 전 코드가 이미 Redis에 저장해둔 캐시 값은 새 코드의 보강 로직과 무관하게 남아 있을 수 있다.

문제가 되는 기존 캐시 예시:

```text
categoryRecommendationIds::경제 시사 = []
```

또는 기존 serializer 설정으로 저장된 ID 목록:

```text
categoryRecommendationIds::경제 시사 = [1, 2, 3]
```

새 코드는 앞으로 캐시를 읽을 때 ID를 `Long`으로 정규화하고, 빈 리스트를 새로 캐시하지 않지만, 이미 저장된 빈 리스트는 TTL이 끝나기 전까지 Redis에 남아 있을 수 있다.

따라서 배포 후 기존 추천 캐시를 한 번 지우면 가장 명확하다.

```bash
redis-cli --scan --pattern 'categoryRecommendationIds*' | xargs redis-cli DEL
redis-cli --scan --pattern 'userLinkIds*' | xargs redis-cli DEL
```

주의:

```text
Redis 추천 캐시는 성능 최적화용 임시 데이터다.
삭제해도 DB/Elasticsearch 원본 데이터는 삭제되지 않는다.
다음 요청에서 다시 생성된다.
```

---

## 8. Redis 키를 직접 지우지 않는 대안

운영 Redis에서 수동 삭제가 부담스러우면 관리자 전체 색인을 다시 실행하는 방법이 있다.

`LinkIndexingService.indexAllLinks()`는 색인 성공 후 카테고리 추천 캐시를 무효화한다.

```java
vectorStore.add(documents);
cacheService.evictCategoryRecommendationIds();
```

따라서 다음 조건을 만족하면 관리자 전체 색인만으로도 `categoryRecommendationIds` 캐시는 제거될 수 있다.

```text
1. 색인 가능한 UserLink가 1개 이상 있음
2. vectorStore.add(documents)가 성공함
3. cacheService.evictCategoryRecommendationIds()까지 실행됨
```

하지만 한계가 있다.

```text
1. 색인 가능한 링크가 없어 조기 return되면 캐시 evict가 실행되지 않을 수 있음
2. userLinkIds 캐시는 관리자 전체 색인으로 지워지지 않음
3. 이미 저장된 빈 캐시가 TTL 동안 남아 있을 수 있음
```

그래서 가장 확실한 운영 조치는 다음 순서다.

```text
1. 새 코드 배포
2. categoryRecommendationIds 캐시 삭제
3. 필요 시 userLinkIds 캐시 삭제
4. 관리자 전체 색인 실행
5. 카테고리별 추천 조회 확인
```

Redis 직접 삭제를 하지 않는다면 다음 순서로 진행한다.

```text
1. 새 코드 배포
2. 관리자 전체 색인 실행
3. 서버 로그에서 "총 N 개의 UserLink를 Elasticsearch에 인덱싱 완료" 확인
4. 카테고리 이동 후 재조회 테스트
5. 여전히 문제가 있으면 Redis 키 삭제
```

---

## 9. 관리자 전체 색인 후에도 안 보일 때 확인할 것

관리자 전체 색인을 실행했는데도 화면에 링크가 표시되지 않으면 다음 순서로 확인한다.

### 9.1 색인 로그 확인

정상 로그:

```text
총 N 개의 UserLink를 Elasticsearch에 인덱싱 완료
```

문제 로그:

```text
인덱싱할 공개 UserLink가 없습니다.
인덱싱 가능한 유효한 UserLink가 없습니다.
Link의 title 또는 aiSummary가 없어 N 개의 UserLink 인덱싱 제외
```

### 9.2 DB 색인 대상 확인

```sql
SELECT COUNT(DISTINCT ul.user_link_id) AS indexable_count
FROM user_links ul
JOIN links l ON l.link_id = ul.link_id
JOIN reference_user_links rul ON rul.user_link_id = ul.user_link_id
JOIN reference r ON r.reference_id = rul.reference_id
WHERE r.is_public = true
  AND l.processing_status = 'READY'
  AND l.title IS NOT NULL
  AND TRIM(l.title) <> ''
  AND l.ai_summary IS NOT NULL
  AND TRIM(l.ai_summary) <> '';
```

### 9.3 Redis 캐시 확인

```bash
redis-cli --scan --pattern 'categoryRecommendationIds*'
```

특정 카테고리 예시:

```text
categoryRecommendationIds::경제 시사
```

### 9.4 로그인 사용자 필터링 확인

추천 조회는 현재 로그인한 사용자가 이미 저장한 Link ID를 제외한다.

따라서 테스트 계정이 대부분의 링크를 저장한 상태라면, Elasticsearch에 결과가 있어도 화면에서는 제외될 수 있다.

```java
Set<Long> myLinkIds = userId != null
        ? new HashSet<>(normalizeIds(cacheService.getUserLinkIds(userId)))
        : Collections.emptySet();

allResults = allResults.stream()
        .filter(resp -> !myLinkIds.contains(resp.id()))
        .collect(Collectors.toList());
```

익명 요청 또는 다른 사용자 계정으로도 비교 확인한다.

### 9.5 프론트 cursor 초기화 확인

카테고리를 변경할 때 이전 카테고리의 `cursor`를 그대로 들고 요청하면 빈 페이지를 요청할 수 있다.

예시:

```text
경제/시사 cursor=20
→ 뷰티/패션 cursor=20
→ 경제/시사로 복귀하면서 cursor=20 유지
→ 첫 페이지가 아니라 20번 이후 페이지를 요청
→ 결과가 없으면 빈 화면
```

카테고리가 변경되면 프론트는 `cursor`와 기존 목록 상태를 초기화해야 한다.

---

## 10. 적용한 해결책

이번 대응에서 적용한 핵심 해결책은 다음 두 가지다.

### 10.1 Redis ID 역직렬화 방어

Redis에서 조회한 ID 목록을 DB 조회에 사용하기 전에 `Long`으로 정규화한다.

대상:

```text
categoryRecommendationIds
userLinkIds
```

효과:

```text
Redis cache hit 시 숫자 ID가 Integer/String 등으로 복원되어도 DB 조회 전 Long으로 통일됨
```

운영 Redis에서 실제로 확인된 typed JSON wrapper 형태도 처리한다.

```text
["java.lang.Long", 108] → 108L
```

단, 길이가 2인 모든 리스트/배열을 typed wrapper로 보지 않고, 첫 번째 원소가 `java.`로 시작하는 타입 마커 문자열인 경우에만 두 번째 값을 ID로 해석한다.

```java
private boolean isTypedValueWrapper(Object typeMarker, int size) {
    return size == 2
            && typeMarker instanceof String marker
            && marker.startsWith("java.");
}
```

이 조건을 둔 이유는 일반 리스트/배열 값을 잘못 변환하는 것을 막기 위해서다.

```text
[1, 2] 같은 일반 값이 들어왔을 때 2L로 오변환하지 않음
```

### 10.2 빈 카테고리 추천 결과 캐시 방지

카테고리 추천 후보가 빈 리스트면 Redis에 저장하지 않는다.

효과:

```text
색인 전 조회, 일시적 ES 0건, 장애 fallback 등으로 생성된 빈 결과가 30분 동안 고정되는 문제 방지
```

### 10.3 ID 목록 캐시 serializer 분리

운영 로그에서 확인된 역직렬화 실패는 `normalizeIds()` 이전 단계에서 발생했다.
따라서 ID 정규화 로직만으로는 완전히 해결할 수 없었다.

해결을 위해 캐시 값의 성격에 따라 Redis value serializer를 분리했다.

```text
popularLinks 및 기본 캐시
→ 기존 GenericJackson2JsonRedisSerializer 유지

categoryRecommendationIds, userLinkIds
→ JdkSerializationRedisSerializer 적용
```

`categoryRecommendationIds`, `userLinkIds`는 외부 시스템과 공유하는 JSON 문서가 아니라
백엔드 내부에서만 사용하는 단순 ID 목록 캐시다.

```java
List<Long>
```

따라서 Jackson 타입 메타데이터가 필요한 복잡한 DTO 캐시가 아니며,
Java 애플리케이션이 저장한 `List<Long>`을 다시 Java 애플리케이션이 읽는 용도에 가깝다.

이 경우 JDK serializer를 사용하면 다음 장점이 있다.

```text
1. Jackson default typing/type id 해석 문제를 피할 수 있음
2. [["java.lang.Long", 108], ...] 같은 typed JSON wrapper가 생성되지 않음
3. 캐시 hit 시 List<Long> 복원이 더 단순하고 일관적임
4. 추천 응답 DTO 캐시와 ID 목록 캐시의 직렬화 정책을 분리할 수 있음
```

반면 단점도 있다.

```text
1. Redis CLI에서 GET 했을 때 사람이 읽기 어려운 바이너리 값으로 보임
2. Java 이외의 서비스가 해당 캐시 값을 직접 읽기 어렵다
```

현재 추천 ID 캐시는 백엔드 내부 성능 최적화용 임시 데이터이므로 이 단점은 허용 가능하다고 판단했다.

적용한 설정 방향:

```java
RedisSerializationContext.SerializationPair<Object> jsonValueSerializer =
        RedisSerializationContext.SerializationPair.fromSerializer(serializer);
RedisSerializationContext.SerializationPair<Object> jdkValueSerializer =
        RedisSerializationContext.SerializationPair.fromSerializer(new JdkSerializationRedisSerializer());

RedisCacheConfiguration defaultConfig = RedisCacheConfiguration.defaultCacheConfig()
        .serializeValuesWith(jsonValueSerializer);

cacheConfigurations.put("categoryRecommendationIds", defaultConfig.entryTtl(Duration.ofMinutes(30))
        .serializeValuesWith(jdkValueSerializer));
cacheConfigurations.put("userLinkIds", defaultConfig.entryTtl(Duration.ofMinutes(10))
        .serializeValuesWith(jdkValueSerializer));
```

주의할 점은 기존 Redis에 남아 있는 값이다.

serializer를 JDK 방식으로 바꿔도 Redis에 이미 JSON serializer로 저장된 기존 값은 자동 변환되지 않는다.
따라서 이 변경 배포 후에는 기존 추천 ID 캐시를 한 번 삭제해야 한다.

```redis
EVAL "for _,p in ipairs(ARGV) do for _,k in ipairs(redis.call('keys', p)) do redis.call('del', k) end end" 0 "categoryRecommendationIds*" "userLinkIds*"
```

이 삭제는 원본 데이터 삭제가 아니다.
Redis 추천 캐시는 Elasticsearch/DB 결과를 빠르게 재사용하기 위한 임시 데이터이므로,
삭제 후 다음 요청 또는 관리자 전체 색인을 통해 다시 생성된다.

---

## 11. 검증 결과

로컬에서 다음 명령으로 빌드와 테스트를 확인했다.

```bash
./gradlew test
```

결과:

```text
BUILD SUCCESSFUL
```

테스트 중 `@MockBean` deprecation warning은 발생했지만, 이번 추천 캐싱 문제와 직접 관련된 실패는 없었다.

---

## 12. 운영 확인 체크리스트

배포 후 다음 순서로 확인한다.

```text
1. 관리자 전체 색인 실행
2. 색인 로그에서 인덱싱 완료 건수 확인
3. Redis categoryRecommendationIds 기존 키 삭제 또는 색인에 의한 evict 확인
4. 경제/시사 카테고리 첫 조회 확인
5. 다른 카테고리 이동
6. 경제/시사로 복귀 후 결과 유지 확인
7. 같은 카테고리 재조회 시 metric 증가 여부 확인
```

관련 metric:

```text
recommendation.category.source.calls{source="elasticsearch"}
recommendation.user_link_ids.source.calls{source="db"}
```

기대 동작:

```text
첫 요청: cache miss → source.calls 증가
동일 카테고리 재요청: cache hit → source.calls 증가하지 않음
```

---

## 13. 재발 방지 제안

추가로 고려할 개선 사항은 다음과 같다.

```text
1. Redis 캐시 hit/miss 로그를 개발/운영에서 추적 가능하게 보강
2. 관리자 전체 색인 시작 시점 또는 finally 블록에서 categoryRecommendationIds 캐시 evict
3. 카테고리 변경 시 프론트 cursor 초기화 테스트 추가
4. RecommendationCacheService 단위 테스트에서 Redis 역직렬화 형태(Integer/String/Long) 방어 테스트 추가
5. 빈 리스트 캐시 방지 정책을 캐시별로 명시적으로 문서화
```

특히 `indexAllLinks()`는 색인 가능한 링크가 0개일 때 조기 return될 수 있으므로, 캐시 무효화를 색인 성공 후에만 할지, 색인 요청 시작 시점에도 할지 정책을 정해야 한다.

운영 안정성 관점에서는 다음 방식이 더 안전하다.

```java
public void indexAllLinks() {
    cacheService.evictCategoryRecommendationIds();

    // 이후 색인 대상 조회 및 vectorStore.add 수행
}
```

이렇게 하면 색인 가능한 링크가 없더라도 오래된 카테고리 추천 캐시는 제거된다.
