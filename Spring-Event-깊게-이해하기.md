> 이번 프로젝트에서 Spring Event 를 주로 사용했지만, 동작 원리를 충분히 이해할 시간이 부족했다고 생각했습니다.
> 이에 팀 전체의 이해도를 높이기 위해 학습한 내용을 정리하여 공유하고자 합니다.
>
> 이 글에서는 이벤트가 리스너에게 전달되는 과정, 동기/비동기 처리, 트랜잭션과의 관계를 다루고자 합니다.
>
>  💡 본문의 코드와 캡처는 **Spring Boot 4.1.1 (Spring Framework 7.x)** 기준입니다.

# 1. EventPublish 동작 흐름

publisher는 단순히 publishEvent(new MyEvent()) 만 호출하고, Listener에 대한 정보가 없지만 Listener가 알아서 동작합니다.

Spring의 이벤트 시스템이 Pub-Sub 패턴으로 동작 하기 때문입니다.

<p align="center">
  <img width="690" height="211" alt="image" src="https://github.com/user-attachments/assets/02a8e549-52ea-43f8-91f1-9aba0466f025" />
  <br>
  <em>이벤트 동작 흐름</em>
</p>

- SpringBoot 1.3 (스프링 4.2) 이전 버전이라면 이벤트 클래스가 `Application Event`를 상속한다.
- 이벤트 발행을 위해서는 `ApplicationEventPublisher`를 주입받아 사용해야 한다.
- 이벤트 구독을 위해서는 `Application Listener` 인터페이스를 구현하거나 `@EventListener`를 사용해야 한다.

> Spring에서 이벤트 발행은 `ApplicationEventPublisher` 인터페이스가 담당하는데, 이를 구현하는 것은 결국 `ApplicationContext`이다.

## 1-1. ApplicationContext의 책임
- Bean 관리 [ 등록, Dependency lookup(DL), Dependency injection(DI) ]
- 리소스 관리
- 국제화(i18n) 지원
- 설정 관리
- 이벤트 발행 및 처리 (ApplicationEventPublisher 역할 포함)
<br>

# 2. EventListener 와 TransactionalEventListener 차이
## 2-1. EventListener

- 기본 이벤트 리스너
- 트랜잭션과는 관계없이 이벤트가 발행되면 즉시 실행됨
- 발행 시점 : `publishEvent()` 호출 직후
- 따라서, 해당 이벤트 리스너 안에서 DB 작업을 한다면, 호출한 메서드의 트랜잭션이 커밋되지 않을 수 있음 --> 트랜잭션 일관성 보장 불가

```java
@Component
public class EventHandler {
    @EventListener
    public void handler(MyEvent event) {
        System.out.println(“즉시 실행: “ + event.getMessage());
    }
}
```

## 2-2. TransactionalEventListener

- 이벤트 실행 시점을 트랜잭션의 라이프사이클에 맞출 수 있다.
- 속성 : phase(기본값 : AFTER_COMMIT)
    - `AFTER_COMMIT` : 트랜잭션이 정상적으로 커밋된 후 실행
    - `AFTER_ROLLBACK` : 트랜잭션이 롤백된 후 실행
    - `AFTER_COMPLETION` : 트랜잭션 종료 후 (커밋/롤백 관계없이) 실행
    - `BEFOR_COMMIT` : 트랜잭션 커밋 직전에 실행
- DB 반영이 확정된 이후 이벤트를 처리할도록 할 수 있다. → 트랜잭션과 강하게 일관성 유지 가능

```java
@Component
public class TransactionalEventHandler {
    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
    public void handler(MyEvent event) {
        System.out.println("트랜잭션 커밋 후 실행: " + event.getMessage());
    }
}
```
<br>

# 3. ApplicationEventPublisher 구현체

<p align="center">
  <img width="682" height="46" alt="image" src="https://github.com/user-attachments/assets/75daee1f-b1a3-4ccd-a03b-d0fb1881e1c6" />
  <br>
  <em>ApplicationContext 인터페이스</em>
