> **Gradle 멀티모듈 vs Spring Modulith** 두 가지 방식을 비교한다.

## 배경과 목표

MSA로 전환하기 전 단계로, ** 하나의 레포 / 하나의 JVM ** 안에서 도메이별로 모듈을 아누는 모듈러 모놀리스를 구성한다.

- 각 도메인은 독립된 모듈로 개발하고 테스트한다.
- 모듈 간 통신은 **Spring 이벤트**로 한다. (같은 `ApplicationContext`를 공유해야 하므로 같은 JVM에서 실행)
- 실행 시에는 모든 모듈을 한 번에 띄운다.
- 추후 모듈을 서비스로 분리할 수 있도록 **모듈 간 직접 의존을 만들지 않는다.**

이 문서는 이를 구현하는 두 가지 방식을 비교한다.

---

## 방식 A. Gradle 멀티모듈

Gradle 서브프로젝트로 모듈을 나눈다. 모듈 간 의존 방향을 **빌드 의존성**으로 강제한다.

```
multi-module/
├── settings.gradle            # include 'app', 'common', 'order', 'member'
├── build.gradle               # 공통 설정(최소)
├── app/                       # 유일한 @SpringBootApplication, bootJar 생성
├── common/                    # 모듈 간 공유 계약 (이벤트 클래스 등)
├── order/                     # 도메인 모듈 (라이브러리)
│   └── src/test/.../OrderDevApplication.java   # 단독 실행용 (test 소스)
└── member/
```

```mermaid
graph LR
    app --> order
    app --> member
    app --> common
    order --> common
    member --> common
```

### 핵심 규칙

- 실행 가능한 앱(`@SpringBootApplication`, `bootJar`)은 `app` 하나만 둔다.
- 도메인 모듈은 일반 라이브러리 jar다. `order`와 `member`는 서로 의존하지 않고 `common`의 이벤트만 바라본다.
- 개발자가 자기 모듈만 실행할 때는 `src/test`에 둔 `*DevApplication`을 사용한다.
- 의존성 노출 범위는 `api` / `implementation`으로 제어한다. (`api`는 `java-library` 플러그인 필요)

### 장점

- **컴파일 수준 격리.** 의존성을 선언하지 않으면 `import` 자체가 컴파일 에러다. 모듈 간 의존 방향이 빌드에서 강제된다.
- **도메인 간 직접 의존 금지가 기본값이다.** Gradle 의존을 걸지 않으면 되므로 별도 선언이 필요 없다.
- **모듈별 의존성 분리.** 한 모듈에서만 쓰는 라이브러리가 다른 모듈 클래스패스에 올라가지 않는다.
- **모듈 단위 빌드/테스트.** `gradle :member:test`처럼 모듈 단위로 실행할 수 있다.
- **증분 빌드.** 변경된 모듈과 그에 의존하는 모듈만 다시 빌드한다. 모듈이 커질수록 유리하다.
- **MSA 분리가 쉽다.** 모듈이 이미 독립된 빌드 단위라 따로 떼어 배포하기 좋다.

### 단점

- **빌드 설정이 복잡하다.** `settings.gradle`, 모듈별 `build.gradle`, `app` 모듈, `bootJar` 활성/비활성 등을 관리해야 한다.
- **설정 실수 여지가 크다.** 예) 루트의 `project(":x") { dependencies { ... } }`는 대상 모듈의 `java` 플러그인이 적용되기 전에 평가되어 `Could not find method implementation()` 에러가 난다.
- **단독 실행을 따로 만들어야 한다.** 모듈별 `*DevApplication`과 필요한 의존성을 직접 구성한다.
- **의존 방향 외의 경계는 Gradle이 막지 못한다.** 의존하는 모듈의 `public` 클래스는 모두 접근 가능하므로, `internal` 같은 비공개 패키지 접근은 별도 검증 수단이 필요하다.
- **이벤트 기능을 직접 구성한다.** 이벤트 영속화, 재발행 같은 기능은 제공되지 않는다.
- **공유 계약 모듈(`common`)이 비대해지기 쉽다.**

---
## 방식 B. Spring Modulith

**Gradle 프로젝트는 하나**이고, **최상위 패키지 하나가 모듈 하나**다. 경계는 **테스트로 검증**한다.

```
multi-module/
├── settings.gradle            # rootProject.name 만
├── build.gradle               # 하나
└── src/main/java/com/
    ├── App.java               # @SpringBootApplication (유일)
    ├── common/                # 모듈: 공유 계약
    │   └── OrderCreatedEvent.java
    ├── order/                 # 모듈 (최상위 패키지 = 모듈)
    │   ├── OrderService.java      # 모듈 루트 = 다른 모듈에 공개되는 API
    │   └── internal/              # 하위 패키지 = 다른 모듈 접근 불가
    └── member/                # 모듈
        └── OrderCreatedListener.java
```

