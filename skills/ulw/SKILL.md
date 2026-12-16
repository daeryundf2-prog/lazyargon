---
name: ulw
description: "Unified autonomous execution workflow for Antigravity (/ulw, ultrawork, ulw-plan, mass-ulw, ulw-loop). Locks scope in 3 lines (목표/완료 조건/범위) persisted to .lazyargon/ulw-scope.md, declares a quota budget, routes 1-2 file tasks directly or 3+ independent tasks via tiered parallel subagents, enforces chunked writes and post-compaction re-reads, and requires empirical verification before completion."
---

# ULW — Unified Autonomous Execution (`/ulw`)

단일 진입점(`/ulw`, `ulw`, `ultrawork`, `ulw-plan`, `mass-ulw`, `ulw-loop`)으로 계획·병렬 구현·검증을 끝까지 완수하는 자율 실행 프로토콜이다. 별칭 정의: `ultrawork`는 `/ulw` 동등 별칭, `ulw-plan`은 사전 계획 승인 후 실행, `mass-ulw`/`ulw-loop`는 완료 조건 충족까지 예산 범위 내에서 다중 웨이브를 반복 실행하는 모드다. 지속 상태 파일은 **`.lazyargon/ulw-scope.md`**(범위 잠금 복구용)와 **`.lazyargon/pins.md`**(검증된 식별자·수치 고정용) **2종**만 쓴다. 형식적 역할극 없이 범위 잠금과 실제 실행 증거(`verified`)로만 동작한다.

`rules/AGENTS.md`의 `<argon_runtime_constraints>`가 이 스킬의 전제다: ≤200줄 원샷 쓰기(초과 시 100줄 청크 분할), 컴팩션 후 재열람, 쓴 뒤 재열람, 완전성 명시, 짧은 출력, 쿼터 예산.

---

## Step 1. 3줄 범위 잠금 + 예산 (Scope Lock)

**[작업 분류]** 범위 잠금 작성 전에, `node scripts/classify-task.mjs "<작업 설명>"` 을 실행하고 JSON 출력에 따라 모델과 모드를 정한다(`references/model-routing.json`의 `task_kinds` → `roles` 연결; 모델 이름은 그 파일에만 있다):

- `action`: **지금 당장 취할 수 있는 경로**만 나타낸다. 값은 `size`와 모델에 따라 결정된다. `"proceed in session"` = Tier 0 단독 실행(`size: single`; 서브에이전트 기동 비용 14~18K 토큰 불필요). `"delegate via invoke_subagent Model: \"pro\""` = `size: subagents`일 때만 Argon 서브에이전트 위임(세션 내 검증된 유일 경로; 레인당 1 워커). `"proceed in session model + notice"` = 이상적 모델(Hydrogen·Carbon)이 현재 세션과 다르지만 검증된 중첩 경로가 없으므로 현재 세션 모델로 진행. sensitive 작업에는 뒤에 `", apply v2 flag/fail rule"` 이 붙는다.
- `verified_path`: `"invoke_subagent Model: \"pro\""` 만 세션 내 검증된 경로다. 그 외는 `"unverified-nested"`(agy CLI는 터미널에서만 확인됨; `/ulw` 세션 내 `run_command` 경유 중첩 호출은 미검증).
- `session_notice`: `null`이 아니면 한 줄 출력 후 현재 세션 모델로 계속 진행한다. `/ulw`는 세션 도중 모델을 바꿀 수 없다.
- `prompt: "v2"`: sensitive 작업에만 설정된다. **v2 flag/fail 규칙**(`references/sensitive-check-v2.md`, 판정 전에 반드시 읽는다)을 적용해야 한다(`roles.pii_inject_docfmt` 의 `"prompt": "v2 flag/fail rule required"` 참조). 이 필드가 `"v2"`이면 판정 프롬프트를 v2로 교체하지 않고는 진행하지 않는다.
- `rules`: 이 작업에 걸린 모든 종류의 규칙과 공통 규칙이다. 범위 잠금에 그대로 옮겨 적고, 끝내기 전에 하나씩 지켰는지 확인한다. 키워드는 다른 말로 표현된 작업을 놓칠 수 있으므로, 작업이 포렌식 판정(위변조·편집·원본 여부·삭제 흔적·감정 결론), 숫자 집계(건수·개수·합계·해시·기간), 미디어 판독(OCR·STT·자막·녹취), 반복 변환(형식 변환·이름 일괄 변경)에 해당하는데 그 규칙이 `rules`에 없으면 `model-routing.json`의 `roles.forensic_verdict` / `script_first` / `tool_first` / `mechanical` 의 `rule`을 추가한다.
- `size: "subagents"`: Tier 1 이상 병렬 경로를 우선 고려한다.

