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
