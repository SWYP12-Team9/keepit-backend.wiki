# 추천 시스템 Redis 캐싱 설계

## 현재 상태

- **Redis는 현재 미사용** (의존성, 설정 모두 없음)
- 추천 시스템은 **Elasticsearch 벡터 검색** (OpenAI 임베딩) 기반
- 캐싱 없이 매 요청마다 Elasticsearch 또는 DB에 직접 접근

---

## Redis 캐싱 적용 가능한 포인트

### 1. 카테고리 목록 (`GET /recommendations/categories`)

8개 고정값인데 매번 조회할 필요가 없다.

```java
@Cacheable(value = "categories")
public List<String> getCategories() { ... }
```

- TTL: 24시간 이상 (거의 변하지 않는 데이터)
- 효과: DB 접근 완전 제거

### 2. 카테고리별 추천 (`GET /recommendations?category=경제/시사`)

카테고리가 8개로 고정이고, 같은 카테고리로 여러 사용자가 동시에 요청한다.

```java
@Cacheable(value = "recommendations", key = "#category + ':' + #size")
```

- TTL: 5~10분 (새 링크가 등록되면 갱신 필요)
- 효과: 동일 카테고리 반복 요청 시 Elasticsearch 호출 제거

### 3. 인기 키워드 검색 결과 (`GET /recommendations/search?keyword=...`)

같은 키워드를 여러 사용자가 검색하는 경우 효과적이다. 다만 **사용자별로 본인 링크를 제외**하는 로직이 있어서, 캐싱 후 필터링하는 방식이 필요하다.

```java
// 전체 결과를 캐싱 → 사용자별 필터링은 애플리케이션 레벨에서 처리
@Cacheable(value = "search", key = "#keyword + ':' + #size")
public List<RecommendationResponse> searchAll(keyword, size) { ... }

// 이후 사용자별 본인 링크 제외 처리
```

- TTL: 3~5분
- 복잡도가 높아서 우선순위는 낮음

### 4. 사용자별 저장 링크 ID 목록

추천 시 본인 링크 제외 필터에 사용되는 `findLinkIdsByUserId()`를 캐싱한다.

```java
@Cacheable(value = "userLinkIds", key = "#userId")
```

- TTL: 5분 (링크 생성/삭제 시 `@CacheEvict`)
- 효과: 매 추천 요청마다 DB 조회 제거

---

## 적용 우선순위

| 순위 | 대상 | 난이도 | 효과 | 이유 |
|------|------|--------|------|------|
| 1 | 카테고리 목록 | 낮음 | 높음 | 고정 데이터, 가장 간단 |
| 2 | 카테고리별 추천 | 중간 | 높음 | 8개 카테고리 × 동시 사용자 |
| 3 | 사용자 링크 ID 목록 | 중간 | 중간 | 추천 필터링 DB 호출 제거 |
| 4 | 키워드 검색 결과 | 높음 | 낮음 | 사용자별 제외 로직 때문에 복잡 |

1번과 2번만 적용해도 추천 API의 응답 시간을 크게 줄일 수 있다.

---

## 현재 요청 흐름

```text
카테고리별 추천 요청 (GET /recommendations?category=경제/시사)
  ① findLinkIdsByUserId()          → DB 조회 (내 링크 ID 목록)
  ② vectorStore.similaritySearch() → Elasticsearch + OpenAI 임베딩 호출
  ③ findAllById(userLinkIds)       → DB 조회 (UserLink 상세 정보)
```

매 요청마다 **DB 2회 + Elasticsearch 1회 + OpenAI 임베딩 1회**가 발생한다.
특히 ②번은 OpenAI API를 호출해서 키워드를 벡터로 변환하므로 비용과 지연이 크다.

---

## 핵심 문제: 사용자별 필터링

카테고리별 추천에서 "내가 저장한 링크 제외" 로직 때문에 **같은 카테고리라도 사용자마다 결과가 다르다**.

```text
사용자 A: "경제/시사" → [링크1, 링크3, 링크5]  (링크2, 4는 이미 저장)
사용자 B: "경제/시사" → [링크1, 링크2, 링크4]  (링크3, 5는 이미 저장)
```