```java
// 모듈 경계 검증 (순환 의존, 내부 패키지 접근 위반 등을 테스트 실패로 잡는다)
@Test
void verifiesModuleStructure() {
    ApplicationModules.of(App.class).verify();
}
```

### 핵심 규칙

- 다른 모듈에서는 **모듈 최상위 패키지에 있는 타입만** 사용할 수 있다. 하위 패키지는 내부 구현이다.
- 모듈 간 순환 의존은 금지된다.
- **도메인 모듈 간 직접 의존(예: `member` → `order`)은 기본적으로 허용된다.** 막으려면 모듈의 `package-info.java`에 `@ApplicationModule(allowedDependencies = "common")`처럼 허용 대상을 명시해야 한다.
- 이벤트 통신은 `ApplicationEventPublisher` + `@EventListener`(필요 시 `@TransactionalEventListener`, `@Async`)를 쓴다.

### 장점

- **설정이 단순하다.** `build.gradle` 하나로 끝난다. 멀티모듈에서 겪는 플러그인/평가 순서 문제가 없다.
- **모듈 규약과 경계 규칙이 내장되어 있다.** `internal` 접근, 순환 의존을 `verify()` 한 줄로 검증한다.
- **모듈 단위 테스트 지원.** `@ApplicationModuleTest`로 해당 모듈만 부팅해 테스트한다. 다른 모듈이 필요하면 `extraIncludes`로 끌어올 수 있다.
- **이벤트 기능이 풍부하다.** 이벤트 발행 영속화(유실 방지), 재발행, 모듈 관계 문서 자동 생성 등을 제공한다. (영속화는 JPA 등 저장소 설정이 필요하다.)
- **패키지 구조가 이미 잡혀 있어** 나중에 멀티모듈로 쪼개기 쉽다.

### 단점

- **컴파일 수준 격리가 없다.** 같은 소스 트리라서 경계를 어겨도 컴파일은 통과한다. **검증 테스트를 CI에서 반드시 돌려야** 경계가 유지된다.
- **도메인 간 직접 의존 금지가 기본값이 아니다.** `allowedDependencies`를 모듈마다 빠뜨리지 않고 선언해야 한다.
- **모듈별 의존성 분리가 안 된다.** 모든 라이브러리가 하나의 클래스패스에 올라간다.
- **모듈 단위 빌드/배포가 어렵다.** 모듈 하나만 따로 빌드하거나 jar로 분리하기 어렵다.
- **프로젝트가 커지면 전체 빌드 시간이 길어진다.** 증분 빌드의 이점이 적다.
- **Modulith는 모듈 경계만 검증한다.** 계층, 네이밍 같은 팀 고유 규약은 별도의 규약 테스트가 필요하다.
- **`@SpringBootApplication`을 모듈 패키지(`com.member`)에 두면 `@ApplicationModuleTest`가 깨졌다.** 단독 실행용 `DevApplication`과 `@ApplicationModuleTest`를 같은 모듈 패키지에서 함께 쓸 수 없다. (현상만 확인했고 원인 분석은 하지 않았다.)
- Spring Modulith 버전과 Spring Boot 버전의 호환을 맞춰야 한다. (이 프로젝트에서는 Boot 4.1.1 + Modulith 2.1.1로 빌드와 테스트를 확인했다.)

---
## 같은 위반을 넣어 본 검증 결과

`order`, `member`, `common` 구조에서 의도적으로 규칙을 어긴 코드를 넣고, 어느 시점에 잡히는지 확인했다. (Spring Boot 4.1.1, Spring Modulith 2.1.1)

| # | 위반 | A. Gradle 멀티모듈 | B. Modulith |
|---|---|---|---|
| 1 | `member`가 `order.internal`에 접근 | **컴파일 실패** (`order`에 Gradle 의존이 없음) | 컴파일 통과, **`verify()` 실패** (`depends on non-exposed type`) |
| 2 | `common`이 `member`를 import (순환) | **컴파일 실패** | 컴파일 통과, **`verify()` 실패** (`Cycle detected`) |
| 3 | `member`가 `order`를 직접 import (순환 아님) | **컴파일 실패** | **통과 (못 잡음)** |
| 4 | `member`가 `common.internal`에 접근 (Gradle 의존은 있음) | 컴파일 통과, **못 막음** (별도 검증 수단 필요) | 컴파일 통과, **`verify()` 실패** |
| 5 | #3에 `@ApplicationModule(allowedDependencies = "common")` 추가 | (해당 없음) | **`verify()` 실패** (`Allowed targets: common`) |