모든 `/ulw` 작업은 먼저 대상 저장소의 규약 문서와 호출처를 읽기 전용 도구(`read_file`·`rg`)로 빠르게 확인한 직후 **첫 쓰기 호출로 `.lazyargon/ulw-scope.md`에 아래 범위 잠금을 작성**하고 짧게 선언한다(긴 본문 텍스트와 파일 쓰기 툴콜을 한 턴에 섞어 출력하면 JSON 닫기 괄호 `}}}}` 스트리밍 루프가 발생할 수 있으므로 툴 호출 시에는 부연 설명을 생략하고 바로 도구를 호출한다):

```text
목표: <한 문장>
완료 조건: <직접 실행할 검증 명령과 기대 결과>
범위: <수정할 파일·디렉토리 전수 / 손대지 않을 경로>
예산: <N 레인 / M 웨이브 / 세션 한도 추정 %>   ← 기본 4 레인 / 2 웨이브
시간 예산: <분>                                  ← 기본 메인 60분, 워커당 20분
```

- **저장소 규약 및 완전성 선탐색**: `ulw-scope.md` 작성 전에 대상 저장소의 `AGENTS.md`·`CLAUDE.md`·`GEMINI.md`, 기여 문서, 린트·CI 설정, 작업과 맞는 `skills/`를 `read_file`로 읽고 `rg`로 호출처·사용처 전수를 세어 범위에 파일 목록 전수를 적는다(범위 잠금 아래에 `규약: <읽은 파일 목록>` 한 줄 기록).

