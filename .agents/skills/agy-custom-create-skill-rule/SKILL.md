---
name: agy-custom-create-skill-rule
description: >-
  사용자가 전달한 내용(텍스트 또는 첨부파일)을 기반으로 Antigravity 표준 규격의 Skill(SKILL.md) 또는 Rule(<rule-name>.md) 파일을 생성합니다.
  사용자가 "주어진 내용을 이용해서", "아래 내용을 이용해서", "첨부파일 내용을 이용해서"와 함께 "antigravity skill 파일을 생성해 줘" 또는 "antigravity rule 파일을 생성해 줘"라고 요청할 때 이 스킬을 활성화하십시오.
version: 1.0.0
author: parkjunhong77@gmail.com
tags: [antigravity, skill-generator, rule-generator, customization, asr-cli]
---

# Antigravity Custom Skill & Rule Generator

## 1. 개요 (Summary)
사용자가 프롬프트 본문이나 첨부파일로 전달한 요구사항·가이드라인을 분석하여, Antigravity의 엄격한 파서 스키마와 표준 마크다운 구조를 준수하는 **Skill 파일(`SKILL.md`)** 또는 **Rule 파일(`<rule-name>.md`)**을 생성합니다. 기본 동작으로 다운로드 가능한 파일 형태를 제공하며, 명시적 요청 시 `asr-cli`와 연동하여 커스터마이징 디렉토리에 직접 생성합니다.

## 2. 사용 시점 (When to Use)
- 사용자가 **"주어진 내용을 이용해서"**, **"아래 내용을 이용해서"**, **"첨부파일 내용을 이용해서"** 등의 표현과 함께 **"antigravity skill 파일을 생성해 줘"**라고 요청할 때
- 사용자가 **"주어진 내용을 이용해서"**, **"아래 내용을 이용해서"**, **"첨부파일 내용을 이용해서"** 등의 표현과 함께 **"antigravity rule 파일을 생성해 줘"**라고 요청할 때
- 추가로 **"asr-cli를 이용해서"** 스킬 또는 룰 생성을 요청할 때 (`asr-cli` 연동 모드 실행)
- *비대상(Out of Scope)*: Antigravity와 무관한 일반 마크다운 문서 작성이나 단순 코드 생성 요청 시에는 사용하지 않습니다.

## 3. 사전 요구사항 (Prerequisites)
1. **입력 소스 및 파라미터 파싱**:
   - 사용자가 프롬프트에 직접 작성한 텍스트 또는 멘션(`@[파일경로]`)으로 첨부한 원본 파일의 내용을 누락 없이 읽어 분석하십시오.
   - **`author` 속성 처리 기준**:
     - 사용자 요청에 **'작성자는'**, **'author는'**, **'만든사람은'** 표현과 함께 정보가 전달된 경우에만 `SKILL.md` 파일 Frontmatter의 `author` 속성값으로 적용하십시오.
     - 해당 표현이 없는 경우, `author` 속성은 Frontmatter에 **일절 작성하지 마십시오 (완전 생략)**.
   - **`asr-cli` 옵션값 연결 기준**:
     - **카테고리 (`--category`)**: 사용자 요청에 **'category는'**, **'카테고리는'** 표현과 함께 전달된 정보를 `asr-cli` 도구의 `--category` 옵션값으로 사용하십시오. 미지정 시 내용에서 자동 도출합니다.
     - **이름 (`--name`)**: 사용자 요청에 **'name은'**, **'이름은'**, **'파일명은'**, **'파일이름은'**, **'스킬이름은'**, **'스킬명은'** (Rule의 경우 **'규칙이름은'**, **'규칙명은'**) 표현과 함께 전달된 정보를 `asr-cli` 도구의 `--name` 옵션값으로 사용하십시오. 미지정 시 내용에서 `kebab-case`로 자동 도출합니다.