- **#3이 중요하다.** 방식 B는 도메인 모듈 간 직접 의존을 기본적으로 막지 않는다. `allowedDependencies`를 모듈마다 선언해야 한다. 방식 A는 Gradle 의존을 걸지 않는 것만으로 컴파일에서 막힌다.
- **#4에서 A는 Gradle만으로 못 막는다.** 의존이 이미 걸려 있는 모듈의 비공개 패키지는 컴파일러가 구분하지 않기 때문이다. B는 `verify()`에 내장되어 있다.
- #1~#3의 컴파일 결과는 Gradle 모듈 구조에서 확인한 것이다. (컴파일 단계라 Modulith 유무와 무관하다.)
- 모듈 단독 테스트: 방식 A 구조의 `member` 모듈 안에 `DevApplication`을 두고 `@ApplicationModuleTest`를 실행해 통과를 확인했다. 방식 B에서는 `@ApplicationModuleTest(extraIncludes = "order")`로 `order`를 포함한 `member` 테스트가 통과했다.

---
## 비교 요약

| 항목 | A. Gradle 멀티모듈 | B. Spring Modulith |
|---|---|---|
| 모듈 단위 | Gradle 서브프로젝트 | 최상위 패키지 |
| 모듈 간 의존 방향 강제 | 컴파일 | 테스트 (`verify()`) |
| 도메인 모듈 간 직접 의존 금지 | 컴파일 (Gradle 의존을 걸지 않으면 됨) | 기본 허용. `allowedDependencies`를 모듈마다 선언해야 테스트로 차단 |
| 모듈 내부 패키지 접근 제한 | Gradle만으로는 불가 (별도 검증 필요) | 내장 (`verify()`) |
| 빌드 설정 | 복잡 (모듈마다 `build.gradle`) | 단순 (`build.gradle` 하나) |
| 모듈별 의존성 분리 | 가능 | 불가 |
| 증분 빌드 | 유리 | 제한적 |
| 모듈 단독 테스트 | `gradle :member:test` + `*DevApplication` 구성 | `@ApplicationModuleTest` |
| 다른 모듈을 끼워 넣어 테스트 | 모듈 `build.gradle`에 `testImplementation project(':order')` (main 코드의 경계는 유지) | `@ApplicationModuleTest(extraIncludes = "order")` |
| 이벤트 지원 | 직접 구성 | 영속화/재발행 등 제공 |
| MSA 분리 시 | 모듈이 이미 독립된 빌드 단위 | 패키지를 모듈로 승격 필요 |
| 경계 위반 발견 시점 | 의존 방향은 컴파일, 나머지는 테스트 | 테스트 실행 |
| 학습/설정 비용 | 높음 | 낮음 |

## 선택 기준

**Spring Modulith를 선택하는 경우**
- 팀과 모듈 수가 작고, 모듈 경계를 규칙과 테스트로 지킬 수 있다.
- 지금 단계의 목표가 "이벤트 기반 모듈 통신 검증"이고 빌드 설정에 시간을 쓰고 싶지 않다.
- 이벤트 영속화, 모듈 통합 테스트, 문서 자동 생성이 필요하다.

**Gradle 멀티모듈을 선택하는 경우**
- 팀이 크고 컴파일 단계에서 모듈 간 의존을 강제해야 한다.
- 모듈별 의존성을 엄격히 분리하거나 모듈별 빌드 시간이 중요하다.
- 일부 모듈을 곧 독립 서비스로 분리할 가능성이 높다.
- Modulith의 부가 기능이 필요 없고, 경계 검증을 직접 구성하고 유지할 수 있다.

### 권장 순서

**단일 프로젝트 Modulith로 시작하고, 빌드 시간이나 의존성 분리 같은 실제 문제가 생겼을 때 Gradle 멀티모듈로 옮기는** 순서를 권장한다. Modulith 단계에서 패키지를 `com.jk.<모듈명>`으로 이미 나눠 두면, 옮기는 작업은 패키지를 Gradle 모듈로 분리하는 일이 될 것으로 예상한다. (실제로 옮겨 보지는 않았다.)

## 구조 유지: 아키텍처 규약 테스트

어느 방식을 택하든 경계와 코딩 규약은 리뷰가 아니라 테스트로 강제해야 한다. 방식 A는 Gradle이 막지 못하는 규약에, 방식 B는 모듈 경계 밖의 팀 규약에 별도 검증이 필요하다. 