</p>

> 라이브러리 및 프레임워크를 공부할 때 LifeCycle 에 대해 숙지한다면 대부분의 오류를 이해하기 용이하다.

## 3-1. Event Life Cycle

`ApplicationContext` 인터페이스는 `ApplicationEventPublish`를 상속한다. 그렇기 때문에 `ApplicationContext`는 이벤트를 발행할 수 있다. 그렇다면, `Spring의 Event LifeCycle`은 대게 `ApplicationContext`의 `LifeCyle`과 맞물려서 동작한다.

### 1. ConfigurableApplicationContext는 Lifecyle, Closeable 인터페이스를 구현하고 있다.

- `LifeCycle` 인터페이스에는 `start()`, `stop()`, `isRunning()` 메서드
- `Closeable` 인터페이스에는 `close()` 메서드
- `ConfigurableApplicationContext`에 `refresh()` 메서드

그러나 `ConfigurableApplicationContext`는 직접 모든 `Lifecyc` 빈을 관리하지 않고 `LifecycProcessor`를 통해서 관리한다.

- `LifecycleProcessor`의 구현체는 `DefaultLifecycleProcessor` 이다.

<p align="center">
  <img width="877" height="426" alt="image" src="https://github.com/user-attachments/assets/2920f056-1784-4ecb-8679-11880913e089" />
  <br>
  <em>AbstractApplicationContext.java의 LifecycleProcessor 초기화</em>
</p>
<br>

## 3-2. AbstractApplicationContext에서 Lifecycle 인터페이스를 implement하는데, 직접 Lifecycle bean을 관리하지 않고 LifecycleProcessor에 책임을 위임하는 이유

### 1. 역할 분리
- `ApplicationContext`의 핵심은 Bean 생성/주입/컨티에너 관리가 주된 역할이다.
- `Lifecycle`은 특정 빈을 제어하는 "다른 관심사”
- 만약 `Context`가 직접 제어를 관리한다면 코드가 복잡해지고, **SRP**를 어긴다.
- 따라서, 제어 위임자(`Processor`)를 갖고 , 실제 로직은 `LifecycleProcessor`가 담당하는 구조로 나누었다.
### 2. 확장 가능성
- 기본 구현은 `DefaultLifecycleProcessor` 이지만, 사용자가 커스텀한 `Processor`를 `Bean`으로 등록하여 교체할 수 있다.
- 만약 `ApplicationContext`에서 직접 start/stop 관리하였다면 교체가 어렵다. -> 전략 패턴

<p align="center">
  <img width="631" height="631" alt="image" src="https://github.com/user-attachments/assets/df4c1666-93a2-42d9-989e-ce01bbd48c75" />
  <br>
  <em>LifecycleProcessor 인터페이스 (Spring 7.0 기준, onRestart·onPause는 7.0에서 추가)</em>
</p>

### 3. ApplicationContext가 Lifecycle을 implements 한 이유
- 컨텍스트 전체를 외부에서 제어할 수 있도록 하기 위함 -> context.start() 호출하면 lifecycleProcessor.start() 호출한다.
- 외부 API 역할을 위해 -> 실제 내부 로직은 LifecycleProcessor에게 위임하는 Facade 패턴 구조

### 4. 제어 복잡성 (특히 `SmartLifecycle`)
- 단순 `Lifecycle`은 `start()`/`stop()` 이지만, `SmartLifecycle`은 다음과 같은 추가 제약을 갖는다.
    - `isAutoStartup()`  : context refresh 시점에 빈이 자동으로 시작될지 여부
    - `getPhase()`  : 시작/종료 순서. phase 값이 작은 빈부터 시작하고, 종료는 역순으로 동작한다.
