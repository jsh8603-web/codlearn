# Claude Code 개선사항 적용 계획

> 작성일: 2026-03-24
> 대상: 글로벌 설정 (`~/.claude/`) + 프로젝트별 적용 가능 항목

---

## Phase 1: 즉시 적용 (설정 변경만으로 완료, ~5분)

### 1-1. Agent Team 활성화

**무엇을 하나**: `settings.json`에 환경변수 1줄 추가

**변경 내용**:
```json
// ~/.claude/settings.json → "env" 블록 추가
{
  "env": {
    "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAM": "1"
  }
}
```

**구체적 활용방안**:

| 시나리오 | 프롬프트 예시 | 기대 효과 |
|---------|-------------|----------|
| 코드 리뷰 | "에이전트 팀으로 리뷰해줘: 팀원1=보안, 팀원2=성능, 팀원3=테스트 커버리지" | 3개 관점 동시 검토 → 단일 리뷰 대비 누락 감소 |
| 설계 검증 | "팀원1=기술 아키텍트, 팀원2=Devil's Advocate(반론), 팀원3=UX 전문가 관점으로 이 설계 검토" | 다각적 비판 → 설계 결함 조기 발견 |
| 디버깅 | "팀원 2명 병렬로 띄워서 각각 프론트/백엔드 원인 분석" | 분리된 컨텍스트에서 동시 추적 → 속도 2배 |

**기존 오케스트레이터와의 관계**:
- 기존 `.claude/docs/orchestrator.md`의 Swarm 패턴(Hive/Council/Pipeline)은 서브에이전트 기반
- Agent Team은 팀원 간 **직접 소통**이 추가됨 → Council 패턴에 특히 적합
- 공존 가능: 단순 병렬 작업은 서브에이전트, 상호 비판/합의가 필요한 작업은 에이전트 팀

**tmux 연동**:
- tmux 세션 안에서 `claude` 실행 시 → 자동으로 분할창 모드 (팀원별 페인 표시)
- 일반 터미널 → 인프로세스 모드 (하단에 팀원 목록)
- 현재 remote 세션 규칙(`remote-session.md`)에서 tmux 감지 로직 이미 있으므로 호환

---

### 1-2. Stop 훅 — 작업 완료 TTS 알림

**무엇을 하나**: `settings.json`의 hooks에 `Stop` 이벤트 추가

**변경 내용**:
```json
// ~/.claude/settings.json → hooks 블록에 추가
"Stop": [
  {
    "hooks": [
      {
        "type": "command",
        "command": "powershell -Command \"C:\\tools\\nircmd\\nircmdc.exe speak text '작업이 완료되었습니다' 0 100\"",
        "timeout": 10
      }
    ]
  }
]
```

**구체적 활용방안**:

| 상황 | 효과 |
|------|------|
| 서브에이전트 병렬 실행 중 다른 작업 | 완료 시 음성으로 알려줌 → 수동 확인 불필요 |
| Ralph Loop 장시간 돌릴 때 | 끝나면 알림 → 자리 비워도 됨 |
| 밤/이동 중 Remote Control로 작업 맡기고 대기 | 소리로 확인 |

**NirCmd 경로**: 이미 `C:\tools\nircmd\nircmdc.exe` 확인됨 (skill-system-control.md 기준)
**주의**: PowerShell 래퍼 필수 (bash 직접 시 hang — 기존 규칙 준수)

---

### 1-3. ccusage 설치 및 활용

**무엇을 하나**: 토큰 사용량/비용을 시각화하는 CLI 도구 설치

**실행**:
```bash
npx ccusage
```

**구체적 활용방안**:

| 활용 | 방법 |
|------|------|
| 일간 비용 추적 | `npx ccusage` → 일별 입출력 토큰, 달러 비용 표시 |
| 에이전트별 비용 비교 | 서브에이전트 많이 쓴 날 vs 단일 세션 날 비교 → 비용 효율 판단 |
| Ralph Loop 비용 사후 확인 | 밤새 돌린 후 다음 날 비용 검증 |
| 월간 예산 관리 | 주기적으로 확인해 과금 추세 파악 |

---

## Phase 2: Skills 구조 정규화 (~15분)

### 2-1. 현재 상태

```
~/.claude/skills/
  skill-browser-automation.md    ← flat 파일 (skill.md 아님)
  skill-download-tools.md
  skill-gui-automation.md
  skill-system-control.md
```

현재는 flat 파일이지만, 이미 PC 제어 스킬로서 잘 동작하고 있음.
**추가적으로** 코딩 워크플로우용 스킬을 새로 만드는 것이 핵심.

### 2-2. 추가할 코딩 워크플로우 스킬 (3개)

#### 스킬 A: `test-pipeline` — E2E 테스트 자동화

```
~/.claude/skills/test-pipeline/
  skill.md          ← 3단계 파이프라인 (플래너→제너레이터→힐러)
```

**description 핵심**: "사용자가 E2E 테스트, Playwright 테스트, 테스트 자동화를 요청할 때"

**활용방안**:
- `"이 프로젝트의 E2E 테스트 만들어줘"` → 자동으로 이 스킬 로드
- 플래너 → 그룹화 → 제너레이터 병렬 → 힐러 병렬 파이프라인 자동 진행
- 프로젝트마다 별도 설정 없이 글로벌 스킬로 재사용

#### 스킬 B: `code-review-team` — 멀티 관점 코드 리뷰

```
~/.claude/skills/code-review-team/
  skill.md          ← Agent Team으로 3관점 리뷰 자동 구성
```

**description 핵심**: "코드 리뷰, PR 리뷰, 보안/성능/테스트 관점 검토를 요청할 때"