2. **제공 방식 분기 기준 (엄격 준수)**:
   - **기본 모드 (파일 형태 제공)**: 요청 문구에 `"asr-cli를 이용해서"`와 같은 명시적 지시가 **없는 경우**, 생성된 `SKILL.md` 또는 `<rule-name>.md`를 사용자가 즉시 확인·다운로드할 수 있도록 **독립된 파일(Artifact 및 로컬 파일)** 형태로 제공하십시오.
   - **`asr-cli` 연동 모드**: 요청 문구에 `"asr-cli를 이용해서"`와 같은 명시적 지시가 **있는 경우**, 환경변수 `$AI_AGENT_CUSTOMIZATION_HOME`(또는 `--home`) 기반의 `asr-cli --agent antigravity create <skill|rule> --category <카테고리> --name <이름>` 명령을 실행하여 표준 디렉토리 구조를 스캐폴딩한 뒤 해당 경로의 파일을 업데이트하십시오.
3. **언어 및 문체 원칙**:
   - 생성되는 모든 Skill 및 Rule 문서의 본문은 **한국어**로 작성하며, 에이전트에게 모호함을 주지 않도록 **단정형·명령형 문장**(`"~하십시오"`, `"~하지 마십시오"`)을 사용하십시오.
4. **Skill / Rule 생성 규칙 참조**
   - Skill 을 생성하는 규칙은 `references/antigravity-skill-생성규칙.md` 파일입니다.
   - Rule 을 생성하는 규칙은 `references/antigravity-rule-생성규칙.md`, `references/antigravity-rule-파일생성규칙.md` 파일입니다.

## 4. 실행 워크플로우 (Execution Steps)

---

### A. Antigravity Skill 파일(`SKILL.md`) 생성 워크플로우
> **실행 트리거**: `"주어진/아래/첨부파일 내용을 이용해서"` + `"antigravity skill 파일을 생성해 줘"`

1. **입력 내용 분석 및 메타데이터 추출**
   - 전달된 내용에서 스킬의 고유 역할(What), 활성화 조건 및 사용자 발화 트리거(When to trigger), 사전 준비 사항, 단계별 실행 절차, 검증 방법, 주의사항을 구조화하십시오.
   - **식별자 (`name`) 결정**:
     - 사용자 요청에 **'name은'**, **'이름은'**, **'파일명은'**, **'파일이름은'**, **'스킬이름은'**, **'스킬명은'** 표현이 있으면 해당 값을 kebab-case로 정제하여 사용하십시오.
     - 미지정 시 영문 소문자, 숫자, 하이픈(`-`)만 사용하여 1~5단어(최대 64자, 시작/끝 하이픈 금지)의 `kebab-case`로 도출하십시오.
   - **작성자 (`author`) 결정**:
     - 사용자 요청에 **'작성자는'**, **'author는'**, **'만든사람은'** 표현이 명시된 경우에만 해당 값을 추출하여 적용하십시오.
     - 표현이 없는 경우 `author`는 추출하지 않고 생략합니다.
   - **카테고리 (`category`) 결정**:
     - `asr-cli` 연동 시 **'category는'**, **'카테고리는'** 표현이 있으면 해당 값을 사용하고, 없으면 내용에서 적절한 도메인(예: `devops`, `bash`, `java` 등)을 도출하십시오.

2. **YAML Frontmatter 작성 (Skill 규격)**
   - 파일 최상단에 `---`로 감싼 YAML Frontmatter를 아래 명세에 따라 작성하십시오:
     | 속성명 | 필수 여부 | 형식 / 제약조건 | 작성 기준 |
     | :--- | :---: | :--- | :--- |
     | `name` | **필수** | String (1~5단어, 최대 64자, `[a-z0-9-]`) | 스킬 디렉토리명과 일치 권장 (사용자 지정 이름 우선) |
     | `description` | **필수** | String (최대 1024자 이내) | **핵심 트리거 역할**. 스킬의 기능(What)과 **어떤 상황/사용자 발화에서 활성화해야 하는지(When to trigger)**를 능동적 키워드로 구체적으로 기술 |
     | `version` | 선택 | Semantic Versioning (예: `1.0.0`) | 스킬 버전 정보 |
     | `author` | **조건부 선택** | String | 사용자 요청에 **'작성자는/author는/만든사람은'** 표현이 있는 경우에만 작성.<br>⚠️ **해당 표현이 없는 경우 절대 작성하지 마십시오 (Frontmatter에서 제외).** |
     | `tags` | 선택 | List<String> | 분류용 태그 배열 (예: `[deployment, docker, devops]`) |