- DefaultLifecycleProcessor는 이러한 phase 기반 정렬/동기화/예외처리를 다루고 있다.
- 결국 위와 같은 여러 제어의 복잡성 때문에, 전담 클래스로 분리한다.

### 3-3. Spring이 제공하는 표준 Event

#### 1. Context Lifecycle Event
- `ContextRefreshedEvent` 발행 : 모든 bean 로딩 및 초기화가 끝났음을 알림, refresh() 호출시 발행
- `ContextStartedEvent` 발행 : Lifecycle 빈들이 시작됨, start() 호출시 발행
- `ContextStoppedEvent` 발행 : Lifecycle 빈들이 중지됨, stop() 호출 시 발행
- `ContextClosedEvent` 발행 : 컨텍스트 종료 및 자원 해제, close() 호출 시 발행

> AbstractApplicationContext 추상클래스에서 구현된 Lifecycle 호출 시, 표준 이벤트 Event를 발행한다.

#### 2. Web Request Event
- ReqeustHandledEvent
    - Spring MVC(DispatcherServlet)가 요청 처리하고 발행
    -> 따라서, 컨텍스트의 제어와 별개로, WebApplicationContext + DispatcherServlet 환경일 때
- ServletRequestHandledEvent
    - RequestHandleEvent의 하위 클래스
    - 클라이언트 IP, URI, 상태 코드, 소요 시간 등 구체적인 서블릿 요청 정보 포함

> **Event**는 Lifecycle 동작의 신호를 외부에 알리기 위한 **브로드캐스트 역할**
> **ApplicationEvent*는 트리거가 아니라 `알림`이다.
> 

> 이전에 `Lifecycle`에서 5가지 상태 중 isRunning() 역할
> 1. `ApplicationContext`가 실행 중인지 반환
> 2. 서버를 죽이지 않고 일시정지 상태
> 3. 동적으로 환경을 교체하는 환경
>

### 3-4. Listener 설정
> classes 설정의 Default는 ContextStartedEvent.class 이다.

<p align="center">
  <img width="558" height="239" alt="image" src="https://github.com/user-attachments/assets/fb389506-ce36-4107-8cf6-9418a21c5758" />
  <br>
</p>


start/stop은 Spring Application에서 실행하지 않고, 아래와 같이 명시적으로 호출해야 한다.

<p align="center">
  <img width="557" height="163" alt="image" src="https://github.com/user-attachments/assets/71e4aa88-4277-4384-ad89-14226ec446b4" />
  <br>
</p>

반면에, refresh는 SpringApplication.run에서 실행되고, close, doClose는 refresh 내부에서 shutdown이 등록된다.

SpringApplication.java의 close 메서드

<p align="center">
  <img width="552" height="117" alt="image" src="https://github.com/user-attachments/assets/40527ec8-4b1a-4677-a0a1-5fdbb78d2edf" />
  <br>
</p>

## 4. Event 관련 UML Class Diagram
<p align="center">
  <img width="1384" height="1000" alt="image" src="https://github.com/user-attachments/assets/f0710050-ca08-4ee8-9dd5-b69298a1136d" />
  <br>
</p>


### 1. Root: 이벤트의 시작 (`ApplicationEventPublisher`)

  - 역할 : 스프링 이벤트 모델의 핵심 인터페이스
  - 특징 : `@FuntionalInterface`로 되어있어, 이벤트를 발행하는 기능(publishEvent)에만 집중한다. 코드에서 이벤트를 던질 때 사용하는 객체가 ApplicationEventPublisher의 구현체 이다.

### 2. Core: 스프링 컨테이너와의 통합 (`ApplicationContext`)
    
중간 계층을 보면 ApplicationContext가 ApplicationEventPublisher를 상속(extends) 하고 있다.
이는 스프링 컨테이너 자체가 곧 이벤트 발행기라는 뜻이다. 따라서, `ApplicationContext` 를 주입받아 이벤트를 발생시킬 수 있는 이유가 이러한 계층 구조 덕분이다.
    
