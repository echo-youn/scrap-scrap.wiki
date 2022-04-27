# Persistent Context(영속성 컨텍스트)



https://velog.io/@neptunes032/JPA-%EC%98%81%EC%86%8D%EC%84%B1-%EC%BB%A8%ED%85%8D%EC%8A%A4%ED%8A%B8%EB%9E%80


## EntityGraph
https://docs.spring.io/spring-data/jpa/docs/current/api/org/springframework/data/jpa/repository/EntityGraph.html

DEFAULT : EntityGraph.EntityGraphType.FETCH

EntityGraph.EntityGraphType.FETCH: 설정한 속성만 EAGER, 나머지는 LAZY

EntityGraph.EntityGraphType.LOAD: 설정한 속성 EAGER, 나머지는 기본값 혹은 속성에 설정된 방식에 따름.

LazyInitializationException, EAGER FETCH, LAZY FETCH

