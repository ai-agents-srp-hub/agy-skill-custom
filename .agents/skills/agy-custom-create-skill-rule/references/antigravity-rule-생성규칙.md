Antigravity의 Rule(`*.md`)은 에이전트가 코드를 작성하거나 수정할 때 항상 또는 특정 파일 작업 시 준수해야 하는 가이드라인과 제약 조건(Guardrails)을 정의합니다.

YAML Frontmatter의 속성 체계와 권장되는 Markdown 본문 구조 및 작성 원칙은 다음과 같습니다.

---

## 1. YAML Frontmatter 속성 명세

Rule 파일 최상단에 `---`로 감싸 작성하며, **기본적으로 `trigger` 속성만 지원**합니다. **`trigger` 값이 `glob`인 경우에 한해서만 `globs` 속성이 추가로 지원**됩니다. (※ `name`, `description` 등은 스킬(`SKILL.md`)의 고유 속성이며, Rule의 Frontmatter에서는 지원하지 않습니다.)

| 속성명 | 필수 여부 | 타입 | 기본값 | 설명 및 동작 방식 |
| --- | --- | --- | --- | --- |
| `trigger` | **필수** | String | `model_decision` | 규칙 활성화 방식을 제어하는 **기본 지원 속성**입니다.<br>- `always_on`: 프로젝트 내 모든 세션과 파일 작업에 **상시 주입** (Always-on 전용 20,000 토큰 예산 공유).<br>- `glob`: `globs`에 지정된 파일 패턴과 일치하는 파일 작업 시 **조건부 주입**.<br>- `model_decision`: 작업 맥락에 따라 에이전트가 **능동적으로 판단**하여 로드 (Progressive Disclosure).<br>- `manual`: 사용자가 명시적으로 호출할 때만 주입. |
| `globs` | 조건부 필수 | **String** | `""` | **`trigger: glob`인 경우에 한해서만 지원**되는 속성입니다. 규칙이 적용될 대상 파일 패턴(Glob)을 지정합니다.<br>⚠️ **작성 주의 (YAML 배열 금지)**: 내부 엔진(Go)에서 단일 문자열(`string`)로 언마샬링한 후 쉼표로 분리하므로, **반드시 쉼표(`,`)로 구분된 단일 문자열**로 작성해야 합니다. YAML 배열(`- ...`)로 작성 시 `cannot unmarshal !!seq into string` 파싱 에러로 파일 로드 자체가 실패합니다. (예: `globs: "**/*.sh, **/*.completion"`) |

> [!IMPORTANT]
> - Rule의 Frontmatter는 오직 **`trigger`**와 (`trigger: glob`일 때의) **`globs`**만 사용합니다.
> - `trigger`가 `always_on`, `model_decision`, `manual`인 경우에는 `globs` 속성을 포함하지 마십시오.

---

### `trigger`별 Frontmatter 작성 패턴

* **전역 상시 규칙 (`always_on`)**:
  - 모든 파일 작업 시 기본 컨텍스트에 상시 적용됩니다.
  ```yaml
  ---
  trigger: always_on
  ---
  ```
* **파일 패턴 조건부 규칙 (`glob`)**:
  - `trigger: glob`과 함께 쉼표 구분 문자열로 `globs`를 지정합니다.
  ```yaml
  ---
  trigger: glob
  globs: "src/**/*.tsx, src/**/*.jsx"
  ---
  ```
* **맥락 기반 능동 규칙 (`model_decision`)**:
  - 작업 내용에 따라 에이전트가 필요 시 능동적으로 판단하여 컨텍스트에 주입합니다.
  ```yaml
  ---
  trigger: model_decision
  ---
  ```
* **수동 호출 규칙 (`manual`)**:
  - 사용자가 명시적으로 규칙을 호출할 때만 주입됩니다.
  ```yaml
  ---
  trigger: manual
  ---
  ```

---

## 2. Markdown 본문(Body) 구조 및 표준 타이틀

Rule의 본문은 에이전트에게 전달되는 **엄격한 행동 지침서**입니다. 애매한 서술 대신 즉시 검증 가능한 명확한 조건과 예시 위주로 구성하며, 아래의 계층 구조를 권장합니다.

```text
# [H1] 규칙 명칭 (Rule Title)
## [H2] 1. 개요 및 목적 (Context & Purpose)
## [H2] 2. 핵심 준수 사항 (Core Constraints / Guidelines)
## [H2] 3. 코드 패턴 및 사례 (Good vs Bad Examples)
## [H2] 4. 예외 및 주의사항 (Exceptions & Edge Cases)

```

### 섹션별 세부 작성 기준

#### 1) H1: 규칙 명칭 (`# <Rule Title>`)

* 규칙의 목적과 역할을 직관적인 제목으로 표기합니다. (파일명: `<rule-name>.md` 권장)
* 예: `# Java Spring Boot Controller 설계 및 검증 규칙`

#### 2) H2: 1. 개요 및 목적 (`## 1. 개요 및 목적 (Context & Purpose)`)

* 이 규칙이 왜 존재하는지 1~2문장으로 간결하게 설명합니다.
* 이유(Why)가 명시되면 에이전트가 모호한 상황에서도 올바른 판단을 내릴 확률이 높아집니다.

