

## 1. 개요
추천 서비스는 사용자에게 끊김 없는 경험을 제공해야 하며, 데이터량이 늘어나더라도 빠른 응답 속도를 유지해야 하였다. 이를 위해 Elasticsearch의 고급 검색 기능을 활용한 **성능 최적화**와 예기치 못한 엔진 장애에 대응하는 **안정성 설계**를 병행하였다.

---

## 2. 검색 성능 최적화 전략

### ① 엔진 레벨의 Pre-filtering 도입
추천 시스템의 핵심 요구사항 중 하나는 '사용자가 이미 저장한 링크는 제외하고 추천하는 것'이었다. 
*   **기존 방식의 문제**: 검색 결과를 모두 가져온 후 애플리케이션 메모리에서 필터링하는 방식은 불필요한 데이터 전송과 연산 낭비를 초래하였다.
*   **개선 방식**: Elasticsearch 검색 요청 시 `FilterExpressionBuilder`를 활용하여 **엔진 레벨에서 `nin`(Not In) 필터**를 적용하였다. 이를 통해 네트워크 트래픽을 최소화하고 검색 엔진의 연산 자원을 풀(Full)로 활용할 수 있도록 설계하였다.

### ② 커서 기반 페이징(Cursor-based Pagination) 및 Top-K 최적화
무한 스크롤 형태의 UI를 지원하기 위해 효율적인 페이징 처리가 필요하였다.
*   **유연한 Top-K 계산**: 요청된 페이지의 위치(`startIndex`)와 사이즈(`size`)를 바탕으로 동적으로 `topK`를 계산하여, 검색 엔진이 불필요하게 많은 문서를 스캔하지 않도록 조절하였다.
*   **커서 활용**: 전통적인 페이지 번호 방식 대신 마지막 데이터를 가리키는 커서 방식을 채택하여, 실시간 데이터 추가 시 발생할 수 있는 결과 중복이나 누락 현상을 원천 차단하였다.

---

## 3. 시스템 안정성을 위한 Fallback 메커니즘
실제 서비스 환경에서 Elasticsearch 엔진은 네트워크 장애나 리소스 부족 등으로 일시 정지될 가능성이 존재하였다. 서비스 가용성을 보장하기 위해 **Graceful Degradation(단계적 기능 저하)** 전략을 수립하였다.

### ① Try-Catch 기반의 자동 전환
[RecommendationService](cci:2://file:///Users/yangjinmo/Desktop/server/src/main/java/swyp12/team9/server/domain/recommendation/service/RecommendationService.java:30:0-325:1) 내의 모든 ES 검색 로직을 `try-catch` 블록으로 감싸 장애 상황에 대비하였다. 
*   **장애 감지**: 검색 과정에서 예외(`Exception`) 발생 시 즉시 로그를 기록하고, 사용자에게 에러 페이지 대신 차선책의 결과를 반환하도록 구현하였다.
*   **DB 기반 대체 검색**: 장애 발생 시 MySQL의 `LIKE` 검색을 활용하는 [fallbackGetRecentLinks](cci:1://file:///Users/yangjinmo/Desktop/server/src/main/java/swyp12/team9/server/domain/recommendation/service/RecommendationService.java:251:4-293:5) 메서드로 제어권을 넘겨, 검색 품질은 다소 낮아지더라도 서비스가 중단되지 않는 최소한의 가용성을 확보하였다.

---

## 4. 잠재적 리스크 관리 (Future-Proofing)
현재 설계에서 발생할 수 있는 기술적 한계점을 명확히 인지하고 그에 대한 대비책을 마련해 두었다.

*   **ES Terms Limit 경계**: Elasticsearch의 `terms` 쿼리는 기본적으로 65,536개의 제한을 가지고 있었다. 따라서 사용자가 저장한 링크가 이 수치를 초과할 경우 `nin` 필터에서 오류가 발생할 수 있음을 파악하였으며, 향후 대규모 사용자를 위해 배치 처리 또는 복합 필터링 로직으로의 고도화 계획을 수립하고 이를 코드 내 TODO 주석으로 명시하였다.

---

## 5. 결론 및 성과
단순히 신기술을 도입하는 데 그치지 않고, 시스템이 무너졌을 때의 **보완책(Fallback)**과 대규모 데이터를 효율적으로 다루기 위한 **최적화(Filtering)**를 깊이 고민하였다. 이러한 노력을 통해 신뢰할 수 있고 지속 가능한 서비스를 만드는 데 가치를 두었음을 증명하였다.
