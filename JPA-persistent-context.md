# Persistent Context(영속성 컨텍스트)


https://docs.oracle.com/cd/E16439_01/doc.1013/e13981/undejbs003.htm
https://velog.io/@neptunes032/JPA-%EC%98%81%EC%86%8D%EC%84%B1-%EC%BB%A8%ED%85%8D%EC%8A%A4%ED%8A%B8%EB%9E%80

![JPA Entity Life Cycle](https://user-images.githubusercontent.com/39899731/165418287-c29a5032-e527-4082-be87-97cea373584c.png)



## EntityGraph
https://docs.spring.io/spring-data/jpa/docs/current/api/org/springframework/data/jpa/repository/EntityGraph.html

DEFAULT : EntityGraph.EntityGraphType.FETCH

EntityGraph.EntityGraphType.FETCH: 설정한 속성만 EAGER, 나머지는 LAZY

EntityGraph.EntityGraphType.LOAD: 설정한 속성 EAGER, 나머지는 기본값 혹은 속성에 설정된 방식에 따름.

LazyInitializationException, EAGER FETCH, LAZY FETCH


### HISTORY

--- 
2022-05-04 : Persistent Bag 경험 기록



Inventory 엔티티에 Item 엔티티 자식이 `One to Many`로 설정되어 있다.

```
@OneToMany(mappedBy = "inventory", fetch = FetchType.EAGER, cascade = [CascadeType.ALL], orphanRemoval = true)
    @OrderBy(value = "index asc")
    var items: MutableList<AdItem>? = mutableListOf()
```

이때 `orphanRemoval` 을 잠시 제거한 뒤 `cascade`의 동작을 확인해보기 위해서 아래와 같은 실험을 했다.

```
    inventory.items?.clear() // A
    inventory.items?.addAll(filterInventory) // B
    adInventoryRepository.delete(inventory) // C

```

inventory.items에 조회된 내용을 보면 `persistent bag`에 잘 담겨 있다.

이때 A -> B -> C 순서로 실행한다면 필터링된 `filterInventory`만 `cascade` 설정에 의해 삭제처리 된다.

A -> C -> B 순서로 실행한다면 아무것도 삭제 되지 않는다.

지금까지는 `orphanRemoval = false` 상태이다.

그렇다면 `orphanRemoval`을 킨다면 어떻게 될까? 

기능 이름답게 Persistent bag에 담겨있지 않아도 `filterInventory`와 `clear()`된 객체 모두 고아가 된 후 삭제처리가 되었다. 

그럼 `clear()` 후에 add 하지 않으면? -> 삭제가 되어버린다... persistent bag에서 없어지면 삭제되는건가...?

`clear` 후에 add 해준다면? filter를 제외한 데이터만 삭제된다. -> cascade 설정 중 PERSIST 설정에 해당되는 듯하다. (아래 테스트로 아닌것으로 파악됨)

PERSIST 설정만 하고 clear(), add 한다면? -> 데이터에 아무런 변화가 없다. 로그도 없음.

REMOVE 설정만 한다면? -> 데이터에 아무런 변화가 없음.. 로그에도 delete 쿼리 발생하지 않음.

MERGE만 설정 -> 데이터에 아무런 변화가 없음.. 로그에도 delete 쿼리 발생하지 않음.

REFRESH만 설정 -> 데이터에 아무런 변화가 없음.. 로그에도 delete 쿼리 발생하지 않음.

DETACH만 설정 -> 데이터에 아무런 변화가 없음.. 로그에도 delete 쿼리 발생하지 않음.

ALL 설정 -> 데이터에 아무런 변화가 없음.. 로그에도 delete 쿼리 발생하지 않음.??????

ALL, orphanRemoval true -> filter된 자식 엔티티만 삭제처리 됨..

orphanRemoval true -> 아무 변화 없음. 부모를 삭제하면? -> 예상대로 부모가 삭제되니 자식도 다 삭제됨.

---