3. **Markdown 본문(Body) 작성 (500줄 이내, 6단계 표준 섹션)**
   - 컨텍스트 토큰 최적화를 위해 본문은 **500줄 이내**로 작성하며, 다음 표준 헤더 구조를 엄격히 준수하십시오:
     ```markdown
     ---
     name: <skill-name>
     description: >-
       <스킬의 핵심 기능(What) 요약>. 사용자가 "<구체적 트리거 발화 1>", "<구체적 트리거 발화 2>"를 요청하거나 <적용 상황>을 문의할 때 이 스킬을 활성화하십시오.
     version: 1.0.0
     # [사용자가 '작성자는', 'author는', '만든사람은'을 지정한 경우에만 포함, 미지정 시 생략]
     # author: <지정된 작성자 정보>
     tags: [<tag1>, <tag2>]
     ---

     # <Skill Title>

     ## 1. 개요 (Summary)
     <1~2문장으로 스킬의 핵심 산출물 및 해결하려는 문제를 간결하게 정의>

     ## 2. 사용 시점 (When to Use)
     - <스킬이 동작해야 하는 구체적 상황/발화 조건 1>
     - <스킬이 동작해야 하는 구체적 상황/발화 조건 2>
     - *비대상(Out of Scope)*: <오작동 방지를 위해 이 스킬을 사용하지 말아야 하는 범위>

     ## 3. 사전 요구사항 (Prerequisites)
     - <필수 환경 변수, 실행 권한, 패키지, 설정 파일 존재 여부 등 나열>

     ## 4. 실행 워크플로우 (Execution Steps)
     1. **<1단계 명칭>**
        - <구체적 수행 지침 및 CLI 명령어/로직>
     2. **<2단계 명칭>**
        - <구체적 수행 지침 (위험 작업은 낮은 자유도의 정확한 명령 제시, 분석/리팩토링은 높은 자유도의 원칙 제시)>

     ## 5. 검증 기준 (Verification)
     - <"Verify, Don't Trust" 원칙에 따라 각 단계 완료 후 성공 여부를 판별할 수 있는 커맨드나 확인 지표>

     ## 6. 주의사항 (Gotchas)
     - <엣지 케이스, 자주 발생하는 실패 원인 및 롤백/대응 절차>
     ```
   - 긴 스크립트나 보일러플레이트가 포함된 경우 본문에 모두 넣지 말고 보조 리소스 디렉토리(`scripts/`, `templates/`, `references/`)로 분리하여 상대 경로로 참조하도록 구성하십시오.

4. **산출물 제공**
   - **기본 모드**: 다운로드 가능한 `SKILL.md` 파일(아티팩트 및 로컬 파일 링크)을 생성하여 제공하십시오.
   - **`asr-cli` 요청 시**:
     - `asr-cli --agent antigravity create skill --category <category> --name <skill-name>` 명령을 실행하십시오.
       - `<category>`: 'category는', '카테고리는' 표현으로 전달된 값 (미지정 시 자동 도출값)
       - `<skill-name>`: 'name은', '이름은', '파일명은', '파일이름은', '스킬이름은', '스킬명은' 표현으로 전달된 값 (미지정 시 자동 도출값)
     - 생성된 `SKILL.md` 및 하위 리소스(`scripts/`, `templates/`, `references/`)에 내용을 반영하십시오.

---

### B. Antigravity Rule 파일(`<rule-name>.md`) 생성 워크플로우
> **실행 트리거**: `"주어진/아래/첨부파일 내용을 이용해서"` + `"antigravity rule 파일을 생성해 줘"`

1. **입력 내용 분석 및 트리거(`trigger`) 결정**
   - 전달된 내용의 적용 범위를 분석하여 다음 4가지 `trigger` 값 중 하나를 결정하십시오:
     - `always_on`: 프로젝트 내 모든 세션과 파일 작업에 상시 주입 (전역 코딩 컨벤션, 공통 규칙 등)
     - `glob`: 특정 파일 확장자나 경로 작업 시에만 조건부 주입 (`globs` 속성 필수 동반)
     - `model_decision`: 작업 맥락에 따라 에이전트가 능동적으로 판단하여 로드
     - `manual`: 사용자가 명시적으로 호출할 때만 주입
   - **이름 및 카테고리 결정**:
     - 'name은', '이름은', '파일명은', '파일이름은', '규칙이름은', '규칙명은' 표현이 있으면 해당 값을 규칙 파일명으로 사용하십시오.
     - `asr-cli` 연동 시 'category는', '카테고리는' 표현이 있으면 해당 값을 `--category`로 사용하십시오.