`user + category` 조합으로 캐싱하면 캐시 히트율이 떨어지므로, **2단계 캐싱 전략**을 사용한다.

---

## 설계: 2단계 캐싱 전략

### 변경 후 흐름

```text
카테고리별 추천 요청
  ① 사용자 링크 ID 조회            → Redis 캐시 (userLinkIds:{userId})
  ② ES 벡터 검색 결과              → Redis 캐시 (categoryRecommendations:{category}:{size})
  ③ 캐시된 결과에서 내 링크 제외     → 애플리케이션 레벨 필터링 (메모리)
  ④ UserLink 상세 조회             → DB (필터링된 소수만 조회)
```

**핵심**: Elasticsearch 결과를 **사용자 필터링 없이** 캐싱하고, 필터링은 캐시 조회 후 메모리에서 수행한다.

---

## 구현

### 1단계: Redis 의존성 및 설정

**build.gradle**

```gradle
// Redis
implementation 'org.springframework.boot:spring-boot-starter-data-redis'
```

**application-dev.yaml**

```yaml
spring:
  data:
    redis:
      host: ${REDIS_HOST:localhost}
      port: ${REDIS_PORT:6379}
```

**RedisConfig.java**

```java
@Configuration
@EnableCaching
public class RedisConfig {

    @Bean
    public RedisCacheManager cacheManager(RedisConnectionFactory connectionFactory) {

        // 캐시별 TTL 설정
        Map<String, RedisCacheConfiguration> cacheConfigs = Map.of(
            "categoryRecommendations", createConfig(Duration.ofMinutes(10)),  // 카테고리별 추천
            "userLinkIds", createConfig(Duration.ofMinutes(5))               // 사용자 링크 ID
        );

        return RedisCacheManager.builder(connectionFactory)
                .cacheDefaults(createConfig(Duration.ofMinutes(5)))  // 기본 TTL
                .withInitialCacheConfigurations(cacheConfigs)
                .build();
    }

    private RedisCacheConfiguration createConfig(Duration ttl) {
        return RedisCacheConfiguration.defaultCacheConfig()
                .entryTtl(ttl)
                .serializeValuesWith(
                    RedisSerializationContext.SerializationPair
                        .fromSerializer(new GenericJackson2JsonRedisSerializer())
                );
    }
}
```

---

### 2단계: 캐싱 적용 대상

#### (A) 카테고리별 추천 — ES 벡터 검색 결과 캐싱

현재 `getRecommendationsByCategory()`에서 Elasticsearch 검색을 **사용자 필터링 없이** 수행하는 메서드를 분리한다.

```java
// RecommendationService.java

/**
 * [캐싱 대상] 카테고리별 ES 벡터 검색 (사용자 필터링 없음)
 * - 같은 카테고리 요청은 모든 사용자가 동일한 캐시를 공유
 * - 8개 카테고리 × size 조합만 캐싱 → 캐시 키가 적고 히트율 높음
 */
@Cacheable(value = "categoryRecommendations", key = "#category + ':' + #size")
public List<Long> searchUserLinkIdsByCategory(String category, int size) {
    String processedCategory = category.contains("/")
            ? category.replace("/", " ") : category;

    SearchRequest request = SearchRequest.builder()
            .query(processedCategory)
            .topK(size)
            .build();

    List<Document> results = vectorStore.similaritySearch(request);

    // 중복 Link 제거 후 userLinkId 목록만 반환
    Set<Long> seenLinkIds = new HashSet<>();
    return results.stream()
            .filter(doc -> {
                Long linkId = getLongFromMetadata(doc.getMetadata(), "linkId");
                return linkId != null && seenLinkIds.add(linkId);
            })
            .map(doc -> getLongFromMetadata(doc.getMetadata(), "userLinkId"))
            .filter(Objects::nonNull)
            .toList();
}
```

**캐시 키 예시:**

```text
categoryRecommendations::경제/시사:10  → [userLinkId1, userLinkId2, ...]
categoryRecommendations::뷰티/패션:10  → [userLinkId5, userLinkId6, ...]
```