**활용방안**:
- `"이 PR 리뷰해줘"` → 자동으로 보안/성능/테스트 3팀원 에이전트 팀 생성
- 각 팀원이 독립 검토 후 서로 비판 → 최종 종합 보고서

#### 스킬 C: `cross-verify` — tmux 교차 검증

```
~/.claude/skills/cross-verify/
  skill.md          ← Claude가 Codex/Gemini를 tmux 페인으로 스폰해 교차 검증
```

**description 핵심**: "교차 검증, 멀티 모델 검증, 다른 AI와 비교 검토를 요청할 때"

**활용방안**:
- `"이 아키텍처를 교차 검증해줘"` → Claude가 tmux 다른 페인에 Codex/Gemini 자동 생성
- 3개 모델이 독립 분석 → Claude가 결과 종합
- tmux `send-keys` + `capture-pane`으로 자동화

**전제조건**: Codex CLI, Gemini CLI 설치 필요 (미설치 시 스킬이 안내)

### 2-3. 기존 PC 스킬 구조 변경 여부

**결론: 변경하지 않음.**
- 현재 flat 구조로 잘 동작 중
- `.claude/docs/` 상세 문서와 `.claude/rules/pc-tools.md` 인덱스가 이미 on-demand 로드 역할
- 구조 변경 시 기존 `CLAUDE.md`의 포인터 전부 수정 필요 → 비용 대비 효과 낮음

---

## Phase 3: Output Style 프리셋 생성 (~5분)

### 3-1. 커스텀 스타일: `teaching` (비개발자 협업용)

**무엇을 하나**: 코딩을 모르는 사람과 협업할 때 사용하는 응답 스타일

**생성 방법**:
```
/output-style new 모든 기술 용어에 일상 비유를 포함하고, 단계를 작게 쪼개서 설명해줘. 코드 블록에는 각 줄에 한국어 주석을 달아줘.
```

**활용방안**:
- 비개발 팀원에게 코드 설명할 때 스타일 전환
- 문서/가이드 작성 시 활용
- 기본 스타일(Default)과 필요에 따라 전환

### 3-2. 커스텀 스타일: `audit` (감사/검증용)

**생성 방법**:
```
/output-style new 모든 판단에 근거를 명시하고, 확실하지 않은 부분은 반드시 "불확실" 표기. 결론은 항상 표 형태로 정리.
```

**활용방안**:
- self-improvement-loop 감사 시
- cross-audit 패턴 실행 시
- 결론의 신뢰도를 높이고 싶을 때

---

## Phase 4: 워크플로우 문서 갱신 (~10분)

### 4-1. `orchestrator.md` 보강

기존 오케스트레이터 문서에 다음 항목 추가:

| 추가 항목 | 내용 |
|----------|------|
| Agent Team 모드 분기 | Council 패턴 시 서브에이전트 대신 에이전트 팀 사용 조건 |
| tmux 교차 검증 패턴 | 멀티 모델 검증이 필요한 고위험 작업 시 활용 |
| Ralph Loop 연동 | 밤새 자동화 시 Stop 훅 + max-iterations 안전장치 |

### 4-2. `CLAUDE.md` 글로벌 규칙 보강

| 추가 항목 | 내용 |
|----------|------|
| `simplify` 언급 | 기능 구현 후 `simplify` 실행 권장 (이미 내장 스킬) |
| `batch` 언급 | 대규모 일괄 변경 시 `batch` 사용 (Git Worktree 병렬) |
| 비용 모니터링 | 대규모 에이전트 작업 후 `npx ccusage` 확인 권장 |

---

## Phase 5: 검증 (~10분)

### 5-1. Agent Team 동작 확인

```
# tmux 세션에서 Claude Code 실행
tmux new-session -s test
claude

# 팀 구성 테스트
"간단한 함수 하나를 팀으로 리뷰해줘. 팀원1=보안, 팀원2=성능"
→ 분할창 표시 확인
→ 팀원 간 소통 확인
→ "팀 정리해줘" 로 종료 확인
```

### 5-2. Stop 훅 TTS 확인

```
# 간단한 작업 요청 후 완료 시 음성 출력 확인
"현재 시간 알려줘"
→ 응답 후 "작업이 완료되었습니다" TTS 확인
```

### 5-3. Skills 로드 확인

```
# 새로 추가한 스킬이 감지되는지 확인
"E2E 테스트 만들어줘"
→ test-pipeline 스킬 호출 제안 확인
```

---

## 요약 — 전체 타임라인

| Phase | 작업 | 소요 |
|-------|------|------|
| **1** | settings.json 수정 (Agent Team + Stop 훅) + ccusage | ~5분 |
| **2** | 코딩 스킬 3개 생성 (test-pipeline, code-review-team, cross-verify) | ~15분 |
| **3** | Output Style 프리셋 2개 생성 | ~5분 |
| **4** | orchestrator.md, CLAUDE.md 보강 | ~10분 |
| **5** | 동작 검증 | ~10분 |
| **합계** | | **~45분** |

---

## 적용하지 않는 항목 및 사유

| 항목 | 사유 |
|------|------|
| Ralph Loop 플러그인 설치 | 필요 시 `/plugins`에서 바로 설치 가능 → 사전 설치 불필요 |
| Dev Container 구성 | 현재 WSL/Docker 환경 확인 필요 → 별도 세션에서 진행 |
| OpenCode/Oh My OpenCode | Claude Code 중심 워크플로우에 추가 도구 도입은 복잡도만 증가 |
| cmux 설치 | Windows 미지원 (Mac/Linux 전용) |
| AGENTS.md 생성 | Claude Code 미지원 → CLAUDE.md로 충분히 대체 중 |
| 기존 PC 스킬 구조 변경 | 현재 잘 동작 + 변경 비용 대비 효과 낮음 |
