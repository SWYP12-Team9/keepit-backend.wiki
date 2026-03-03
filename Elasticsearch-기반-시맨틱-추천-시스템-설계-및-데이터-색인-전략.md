
## 1. 개요
성능 좋은 추천 시스템의 토대는 '어떤 데이터를 어떻게 저장하느냐'에 달려 있었다. 단순히 DB의 내용을 복사하는 수준을 넘어, 시맨틱 검색의 효율을 극대화하기 위한 **데이터 가공 로직**과 **색인 파이프라인**을 설계하는 데 집중하였다.

---

## 2. 검색 대상(Content)의 전략적 구성
벡터 검색의 핵심은 텍스트를 고차원 벡터로 변환하는 것이며, 이 과정에서 어떤 정보를 포함하느냐가 추천의 정밀도를 결정했다. 본 프로젝트에서는 다음과 같은 기준으로 검색 대상(Content)을 통합하였다.

*   **통합 컨텍스트 구축**: `Link.title` + `Link.aiSummary` + `UserLink.why` + `UserLink.memo` 기반의 통합 스트링을 생성하였다.
*   **객관적 정보와 주관적 맥락의 결합**: AI가 분석한 객관적 요약본(`aiSummary`)에 사용자가 저장할 당시의 의도(`why`, `memo`)를 결합함으로써, 단순히 제목이 비슷한 링크가 아닌 **'의미적 맥락'이 일치하는 링크**를 찾을 수 있도록 설계하였다.
*   **텍스트 정규화**: [RecommendationService](cci:2://file:///Users/yangjinmo/Desktop/server/src/main/java/swyp12/team9/server/domain/recommendation/service/RecommendationService.java:30:0-325:1)에서 카테고리명 검색 시, "경제/시사"와 같은 기호를 "경제 시사"로 변환하는 전처리 로직을 도입하여 임베딩 엔진(`text-embedding-3-small`)이 단어 본연의 의미를 더 잘 포착하도록 유도하였다.

---

## 3. 데이터 색인 파이프라인 (Indexing Workflow)
[LinkIndexingService](cci:2://file:///Users/yangjinmo/Desktop/server/src/main/java/swyp12/team9/server/domain/recommendation/service/LinkIndexingService.java:19:0-182:1)를 통해 MySQL의 정형 데이터를 Elasticsearch의 벡터 문서로 변환하는 과정을 체계화하였다.

1.  **공개 데이터 필터링**: 보안과 개인정보 보호를 위해 `Reference.isPublic = true`인 공개 유저 링크만을 색인 대상으로 한정하였다.
2.  **데이터 유효성 검증**: 검색 품질 저하를 막기 위해 제목(`title`)이나 AI 요약(`aiSummary`)이 존재하지 않는 불완전한 데이터는 색인에서 제외하는 필터링 로직을 구축하였다.
3.  **벌크 색인 엔진 활용**: 대량의 링크 데이터를 효율적으로 처리하기 위해 `vectorStore.add(documents)`를 통한 벌크 연산을 수행하여 인덱싱 성능을 확보하였다.
4.  **실시간 동기화**: [indexUserLink](cci:1://file:///Users/yangjinmo/Desktop/server/src/main/java/swyp12/team9/server/domain/recommendation/service/LinkIndexingService.java:101:4-122:5) 메서드를 통해 사용자가 링크의 공개 상태를 변경하거나 정보를 수정할 경우, 즉시 ES에 반영(Upsert)하거나 삭제(Delete)되도록 설계하여 데이터 일관성을 유지하였다.

---

## 4. 메타데이터(Metadata) 설계 전략
검색 결과로부터 응답 DTO를 생성하거나 검색 품질을 높이기 위해, 문서 본문 외에 다양한 메타데이터를 함께 저장하였다.

| 필드명 | 용도 | 설명 |
| :--- | :--- | :--- |
| `userId` | **Pre-filtering** | 검색 결과에서 현재 사용자의 데이터를 제어하기 위함 |
| `linkId` | **중복 제거** | 동일한 링크를 여러 명의 유저가 저장했더라도 하나만 노출하기 위한 기준점 |
| `userLinkId` | **DB 매핑** | 검색 결과로부터 원본 저장 정보를 재조회하기 위한 Key |
| `title`, `url` | **UI 렌더링** | 검색 엔진 결과만으로도 기본적인 리스트 렌더링이 가능하도록 최 최적화 |

---

## 5. 중복 추천 방지 및 성능 고려 사항
동일한 원천 링크([Link](cci:1://file:///Users/yangjinmo/Desktop/server/src/main/java/swyp12/team9/server/domain/recommendation/service/LinkIndexingService.java:66:4-99:5))를 여러 사용자가 각각 다른 메모를 달아 공개 저장했을 경우, 검색 결과에는 같은 링크가 중복 노출될 위험이 있었다.

*   **ID 기반 식별**: `Document ID`를 `ul-{userLinkId}` 형식으로 구성하여 각 유저의 저장 정보를 고유하게 식별하였다.
*   **애플리케이션 레벨 중복 제거**: 검색 결과 리스트에서 `seenLinkIds` 집합을 활용하여, 동일한 `linkId`를 가진 결과는 가장 유사도가 높은 하나만 남기고 제거함으로써 사용자에게 다양한 링크를 보여주도록 처리하였다.

---

## 6. 결론
이러한 설계 전략을 통해 우리는 단순한 '검색' 기능 이상의 **'맥락 이해형 추천 엔진'**을 확보할 수 있었다. 특히 데이터 가공 단계에서부터 검색 품질을 고민하고, 메타데이터를 활용해 성능과 UX를 동시에 잡아낸 것이 이번 설계의 핵심적인 성과였다.