#### 3) H2: 2. 핵심 준수 사항 (`## 2. 핵심 준수 사항 (Core Constraints)`)

* 지켜야 할 사항(Do)과 하지 말아야 할 사항(Don't)을 명문화합니다.
* 글머리 기호(Bullet points)와 굵은 글씨(`**`)를 활용해 가독성을 높입니다.
* 서술형 대신 단정형/명령형 문장을 사용합니다. (예: "~하는 것을 권장한다" → "~하지 마십시오", "~를 필수로 적용하십시오")

#### 4) H2: 3. 코드 패턴 및 사례 (`## 3. 코드 패턴 (Good vs Bad Examples)`)

* 에이전트에게 가장 직접적인 효과를 발휘하는 영역입니다.
* 반드시 권장 패턴(`Good`)과 지양 패턴(`Bad`)을 대조하여 코드 블록으로 제공합니다.
* 나쁜 예시에는 어떤 점이 위반되었는지 주석으로 지적합니다.

#### 5) H2: 4. 예외 및 주의사항 (`## 4. 예외 및 주의사항 (Exceptions)`)

* 규칙을 엄격히 적용하지 않아도 되는 예외 조건이나 레거시 코드 처리 방식을 명시합니다.

---

## 3. 표준 Rule 템플릿 예시 (`.agents/rules/<rule-name>.md`)

```markdown
---
trigger: glob
globs: "src/main/java/**/*Controller.java, src/main/java/**/controller/**/*.java"
---

# Spring Boot API 컨트롤러 설계 규칙

## 1. 개요 및 목적
컨트롤러 계층의 책임을 클라이언트 요청 검증 및 서비스 위임으로 한정하여, 계층 간 결합도를 낮추고 일관된 RESTful API 스펙을 유지합니다.

## 2. 핵심 준수 사항
- **엔티티 노출 금지**: JPA Entity를 컨트롤러 메서드의 매개변수나 반환 타입으로 직접 노출하지 마십시오. 반드시 별도의 Request/Response DTO를 사용해야 합니다.
- **비즈니스 로직 격리**: 비즈니스 연산, 트랜잭션 처리, 직접적인 DB 쿼리는 컨트롤러에 작성하지 말고 Service 계층으로 위임하십시오.
- **유효성 검증 필수화**: Request Body DTO에는 `@Valid` 또는 `@Validated`를 명시하고, DTO 내부 필드에 적절한 Validation 어노테이션(`@NotNull`, `@NotBlank` 등)을 선언하십시오.
- **응답 래퍼 사용**: 모든 정상 응답은 공통 응답 규격인 `ApiResponse<T>` 객체로 감싸서 반환하십시오.

## 3. 코드 패턴

### 올바른 패턴 (Good)
```java
@RestController
@RequestMapping("/api/v1/orders")
@RequiredArgsConstructor
public class OrderController {

    private final OrderService orderService;

    @PostMapping
    public ResponseEntity<ApiResponse<OrderResponseDto>> createOrder(
            @Valid @RequestBody OrderCreateRequestDto request) {
        OrderResponseDto response = orderService.createOrder(request);
        return ResponseEntity.status(HttpStatus.CREATED)
                .body(ApiResponse.success(response));
    }
}
```

### 지양해야 할 패턴 (Bad)
```java
@RestController
@RequestMapping("/api/v1/orders")
public class OrderController {

    @Autowired
    private OrderRepository orderRepository; // 위반: 레포지토리 직접 주입

    @PostMapping
    public Order createOrder(@RequestBody Order order) { // 위반: Entity 직접 노출 및 검증 어노테이션 누락
        // 위반: 컨트롤러 내부 비즈니스 로직 수행
        if (order.getAmount() <= 0) {
            throw new IllegalArgumentException("주문 금액 오류");
        }
        return orderRepository.save(order);
    }
}
```

## 4. 예외 및 주의사항
- 대용량 파일 다운로드 스트리밍 엔드포인트(`StreamingResponseBody`, `Resource`)는 공통 `ApiResponse<T>` 래퍼 적용 대상에서 제외합니다.

```

---

## 4. 효율적인 Rule 작성을 위한 핵심 지침

1. **컨텍스트 토큰 예산(Token Budget) 최적화**:
* `trigger: always_on` 규칙은 모든 프롬프트 세션의 기본 컨텍스트에 상주하며, 20,000 토큰의 규칙 전용 예산(`defaultRulesBudget`)을 공유합니다. 상시 규칙이 많아질수록 매 요청마다 기본 토큰 소비가 증가하므로, 전역 설정은 프로젝트 핵심 규칙 1~2개로 제한하고 나머지는 `globs`나 `model_decision`을 통해 필요 시에만 주입되도록 설계하십시오.


2. **지침의 구체성 (Concrete Constraints)**:
* "가독성 높은 코드를 작성하십시오" 대신 "함수의 길이는 최대 30줄을 넘지 않도록 분리하십시오"와 같이 명확한 기준치를 제시하십시오.


3. **충돌 방지 (Single Source of Truth)**:
* 서로 다른 규칙 파일 간에 동일한 패턴에 대해 상충되는 지침이 포함되지 않도록 범위를 배타적으로 분리하십시오.
