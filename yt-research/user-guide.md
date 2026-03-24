# 신규 기능 사용자 가이드

> 적용일: 2026-03-24
> YouTube 리서치 기반 Claude Code 개선사항

---

## 1. 트리거 & 명령어 총정리

### 새 트리거 (대화에서 바로 사용)

| 트리거 | 동작 | 언제 사용 |
|--------|------|----------|
| `코딩 wf enhanced` | 강화 코딩 워크플로우 (의존성 그룹화 + Agent Team 리뷰 + simplify) | 중대규모 기능 구현, 고품질 필요 시 |
| `강화 워크플로우` | 위와 동일 | 짧은 트리거 |
| `계획 wf enhanced` | 강화 계획 워크플로우 (Agent Team 설계 검증 + audit 스타일) | 중요 프로젝트 설계 시 |
| `강화 계획` | 위와 동일 | 짧은 트리거 |

### 기존 트리거 (변경 없음, 하위 호환)

| 트리거 | 동작 |
|--------|------|
| `코딩 wf` / `수정 wf` | 기존 코딩 워크플로우 (변경 없음) |
| `계획 wf` | 기존 계획 워크플로우 (변경 없음) |

### 자동 감지 스킬 (트리거 없이 자연어로 호출)

| 요청 예시 | 감지되는 스킬 |
|----------|-------------|
| "E2E 테스트 만들어줘" | test-pipeline |
| "이 코드 리뷰해줘" | code-review-team |
| "이 설계 교차 검증해줘" | cross-verify |

### 내장 명령어 (이번에 활용 권장 추가)

| 명령어 | 기능 | 권장 시점 |
|--------|------|----------|
| `simplify` | 3개 에이전트가 병렬로 코드 정리 (재사용성/품질/효율성) | 기능 구현 또는 버그 수정 직후 |
| `batch [작업]` | Git Worktree 기반 대규모 일괄 변경 | 10개+ 파일에 동일 패턴 적용 시 |
| `/output-style teaching` | 비개발자용 설명 스타일로 전환 | 비개발 팀원에게 설명할 때 |
| `/output-style audit` | 감사/검증용 스타일로 전환 (근거+신뢰도 표기) | 중요 판단 검증 시 |
| `/output-style default` | 기본 스타일로 복원 | 스타일 전환 후 원래대로 |

---

## 2. 기능별 상세 설명

### 2-1. Agent Team (에이전트 팀)

**무엇**: Claude Code가 팀 리더로서 여러 AI 팀원을 만들어 서로 소통하며 협업하는 기능

**기존 서브에이전트와 차이점**:
- 서브에이전트: 팀장 → 팀원 일방향 지시
- 에이전트 팀: 팀원끼리 직접 대화 + 상호 비판 가능

**활성화**: 이미 적용됨 (`settings.json` → `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAM=1`)

**사용법**:
```
"에이전트 팀으로 이 코드를 리뷰해줘:
 - 팀원 1: 보안 관점
 - 팀원 2: 성능 관점
 - 팀원 3: 품질 관점"
```

**tmux에서 실행하면**: 팀원별 분할창이 자동으로 표시됨
**일반 터미널에서**: 하단에 팀원 목록 표시, 선택해서 확인

**팀 해산**: `"팀 정리해줘"`

---

### 2-2. Stop 훅 — TTS 완료 알림

**무엇**: Claude Code가 응답을 마칠 때마다 "작업이 완료되었습니다" 음성 알림

**자동 동작**: 별도 조작 불필요 — 모든 응답 완료 시 자동 발동

**유용한 상황**:
- 서브에이전트 병렬 실행 중 다른 작업할 때
- 화면에서 눈을 뗀 사이 완료 여부 확인
- Remote Control로 맡기고 대기할 때

**비활성화하려면**: `settings.json`에서 `"Stop"` 블록 삭제

---

### 2-3. test-pipeline 스킬

**무엇**: E2E 테스트를 3단계로 자동 생성하는 파이프라인

**호출**: `"이 프로젝트 E2E 테스트 만들어줘"` (자동 감지)

**파이프라인**:
```
1. 플래너 → 테스트 시나리오 도출 (마크다운 계획서)
2. 의존성 그룹화 → 충돌 없는 시나리오끼리 분류
3. 제너레이터 × N개 병렬 → 그룹별 테스트 코드 생성
4. (실패 시) 힐러 × N개 병렬 → 자동 수정
```

**전제**: Playwright 설치 필요 (`npm install -D @playwright/test`)

