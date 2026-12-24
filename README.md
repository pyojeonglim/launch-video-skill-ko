한국어 · [English](README.en.md)

> **원본 출처 (Original Repository)**: [latent-spaces/brag](https://github.com/latent-spaces/brag) (License: MIT) — 본 저장소는 인기 AI 스킬을 한국어 환경에서 바로 쓰기 쉽게 번역·현지화한 버전입니다.

# 🎬 만든 프로젝트를 15–25초 런치 영상으로 — 음악·모션·공유 문구까지 한 번에 (/brag 한국어판)

## 3초 훅 (빠른 요약)

- **무엇인가요?** 만든 프로젝트(웹사이트·앱 코드)를 읽고 **15–25초짜리 숏폼 런치 영상**을 만들어 주는 에이전트 스킬입니다. 스토리보드 기획, 모션, 음악·효과음, 포스터 프레임, 공유 문구까지 한 번에 뽑아 줍니다. 스킬은 두 가지 — Hyperframes로 렌더하는 `/brag`, 모델이 직접 영상을 만드는 단일 파일 `/brag-slim`.
- **3초 사용법:** 프로젝트 폴더에서 에이전트에게 `let's /brag` 또는 `/brag --tone "2016년 가짜 시리즈 A 런칭"`처럼 말하면 됩니다. 결과는 `brag-output/` 폴더에 `brag.mp4`·`brag.jpg`·`share-copy.txt`로 나옵니다. 가로(1920×1080)·세로(1080×1920)·정사각(1080×1080) 30fps를 지원합니다.
- **3초 설치**

  ```bash
  # 어떤 에이전트에서든 (skills CLI)
  npx skills add pyojeonglim/launch-video-skill-ko --skill brag
  ```

  ```bash
  # Claude Code 플러그인으로 설치
  /plugin marketplace add pyojeonglim/launch-video-skill-ko
  /plugin install brag@brag
  ```

  ```bash
  # Codex CLI
  codex plugin marketplace add pyojeonglim/launch-video-skill-ko
  codex plugin add brag@brag
  ```

- **한국어판 안내:** `README.md`, `skills/brag/SKILL.md`, `skills/brag/slim.md`, `skills/brag-slim/SKILL.md`, 그리고 참고 문서 6개(`references/step-1-inspect.md`, `step-2-plan.md`, `step-3-compose.md`, `step-4-deliver.md`, `tones.md`, `audio.md`)를 한국어로 번역했습니다. 원문은 각각 `README.en.md`, `SKILL.en.md`, `slim.en.md`, `references/*.en.md`에 그대로 보존했습니다. `PRODUCT.md`, `docs/`(런치 사이트), `examples/`(데모 사이트), `scripts/`, 오디오·효과음·음악 자산(`assets/`), 플러그인 매니페스트는 원본 그대로(영문)입니다. 스킬 이름(`/brag`, `/brag-slim`)·명령어·플래그·파일 경로는 원본과 동일하며, 설치 명령의 저장소 주소만 이 저장소(`pyojeonglim/launch-video-skill-ko`)로 바꿨습니다.

---

원래 README (번역):

# /brag

**만들었으면, 자랑하세요.**

> **직접 `/brag`를 돌리지 않고 영상을 받고 싶나요?** 사이트 링크를 [letsbrag.app](https://letsbrag.app)에 붙여 넣으세요.

[![the /brag launch site — you built it, now brag](docs/assets/hero.png)](https://latent-spaces.github.io/brag/)

`/brag`는 만든 프로젝트를 짧고 공유하고 싶은 런치 영상으로 바꿔 주는 에이전트 스킬입니다 — 음악, 모션, 공유 문구까지 포함입니다. 명령어 한 번이면 되고, [Hyperframes](https://hyperframes.heygen.com/)가 렌더를 맡습니다.

[런치 사이트](https://latent-spaces.github.io/brag/)에 도는 루프 영상은 바로 이 저장소에 `/brag`를 돌려 만든 것입니다.

## 직접 돌리기 귀찮다면? letsbrag.app을 쓰세요

[letsbrag.app](https://letsbrag.app)이 대신 `/brag`를 돌려 줍니다. 사이트 링크를 붙여 넣으면 음악·모션·공유 문구가 들어간 20초 런치 영상을 받습니다. 설치도, 구독도 없습니다.

스킬은 계속 무료 오픈소스입니다. 아래에서 설치해 언제든 직접 돌려 보세요.

## 새로운 기능: `/brag-slim`

**`/brag-slim`은 최신 모델에 더 많은 창작 자유를 줍니다.** 모델이 비주얼을 설계하고, 사운드트랙을 작곡하고, 그것들을 편집해 프로젝트의 런치 영상으로 만듭니다.

Hyperframes도, 번들 자산도 없이 같은 창작 규칙을 지킵니다.

에이전트에게 그냥 말하세요: *이거 /brag 해 보자.*

에이전트가 자신의 활성 모델을 GPT‑6.3 Astra, Opus 5.5, Sonnet 5.5, Fable 5.2 또는 그 이후 버전 중 하나로 확인할 수 있으면 `/brag`가 자동으로 `/brag-slim`으로 넘어갑니다. `/brag-slim`을 직접 불러도 됩니다. Hyperframes 워크플로를 쓰려면 `/brag --full`, 내레이션을 넣으려면 `/brag --voice`를 쓰세요.

**`/brag-slim`만 설치하기:**

```bash
npx skills add https://github.com/pyojeonglim/launch-video-skill-ko --skill brag-slim
```

([skills.sh에서 /brag-slim 보기](https://www.skills.sh/latent-spaces/brag/brag-slim))

이미 Claude Code `/brag` 플러그인이 있나요? `/brag-slim`은 0.4.0 버전부터 포함되어 있습니다. `claude plugin update brag`를 실행해 받으세요.

## /brag 설치

**Codex:**

```bash
codex plugin marketplace add pyojeonglim/launch-video-skill-ko
codex plugin add brag@brag
```

나중에 업데이트하려면:

```bash
codex plugin marketplace upgrade brag
codex plugin add brag@brag
```

Codex 플러그인에는 `/brag`뿐 아니라 `/brag-slim`도 들어 있습니다.

**Claude Code:**

```bash
/plugin marketplace add pyojeonglim/launch-video-skill-ko
/plugin install brag@brag
```

그다음 아무 프로젝트에서나 `/brag`를 실행하세요. 플러그인에 `/brag-slim`도 들어 있습니다.

**그 밖의 에이전트** — [`skills`](https://github.com/vercel-labs/skills) CLI로 명령어 하나면 됩니다(Cursor, Codex, Copilot, Gemini CLI, opencode 등):

```bash
npx skills add https://github.com/pyojeonglim/launch-video-skill-ko --skill brag
```

`-g`를 붙이면 모든 프로젝트에서 쓸 수 있게 전역 설치되고, 빼면 현재 프로젝트에만 설치됩니다. ([skills.sh에서 보기](https://www.skills.sh/latent-spaces/brag/brag))

<details>
<summary>설치 도구 없이? 스킬 폴더를 직접 복사하세요.</summary>

```bash
rsync -a --exclude '.DS_Store' skills/brag/ ~/.claude/skills/brag/
rsync -a --exclude '.DS_Store' skills/brag-slim/ ~/.claude/skills/brag-slim/  # 선택: /brag-slim 명령
```

복사한 뒤 Claude Code를 다시 시작하세요.
</details>

### 함께 동작하는 에이전트

이 저장소는 심볼릭 링크로 각 에이전트의 표준 탐색 경로에 스킬을 노출합니다. 추가 설정은 필요 없습니다.

| 에이전트 | 탐색 방법 |
|---|---|
| **Google Antigravity** | 프로젝트 루트의 `.agents/skills/brag/` 또는 전역 `~/.gemini/config/skills/brag/`를 자동 감지 |
| **opencode** | 프로젝트 루트의 `.opencode/skills/brag/`를 자동 감지 |
| **Codex CLI** | `.agents/skills/brag/`를 읽음(저장소 루트까지 거슬러 탐색) |
| **Claude Code** | `.claude/skills/brag/`도 읽음(위의 `.claude-plugin/` 마켓플레이스 설치와 별개) |
| **그 밖의 에이전트** | 커스텀 지시를 `skills/brag/SKILL.md`로 연결 — [`docs/other-agents.md`](docs/other-agents.md) 참고 |

> **Windows 사용자:** Git에서 심볼릭 링크를 쓰려면 `git config core.symlinks true`(또는 `git clone -c core.symlinks=true`)와 Windows 개발자 모드 또는 관리자 권한이 필요합니다. 심볼릭 링크가 동작하지 않으면 `skills/brag/`를 에이전트의 스킬 폴더에 직접 복사하세요.

## 사용법

아무 프로젝트 폴더에서나 에이전트에게 말하세요:

```text
let's /brag
```

톤을 조정하려면:

```text
/brag --tone "2016년 가짜 시리즈 A 런칭"
```

내레이션은 기본으로 꺼져 있습니다. 쓰려면 직접 켜세요:

```text
/brag --voice
```

내레이션을 켜면 Hyperframes를 통해 Kokoro를 사용합니다.

그러면 `brag-output/` 폴더에 기획안, 컴포지션 브리프, 공유 문구, 렌더된 `brag.mp4`가 나옵니다.

## 동작 방식

`/brag`가 스토리를 맡습니다 — 제품 앵글, 톤, 어떤 순간을 보여 줄지. 그리고 집중된 브리프를 [Hyperframes](https://hyperframes.heygen.com/)에 넘기면, Hyperframes가 영상을 만들고 타이밍을 잡고 렌더합니다.

## 요구 사항

- Agent Skills를 지원하는 에이전트 — Claude Code, opencode, Codex CLI, 또는 커스텀 지시를 받는 아무 에이전트(위의 "함께 동작하는 에이전트" 참고)
- Node.js 22+
- `PATH`에 있는 FFmpeg
- Hyperframes CLI — `npx hyperframes` (`npx hyperframes doctor`로 확인)

## 이 저장소에 들어 있는 것

- `skills/brag/` — 스킬, 참고 문서, 번들 음악 + 효과음
- `skills/brag-slim/` — `/brag-slim`, GPT‑6.3 Astra·Claude Opus 5.5·Sonnet 5.5·Fable 5.2 이후 버전용 단일 파일 스킬
- `examples/` — 벤치마크 스위트로 쓰는 가짜 제품 사이트
- `docs/` — 런치 사이트(GitHub Pages)
- `plugin.json` — 이식형 Agent Plugins 매니페스트
- `.codex-plugin/` — Codex 호환 매니페스트
- `.claude-plugin/` — Claude Code 매니페스트 + 공용 마켓플레이스 카탈로그(Codex도 인식)
- `.claude/skills/brag/` — 심볼릭 링크 → `skills/brag/` (Claude Code 탐색)
- `.claude/skills/brag-slim/` — 심볼릭 링크 → `skills/brag-slim/`
- `.agents/skills/brag/` — 심볼릭 링크 → `skills/brag/` (Codex CLI + opencode 탐색)
- `.agents/skills/brag-slim/` — 심볼릭 링크 → `skills/brag-slim/`
- `.opencode/skills/brag/` — 심볼릭 링크 → `skills/brag/` (opencode 탐색)
- `.opencode/skills/brag-slim/` — 심볼릭 링크 → `skills/brag-slim/`

## 크레딧

- 음악 — [ende.app](https://ende.app/en) "Happy Beats / Business Moves" (CC BY 4.0)
- 효과음 — [Kenney](https://kenney.nl/)
- 영상 생성 — [Hyperframes](https://hyperframes.heygen.com/)
- 가짜 데모 사이트 — [Impeccable](https://impeccable.style/)로 제작

## 기여

기여, 아이디어, 새 데모 brag 영상 모두 환영합니다 — 이슈나 PR을 열어 주세요.

## Star History

<a href="https://www.star-history.com/?type=date&repos=latent-spaces%2Fbrag">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=latent-spaces/brag&type=date&theme=dark&legend=top-left" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=latent-spaces/brag&type=date&legend=top-left" />
   <img alt="Star History Chart" src="https://api.star-history.com/chart?repos=latent-spaces/brag&type=date&legend=top-left" />
 </picture>
</a>
