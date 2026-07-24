# agy-review

> Part of [**claude-skills**](https://github.com/wjb127/claude-skills) — install everything with `/plugin marketplace add wjb127/claude-skills`

**Claude Code skill that gets your git diff reviewed by Gemini 3.1 Pro — independent second-opinion code review.**

**git diff를 Gemini 3.1 Pro에게 독립 검수 요청하는 Claude Code 스킬 — 세컨드 오피니언 코드 리뷰.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude_Code-skill-blueviolet)](https://docs.anthropic.com/en/docs/claude-code)
[![Gemini](https://img.shields.io/badge/model-Gemini_3.1_Pro-4285F4)](https://antigravity.dev)

---

## Why agy-review? / 왜 agy-review인가?

Claude wrote the code. Should Claude also review the code?

Independent review by a different model catches bugs, security issues, and style problems that the original author (whether human or AI) tends to miss.

**agy-review** pipes your git diff to Google's Gemini 3.1 Pro through Antigravity CLI, gets a structured code review, and prints the verdict — without leaving Claude Code, without an API key.

Claude가 작성한 코드를 Claude가 검수해도 될까요?

다른 모델의 독립 검수는 원작성자(사람이든 AI든)가 놓치기 쉬운 버그, 보안 이슈, 스타일 문제를 잡아냅니다.

**agy-review**는 git diff를 Antigravity CLI를 통해 Google Gemini 3.1 Pro에게 보내고, 구조화된 코드 리뷰를 받아 출력합니다. Claude Code를 떠나지 않고, API 키 없이.

```
/agy-review
```

That's it. One command, full diff review. / 이게 끝입니다. 명령어 하나로 전체 diff 리뷰.

---

## What you get / 무엇을 받는가

Gemini 3.1 Pro reviews your diff for:

Gemini 3.1 Pro가 다음 항목을 검수합니다:

1. **Bugs and logic errors** / 버그 및 로직 오류
2. **Security vulnerabilities** (XSS, injection, auth) / 보안 취약점 (XSS, 인젝션, 인증)
3. **Performance issues** / 성능 이슈
4. **TypeScript type safety** / 타입 안전성
5. **React/Next.js best practices** / React/Next.js 베스트 프랙티스
6. **Code style and maintainability** / 코드 스타일 및 유지보수성

Output includes specific file names, line numbers, and concrete suggestions. Reviews are returned in Korean by default (configurable).

출력에 구체적인 파일명, 라인 번호, 제안이 포함됩니다. 기본적으로 한국어로 반환 (설정 가능).

---

## Sample Output / 샘플 출력

```
═══════════════════════════════════════════════
GEMINI 3.1 PRO 검수 결과
═══════════════════════════════════════════════

전반적으로 잘 작성된 코드입니다. 다만 몇 가지 짚어야 할 점이 있습니다.

## 🔴 Critical Issues / 심각한 이슈

### 1. SQL Injection 가능성 (api/users/route.ts:42)

```ts
const query = `SELECT * FROM users WHERE id = ${userId}`;
```

→ Parameterized query로 변경 필요. Supabase 클라이언트를 사용한다면:
```ts
const { data } = await supabase
  .from('users')
  .select('*')
  .eq('id', userId);
```

### 2. 환경변수 노출 (lib/config.ts:8)

`NEXT_PUBLIC_` prefix가 붙은 환경변수에 API 시크릿이 들어있습니다.
클라이언트 번들에 포함되어 누구나 볼 수 있습니다.

## 🟡 Performance / 성능

### 3. N+1 쿼리 (app/dashboard/page.tsx:67)

`users.map()` 안에서 각 유저별로 별도 fetch 호출 중. Promise.all 또는
single JOIN 쿼리로 통합 권장.

## 🟢 Style & Maintainability / 스타일

### 4. Magic number (components/Pagination.tsx:23)

`const ITEMS_PER_PAGE = 20`처럼 상수로 추출 권장.

### 5. Type assertion 남용 (utils/parse.ts:14)

`as any` 4곳 발견. unknown + 타입 가드 사용 권장.

═══════════════════════════════════════════════

CLAUDE 의견 추가:
- Gemini 지적한 SQL Injection은 정확함. 즉시 수정 필요.
- N+1 쿼리는 데이터 규모에 따라 우선순위 결정. 100건 이하면 무시 가능.
- Magic number는 동의하지만 개인 취향 영역.
```

---

## Prerequisites / 사전 준비

| Requirement | Command | Note |
|-------------|---------|------|
| **Claude Code** | [Install guide](https://docs.anthropic.com/en/docs/claude-code) | The host environment / 호스트 환경 |
| **Antigravity CLI** | [antigravity.dev](https://antigravity.dev) | Review engine / 리뷰 엔진 |
| **Google Login** | `agy` (interactive) | One-time OAuth via Google / Google로 최초 1회 OAuth |
| **Gemini Subscription** | Gemini Pro/Advanced | For Gemini 3.1 Pro access / Gemini 3.1 Pro 접근용 |
| **Git repository** | — | The skill reviews `git diff` output |

### Install agy CLI / agy CLI 설치

Download from the official Antigravity website. The binary is typically placed at `~/.local/bin/agy`.

공식 Antigravity 웹사이트에서 다운로드합니다. 바이너리는 일반적으로 `~/.local/bin/agy`에 위치합니다.

```bash
# Verify installation / 설치 확인
~/.local/bin/agy --help | head -3

# First-time login (opens browser) / 최초 로그인 (브라우저 열림)
~/.local/bin/agy
```

### Configure model / 모델 설정

Open `~/.gemini/antigravity-cli/settings.json` and ensure the model is set to the highest tier available:

`~/.gemini/antigravity-cli/settings.json`을 열고 가장 높은 등급의 모델로 설정:

```json
{
  "model": "Gemini 3.1 Pro (High)"
}
```

---

## Installation / 설치

### Option A: Global skill (all projects) / 전역 스킬 (모든 프로젝트)

```bash
git clone https://github.com/wjb127/agy-review.git ~/.claude/skills/agy-review
```

### Option B: Project-local skill / 프로젝트 로컬 스킬

```bash
git clone https://github.com/wjb127/agy-review.git .claude/skills/agy-review
```

After installation, the `/agy-review` command is immediately available in Claude Code.

설치 후 Claude Code에서 `/agy-review` 명령어를 바로 사용할 수 있습니다.

---

## Usage / 사용법

### Basic / 기본

Reviews uncommitted changes against the auto-detected base branch.

자동 감지된 base 브랜치 기준으로 미커밋 변경사항을 검수합니다.

```bash
/agy-review
```

### Specify base branch / base 브랜치 지정

```bash
/agy-review --base main
/agy-review --base develop
```

### Custom focus / 커스텀 포커스

Add natural-language instructions to focus the review:

자연어로 검수 포커스를 추가할 수 있습니다:

```bash
/agy-review 보안 집중해서 봐줘
/agy-review focus on performance and N+1 queries
/agy-review check Korean i18n strings only
/agy-review --base develop SQL injection 가능성 위주로
```

### Options / 옵션

| Flag | Values | Default | Description |
|------|--------|---------|-------------|
| `--base` | branch name | auto-detect (`origin/HEAD`) | Base branch for diff / diff 기준 브랜치 |
| `<text>` | any | (none) | Custom review focus / 커스텀 검수 지시 |

---

## How It Works / 동작 원리

```
┌──────────────────────────────────────────────────────────┐
│  Claude Code                                             │
│  ┌────────────────────────────────────────────────────┐  │
│  │  /agy-review [--base <branch>] [focus...]          │  │
│  │       │                                            │  │
│  │       ▼                                            │  │
│  │  Detect base branch                                │  │
│  │  (--base flag, or origin/HEAD)                     │  │
│  │       │                                            │  │
│  │       ▼                                            │  │
│  │  git diff origin/<base>                            │  │
│  │  (truncate to 8000 lines if huge)                  │  │
│  │       │                                            │  │
│  │       ▼                                            │  │
│  │  echo "$DIFF" | ~/.local/bin/agy --print ──┐       │  │
│  │       │                                    │       │  │
│  └───────┼────────────────────────────────────┼───────┘  │
│          │                                    │           │
│          ▼                                    ▼           │
│  ┌──────────────┐   ┌──────────────────────────────┐    │
│  │  OAuth Auth   │   │  Gemini 3.1 Pro              │    │
│  │  (Google)     │──▶│  System: "Senior reviewer"   │    │
│  │               │   │  Focus: 6 categories         │    │
│  └──────────────┘   │  + user custom instructions  │    │
│                      │  Language: Korean            │    │
│                      └──────────────┬───────────────┘    │
│                                     │                    │
│                                     ▼                    │
│                          ┌──────────────────┐            │
│                          │  Print verdict   │            │
│                          │  + Claude opinion│            │
│                          └──────────────────┘            │
└──────────────────────────────────────────────────────────┘
```

---

## Why Gemini for review? / 왜 리뷰를 Gemini로?

Different models have different blind spots. Using a separate model for review catches issues the original author missed.

다른 모델은 다른 사각지대를 가집니다. 별도 모델로 리뷰하면 원작성자가 놓친 문제를 잡아냅니다.

| Reviewer | Strengths | Blind Spots |
|----------|-----------|-------------|
| **Claude (original)** | Patterns it generated | Same patterns — won't question own choices |
| **Gemini 3.1 Pro** | Different training, different priors | May suggest patterns Claude rejected |
| **GPT/Codex** | Yet another perspective | Different style preferences |

**Best workflow** / **추천 워크플로우**:
1. Claude writes code → `/agy-review` → Gemini gives second opinion
2. For critical changes, also run `/codex-review` for a third opinion
3. Claude integrates feedback and finalizes

1. Claude로 코드 작성 → `/agy-review` → Gemini 세컨드 오피니언
2. 중요 변경에는 `/codex-review`도 돌려 서드 오피니언까지
3. Claude가 피드백 통합 후 마무리

---

## Diff Size Handling / 큰 diff 처리

For diffs exceeding 8000 lines, the skill automatically reduces context:

8000줄을 초과하는 diff는 자동으로 컨텍스트를 축소합니다:

```
1. Full diff (≤8000 lines)
   → Send everything

2. Large diff (>8000 lines)
   → Send: stat summary + code files only (*.ts/*.tsx/*.js/*.css/*.py)
   → Truncate at 8000 lines
   → Suggest narrowing scope with --base
```

If the diff is consistently too large, run multiple targeted reviews:

diff가 지속적으로 너무 크면 범위를 좁혀 여러 번 실행:

```bash
/agy-review --base HEAD~5     # last 5 commits
/agy-review --base feature/x  # only changes since feature branch
```

---

## Troubleshooting / 문제 해결

| Issue | Solution |
|-------|----------|
| `NOT_FOUND` | Install agy from [antigravity.dev](https://antigravity.dev) |
| Auth expired | Re-login: run `agy` interactively |
| Timeout (>5min) | Narrow scope with `--base`, or commit smaller batches |
| Empty response | Check stderr — usually a transient API issue, retry |
| No changes detected | Check `git status` — skill only reviews actual diffs |
| Wrong base branch | Use `--base <branch>` explicitly |
| IDE binary conflict | Skill always uses `~/.local/bin/agy` (full path) |

---

## Comparison: agy-review vs codex-review / 비교

Two skills, two models, two opinions. Use them in tandem for critical reviews:

두 스킬, 두 모델, 두 의견. 중요한 리뷰에는 함께 사용하세요:

| Feature | agy-review | codex-review |
|---------|-----------|-------------|
| **Model** | Gemini 3.1 Pro | OpenAI Codex (GPT) |
| **Auth** | Google OAuth | OpenAI OAuth |
| **CLI** | Antigravity (`agy`) | Codex (`codex`) |
| **Subscription** | Gemini Pro/Advanced | ChatGPT Plus/Team |
| **Strength** | Long context, security, style | Type safety, refactoring suggestions |
| **Diff limit** | 8000 lines | 8000 lines |
| **Custom focus** | ✅ | ✅ |

---

## Security / 보안

- **No API keys stored or transmitted** — OAuth only
- **No telemetry** — no analytics, no error reporting, no tracking
- **Diff content sent to Google's Gemini service** — same trust boundary as your Gemini subscription
- **No persistent storage** — review output is printed inline, not saved anywhere by this skill

API 키 저장/전송 없음. 텔레메트리 없음. diff 내용은 Google Gemini 서비스로 전송됩니다 (Gemini 구독과 동일한 신뢰 경계). 영구 저장 없음 — 리뷰 출력은 인라인 표시만.

> ⚠️ **Do not use on sensitive proprietary codebases without verifying your Gemini subscription's data handling policy.**
>
> ⚠️ **민감한 비공개 코드베이스에는 Gemini 구독의 데이터 처리 정책 확인 후 사용하세요.**

---

## Project Structure / 프로젝트 구조

```
agy-review/
├── SKILL.md          # Claude Code skill definition / 스킬 정의
├── README.md         # Documentation / 문서
├── LICENSE           # MIT License
├── .gitignore
└── examples/         # Sample review outputs / 샘플 리뷰 출력
    └── sample-review.md
```

---

## Related / 관련

- [agy-image](https://github.com/wjb127/agy-image) — Gemini image generation via the same Antigravity CLI
- [codex-image](https://github.com/wjb127/codex-image) — Image generation via Codex (gpt-image-2)
- [Antigravity CLI](https://antigravity.dev) — Google's official Gemini CLI
- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) — Anthropic's terminal-based AI coding agent

## License / 라이선스

MIT — see [LICENSE](LICENSE)
