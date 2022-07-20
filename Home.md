
### 교육과정
41 강의
6시간 24분

#### 섹션 0. Querydsl 소개
2 강의
05 : 31
- [[소개]]
05 : 31
- [[강의 자료]]

#### 섹션 1. 프로젝트 환경설정
5 강의
39 : 51
- [[프로젝트 생성]]
09 : 11
- [[Querydsl 설정과 검증]]
13 : 30
- [[라이브러리 살펴보기]]
06 : 03
- [[H2 데이터베이스 설치]]
03 : 13
- [[스프링 부트 설정 - JPA, DB]]
07 : 54

#### 섹션 2. 예제 도메인 모델
1 강의
17 : 22
- [[예제 도메인 모델과 동작확인]]
17 : 22

#### [[섹션 3. 기본 문법]]
13 강의
104 : 53
- [[시작 - JPQL vs Querydsl]]
12 : 04
- [[기본 Q-Type 활용]]
05 : 10
- [[검색 조건 쿼리]]
06 : 07
- [[결과 조회]]
06 : 08
- [[정렬]]
03 : 58
- [[페이징]]
04 : 12
- [[집합]]
08 : 27
- [조인 - 기본 조인](https://github.com/KwangtaekJung/inflearn-querydsl/wiki/%EC%84%B9%EC%85%98-3.-%EA%B8%B0%EB%B3%B8-%EB%AC%B8%EB%B2%95#%EC%A1%B0%EC%9D%B8---%EA%B8%B0%EB%B3%B8-%EC%A1%B0%EC%9D%B8)
09 : 32
- [조인 - on절](섹션-3.-기본-문법#조인---on절)
17 : 00
- [[조인 - 페치 조인]]
06 : 05
- [[서브 쿼리]]
16 : 54
- [[Case 문]]
04 : 57
- [[상수, 문자 더하기]]
04 : 19

#### [[섹션 4. 중급 문법]]
7 강의
75 : 25
- 참고: [querydsl에서 projection 다루기](https://devkingdom.tistory.com/253)
- [[프로젝션과 결과 반환 - 기본]]
06 : 33
- [[프로젝션과 결과 반환 - DTO 조회]]
19 : 10
- [[프로젝션과 결과 반환 - @QueryProjection]]
08 : 56
- [[동적 쿼리 - BooleanBuilder 사용]]
06 : 52
- [[동적 쿼리 - Where 다중 파라미터 사용]]
12 : 38
- [[수정, 삭제 벌크 연산]]
12 : 54
- [[SQL function 호출하기]]
08 : 22

#### 섹션 5. 실무 활용 - 순수 JPA와 Querydsl
4 강의
53 : 20
- [[순수 JPA 리포지토리와 Querydsl]]
15 : 55
- [[동적 쿼리와 성능 최적화 조회 - Builder 사용]]
14 : 42
- [[동적 쿼리와 성능 최적화 조회 - Where절 파라미터 사용]]
10 : 27
- [[조회 API 컨트롤러 개발]]
12 : 16

#### 섹션 6. 실무 활용 - 스프링 데이터 JPA와 Querydsl
5 강의
40 : 12
- 참고
  - [[스프링 데이터 JPA의 Sort를 Querydsl에 적용하는 방법]]  
- [[스프링 데이터 JPA 리포지토리로 변경]]
06 : 06
- [[사용자 정의 리포지토리]]
09 : 30
- [[스프링 데이터 페이징 활용1 - Querydsl 페이징 연동]]
13 : 23
- [[스프링 데이터 페이징 활용2 - CountQuery 최적화]]
03 : 46
- [[스프링 데이터 페이징 활용3 - 컨트롤러 개발]]
07 : 27

#### 섹션 7. 스프링 데이터 JPA가 제공하는 Querydsl 기능
4 강의 48 : 12
> 여기서 소개하는 기능은 제약이 커서 복잡한 실무 환경에서 사용하기에는 많이 부족하다.   
> 그래도 스프링 데이터에서 제공하는 기능이므로 간단히 소개하고, 왜 부족한지 설명하겠다.
- [[인터페이스 지원 - QuerydslPredicateExecutor]]
08 : 16
- [[Querydsl Web 지원]]
05 : 22
- [[리포지토리 지원 - QuerydslRepositorySupport]]
13 : 31
- [[Querydsl 지원 클래스 직접 만들기]]
21 : 03

## 참고
- [Querydsl Repository 확장에 대한 고찰](https://velog.io/@shining_dr/Querydsl-Repository-expansion)
- [QueryDSL을 효과적으로 실무에 적용하기 위한 고민](https://dico.me/java/articles/290/ko)
- [[com.springframework.data.jpa.repository.support 코드분석]]