## 리포지토리지원 - QuerydslRepositorySupport
- QuerydslRepositorySupport 

### 장점
- getQuerydsl().applyPagination() 스프링데이터가제공하는페이징을 Querydsl로편리하게변환 가능(단! Sort는오류발생)
- from()으로시작가능(최근에는 QueryFactory를사용해서select()로시작하는것이더명시적) 
- EntityManager 제공

### 한계
- Querydsl 3.x 버전을대상으로만듬
- Querydsl 4.x에나온 JPAQueryFactory로시작할수없음 
  - select로시작할수없음 (from으로시작해야함)
- QueryFactory를제공하지않음
- 스프링데이터 Sort 기능이 정상동작하지않음