---

### 2-4. code-review-team 스킬

**무엇**: 에이전트 팀을 활용해 보안/성능/품질 3관점 동시 코드 리뷰

**호출**: `"이 코드 리뷰해줘"` 또는 `"PR 리뷰해줘"` (자동 감지)

**결과물**: Critical / Warning / Info로 분류된 종합 리뷰 보고서

**자동 수정**: 사용자 승인 시 Critical/Warning 항목 자동 반영

---

### 2-5. cross-verify 스킬

**무엇**: Claude가 tmux를 통해 다른 AI(Codex, Gemini)를 자동 스폰하여 교차 검증

**호출**: `"이 아키텍처 교차 검증해줘"` (자동 감지)

**전제조건**:
- tmux 세션 안에서 실행 중이어야 함
- Codex CLI 또는 Gemini CLI 중 최소 1개 설치

**결과물**: 전원 합의 / 다수 합의 / 이견 존재로 분류된 검증 보고서

---

### 2-6. enhanced-coding-wf 스킬

**무엇**: 기존 코딩 wf에 다음을 추가한 강화 버전
- Planner가 **의존성 그룹화**를 포함 → Coder 병렬 처리 시 충돌 방지
- Guardian 대신 **Agent Team 리뷰** 옵션 (파일 4개+ 시)
- Tester 실패 시 **힐러 에이전트** 자동 수정
- 완료 후 **simplify** 자동 코드 정리

**호출**: `코딩 wf enhanced` 또는 `강화 워크플로우`

**기존 wf와 공존**: `코딩 wf`만 입력하면 기존 버전 실행 (하위 호환)

---

### 2-7. enhanced-planning-wf 스킬

**무엇**: 기존 계획 wf에 다음을 추가한 강화 버전
- Phase 1에서 **Agent Team 설계 검증** (3관점: 기술/반론/비용)
- Phase 3에서 **audit 출력 스타일** 적용 (근거+신뢰도 표기)
- Phase 4에서 **의존성 그룹화 + batch 판정** 포함

**호출**: `계획 wf enhanced` 또는 `강화 계획`

---

### 2-8. Output Style 전환

**teaching 스타일** (비개발자 협업용):
```
/output-style teaching
```
→ 모든 기술 용어에 일상 비유 + 코드 줄마다 한국어 주석

**audit 스타일** (검증/감사용):
```
/output-style audit
```
→ 모든 판단에 근거+신뢰도 + 결론 표 형태 + 반론 포함

**기본으로 복원**:
```
/output-style default
```

---

## 3. 변경된 파일 목록

| 파일 | 변경 유형 | 내용 |
|------|----------|------|
| `~/.claude/settings.json` | 수정 | Agent Team env + Stop TTS 훅 |
| `~/.claude/CLAUDE.md` | 수정 | enhanced wf 트리거 + simplify/batch 권장 |
| `~/.claude/skills/test-pipeline/skill.md` | 신규 | E2E 테스트 파이프라인 |
| `~/.claude/skills/code-review-team/skill.md` | 신규 | 3관점 코드 리뷰 |
| `~/.claude/skills/cross-verify/skill.md` | 신규 | 멀티 모델 교차 검증 |
| `~/.claude/skills/enhanced-coding-wf/skill.md` | 신규 | 강화 코딩 워크플로우 |
| `~/.claude/skills/enhanced-planning-wf/skill.md` | 신규 | 강화 계획 워크플로우 |
| `~/.claude/output-styles/teaching.md` | 신규 | 비개발자용 스타일 |
| `~/.claude/output-styles/audit.md` | 신규 | 검증/감사용 스타일 |

---

## 4. 빠른 시작

### 바로 해볼 수 있는 것

1. **simplify 체험**: 아무 프로젝트에서 `simplify` 입력
2. **팀 리뷰 체험**: `"이 파일 리뷰해줘"` 입력 → code-review-team 스킬 자동 감지 확인
3. **스타일 전환 체험**: `/output-style teaching` → 질문 → `/output-style default`
4. **TTS 확인**: 짧은 요청 후 음성 알림 확인

### 준비가 필요한 것

| 기능 | 필요 조건 |
|------|----------|
| Agent Team 분할창 | tmux 세션에서 claude 실행 |
| cross-verify | tmux + Codex CLI 또는 Gemini CLI 설치 |
| test-pipeline | 프로젝트에 Playwright 설치 |
| batch | Git 저장소 필요 (Worktree 사용) |