2. **YAML Frontmatter 작성 (Rule 엄격 스키마 적용)**
   - **Rule의 Frontmatter는 기본적으로 `trigger` 속성만 지원**하며, **`trigger` 값이 `glob`인 경우에 한해서만 `globs` 속성이 추가로 지원**됩니다.
   - ⚠️ **미지원 속성 절대 포함 금지**: `name`, `description`, `always_apply`, `priority`, `tags`, `version`, `author` 등 Skill 전용 또는 비표준 속성을 절대 넣지 마십시오.
   - ⚠️ **`globs` 단일 문자열(`String`) 작성 강제 (YAML 배열 금지)**:
     - `trigger: glob`일 때 `globs`는 내부 엔진(Go)에서 단일 `string`으로 언마샬링한 뒤 쉼표(`,`)로 분리합니다.
     - YAML 배열(`- "..."`) 형태로 작성하면 `cannot unmarshal !!seq into string` 에러로 파일 로딩이 완전히 실패하므로, **반드시 큰따옴표로 감싼 쉼표(`,`) 구분 단일 문자열**로 작성하십시오.
   - **`trigger`별 표준 Frontmatter 패턴**:
     ```yaml
     # 패턴 1: 상시 적용 (always_on), 맥락 판단 (model_decision), 수동 호출 (manual)
     ---
     trigger: always_on
     ---

     # 패턴 2: 파일 패턴 조건부 적용 (glob인 경우에 한해서만 globs 사용)
     ---
     trigger: glob
     globs: "src/main/java/**/*Controller.java, src/main/java/**/controller/**/*.java"
     ---
     ```

3. **Markdown 본문(Body) 작성 (4단계 표준 섹션)**
   - Rule 본문은 즉시 검증 가능한 명확한 제약 조건과 대조 코드 예시(`Good` vs `Bad`) 중심으로 아래 구조를 준수하여 작성하십시오:
     ```markdown
     ---
     trigger: <always_on | glob | model_decision | manual>
     # trigger가 glob인 경우에만 아래 줄 포함 (반드시 쉼표 구분 단일 문자열)
     globs: "<pattern1>, <pattern2>"
     ---

     # <규칙 명칭 (Rule Title)>

     ## 1. 개요 및 목적 (Context & Purpose)
     <이 규칙이 왜 존재하는지, 어떤 품질/일관성 목표를 달성하려는 것인지 1~2문장으로 간결하게 기술>

     ## 2. 핵심 준수 사항 (Core Constraints / Guidelines)
     - **<핵심 제약 1>**: <단정형/명령형 문장("~하십시오", "~하지 마십시오")으로 구체적인 기준치와 함께 명문화>
     - **<핵심 제약 2>**: <단정형/명령형 문장으로 작성>

     ## 3. 코드 패턴 및 사례 (Good vs Bad Examples)

     ### 올바른 패턴 (Good)
     ```<lang>
     // 규칙을 준수한 표준 코드 예시
     ```

     ### 지양해야 할 패턴 (Bad)
     ```<lang>
     // 위반 패턴 및 위반 이유 주석 표기
     ```

     ## 4. 예외 및 주의사항 (Exceptions & Edge Cases)
     - <규칙을 엄격히 적용하지 않아도 되는 예외 조건이나 레거시 처리 기준 명시>
     ```

4. **산출물 제공**
   - **기본 모드**: 다운로드 가능한 `<rule-name>.md` 파일(아티팩트 및 로컬 파일 링크)을 생성하여 제공하십시오.
   - **`asr-cli` 요청 시**:
     - `asr-cli --agent antigravity create rule --category <category> --name <rule-name>` 명령을 실행하십시오.
       - `<category>`: 'category는', '카테고리는' 표현으로 전달된 값 (미지정 시 자동 도출값)
       - `<rule-name>`: 'name은', '이름은', '파일명은', '파일이름은', '규칙이름은', '규칙명은' 표현으로 전달된 값 (미지정 시 자동 도출값)
     - 생성된 `<rule-name>.md` 파일에 내용을 반영하십시오.

