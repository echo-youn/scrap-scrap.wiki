# Reducer
여러 값들을 하나로 모아줄때 필수적으로 쓰이는 감산기. kotlin은 reduce()와 fold()가 있다.

reduce는 초기값을 설정하지 않아서 Empty Collection을 수행하게되면 Runtime Error! fold()는 초기값을 설정해 준다.

 #감산기 #reduce #fold #acc

#Spring Boot 특이사항
## Data Class X @Entity
`data class`에 `@Entity` 적용하기 위해선 아래 옵션 추가해야함.