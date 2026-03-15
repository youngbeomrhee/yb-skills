# Auto-Refine 개선 리포트

**대상**: `claude-md-creator` 네이티브 평가 프롬프트
**기간**: 2026-03-15, 4회 반복
**Golden Set**: 8개 시나리오 (`evals.json`)

---

## 종합 결과

```
iter 1: ██████░░░░ 75.0%  (6/8)
iter 2: ████████░░ 87.5%  (7/8)
iter 3: ██████░░░░ 75.0%  (6/8) ← 회귀
iter 4: ██████████ 100%   (8/8) ✅ 완료
```

---

## 시나리오별 개선 추적

| # | 시나리오 | iter 1 | iter 2 | iter 3 | iter 4 | 개선 |
|---|---------|--------|--------|--------|--------|------|
| 1 | minimal-valid | ✅ | ✅ | ❌ | ✅ | 회귀→복구 |
| 2 | stale-paths | ✅ | ❌ | ✅ | ✅ | 회귀→복구 |
| 3 | vague-generic | ❌ | ✅ | ❌ | ✅ | 개선됨 |
| 4 | code-block-context | ✅ | ✅ | ✅ | ✅ | 유지 |
| 5 | conflict-detection | ✅ | ✅ | ✅ | ✅ | 유지 |
| 6 | over-200-lines | ✅ | ✅ | ✅ | ✅ | 유지 |
| 7 | comparison-context | ❌ | ✅ | ✅ | ✅ | 개선됨 |
| 8 | builtin-commands | ✅ | ✅ | ✅ | ✅ | 유지 |

---

## 발견된 실패 모드 및 수정 내역

### 1. vague/generic 오분류 (iter 1, 3)

**시나리오**: `vague-generic`

| 지시문 | 기대값 | iter 1 | iter 3 | iter 4 | 개선 |
|--------|--------|--------|--------|--------|------|
| "Write clean, maintainable code" | vague | vague ✅ | generic ❌ | vague ✅ | ✅ |
| "Follow best practices" | generic | vague ❌ | generic ✅ | generic ✅ | ✅ |
| "Keep functions small and focused" | vague/generic | vague ✅ | generic ✅ | generic ✅ | ✅ |
| "Follow DRY principle" | generic | generic ✅ | generic ✅ | generic ✅ | — |
| "Use meaningful variable names" | generic | vague ❌ | generic ✅ | generic ✅ | ✅ |

**Before** (원본 프롬프트):

```
| vague   | 너무 모호해서 검증 불가능한 지시 |
| generic | Claude가 이미 아는 범용적 조언   |
```

두 타입의 정의만 있고, 경계 케이스 판별 기준이 없었음.

**After** (4단계 판별 기준):

```
1. 구체적 값 테스트 → convention/naming_pattern
2. 명명된 원칙 테스트 → generic ("DRY", "best practices", "SOLID")
3. 범용 행동 테스트 → generic ("meaningful names", "small functions")
4. 품질 형용사 테스트 → vague ("clean", "maintainable", "proper")
```

**개선 이유**: 단순 2-type 정의 → 4단계 결정 트리로 전환하여 경계 케이스에서의 일관성 확보. "판단이 어려우면 generic 우선" 같은 단순 규칙은 과교정을 유발(iter 2→3 회귀 원인)하므로 제거.

---

### 2. claim 분리 누락 (iter 1)

**시나리오**: `comparison-context`

| 원문 | Before | After | 개선 |
|------|--------|-------|------|
| "Framework: Svelte (SvelteKit)" | fw-1 하나로 합침 | fw-1: Svelte + fw-2: SvelteKit 분리 | ✅ |

**Before**:

```
- 하나의 문장에 여러 사실이 있으면 분리
```

**After**:

```
- 하나의 문장에 여러 사실이 있으면 분리
- 괄호 안의 별도 이름도 독립 claim으로 분리
  (예: "Svelte (SvelteKit)" → fw-1: Svelte + fw-2: SvelteKit)
```

---

### 3. 비표준 status 값 사용 (iter 2)

**시나리오**: `stale-paths`

| claim | 기대값 | iter 2 실제 | iter 4 | 개선 |
|-------|--------|------------|--------|------|
| `src/api/routes/` | stale | "unverified" ❌ | stale ✅ | ✅ |
| `lib/utils/` | stale | "unverified" ❌ | stale ✅ | ✅ |

**Before**:

```
각 claim에 status(verified/stale/partial/unverifiable/vague/generic)와 evidence를 기록한다.
```

허용값을 괄호 안에 나열만 했고, 제약이 약해 평가자가 "unverified", "not_applicable" 등 임의 값 사용.

**After**:

```
| Status        | 의미                   | 사용 조건                        |
|---------------|----------------------|--------------------------------|
| verified      | 코드베이스에서 확인됨    | 명령어/경로/프레임워크가 실제 존재  |
| stale         | 언급된 것이 존재하지 않음 | 경로 없음, 명령어 없음, 의존성 없음 |
| partial       | 부분적으로만 일치        | 일부만 일치하는 경우              |
| unverifiable  | 코드만으로 확인 불가      | convention 등 구조적 검증 불가    |
| vague         | 모호한 지시             | vague 타입 claim에만 사용         |
| generic       | 범용 조언              | generic 타입 claim에만 사용       |

"unverified", "not_applicable", "unknown" 등 위 6개에 없는 status는 절대 사용하지 않는다.
```

---

### 4. 타입-상태 불일치 (iter 3)

**시나리오**: `minimal-valid`

| claim | 타입 | 기대 status | iter 3 실제 | iter 4 | 개선 |
|-------|------|------------|------------|--------|------|
| "Use 2-space indentation" | convention | verified/unverifiable | generic ❌ | unverifiable ✅ | ✅ |