- **식별자 고정 (`Workspace Fact` vs `Domain Procedure` 이원화)**: 해시·ID·파일 경로·버전·측정값·테이블 조인 키 매핑처럼 현재 워크스페이스에서 검증된 사실(`Workspace Fact`)은 확인한 즉시 `.lazyargon/pins.md`에 `- [fact] <이름>: <값> (출처 명령 또는 파일:라인)`으로 적는다. 실제 컨텍스트 상한은 UI 표시와 무관하게 256K이고 240~280K에서 컴팩션되며 요약(`<CONTEXT_SUMMARY>`) 뒤 인접 행의 ID(`hit_id`·`source_id`)·분류명(`artifact_name`)·스케일·SHA를 서로 뒤섞어 날조한 사례가 있다(antigravity-cli #1245, 로컬 세션 6b6b9fad). 따라서 `<CONTEXT_SUMMARY>`는 절대 1차 근거로 신뢰하지 않고 컴팩션 뒤에는 반드시 `.lazyargon/pins.md`·원본 DB(`query_evidence_db.py --verify-hits/--verify-report`)·원시 실행 로그(`steps/*/output.txt`)에서 재검증한 값만 인용한다. `SessionStart`가 이 파일의 **최신 20줄**을 다시 주입한다. 다른 과제·사건으로 넘어갈 때 이전 워크스페이스의 `[fact]`는 가설로만 취급해 재검증한다. 도메인 전반에서 재사용할 절차(`Domain Procedure`)는 `cue`(발동 조건) / `lesson`(행동 지침) / `evidence`(근거 궤적) 3요소로 스킬·스크립트에 분리 기록한다(`google-research/harness2`).
- **재개 규칙**: 턴 시작 시 `.lazyargon/ulw-scope.md`가 있으면 먼저 읽는다. 트랜스크립트에 "Resuming from a compaction"이 보이거나 범위 잠금을 그대로 인용할 수 없으면 이 파일이 유일한 진실이다. 작업이 끝나면 파일 맨 끝에 `상태: 완료 <검증 명령>` 한 줄을 추가한다(삭제하지 않는다).
- **모호성 게이트**: 요구사항에 치명적 충돌이나 방향 결정을 요하는 모호함이 있을 때만 `ask_question`으로 딱 1회 질문한다. 코드베이스 탐색으로 답을 찾을 수 있는 사실 관계는 질문하지 않고 직접 확인한다.
- **실수 시나리오 (판단이 필요한 작업만)**: 결과가 정해진 절차가 아니라 판단에 달린 작업이면 범위 잠금 아래에 `실수 시나리오: <틀리기 쉬운 단계> → <틀린 결과> / <그렇게 판단하기 쉬운 이유>` 한 줄을 쓰고 그 함정을 피해 진행한다. 절차 작업에는 생략하며 답변에 반복하지 않는다.
- **계획 승인 게이트 (`ulw-plan` / 대규모 설계 요청 시)**: 사용자가 명시적으로 계획 검토를 요청했거나 비가역적 아키텍처 변경(DB 마이그레이션, 공용 API 파괴 등)인 경우 수정할 파일 목록과 검증 명령을 간결히 제시해 승인받은 뒤 즉시 실행한다. 이때 세션 사고 수준을 HIGH로 올려 달라고 한 번 요청한다(서브에이전트에서는 설정 불가).

---

## Step 2. 실행 라우팅 (Direct vs. Budgeted Fan-Out)

작업 규모와 파일 결합도에 따라 가장 가벼운 경로를 즉시 선택한다:

| 작업 형태 | 실행 경로 | 모델 및 규칙 |
|---|---|---|
| **Tier 0 — 단일~2개 파일 / 순차·직렬 락 작업** | 메인 에이전트 직접 수행 (`subagent = 0`, `≤200줄` 원샷 편집 + 즉시 검증) | 서브에이전트 기동 고정비(`14K~18.4K` 토큰) 금지 |
| **Tier 1 — 3~8개 배타 파일 / 샤드 조사** | 레인별 평면 `invoke_subagent` 병렬 호출 (워커당 1호출, 레인 수 ≤ 예산) | 전 레인 `Model: "inherit"` 일원화(세션 모델 배치는 `references/model-routing.json`); 구현 워커는 **편집·재열람만 수행(`Edit-Only`)** 후 부모가 **1회 배치 검증** |
| **Tier 2 — 고위험 변경(정산·보안·인증·스키마·WCAG·법원 제출)** | 1차 구현·로컬 테스트 후 `references/dual-verify.md` Pass 3 수행 | `swarm` 핀 고정 `claude-opus-5-5-medium` 읽기 전용 감사관 1기 호출 후 `kill` 회수 |
| **Tier 3 — 6개+ 모듈 신규 구축 / 특수 예외** | 대형 다회차 핑퐁은 `swarm` 하이브리드 메시(`Argon` 범용/`Carbon` 리버싱 `share` 저자 + `Opus 5.5` 검증관) | `browser` 포함 전 레인 `inherit` 일원화(`flash` 폐기, 0% 쿼터 고갈 비상시만 `Model: "flash_lite"`) |

### 기본 오케스트레이션 (역할·모드 표는 `references/model-routing.json`)

- 작업을 시작할 때 `references/model-routing.json`을 읽고, 역할(계획·검토·구현·긴 실행 등)과 모드(단독·서브에이전트·swarm·boost)를 그 표대로 고른다. 표는 매일 고칠 수 있는 설정이므로 이 문서에 모델 이름을 적지 않는다. 선택 규칙: 통과율이 먼저, 같은 통과율이면 토큰·쿼터가 적은 쪽, 그다음 시간.
- 세션 모델은 사용자가 고른 그대로 둔다(`/ulw`는 세션 도중에 모델을 바꾸지 못한다). 표의 시간 예산(`timeout_sec`)을 넘기면 추론을 멈추고 표의 `fallback` 등급 워커에게 넘긴다.
- 워커 `Model`은 `pro` / `flash` / `inherit` / `flash_lite`만 쓴다(명시 모델 ID는 미검증). `teamwork`는 여러 날 걸리는 작업이면 제안만 하고 조용히 시작하지 않는다. 근거: `docs/model-routing.md`.

### 병렬 서브에이전트 프롬프트 규약 (평면 스키마 엄수 — `Subagents` 배열 래퍼 금지)

> **경고 (`}}}}` 디코더 루프 방지)**: Antigravity의 `invoke_subagent` 스키마는 최상위 `{ TypeName, Role, Prompt, Model, Workspace }` 평면(flat) 객체다. 구버전 `Subagents: [...]` 중첩 배열이나 존재하지 않는 `toolAction` / `toolSummary` 키를 넣으면 JSON 스키마 제약 디코더가 닫는 괄호(`}}}}...`) 무한 루프에 빠진다. 또한 텍스트 출력 직후 같은 턴에서 거대한 툴콜을 동시에 생성하지 말고, 툴 호출 턴에는 본문 텍스트를 최소화(1~2문장 이내 또는 생략)하고 곧바로 도구를 호출한다.

병렬 워커를 띄울 때는 파일 소유권이 겹치지 않도록 분할(`references/swarm-sync.md`)한 뒤 한 턴에 워커별로 `invoke_subagent`를 각각 호출하고, 다중 파일 구현 웨이브에서는 워커의 `run_command`를 생략해 부모가 전원 복귀 직후 `npm test`·`pytest`·`lsp_diagnostics.mjs`·`verify_report.py`를 단 1회 일괄 실행한다:

```javascript
invoke_subagent({
  TypeName: "self",
  Role: "Module A Implementation",
  Model: "inherit",
  Prompt: [
    "목표: <구체적 목표>",
    "완료 조건: <담당 파일 편집·재열람 완료 기준 (통합 테스트·검산은 부모가 배치 실행)>",
    "범위: <담당 파일 전수 — 외부 파일 수정 금지, 동일 기능 중복 구현 금지>",
    "종료 조건: 같은 도구 호출 3회 반복 / 도구 호출 40회 초과 / 진척 없는 턴 2회 / 시간 예산 초과 → 즉시 UNKNOWN 반환",
    "시간 예산: 20분",
    "근거 순서: 로컬 파일·로그·테스트 출력 → 저장소 문서 → 웹(검색 ≤8회). 로컬에서 답이 나오면 웹을 열지 않는다",
    "도구 규칙: 구현 웨이브 워커는 담당 파일 편집·재열람만 수행하고 run_command는 호출하지 않는다(실행이 필수인 탐색·디버깅 워커만 한 턴에 단독 호출, #1249)",
    "반환 형식: ≤40줄 — 결과·변경 요약·재열람 확인·미해결 항목만. 계획 재진술 금지",
    "쓰기 규칙: ≤200줄(<18KB)은 원샷 작성 후 최종 1회 재열람하고 200줄 초과 시에만 100줄 이하 청크로 분할 작성"
  ].join("\n")
})
```

- 서브에이전트 호출 후에는 폴링 루프를 돌지 않고 즉시 독립 작업을 수행하거나 턴을 종료해 Reactive Wakeup을 기다린다.
- `UNKNOWN`이나 실패로 돌아온 레인은 같은 프롬프트로 1회만 재시도한다. 두 번째도 실패하면 `미해결`로 기록하고 합성에서 제외한다. 루프에 빠진 레인을 기다리느라 런을 열어 두지 않는다.
- 워커 보고서가 40줄을 넘으면 요약하지 말고 처음 40줄만 메인 합성 컨텍스트에 남긴다. 긴 보고는 계약 위반이며 다음 웨이브 프롬프트에 "반환 형식" 줄을 다시 강조한다.

### 단계 인계 (산출물 경로로 넘긴다)

> 출처: [alpoxdev/hypercore](https://github.com/alpoxdev/hypercore) `skills/hyper/rules/stage-handoff.md`, `workflow-routing.md` (MIT, commit 2d305cbf5db72e337189aa584b363bb9ced2d9bc). `NOTICE` 참고.

- 단계가 둘 이상이면(조사 → 구현 → 검증, 레인 → 합성 등) 범위 잠금 아래에 `워크플로: A -> B -> C` 한 줄로 체인과 단계 선택 근거(요청의 어느 문구 때문인지)를 남긴다. 단계 하나로 끝나는 작업에는 쓰지 않는다.
- 단계 사이에는 채팅 요약이 아니라 **저장된 산출물의 경로**를 넘긴다: 다음 단계 프롬프트에 앞 단계 산출물 경로와 그 결론 최대 3줄만 적고, 보고서 전문을 붙여넣지 않는다.
- 다음 단계를 시작하기 전에 앞 단계 산출물을 디스크에서 **읽어** 확인한다. 채팅에서 "만들었다"고 한 파일이 없으면 그 단계는 끝난 것이 아니다.
- 사용자 제약(범위 제한, 건드리지 말 경로, "커밋하지 말고")은 모든 단계 프롬프트에 그대로 전달한다.
- 세션을 넘겨야 하면 `$handoff`로 메모를 쓰고, 이 체인 줄과 산출물 경로는 메모의 `Where`에 둔다.

---

## Step 3. 도메인 스킬 & 전술 레퍼런스 연동

작업 성격에 따라 `lazyargon` 및 `lazyargon-workspace`의 전문 스킬을 결합한다:

- **엄격한 구현 / 250줄 상한**: `programming` (`skills/programming/SKILL.md`)
- **근본 원인 디버깅 / 3가설 반증**: `debugging` (`skills/debugging/SKILL.md`), `references/hypothesis-tree.md`
- **AST 구조 개편 / 슬롭 제거**: `refactor`, `ast-grep`, `remove-ai-slops`
- **UI/UX/AX & 시각 검증**: `frontend`, `visual-qa`, `diagram-design`, `logo-design`
- **고위험 변경 시 심화 검증 레퍼런스 및 v2.0 엔진**:
  - 아키텍처 경계 감사: `references/arch-guard.md`
  - 간헐적 테스트 격리: `references/flaky-guard.md`
  - 보안/동시성/경계 2중 검증 + 교차 가족 판정: `references/dual-verify.md`
  - 전체 레포지토리 토폴로지 조사: `references/repo-survey.md`
  - 문제 재정의(`/office-hours`)·프로덕션 결함/OWASP 감사(`/review`)·브라우저 루프(`/qa`): `references/gstack-gates.md`
  - 변경 파일 기준 역방향 임포트 테스트 선별: `node scripts/codegraph.mjs tests --changed`

---

## Step 4. 실측 검증 게이트 (Evidence-Bound Verification)

완료 선언 전 반드시 Step 1의 **완료 조건** 명령을 실제로 실행하고 출력을 확인한다. **테스트 통과는 완료의 필요조건이지 충분조건이 아니다.**

1. **행동 검증 (`gf-qa-behavioral-verification`)**: 정적 코드 읽기로 통과를 주장하지 않는다. 테스트 스위트(`pytest`, `npm test`, `cargo test`, `go test`)와 엣지/실패 경로를 실제 실행한다. 시각 표면이 있으면 실제 브라우저(375 / 768 / 1280px)를 연다. Argon은 스스로 브라우저를 열지 않는다.
2. **수식·참조 무결성 (`gf-qa-computed-outputs`)**: 금액, 세액, 해시, ID, 링크, 카운트가 포함된 산출물은 계산식을 재검산한다. 모델이 센 글자 수·줄 수는 측정값이 아니다.
3. **산출물 일관성 및 형태 불변성 (`gf-qa-artifact-consistency` & `Deliverable Shape Invariant`)**: 매니페스트(`plugin.json`, `package.json`), 미러 파일, 설정 파일 간 드리프트가 없는지 확인하고 쓴 파일은 전부 다시 열어 본다. 산출물의 구조(시트·열 이름·순서·섹션·JSON 키)는 전적으로 요청에 속한다 — 검토 편의를 핑계로 설명용 열, 중간 유도 과정, 수식 문자열(요청값이 아닌 미계산 식), 미요청 요약 박스·배지를 산출물 안에 삽입하지 않는다(`google-research/harness2`).
4. **채택 심사 및 레버 비용 계층 (`Adoption Screen` & `KEEP_BASE`)**: 공개 테스트를 통과한 변경도 (a) 스테일 데이터·캐시 가정, (b) 비공개 내부 API·구현 세부 의존, (c) 범위 밖 파일 수정, (d) 요청 30줄짜리를 수백 줄로 부풀림 중 하나에 해당하면 기각한다. 에이전트 하네스(규칙·스킬·훅) 자체를 개선할 때는 실행 궤적(trajectory) 근거가 없으면 수정하지 않고 `KEEP_BASE`를 유지하고 수정이 필요할 때는 Always-on 텍스트 대신 **`SKILL`(온디맨드 절차) → `SCRIPT`(결정론적 연산) → `SUBAGENT`(큰 입력·작은 답 조사) → `HOOK`(툴 루프 내부 강제 검증) → `ALWAYS-ON TEXT`(최후 수단, 추가 시 기존 문장 절삭)** 순서를 따른다.
5. **임시 아티팩트 정리 (Scrub)**: 검증용 스크린샷(`verify_*.png`, `page_*.png`), 일회성 보조 스크립트, Headless 브라우저 임시 프로필(`os.tmpdir()` 하위 `edge_prof*` 등), `__pycache__`가 작업 폴더에 남지 않도록 완료 전 정리한다.
6. **3단계 증거 보고**: 최종 보고에는 실행한 명령어와 관찰된 출력(`PASS` 수, `git status`/`git diff --stat`)을 명시한다. 보고는 20줄 이내.