카테고리 8개 × size 조합이라 캐시 키가 매우 적고, 모든 사용자가 공유하므로 **히트율이 매우 높다**.

---

#### (B) 카테고리별 추천 조회 메서드 (캐시 활용)

```java
// RecommendationService.java

/**
 * 카테고리별 추천 조회 (캐시 활용)
 */
public List<RecommendationResponse> getRecommendationsByCategory(
        Long userId, String category, int size) {
    try {
        // ① 캐시된 ES 결과 조회 (사용자 무관)
        List<Long> allUserLinkIds = searchUserLinkIdsByCategory(category, size);

        if (allUserLinkIds.isEmpty()) {
            return Collections.emptyList();
        }

        // ② 내 링크 제외 (메모리 필터링)
        List<Long> filteredIds = allUserLinkIds;
        if (userId != null) {
            Set<Long> myLinkIds = new HashSet<>(getUserLinkIds(userId));
            filteredIds = allUserLinkIds.stream()
                    .filter(id -> !myLinkIds.contains(id))
                    .toList();
        }

        // ③ DB에서 상세 조회
        return buildResponsesFromUserLinkIds(filteredIds, category);

    } catch (Exception e) {
        log.error("추천 조회 실패: {}", e.getMessage());
        return fallbackGetRecentLinks(userId, category, category, size);
    }
}
```

---

#### (C) 사용자 링크 ID 목록 캐싱

```java
// RecommendationService.java

/**
 * [캐싱 대상] 사용자가 저장한 링크 ID 목록
 * - 추천 시 "내 링크 제외" 필터에 사용
 * - 링크 생성/삭제 시 캐시 무효화 필요
 */
@Cacheable(value = "userLinkIds", key = "#userId")
public List<Long> getUserLinkIds(Long userId) {
    return userLinkRepository.findLinkIdsByUserId(userId);
}
```

---

### 3단계: 캐시 무효화 전략

| 캐시 | 무효화 시점 | 방식 |
|------|------------|------|
| `categoryRecommendations` | TTL 만료 (10분) | 자동 만료 |
| `categoryRecommendations` | 새 링크 색인 시 | `@CacheEvict(allEntries=true)` |
| `userLinkIds` | 링크 생성/삭제 시 | `@CacheEvict(key="#userId")` |
| `userLinkIds` | TTL 만료 (5분) | 자동 만료 |

**링크 생성/삭제 시 사용자 캐시 무효화:**

```java
// LinkService.java

@CacheEvict(value = "userLinkIds", key = "#userId")
public void createLink(Long userId, ...) { ... }

@CacheEvict(value = "userLinkIds", key = "#userId")
public void deleteLink(Long userId, ...) { ... }
```

**색인 시 추천 캐시 전체 무효화:**

```java
// LinkIndexingService.java

@CacheEvict(value = "categoryRecommendations", allEntries = true)
public void indexAllLinks() { ... }

@CacheEvict(value = "categoryRecommendations", allEntries = true)
public void indexLink(Long linkId) { ... }
```

---

## 효과

### 호출 횟수 비교

| 항목 | 변경 전 | 변경 후 (캐시 히트) |
|------|---------|-------------------|
| OpenAI 임베딩 호출 | 매 요청 | 10분에 1회 |
| Elasticsearch 조회 | 매 요청 | 10분에 1회 |
| DB 쿼리 (내 링크 ID) | 매 요청 | 5분에 1회 |
| 예상 응답 시간 | ~150-300ms | ~10-30ms |
| OpenAI API 비용 | 요청 수 비례 | ~90% 절감 |

가장 큰 효과는 **OpenAI 임베딩 API 호출 횟수 감소**이다.
현재는 같은 카테고리를 10명이 조회하면 임베딩을 10번 호출하지만, 캐싱 후에는 10분에 1번만 호출한다.

### 캐시 히트율이 높은 이유

- 카테고리가 **8개로 고정**되어 캐시 키가 적다
- 모든 사용자가 **동일한 카테고리 캐시를 공유**한다
- 사용자별 필터링은 **캐시 조회 후 메모리에서** 처리한다