### 3. Side: 생명주기 관리 (`Lifecycle`)

- 연결고리 : `ConfigurableApplicationContext`는 Lifecycle을 구현한다.
- 의미 : 컨테이너가 시작(`start()`)되거나 종료(`stop()`)될 때, 스프링은 내부적으로 `ContextRefreshEvent` 나 `ContextClosedEvent` 같은 이벤트를 발행한다. 즉, 컨테이너의 생명주기 자체가 이벤트를 통해 관리됨을 보여주는 구조이다.

> 이 구조를 통해 알수 있는 중요한 사실은 `관심사의 분리`이다.
> 비즈니스 로직이 알림 발송이나 로그 로그 기록 같은 로직을 직접 호출하지 않고, `publishEvent` 라는 통로에 이벤트를 던지면, 
> 스프링이 적절한 핸들러를 찾아 실행해주는 구조가 이미 설계 단계부터 완성되어 있다.
>

# 5. @EventListener 메서드를 실제 동작시키는 어댑터 (ApplicationListenerMethodAdapter)

## 5-1. 생성자

<p align="center">
  <img width="864" height="453" alt="image" src="https://github.com/user-attachments/assets/90bcbb92-e84f-4843-a26d-9cea7822acc9" />
  <br>
</p>

`@EventListener`의 메타데이터를 읽어서 `어댑터`가 처리할 이벤트 타입, 조건, 실행 순서등을 초기화

- `this.targetMethod` : 실제 호출될 최종 메서드
  - 프록시 객체인 경우 실제 구현체 메서드를 찾아내거나, 브릿지 메서드를 `resolve`한 최종적인 `Method` 객체
  - 실제 이벤트가 터졌을 때 리플렉션을 통해 `invoke`되는 대상
- `this.methodKey` : 캐싱 및 메서드 식별을 위한 키
  - `AnnotatedElementKey`타입으로, 호출해야 할 타겟 메서드와 클래스 정보를 조합해 만든다.
  - 스프링 내부에서 `SpEL`을 처리하거나 메서드 호출 시, 매번 리플렉션을 무겁게 계산하지 않도록 캐싱 키로 활용된다.
- `this.declaredEventTypes` : 리스너가 수용하는 이벤트의 **관심사**
  - 메서드의 파라미터 타입이나 `@EventListener(classes = …)` 에 정의된 이벤트 타입 목록을 저장한다.
  - 스프링은 이벤트가 발행되면 이 리스트를 보고 `supportsEventType()`를 호출해 1차 필터링을 수행
  - 단순히 타입을 체크하는 것이 아닌, 제네릭 타입까지 계산하여 리스너가 다른 데이터를 처리하지 않도록 보장하는 안정장치 이다.
- `this.condition` : 런타임에 결정되는 `동적 필터`
  - `@EventListener(condition=”#root.event.success”)`와 같이 `SpEL`로 작성된 조건식을 문자열 형태로 보관한다.
  - 이벤트 타입이 일치하더라도, 실제 실행 직전에 이 `SpEL`을  평가하여 결과가 `true` 일 경우에만 메서드를 호출한다.
  - `SpEL` 평가는 비용이 많이 드는 작업이므로, 조건식이 너무 복잡하거나 매번 호출되는 핵심 로직에 남용될 경우 성능 저하의 원인이 될 수 있다.
- `this.defaultExecution` : 이벤트 처리의 필수 여부
  - @EventListener의 내부속성 (기본값은 보통 `true`)을 담는다.
  - 이 값은 이벤트가 발생했을 때, 이 리스너가 반드시 실행되어야 하는지, 혹은 특정 상황에서 생략 가능한지에 대한 메타데이터로 활용
- `this.order` : 이벤트 처리의 **선착순** 제어
  - `@Order` 나 `Ordered` 인터페이스를 통해 지정된 우선순위 값을 저장
  - 동일한 이벤트를 구독하는 리스너가 여러 개일 경우, 어떤 작업을 먼저 처리할지 결정