이를 위해 **ArchUnit 과 같은 라이브러리로 아키텍처 규약을 코드로 명시하고 테스트로 검증하는 방향**을 권장한다. 이 내용은 구조 비교와 주제가 달라서 이 문서에서는 다루지 않고, **추후 별도 위키 문서로 작성할 예정이다.**

---

## 공통 주의사항

- **모듈 간 직접 의존 금지.** 어느 방식이든 도메인 모듈끼리 서로의 클래스를 직접 참조하면 MSA 분리가 어려워진다. 통신은 이벤트로 한다.
- **기본 Spring 이벤트는 동기이며 같은 트랜잭션에서 실행된다.** 구독자 예외가 발행자 트랜잭션에 영향을 줄 수 있다. 분리를 고려한다면 `@TransactionalEventListener(phase = AFTER_COMMIT)`나 비동기 처리를 검토한다.
- **이벤트 클래스는 모듈 간 계약이다.** 나중에 메시지 스키마가 되므로 변경에 신중해야 한다.
- **엔티티는 소유 모듈 안에서만 쓰고, 다른 모듈은 ID로만 참조한다.** 같은 JVM에서는 어느 방식이든 영속성 컨텍스트와 DB를 공유하므로, 다른 모듈의 엔티티를 직접 참조하거나 `@ManyToOne`으로 연관을 맺고 모듈 간 JOIN을 쓰기 쉽다. 이런 결합은 나중에 MSA로 분리할 때 가장 끊기 어렵다. 다른 모듈의 데이터가 필요하면 공개 API(서비스 메서드)나 이벤트로 가져온다. 아키텍처 규약 테스트로 강제하는 것을 권장한다. (예: `@Entity` 클래스는 소유 모듈 밖에서 참조 금지)
- **`AFTER_COMMIT` 구독자에서 DB를 수정하려면 별도 트랜잭션이 필요하다.** `@TransactionalEventListener(phase = AFTER_COMMIT)`는 발행자 트랜잭션이 끝난 뒤에 실행되므로, 거기서 변경한 내용을 저장하려면 `@Transactional(propagation = REQUIRES_NEW)`가 필요하다.

> 위 두 항목은 일반적으로 알려진 동작과 권장 사항을 정리한 것이다. 이 문서의 예제 프로젝트는 JPA를 사용하지 않아서 직접 실행해 검증하지는 않았다.

---
## 결론
이 프로젝트에서는 **Spring Modulith (방식 B)로 시작**한다.

### 선택 이유

  - **현재 목표에 맞는다** : 지금 단계의 목표는 같은 JVM에서 Spring 이벤트로 모듈 간 통신을 검증하는 것이고, 빌드 구조에 드는 비용을 최소화하고 싶다.
  - **설정이 단순하다** : `build.gradle` 하나로 시작할 수 있어 Gradle 멀티모듈의 설정 부담(플러그인 평가 순서, `app` 모듈, `bootJar` 관리 등)이 없다.
  - **필요한 기능이 내장되어 있다** : 모듈 경계 검증(`verify()`), 모듈 단위 테스트(`@ApplicationModuleTest`), 이벤트 영속화를 쓸 수 있다.
  - **되돌릴 수 있다** : 패키지를 `com.<모듈명>`으로 나눠 두면, 나중에 Gradle 멀티모듈로 옮기는 작업은 패키지를 모듈로 분리하는 일이 될 것으로 예상한다.

### 감수하는 점과 대응

  | 감수하는 점 | 대응 |
  |---|---|
  | 컴파일 수준 격리가 없다 | `verify()` 테스트를 CI에서 반드시 실행한다 |
  | 도메인 간 직접 의존이 기본 허용이다 | 모듈마다 `@ApplicationModule(allowedDependencies = ...)`를 선언한다 |
  | 모듈별 의존성 분리가 안 된다 | 필요해지면 재검토한다 |
  | 팀 고유 규약은 Modulith가 검증하지 않는다 | ArchUnit 등으로 규약 테스트를 추가한다 (별도 문서 예정) |


 ### 재검토 시점

  다음 상황이 생기면 Gradle 멀티모듈(방식 A)로의 이전을 검토한다.

  - 전체 빌드와 테스트 시간이 개발에 부담이 될 만큼 길어졌다.
  - 모듈별로 의존성을 엄격히 분리해야 한다.
  - 특정 모듈을 곧 독립 서비스로 분리할 계획이 생겼다.
  - 팀이 커져서 컴파일 단계의 경계 강제가 필요하다.
