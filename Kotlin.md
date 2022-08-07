# Reducer
여러 값들을 하나로 모아줄때 필수적으로 쓰이는 감산기. kotlin은 reduce()와 fold()가 있다.

reduce는 초기값을 설정하지 않아서 Empty Collection을 수행하게되면 Runtime Error! fold()는 초기값을 설정해 준다.

 #감산기 #reduce #fold #acc

#Spring Boot 특이사항
## Data Class X @Entity
`data class`에 `@Entity` 적용하기 위해선 아래 옵션 추가해야함.

```

plugins {
    kotlin("plugin.spring") version "1.6.21"
    kotlin("plugin.jpa") version "1.6.21"
}

allOpen {
	annotation("javax.persistence.Entity")
	annotation("javax.persistence.MappedSuperclass")
}

noArg {
	annotation("javax.persistence.Entity") // @Entity가 붙은 클래스에 한해서만 no arg 플러그인을 적용
	annotation("javax.persistence.MappedSuperclass")
}

```