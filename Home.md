##  Project Overview
- 프로젝트 Overview 바로가기
> 프로젝트 배경/목표/차별성
- 레퍼런스 바로가기
> 딸깍(앱)

## 기술 스택

## 아키텍처

## ERD
[ERD 바로가기](https://www.erdcloud.com/d/Y39yvX9vJA3CdeYhv)

## 기술 도입
### Redis
- [링크 추천 시스템에서 Redis 캐싱을 활용하는 이유 및 장점](https://github.com/SWYP12-Team9/server/wiki/%EB%A7%81%ED%81%AC-%EC%B6%94%EC%B2%9C-%EC%8B%9C%EC%8A%A4%ED%85%9C%EC%97%90%EC%84%9C-Redis-%EC%BA%90%EC%8B%B1%EC%9D%84-%ED%99%9C%EC%9A%A9%ED%95%98%EB%8A%94-%EC%9D%B4%EC%9C%A0)

- [링크 추천 시스템 Redis 캐싱 설계](https://github.com/SWYP12-Team9/server/wiki/%EC%B6%94%EC%B2%9C-%EC%8B%9C%EC%8A%A4%ED%85%9C-Redis-%EC%BA%90%EC%8B%B1-%EC%84%A4%EA%B3%84)

- [추천 시스템 캐싱 전략 분석](https://github.com/SWYP12-Team9/keepit-backend/wiki/%EC%B6%94%EC%B2%9C-%EC%8B%9C%EC%8A%A4%ED%85%9C-%EC%BA%90%EC%8B%B1-%EC%A0%84%EB%9E%B5-%EB%B6%84%EC%84%9D)

### Elasticsearch

- [Elasticsearch 도입 이유 및 장점](https://github.com/SWYP12-Team9/keepit-backend/wiki/Elasticsearch(Vector-Search)%EB%A5%BC-%EB%8F%84%EC%9E%85-%EC%9D%B4%EC%9C%A0-%EB%B0%8F-%EC%9E%A5%EC%A0%90)

- [Elasticsearch 기반 시맨틱 추천 시스템 설계 및 데이터 색인 전략](https://github.com/SWYP12-Team9/keepit-backend/wiki/Elasticsearch-%EA%B8%B0%EB%B0%98-%EC%8B%9C%EB%A7%A8%ED%8B%B1-%EC%B6%94%EC%B2%9C-%EC%8B%9C%EC%8A%A4%ED%85%9C-%EC%84%A4%EA%B3%84-%EB%B0%8F-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EC%83%89%EC%9D%B8-%EC%A0%84%EB%9E%B5)

- [검색 성능 최적화 및 시스템 안정성(Fallback) 전략 분석](https://github.com/SWYP12-Team9/keepit-backend/wiki/%EA%B2%80%EC%83%89-%EC%84%B1%EB%8A%A5-%EC%B5%9C%EC%A0%81%ED%99%94-%EB%B0%8F-%EC%8B%9C%EC%8A%A4%ED%85%9C-%EC%95%88%EC%A0%95%EC%84%B1(Fallback)-%EC%A0%84%EB%9E%B5-%EB%B6%84%EC%84%9D)



## 트러블 슈팅 & 리팩토링

- [Spring Boot에서 효율적으로 로그를 관리하는 방법 (Logback 전략)](https://github.com/SWYP12-Team9/keepit-backend/wiki/Spring-Boot%EC%97%90%EC%84%9C-%ED%9A%A8%EC%9C%A8%EC%A0%81%EC%9C%BC%EB%A1%9C-%EB%A1%9C%EA%B7%B8%EB%A5%BC-%EA%B4%80%EB%A6%AC%ED%95%98%EB%8A%94-%EB%B0%A9%EB%B2%95-(Logback-%EC%A0%84%EB%9E%B5))

- [스크래핑 서버 비동기(Async) 전환 및 브라우저 풀(Browser Pool) 도입을 통한 스크래핑 성능 최적화](https://github.com/SWYP12-Team9/keepit-backend/wiki/%EC%8A%A4%ED%81%AC%EB%9E%98%ED%95%91-%EC%84%9C%EB%B2%84-%EB%B9%84%EB%8F%99%EA%B8%B0(Async)-%EC%A0%84%ED%99%98-%EB%B0%8F-%EB%B8%8C%EB%9D%BC%EC%9A%B0%EC%A0%80-%ED%92%80(Browser-Pool)-%EB%8F%84%EC%9E%85%EC%9D%84-%ED%86%B5%ED%95%9C-%EC%8A%A4%ED%81%AC%EB%9E%98%ED%95%91-%EC%84%B1%EB%8A%A5-%EC%B5%9C%EC%A0%81%ED%99%94)

### 탐색 페이지 내 추천 시스템 캐싱 관련 자료

- [추천 시스템 Redis 캐싱 리팩터링](https://github.com/SWYP12-Team9/keepit-backend/wiki/Redis-%EC%BA%90%EC%8B%B1%EC%9D%84-%ED%99%9C%EC%9A%A9%ED%95%9C-%EC%B6%94%EC%B2%9C-%EC%8B%9C%EC%8A%A4%ED%85%9C-%EB%A6%AC%ED%8C%A9%ED%84%B0%EB%A7%81)

- [캐싱 기능 적용 전 추천 카테고리별 목록 조회 api 부하테스트 설계](https://github.com/SWYP12-Team9/keepit-backend/wiki/%EC%B6%94%EC%B2%9C-%EC%B9%B4%ED%85%8C%EA%B3%A0%EB%A6%AC-API-%EB%B6%80%ED%95%98%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%84%A4%EA%B3%84)

- [캐싱 기능 적용 후 추천 카테고리별 목록 조회 api 부하테스트 결과](https://github.com/SWYP12-Team9/keepit-backend/wiki/%EC%B6%94%EC%B2%9C-%EC%B9%B4%ED%85%8C%EA%B3%A0%EB%A6%AC%EB%B3%84-%EC%A1%B0%ED%9A%8C-API-%EC%BA%90%EC%8B%B1-%EC%A0%81%EC%9A%A9-%ED%9B%84-%EB%B6%80%ED%95%98%ED%85%8C%EC%8A%A4%ED%8A%B8-%EA%B2%B0%EA%B3%BC)

- [추천 Redis 캐싱 장애 분석 및 해결 과정](https://github.com/SWYP12-Team9/keepit-backend/wiki/%EC%B6%94%EC%B2%9C-Redis-%EC%BA%90%EC%8B%B1-%EC%9E%A5%EC%95%A0-%EB%B6%84%EC%84%9D-%EB%B0%8F-%ED%95%B4%EA%B2%B0-%EA%B3%BC%EC%A0%95)

## 프로젝트 진행하면서 학습한 내용

## 블로그 포스팅