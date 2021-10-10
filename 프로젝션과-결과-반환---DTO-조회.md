### 프로젝션과 결과 반환 - DTO 조회
- 굳이 DTO로 조회할 필요가 있을까? Entity로 조회 후 애플리케이션 로직에서 DTO로 컨버팅하면 어떨지?

#### 순수 JPA에서 DTO 조회
MemberDto
```java
package study.querydsl.dto;
import lombok.Data;

@Data
public class MemberDto {
  private String username;
  private int age;

  public MemberDto() {
  }

  public MemberDto(String username, int age) {
    this.username = username;
    this.age = age;
  }
}
```
#### 순수 JPA에서 DTO 조회 코드
```java
List<MemberDto> result = em.createQuery(
    "select new study.querydsl.dto.MemberDto(m.username, m.age) " +
    "from Member m", MemberDto.class)
    .getResultList();
```
- 순수 JPA에서 DTO를 조회할 때는 new 명령어를 사용해야함
- DTO의 package이름을 다 적어줘야해서 지저분함
- 생성자 방식만 지원함

#### Spring Data JPA에서 DTO 조회
```java
@Query("select new study.datajpa.dto.MemberDto(m.id, m.username, t.name) " + "from Member m join m.team t")
List<MemberDto> findMemberDto();
```
- DTO로 직접 조회 하려면 JPA의 new 명령어를 사용해야 한다. 그리고 생성자가 맞는 DTO가 필요하다. (JPA와 사용방식이 동일하다.)

### Querydsl 빈 생성(Bean population)
- 결과를 DTO 반환할 때 사용  
- 다음 3가지 방법 지원  
  - 프로퍼티 접근 : 기본 생성자 필요, setter 필요
  - 필드 직접 접근 : 기본 생성자 필요
  - 생성자 사용 : 기본 생성자는 없어도 됨.
> 기본 생성자 필요한 케이스에서 기본 생성자가 엇을 경우 다음 exception 발생.
```
Caused by: java.lang.NoSuchMethodException: study.querydsl.dto.MemberDto.<init>()
	at java.base/java.lang.Class.getConstructor0(Class.java:3349)
  	at java.base/java.lang.Class.newInstance(Class.java:556)
```

#### 프로퍼티 접근 - Setter
```java
List<MemberDto> result = queryFactory
  .select(Projections.bean(MemberDto.class,
      member.username,
      member.age))
  .from(member)
  .fetch();
```


#### 필드 직접 접근
- setter 필요 없음. 기본 생성자는 기본적으로 있어야 함.
```java
List<MemberDto> result = queryFactory
  .select(Projections.fields(MemberDto.class,
      member.username,
      member.age))
  .from(member)
  .fetch();
```

#### 별칭이 다를 때
```java
package study.querydsl.dto;
import lombok.Data;
@Data
public class UserDto {
private String name;
private int age;
}
```
```java
List<UserDto> fetch = queryFactory
  .select(Projections.fields(UserDto.class,
      member.username.as("name"),
          ExpressionUtils.as(
              JPAExpressions
                  .select(memberSub.age.max())
                  .from(memberSub), "age")
          )
  ).from(member)
  .fetch();
```
- 프로퍼티나, 필드 접근 생성 방식에서 이름이 다를 때 해결 방안
- ExpressionUtils.as(source,alias) : 필드나, 서브 쿼리에 별칭 적용
- username.as("memberName") : 필드에 별칭 적용

#### 생성자 사용
```java
List<MemberDto> result = queryFactory
  .select(Projections.constructor(MemberDto.class,
      member.username,
      member.age))
  .from(member)
  .fetch();
}
```