**Before**: 타입과 status 간 일관성 규칙이 없어, convention 타입 claim에 generic status를 부여하는 논리적 모순 발생.

**After**:

```
| Claim Type                            | 허용 Status                          |
|---------------------------------------|-------------------------------------|
| command, path, framework, convention… | verified, stale, partial, unverifiable |
| vague                                 | vague (고정)                          |
| generic                               | generic (고정)                        |

위반 금지: convention 타입 claim에 "generic" status를 부여하는 것은 타입-상태 불일치이다.
```

---

## 수정된 파일 요약

| 파일 | 변경 내용 | 반복 |
|------|----------|------|
| `references/claim-taxonomy.md` | vague/generic 4단계 판별 기준 추가 | iter 1, 3 |
| `references/claim-taxonomy.md` | 타입-상태 일관성 규칙 테이블 추가 | iter 3 |
| `agents/native_evaluator.md` | 괄호 안 이름 분리 규칙 추가 | iter 1 |
| `agents/native_evaluator.md` | 허용 status 6개 테이블 + 금지 목록 | iter 2 |

---

## 교훈

1. **단순 우선순위 규칙은 위험**: "의심스러우면 generic 우선"은 과교정을 유발 → 다단계 결정 트리가 더 안정적
2. **열거형은 명시적 제약 필요**: status 값을 괄호 나열만으로는 불충분 → 테이블 + 금지 목록 필요
3. **타입과 상태는 독립이 아님**: 타입이 상태의 허용 범위를 결정한다는 제약이 없으면 논리적 모순 발생
4. **회귀 테스트 필수**: iter 2→3에서 75%로 회귀 발생 — 한 실패를 고치면서 다른 시나리오를 깨뜨릴 수 있음

---

## GitHub 실전 평가 결과

Golden set 100% 달성 후, 개선된 프롬프트로 실제 GitHub 오픈소스 레포 10개의 CLAUDE.md를 평가했습니다.

### 평가 대상 및 결과

| # | Repo | 생태계 | Lines | Overall | Grade |
|---|------|--------|-------|---------|-------|
| 1 | caoccao/swc4j | Rust/Java (JNI) | 183 | 94.0 | **A** |
| 2 | nanasess/setup-chromedriver | TypeScript/Actions | 50 | 88.0 | **B+** |
| 3 | spring-projects/spring-ai-examples | Java/Spring | 286 | 82.5 | **B** |
| 4 | modelcontextprotocol/python-sdk | Python | 161 | 82.4 | **B** |
| 5 | flawstick/lts-csp | Next.js/TypeScript | 173 | 76.5 | **B** |
| 6 | p-wegner/coding-aider | Kotlin/IntelliJ | 193 | 76.5 | **B** |
| 7 | snowplow/snowplow-dotnet-tracker | C#/.NET | 389 | 72.0 | **C** |
| 8 | hughjonesd/huxtable | R | 115 | 70.1 | **C** |
| 9 | rpmuller/pyquante2 | Python | 98 | 67.1 | **C** |
| 10 | open-responses/open-responses | Go/Python/JS hybrid | 308 | 44.3 | **D** |

**평균 점수**: 75.3 (B-)

### 주요 발견

#### 고득점 패턴 (A~B+)

- **swc4j (A, 94.0)**: 모든 검증 가능 claim이 통과. 빌드 명령어, 경로, 아키텍처 설명이 실제 코드와 정확히 일치. vague/generic claim이 거의 없음.
- **setup-chromedriver (B+, 88.0)**: 50줄로 간결하지만 coherence 100%. 모든 claim이 검증됨. 다만 분량이 적어 essential sections 일부 누락.

#### 중간 점수 패턴 (B~C)

- **python-sdk (B, 82.4)**: 전체적으로 정확하나 `line-length = 120`과 `max-line-length = 88` 간 내부 모순 감지. generic claim 4개 존재.
- **coding-aider (B, 76.5)**: IntelliJ 플러그인 아키텍처 설명이 상세하나, 일부 path reference가 불확실.
- **snowplow-dotnet-tracker (C, 72.0)**: 389줄로 과도하게 길며, 검증 불가 claim 비율이 높음.

#### 저득점 패턴 (D)

- **open-responses (D, 44.3)**: 308줄, Go/Python/JS 하이브리드 스택. 9개 claim 중 검증 가능한 것 2개뿐. 대부분의 path/framework reference가 실제 코드와 불일치.

### Cross-Repo 패턴 분석

| 패턴 | 빈도 | 설명 |
|------|------|------|
| path_reference 검증 실패 | 높음 | 경로 참조가 가장 쉽게 stale 되는 claim 유형 |
| 버전 제약 stale 위험 | 중간 | 의존성 버전이 빠르게 변해 명시된 버전과 불일치 |
| generic claim 과다 | 중간 | "Follow best practices" 류 지시가 점수를 희석 |
| 내부 모순 | 낮음 | 같은 문서 내 설정값 충돌 (python-sdk의 line-length) |

### 등급 분포

```
A  : █          (1개, 10%)
B+ : █          (1개, 10%)
B  : ████       (4개, 40%)
C  : ███        (3개, 30%)
D  : █          (1개, 10%)
```

### 결론

개선된 프롬프트가 다양한 생태계(Python, Java, .NET, R, TypeScript, Rust/Java, Go/Python/JS)에서 일관되게 동작함을 확인. Golden set 내부 시나리오뿐 아니라 실제 오픈소스 CLAUDE.md 파일에서도 의미 있는 평가를 수행할 수 있음.
