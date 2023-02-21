# Java & Spring Convention

- 기본적으로 [네이버 자바 컨벤션](https://naver.github.io/hackday-conventions-java/#1-var-per-declaration)을 따른다.

## 1. 클래스 패키지

### 1.1. DDD(도메인 주도 설계) 방식을 추구한다.

```
woocheonjae.hirolling
|
|-- auth
|   |-- config
|   |-- controller
|   |-- domain
|   |   |-- entity
|   |   |-- repository
|   |-- exception
|   |-- service
|   |   |-- dto
|   |   |   |-- request
|   |   |   |-- response
|
|-- individual
|   |-- post
|   |   |-- config
|   |	|-- controller
|   |	|-- domain
|   |	|   |-- entity
|   |	|   |-- repository
|   |	|-- exception
|   |	|-- service
|   |	|   |-- dto
|   |	|   |   |-- request
|   |	|   |   |-- response
|
|   |-- rollingpaper
|   |	|-- config
|   |	|-- controller
|   |	|-- domain
|   |	|   |-- entity
|   |	|   |-- repository
|   |	|-- exception
|   |	|-- service
|   |	|   |-- dto
|   |	|   |   |-- request
|   |	|   |   |-- response

...

```

### 1.2. 모든 도메인에서 사용되는 클래스는 `global` 패키지 하위에 위치한다.

```
woocheonjae.hirolling
|
|  ...
|
|-- global
|   |-- config **
|   |-- exception **

...

```

## 2. Lombok Annotation

### 2.1. 어노테이션은 중요도 순서로 작성

```bash
- spring annotation
- jpa annotaion
	- entity
	- table
	- embeddable
- lombok annotation
	- constructor
		- no
		- required
		- all
	- builder
	- getter
	- setter
	- toString
	- EqualsAndHashCode
- controller, service
	- RequiredArgsConstructor
- dto
	- NoArgsConstructor(access = PROTECTED)
	- AllArgsConstructor(access = PRIVATE)
	- static factory method
	- 매개변수가 2개 이일 때, builder 사용
```

### 2.2. Example

```java
@Entity
@NoArgsConstructor(access = ACCESSOR.PROTECTED)
@Builder
@Getter
@ToString
public class ExampleEntity {
    ...
}
```

## 3. JPA

### 3.1. JpaRepository 사용

### 3.2. `@Repository` 어노테이션은 사용하지 않는다.

### 3.3. Entity의 field 명은 `camelCase`로 작성한다.

```java
private String userProfileImage;
```

## 4. 서비스 레이어에서 DTO 반환

## 5. 예외 처리

- 논의 필요

## 6. 클래스의 `첫 필드 혹은 첫 메서드`에는 `개행`을 추가한다.

```java
public 클래스 {

    private final String 변수;
    ...
}

```

## 7. 메서드 순서

### 7.1. 사용 순서로 정렬

### 7.2. CRUD 순서로 정렬

## 8. 불변 수에는 `final`을 붙여 불변을 보장한다.

```
- entity의 생성자의 파라미터는 fianl을 붙이지 않는다.
- 그 외, 생성자의 파라미터에는 final을 붙인다.
```

## 9. 매개변수

### 9.1. 메서드의 매개변수는 3개를 넘기지 않는다.

## 10. 디미터의 법칙 준수

### 10.1. 객체 간 `get` 메서드를 연쇄적으로 사용하지 않는다.

> 각 객체가 스스로 일할 수 있도록 메시지를 던지는 방식으로 해결

```java
(X) Profile profile = user.getAddress().getRegion();
    profile.updateName("hyyena");

(O) userProfile.updateProfileName("hyyena");

```

## 11. 람다식

### 11.1. 큰 의미가 없는 변수명이나 리턴하는 변수명과 람다식에서 사용하는 변수명이 겹치는 경우 한 글자 허용

```java
Member member = memberRepository
    .findByMemberEmail(memberInfoResponse.get
    .map(m -> m.updateMemberInfo(memberInfoResponse))
    .orElse(memberInfoReponse.toEntity()));
```

## 12. 로깅

## 13. API

# Test

# ✅ Clean Code Check List

> [출처](https://github.com/woowacourse/woowacourse-docs/blob/main/cleancode/pr_checklist.md)

## 1. 한 메서드에 오직 한 단계의 들여쓰기만 허용했는가?

### 깊이 2 이상의 Indent는 지양한다.

---

## 2. else 예약어를 쓰지 않았는가?

---

## 3. 모든 원시값과 문자열을 포장했는가?

---

## 4. 콜렉션에 대해 일급 콜렉션을 적용했는가?

---

## 5. 3개 이상의 인스턴스 변수를 가진 클래스를 구현하지 않았는가?

### 가능한 인스턴스 변수의 개수를 줄이도록 한다.

---

## 6. getter/setter 없이 구현했는가?

### 핵심 로직을 구현하는 도메인 객체에 getter/setter를 쓰지 않고 구현했는가?

### 단, DTO는 허용

---

## 7. 메서드의 인자 수를 제한했는가?

### 4개 이상의 인자는 허용하지 않는다.

### 3개도 가능한 최대한 줄이기 위해 노력한다.

---

## 8. 코드 한 줄에 점(.)을 하나만 허용했는가??

### 디미터(Demeter)의 법칙("친구하고만 대화하라")을 지켰는가?

### ex) `location.current.representation.substring(O, 1)`와 같이 여러 개의 점(`.`)이 등장하면 리팩토링 할 부분을 찾아본다.

---

## 9. 메서드가 한 가지 일만 담당하도록 구현했는가?

---

## 10. 클래스를 작게 유지하기 위해 노력했는가?