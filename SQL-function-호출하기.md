## SQL function 호출하기
SQL function은 JPA와 같이 Dialect에 등록된 내용만 호출할 수 있다.  

#### member -> M으로 변경하는 replace 함수 사용
```java
String result = queryFactory
      .select(Expressions.stringTemplate(
            "function('replace', {0}, {1}, {2})", 
            member.username, "member", "M"))
    .from(member)
    .fetchFirst();
```

#### 공백 제거
```java
Expressions.stringTemplate("replace({0},' ','')", column_name)
```

#### 소문자로 변경해서 비교해라.
```java
.select(member.username)
.from(member)
.where(member.username.eq(Expressions.stringTemplate(
    "function('lower', {0})",
    member.username)))
```
lower 같은 ansi 표준 함수들은 querydsl이 상당부분 내장하고 있다. 따라서 다음과 같이 처리해도 결과는 같다.  
```java
.where(member.username.eq(member.username.lower()))
```


#### 날짜 포멧 변경: "%Y-%m-%d %H:%i:%s" 인 형태에서 "%Y-%m-%d %H" 으로 변경하는 경우
```java
 Expressions.stringTemplate("DATE_FORMAT({0}, {1})",contents.startDisplayTime, "%Y-%m-%d %H:%i")
```


### 참고
```java
  @Test
  public void factoryMethods2() {
    Template template = TemplateFactory.DEFAULT.create("");
    Expression<Boolean> arg = ConstantImpl.create(true);

    Expressions.booleanTemplate(template, arg);
    Expressions.comparableTemplate(String.class, template, arg);
    Expressions.dateTemplate(Date.class, template, arg);
    Expressions.dateTimeTemplate(Date.class, template, arg);
    Expressions.enumTemplate(PropertyType.class, template, arg);
    Expressions.numberTemplate(Integer.class, template, arg);
    Expressions.template(Object.class, template, arg);
    Expressions.stringTemplate(template, arg);
    Expressions.timeTemplate(Time.class, template, arg);
  }
}
```