## 5. 검증 기준 (Verification)
파일 생성 완료 후 사용자에게 전달하기 전에 다음 체크리스트를 반드시 자체 검증하십시오:

1. **Skill(`SKILL.md`) 생성 시 검증 항목**:
   - [ ] Frontmatter에 `name`(소문자·숫자·하이픈, 1~5단어, 최대 64자)과 `description`(최대 1024자, 기능 + 능동적 트리거 발화 키워드 포함)이 정확히 선언되었는가?
   - [ ] 사용자 요청에 **'작성자는', 'author는', '만든사람은'** 표현이 명시된 경우에만 `author` 속성이 작성되었고, **해당 표현이 없는 경우 `author` 속성이 완전히 제외(생략)**되었는가?
   - [ ] 본문이 500줄 이내이며, `H1` 타이틀과 6개 표준 `H2` 섹션(`1. 개요`, `2. 사용 시점`, `3. 사전 요구사항`, `4. 실행 워크플로우`, `5. 검증 기준`, `6. 주의사항`)을 모두 갖추었는가?
2. **Rule(`<rule-name>.md`) 생성 시 검증 항목**:
   - [ ] Frontmatter에 `name`, `description`, `always_apply`, `priority`, `tags`, `version`, `author` 등 미지원 속성이 완전히 배제되었는가?
   - [ ] `trigger`가 `always_on`, `model_decision`, `manual`일 때 `globs` 속성이 제거되어 있는가?
   - [ ] `trigger: glob`일 때 `globs`가 YAML 시퀀스(`- ...`)가 아닌 **쉼표(`,`)로 구분된 단일 문자열(`"..."`)**로 작성되었는가?
   - [ ] 본문이 `H1` 타이틀과 4개 표준 `H2` 섹션(`1. 개요 및 목적`, `2. 핵심 준수 사항`, `3. 코드 패턴 및 사례 (Good/Bad)`, `4. 예외 및 주의사항`) 및 단정형/명령형 문체로 작성되었는가?
3. **제공 방식 및 `asr-cli` 옵션 검증 항목**:
   - [ ] `"asr-cli를 이용해서"` 요청이 없을 때는 다운로드 가능한 파일 형태로 제공하고, 요청이 있을 때만 `asr-cli`를 호출하였는가?
   - [ ] `asr-cli` 호출 시 `--agent antigravity`가 명시되었으며, 사용자가 지정한 카테고리('category는', '카테고리는') 및 이름('name은', '이름은', '파일명은' 등)이 `--category`, `--name` 옵션값으로 정확히 연결되었는가?

## 6. 주의사항 (Gotchas)
- **`author` 속성 하드코딩 금지**: 과거처럼 `parkjunhong77@gmail.com` 등의 기본 이메일을 하드코딩하여 넣지 마십시오. 사용자가 '작성자는', 'author는', '만든사람은' 표현으로 명시했을 때만 해당 값을 넣고, 표현이 없을 때는 `author` 키 자체를 Frontmatter에서 생략하십시오.
- **Rule Frontmatter 파싱 에러(`cannot unmarshal !!seq into string`) 주의**: Rule 파일의 `globs`에 `- "**/*.sh"`와 같이 YAML 리스트를 사용하면 Antigravity 로더(`rules.go`)에서 즉시 파싱 에러가 발생하여 규칙이 누락됩니다. 예외 없이 `globs: "**/*.sh, **/*.completion"` 형태의 단일 문자열을 사용하십시오.
- **Skill과 Rule의 Frontmatter 혼동 금지**: Skill은 `name`과 `description`이 필수이지만, Rule은 오직 `trigger`(및 `trigger: glob` 시 `globs`)만 사용합니다. 두 스키마를 절대 혼합하지 마십시오.
- **Always-on 토큰 예산 관리**: Rule 생성 시 특정 언어/확장자에 국한된 규칙임에도 무분별하게 `trigger: always_on`을 부여하면 20,000 토큰 상시 예산(`defaultRulesBudget`)이 고갈됩니다. 파일 패턴이 명확한 도메인 규칙은 `trigger: glob` 사용을 우선 권장하십시오.
