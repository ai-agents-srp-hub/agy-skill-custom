Antigravity의 Rule(`.antigravity/rules/*.md`) 파서는 엄격한 스키마(Strict Schema)를 적용하기 때문에, 파서에 정의되지 않은 임의의 속성이 포함되면 YAML 유효성 검증 실패로 파일 로딩 자체가 차단(Silent Drop)됩니다.

Rule 파일의 Frontmatter에서 **공식적으로 허용되는 속성**과 **배제해야 하는 속성**의 명세입니다.

---

## 1. 허용되는 Frontmatter 속성 명세

| 속성명 | 타입 | 필수 여부 | 허용 값 / 형식 | 설명 |
| --- | --- | --- | --- | --- |
| `trigger` | String | **권장** | `always_on`<br>

<br>`glob`<br>

<br>`model_decision` | 규칙이 에이전트 컨텍스트에 주입되는 방식을 결정합니다.<br>

<br>- **`always_on`**: 세션 내내 상시 주입 (가장 안정적)<br>

<br>- **`glob`**: `globs`에 정의된 대상 파일을 작업할 때만 주입<br>

<br>- **`model_decision`**: 모델이 대화 문맥에 따라 로딩 여부 판단 |
| `globs` | List<String> | 선택 | `["**/*.java"]`<br>

<br>`["shellscripts/**"]` | 규칙이 적용될 대상 파일 패턴 목록입니다. `trigger: glob` 설정 시 함께 사용됩니다. |

> **주의**: 환경이나 IDE 버전에 따라 `globs` 파싱 정책이 다를 수 있으므로, 프로젝트 전체에 적용할 코딩 표준/규칙은 **`trigger: always_on` 단독 사용**이 가장 안전하게 로드됩니다.

---

## 2. 제외해야 하는 속성 (로딩 실패 원인)

Skill(`SKILL.md`)이나 타 IDE(Cursor 등)의 문법에서 차용된 아래 속성들은 Antigravity Rule 스키마에 존재하지 않으므로 **반드시 제거**해야 합니다.

* **`name` (제외)**: 파일명(예: `java-javadoc.md`) 자체가 규칙의 식별자(ID) 역할을 하므로 별도 속성이 필요하지 않으며, 포함 시 Unknown Property 에러를 유발합니다.
* **`description` (제외)**: Rule 본문의 첫 머리글(H1)과 개요를 통해 모델이 내용을 직접 읽으므로 Frontmatter에 메타데이터로 기술하지 않습니다.
* **`always_apply` (제외)**: Antigravity에서는 불린(`true/false`) 플래그 대신 `trigger: always_on`으로 제어합니다.
* **`priority`, `tags`, `author`, `version` (제외)**: 파서 스키마에 정의되지 않은 사용자 임의 메타데이터입니다.

---

## 3. 권장 Frontmatter 작성 패턴

### 패턴 A. 상시 전역 적용 규칙 (가장 권장)

불필요한 속성을 모두 제거하고 `trigger: always_on`만 선언하는 미니멀 구성입니다. 파서 에러 위험이 없고 로딩이 즉시 보장됩니다.

```markdown
---
trigger: always_on
---

# Java Javadoc 작성 규칙

## 1. 개요
...

```

### 패턴 B. 특정 파일 경로/확장자 한정 규칙

특정 확장자 파일(`.java`, `.sh`) 작업 시에만 주입되도록 필터링할 때 사용하는 구성입니다.

```markdown
---
trigger: glob
globs:
  - "**/*.java"
---

# Java Javadoc 작성 규칙

## 1. 개요
...

```

---

## 요약 가이드

* **Skill (`SKILL.md`)**: 에이전트의 시맨틱 판단을 위해 `name`, `description`이 **필수**.
* **Rule (`rules/*.md`)**: 시스템의 컨텍스트 주입 제어만 담당하므로 `trigger: always_on` (필요 시 `globs`)만 **허용**.

앞서 생성된 Rule 파일들에서 `name`, `description`, `always_apply`, `priority`, `tags` 라인을 지우고 `trigger: always_on` 형태로 유지하면 프로젝트 폴더 추가 시 정상적으로 로드됩니다.
