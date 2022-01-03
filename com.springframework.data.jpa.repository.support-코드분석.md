- JPQL
  - TypedQuery
  - Query
    - query.setFirestResult() => page
    - query.setMaxResults()  => size


- com.querydsl.jpa
  - JPAQuery
  - JPQLQuery
  - JPAQueryFactory
  - JPQLQueryFactory

- com.springframework.data.jpa.repository.support
  - QuerydslRepositorySupport
  - Querydsl
    - applyPagination
      - query.offset => page
      - query.limit  => size
      - applySorting: SpringDataJPA의 Sort(Order의 List)를 Querydsl의 OrderSpecifier로 변환하여 JPQLQeury의 orderBy에 적용한다.

- org.springframework.data.domain;
  - Pageable
  - Sort

- org.springframework.data.querydsl;
  - QSort