- `this.listenerId` : 리스너의 고유 식별자
  - `@EventListener(id=”…”)` 를 통해 명시적으로 지정한 `ID` 값을 저장
  - `ID`가 지정되지 않으면 `null` 이 된다. 이 `ID`는 주로 런타임에 해당 리스너를 고유하게 식별하기 위한 용도로 사용된다.

## 5-2. 이벤트 수신 (onApplicationEvent 메서드)

<p align="center">
  <img width="462" height="144" alt="image" src="https://github.com/user-attachments/assets/e4f66985-0c8d-4898-a843-7b316b4a2169" />
  <br>
</p>

- 스프링 이벤트 멀티캐스터가 이벤트를 전달하면 진입점이 되는 메서드
- `isDefaultExecution()` -> `@EventListener(defaultExecution = false)` 이면 동작하지 않음
- 실제 처리는 processEvent()에 위임

## 5-3. 이벤트 처리 (processEvent 메서드)

<p align="center">
  <img width="597" height="268" alt="image" src="https://github.com/user-attachments/assets/8ceb1b5e-c398-4320-b20f-dcebb65fd096" />
  <br>
</p>

- `resolveArguments(event)` -> 메서드 파라미터와 이벤트 매핑 [5-3-1. 참고](#5-3-1-인자-해석-resolvearguments-메서드)
    - `@EventListener` 메서드의 파라미터와 이벤트 객체/페이로드 연결
- `shouldHandle(event, args)` -> SpEL 조건식 (condition) 이 있으면 평가
- `doInvoke(args)` -> Listener method를 reflection으로 실행 [5-3-2. 참고](#5-3-2-메서드-실행-doinvoke-메서드)
- `handlerResult(result)` -> 리턴값이 있으면 처리 (새 이벤트 발행, reactive 지원 등) [5-3-3. 참고](#5-3-3-결과-처리-handleresult-메서드)


### 5-3-1. 인자 해석 (resolveArguments 메서드)

<p align="center">
  <img width="660" height="401" alt="image" src="https://github.com/user-attachments/assets/b476fa93-ee00-4105-a439-4fb70947872f" />
  <br>
</p>

- `ApplicationEvent`를 그대로 넘기거나, `PayloadApplicationEvent`에서 `payload`를 꺼내서 메서드 인자에 맞춘다.

### 5-3-2. 메서드 실행 (doInvoke 메서드)

<p align="center">
  <img width="610" height="486" alt="image" src="https://github.com/user-attachments/assets/c959e80d-25c7-4c76-9925-d787e2af3b44" />
  <br>
</p>

코드흐름

- `this.method` : @EventListner가 붙은 실제 메서드 객체
- `bean` : 해당 메서드를 가진 스프링 빈 인스턴스
- `args` : 이벤트에서 추출한 파라미터들

즉, 이벤트가 들어오면

1. 스프링이 메서드를 찾아서 this.method 객체로 보관
2. 이벤트 발생 시, `method.invoke(bean, args)`로 런타임에 호출 
3. 최종적으로 @EventListener 메서드를 `reflection`으로 호출

```plantext
`Reflection` 을 사용하는 이유
  - 컴파일 시점에는 @EventListner 메서드의 시그니처를 알 수 없다.
  - 모든 메서드를 인터페이스로(`ApplicationListener`)로 강제하면 편하지만, 스프링은 개발자가 `@EventListner`로 간단하게 메서드 정의할 수 있도록 설계
  - 요약 : `런타임`에 Method 객체로 찾아서 실행해야 하므로 `Reflection` 사용
```

### 5-3-3. 결과 처리 (handleResult 메서드)

<p align="center">
  <img width="591" height="337" alt="image" src="https://github.com/user-attachments/assets/44201b9b-f26f-402d-9d04-ca271d6eaa1b" />
  <br>
</p>

Listener 메서드가 리턴한 결과 → 새로운 결과로 `ApplicationContext.publishEvent()` 호출

1. Publisher → subscribe → 이벤트 발행
2. 비동기 완료 시 (`CompletionStage`, `CompletableFuture` 포함) → publishEvent()
3. 일반 객체, 배열, Collection → publishEvent()

> Spring 6.x까지는 `ListenableFuture` 분기가 따로 있었지만, Spring 7.0에서 `ListenableFuture`가 제거되면서 해당 분기도 삭제되었다. `CompletableFuture`는 `CompletionStage`를 구현하므로 2번에서 처리된다.

# 6. EventListener의 이벤트 이벤트 체이닝 (Event Chaining)
스프링은 Listener 메서드가 객체를 반환하면, 그 객체를 `새로운 이벤트로 간주하여 다시 발행(publish)`한다.

## 6-1. 보통 `Event Listener`는 `void` 반환

<p align="center">
  <img width="357" height="96" alt="image" src="https://github.com/user-attachments/assets/b0964014-a109-4c09-8109-55c77d36b743" />
  <br>
</p>

해당 이벤트가 끝나면 추가 작업 없이 끝난다.

## 6-2. 단일 객체

<p align="center">
  <img width="451" height="82" alt="image" src="https://github.com/user-attachments/assets/03edfdad-f4a0-4ddd-bc18-4d608fed09df" />
  <br>
</p>

`PaymentCompletedEvent` 를 새로운 이벤트로 다시 발행한다.

이 패턴은 비즈니스 로직이 단계별로 진행될 때 유용하다. 하지만, `순화참조`에 빠질 위험이 있으니 주의해야 한다.

## 6-3. 컬렉션/배열

<p align="center">
  <img width="408" height="141" alt="image" src="https://github.com/user-attachments/assets/686604f9-6554-4590-b87f-5aa6cb54711f" />
  <br>
</p>

여러 이벤트를 한번에 반환 → 각 각 `publishEvent()` 호출 한다.

각 후속 작업이 서로 독립적일 때, 아주 깔끔한 구조가 된다. 하지만, 리스트 중 하나라도 이벤트 발행에 실패했을 때 `트랜잭션 전파 범위` 를 반드시 고려해야 한다.

## 6-4. 비동기 타입

### 1. `CompletionStage / ListenableFuture`

<p align="center">
  <img width="555" height="112" alt="image" src="https://github.com/user-attachments/assets/26593303-9cd8-41ea-adc6-a11e350276f4" />
  <br>
</p>

- 비동기적으로 완료되면 이벤트를 발행한다.
- 예외 발생 시 handleAsyncError 호출

### 2. Publisher (Reactor Mono, Flux, RxJava Observable 등)

<p align="center">
  <img width="550" height="125" alt="image" src="https://github.com/user-attachments/assets/e1d6f282-3e12-4886-b935-fb248f9ea8c6" />
  <br>
</p>

`Reactive Stream`으로 이벤트 발행

## 6-5. 주의사항

1. 일반적인 `@EventListner` 메서드에 `@Async` 를 붙이고 값을 반환하면, 그 값은 무시될 확률이 높다. 왜냐하면 비동기 스레드는 이미 메인 스레드와 분리되었기 때문에, `ApplicationEventPubliser` 가 반환 값을 가로챌 시점을 놓치기 때문이다. 그러므로 비동기 환경에서 후속 이벤트를 발행하고 싶다면, 직접 `ApplicationEventPublisher.publishEvent()`를 호출하는 것이 훨씬 명확하고 안전하다.
2. `void` 리스너는 `Side Effect`가 없음을 보장하지만, 반환값이 있는 리스너는 시스템에 새로운 이벤트를 던진다. 이 흐름이 공유되지 않을 경우 디버깅 지옥이 펼처질 것이다.
3. 기본적으로 리스너의 반환값으로 발행된 이벤트는 동일한 트랜잭션 범위 내에서 실행된다. 후속 작업 중 하나가 실패해서 롤백될 경우, 앞선 작업들과의 정합성을 어떻게 맞출지 설계 단계에서 고민해야 한다.
4. 이벤트 체이닝을 사용 시, 추적 가능성 저하, 예외 처리와 트랜잭션의 모호함, 무한 루프의 가능성, 비동기와의 부조화, 테스트 코드 작성의 어려움 등 예측하기 어려운 문제가 발생할 수 있기 때문에, 신중하게 사용해야 한다.

# 7. Custom ApplicationEventMulticaster 만들기

initApplicationEventMulticaster 메서드 기본 전략에 의해서 type이 ApplicationEventMulticaster 또는
BeanName이 applicationEventMulticaster를 먼저 찾고, 없을 경우 SimpleApplicationEventMulticaster를 생성한다.

## 7-2. 비동기 동작을 on/off 할 수 있도록 ApplicationEventMulticaster 만들기

<p align="center">
  <img width="601" height="324" alt="image" src="https://github.com/user-attachments/assets/20a069fe-3943-4771-a3da-87f5b6de4b84" />
  <br>
  <em>async 필드는 해당 이벤트를 비동기로 동직할지 설정하는 필드이다.</em>
</p>

<p align="center">
  <img width="557" height="325" alt="image" src="https://github.com/user-attachments/assets/dfd76abe-4fee-40f9-a8ae-6f7d4d7245b3" />
  <br>
  <em>AsyncApplicationEvent를 상속하여 이벤트 클래스를 하나 만든다.</em>
</p>


<p align="center">
  <img width="552" height="372" alt="image" src="https://github.com/user-attachments/assets/c3bc3e43-686f-4e37-b1de-4c821a829e84" />
  <br>
</p>

- AsyncApplicationEventMulticaster을 상속받아 커스터마이징
- AsyncTaskExecutor을 주입받아 내부 TaskExecutor로 설정
-> setTaskExecutor() 시 Object.requiredNonNull을 통해 null이면 즉시 예외 발생
- multicastEvent 메서드
    1. 이벤트 타입 기반으로 타입을 결정
    2. getAPplicationListners로 해당 이벤트를 처리할 모든 ApplicationListener 찾는다.
    3. 리스너 실행 발식 결정 -> TaskExecutor가 존재하고, checkAsyncEvent() 가 true이면 비동기 실행, 아닐 경우 동기 실행
- checkAsyncEvent메서드
    1. 이벤트가 AsyncApplicationEvent 타입인지 확인
    2. isAsync() 값이 true 일 경우, true 반환
    즉, 이벤트 클래스에 async 플래그를 두고, 비동기 실행 시 true로 신호를 주는 구조

## 7-3. 설정 (ApplicationEventConfiguration)

<p align="center">
  <img width="607" height="267" alt="image" src="https://github.com/user-attachments/assets/f4797bc9-252c-4625-b971-136e2b3b2c1f" />
  <br>
</p>

핵심은 스프링이 기본으로 사용하는 이벤트 멀티 캐스터를 구현한 멀티캐스터로 변경하는 것

- `@Bean` 이름을 `applicationEventMulticaster` 으로 등록하기
- `AbstractApplicationContext`에 등록된 해당 `BeanName` 사용

`asyncTaskExecutor` 메서드를 통해 스레드풀 등록

- `setCorePoolSize()` : 최소 스레드 유지 개수
- `setMaxPoolSize()` : 최대 스레드 개수
- `initialize()` : 스레드풀 준비 (Spring에서 자동으로 초기화해주긴 하지만, 명시적으로 설정)

`ThreadPool` 설정에 대해서는 [@Async를 활용한 비동기 처리를 위한 올바른 설정 가이드](https://mangkyu.tistory.com/425) 을 참고 하기