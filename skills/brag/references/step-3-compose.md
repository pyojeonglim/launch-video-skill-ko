# 3단계: Hyperframes에 넘기기

## 컴포지션 브리프 쓰기

Hyperframes 컴포지션을 만들거나 고치기 전에 `<output-dir>/composition-brief.md`를 쓰세요.

아래 템플릿의 섹션 이름·필드명은 다른 문서·도구에서 그대로 참조하므로 **영문 원문을 유지**하세요. 내용만 한국어로 채우면 됩니다.

```markdown
# Hyperframes Composition Brief: [App Name]

## Objective
Create a short launch-style brag video for [App Name].

## Output
- Composition directory: `<output-dir>/composition/`
- Rendered video: `<output-dir>/brag.mp4`
- Format: [landscape / vertical / square] — [width]x[height]
- Duration: [target seconds. 15–25 unless the user set --duration]

## Source Material
- Project root: [path]
- Primary files read: [index.html, styles.css, README, etc.]
- Product name: [name]
- Tagline / strongest claim: [line]
- Key UI or visual moment to recreate: [specific element]
- Copy that must appear verbatim:
  - [line 1]
  - [line 2]

## Creative Direction
- Tone preset: [default / polished / yc-parody / chaotic / deadpan / cinematic / app-store]
- Creative direction: [freeform phrase, inferred or user-provided]
- Interpretation: [how tone affects pacing, writing, visual energy, and restraint]
- Angle: [one paragraph from brag-plan.md]
- Hook: [first 2-3 seconds]
- Outro / punchline: [final line]
- Avoid:
  - Generic SaaS language
  - Abstract filler visuals
  - Unrelated visual redesign

## Visual Identity
- Background: [exact value from project]
- Text: [exact value from project]
- Accent: [exact value from project]
- Display font: [font or fallback decision]
- Body font: [font or fallback decision]
- Visual references from the project: [short list]

## Storyboard
Use the storyboard in `<output-dir>/brag-plan.md` as the creative contract.

Scene summary:
1. [Scene name] — [duration]s — [what must be seen / read]
2. [Scene name] — [duration]s — [what must be seen / read]
3. [...]

## Audio
- Audio role: [warm bed / sparse professional accents / cinematic support / dense rhythmic layer / intentional silence]
- Audio arc: [how sound changes across the video]
- Music: [filename, or none only if disabled, missing, or intentionally silent]
- Music treatment: [volume posture, fade-in/out intent, beat/swell notes; e.g. fade under final logo]
- Music cue guidance: [cue source — bundled preset path, or "detect at composition via analyze_music_cues.py / hyperframes beats" — plus concise optional timing hints; or unavailable]
- Audio-reactive treatment: [none / subtle / expressive; what visual qualities may respond to RMS/frequency energy]
- Audio-coupled moments:
  - [scene/moment] — [typing / beat reveal / counter / card sequence / simulated interaction / final logo]
  - [scene/moment] — [intent]
- SFX selection guidance: [how sound should match motion and interaction; examples only, not rigid rules]
- SFX analysis guidance: [path to sfx-analysis.md/json if present; use lower high-frequency-risk sounds for repeated or polished moments]
- Exact SFX choice: Hyperframes should choose filenames, timestamps, density, and volume based on the implemented animation.
- Audio files: copy the chosen music and any Hyperframes-selected SFX into `<output-dir>/composition/assets/`

## Hyperframes Instructions
Load the composition-building Hyperframes skills — `hyperframes` (composition contract + `data-*` timing, `references/format.md`; motion, eases and seek-safe keyframes in `references/motion.md`; look in `references/look.md`), `hyperframes-registry` (ready-made effects, transitions, titles), `media-use` (music, SFX, audio-reactive data), and `hyperframes-cli` (lint/check/render). /brag is its own workflow: skip the `hyperframes` storyline step: don't read `references/types/*` or `references/story.md`, don't propose storylines, and don't write a `SPEC.md`. The brag plan and composition brief replace them, including the LOOK line `references/look.md` asks for. Also skip its `usage`, `history`, `feedback` and REVIEW.md steps; `check` is brag's gate. Do not route into its generic launch-video workflow. Prefer native Hyperframes conventions over anything in `/brag`.

Requirements:
- Show at least one real UI, copy, or visual element from the source project.
- Keep all text readable in the final render.
- Keep the video within 15-25 seconds.
- Include the planned music/SFX layer unless audio was explicitly disabled or documented as intentionally silent.
- Treat `/brag` audio notes as guidance, not a fixed cue sheet. Choose SFX after the visual animation exists.
- Treat music cue metadata as optional timing hints. Hyperframes decides exact animation timing and should ignore cues that hurt readability, scene pacing, or the product story.
- Major reveals may move toward nearby strong cues within about 0.15s. Smaller entrances may align to nearby beat points within about 0.10s. Use only 1-3 strong cue locks in a 15-25s video unless the edit clearly benefits from more.
- Use SFX to support motion and interaction: card sounds for card-like reveals, short announcement cues for major payoffs, key/click sounds for text or user actions, and restraint when the edit is already busy.
- Honor planned music treatment such as fade-outs, ducking, beat-aligned reveals, or letting a final SFX ring over the music, using the best Hyperframes-supported implementation.
- When music is present and the treatment is not `none`, consider Hyperframes audio-reactive workflow: extract audio data and use RMS/frequency bands for subtle, brand-specific motion. Good targets are glow, depth, background warmth, card presence, title emphasis, or other existing visual elements. Avoid waveform/equalizer visuals, musical-note graphics, generic particle systems, strobing, or heavy pulsing.
- Use local assets for audio and any required runtime/media dependencies when possible.
- Run `hyperframes check` before render — it is brag's single gate.
- Keep creation and rendering local. Remote or publishing workflows require a separate explicit user request.
```

브리프가 경계입니다: 제품 포지셔닝, 문구, 톤, 소스 소재, 순간 선택에 속한 세부는 `/brag`가 규정합니다. 컴포지션 구현에 속한 세부는 Hyperframes가 결정합니다.

---

## 오디오 자산 준비

[audio.md](audio.md)를 읽으세요. 컴포지션을 빌드하기 전에 기획한 음악을 `<output-dir>/composition/assets/music/`에 복사하세요.

```bash
mkdir -p <output-dir>/composition/assets/music
cp <skill-dir>/assets/music/<track>.mp3 <output-dir>/composition/assets/music/
```

`<skill-dir>`은 이 스킬의 디렉터리입니다(`SKILL.md`의 "스킬 디렉터리" 참고).

Hyperframes는 정확한 효과음 파일을 고른 뒤 선택한 효과음을 같은 `assets/` 트리에 복사합니다.

---

## 내레이션 (사용자가 명시적으로 요청한 경우만)

내레이션은 사용자가 `--voice`나 "내레이션 넣어 줘"처럼 명시적으로 요청하지 않는 한 꺼져 있습니다. 일반 `/brag` 실행 중에는 내레이션을 제안하거나 켜지 마세요.

내레이션이 꺼져 있으면 내레이션 스크립트를 쓰지 말고, 내레이션을 생성하지 말고, 오디오를 전사하지 말고, 음악을 덕킹하지 말고, 보이스 트랙을 넣지 말고, 내레이션을 영상에 합치지 마세요. 일반 영상 내보내기는 완전히 음성과 무관하게 유지되어야 합니다.

내레이션이 켜져 있으면 `brag-plan.md`의 `## Voiceover script` 섹션에 내레이션 대사를 쓰고, Kokoro로 오디오를 생성하세요:

```bash
npx hyperframes tts "<narration text or path to script>" \
  --voice af_heart \
  --output <output-dir>/composition/assets/voiceover.wav
```

사용자가 다른 Kokoro 목소리를 원하면 `npx hyperframes tts --list`로 가능한 목소리를 보여 주세요. 기본으로는 위 명령으로 내레이션을 생성합니다.

컴포지션에 별도 트랙으로 연결하세요. 음악은 내레이션이 나오는 동안 0.12–0.15로 덕킹했다가 원래 볼륨으로 돌아옵니다:

```html
<audio id="vo" data-start="0" data-track-index="3" data-volume="1" src="assets/voiceover.wav"></audio>
```

내레이션이 켜져 있든 아니든 15–25초 창은 유지됩니다. 그 창에 맞게 내레이션 스크립트를 쓰세요. 창 안에서 장면 길이는 미리 고정하지 않고 생성된 오디오에 맞춰 유동적으로 조정합니다: 생성 후 WAV 길이를 확인하고 `data-duration` 값을 조정하세요. 렌더된 내레이션이 창을 넘기면 스크립트를 줄여 다시 생성하세요. 맞추려고 영상을 25초 넘게 늘리지 마세요.

---

## 오디오 리액티브 추출 (음악이 있을 때)

음악이 있고 처리가 `none`이 아니면 컴포지션이 프레임별 오디오 데이터에 반응할 수 있습니다. **추출은 Hyperframes 오디오 리액티브 워크플로에 맡기세요** — `/brag`는 추출 스크립트를 제공하지 않으며 그 경로를 하드코딩하면 안 됩니다.

컴포지션 단계에서 `media-use` 스킬이 관리하는 오디오 리액티브 가이드(`audio/references/captions/motion.md`; 그 스킬이 자기 파일을 찾게 두세요)를 따르세요. 그 파일은 캡션용이므로 빌드 타임 오디오 모듈레이션 패턴을 캡션 그룹이 아니라 브랜드 요소(글로우, 헤일로, 카드 프레즌스)에 적용하세요. 데이터 형식, 추출 헬퍼(`audio/scripts/extract-audio-data.py` — `/brag`가 아니라 그 스킬에 들어 있으니 스킬 자기 디렉터리를 통해 해석), 프레임별 샘플링 패턴은 그 스킬이 관리합니다. Hyperframes에 오디오 데이터를 추출해 최소 한 개의 비주얼 요소를 연결하도록 요청하세요.

추출이 불가능하면(헬퍼 없음 또는 ffmpeg 없음) 브리프에 그 사실을 적고 오디오 리액티브를 건너뛰세요 — 렌더를 막지는 마세요.

---

## 비트 싱크 (큐 소스가 있을 때)

먼저 큐 소스를 구하세요(`audio.md` → "Beat and cue sources" 참고): 번들 프리셋, 아무 트랙에나 `analyze_music_cues.py`(Python 필요, `uv`로 실행), 또는 `npx hyperframes beats`(Python 불필요, Hyperframes ≥ 0.6.99 필요). 풍부한 소스는 비트 그리드와 강한 큐를 제공하고, 새 분석은 요청한 기획 창의 `windowStrongCues`도 포함합니다. `hyperframes beats`는 비트 배열 하나를 줍니다.

- **`strongCues`** — 고강도 비트(드롭, 스웰, 액센트). **주요 순간**에 쓰세요: 장면 전환, 히어로 공개, 매치 페이오프, 로고 착지. 영상당 1–3개를 잠그세요. `hyperframes beats`(strongCues 없음)를 쓰면 대신 `strength`가 가장 높은 비트를 쓰세요.
- **`beats`** — 전체 비트 그리드. **작은 순차 이벤트**를 음악 박자에 붙이는 데 쓰세요: 카드 하나씩 도착, 스탯 팝인, 순차 효과음 히트.

### 구현 방법

**주요 순간(강한 큐):**
1. 큐 소스를 불러오세요: 프리셋/분석 JSON(`strongCues` + `beats`), 또는 `hyperframes beats`가 쓰는 비트 그리드 JSON(단순 비트 목록, 위치는 현재 hyperframes-cli 스킬 참고).
2. 기획한 주요 비주얼 순간 근처의 강한 타임스탬프 1–3개를 고르세요. 창이 발췌 구간과 맞으면 `windowStrongCues`를 선호하고, 아니면 `strongCues`를 발췌 구간으로 필터링하거나 `strength`가 가장 높은 비트를 쓰세요.
3. 공개의 시작 시각을 큐의 ±0.15초 안에 오도록 옮기세요.
4. 표시하세요: `// beat-locked: 5.80s`

**순차 이벤트(비트):**
1. 순차 항목이 몇 개인지 정하세요(예: 스탯 3개, 프로필 카드 4개).
2. 첫 항목의 의도한 시작 시각에 가장 가까운 비트를 찾으세요.
3. 그 지점부터 연속 비트를 각 후속 항목에 쓰세요 — 각각 비트 타임스탬프의 ±0.10초 안에 붙이세요.
4. 표시하세요: `// beat-grid: stat 1 at 12.65s, stat 2 at 13.17s, stat 3 at 13.70s`

**읽히는 텍스트 vs 비트 그리드:** 순차 항목이 시청자가 읽는 텍스트(스탯 라벨, 목록 행, 콜아웃)이고 비트 간격이 가까우면(빠른 템포에서 약 0.6초 미만), 매 비트마다 새 줄을 공개하지 마세요 — 읽기를 앞지릅니다(이것 때문에 bicycles 스펙 행들이 급해졌습니다). 한 비트 걸러 붙이거나, 빠르게 공개한 뒤 전체 세트를 화면에 머물게 하세요. 비텍스트 액센트(글로우, 점, 틱)는 여전히 매 비트를 칠 수 있습니다. `step-2-plan.md`의 읽는 시간 최소선을 보세요.

이렇게 하면 두 겹의 음악성이 생깁니다: 큰 순간은 가장 강한 히트에 착지하고, 작은 이벤트는 박자를 따라 틱틱 갑니다.

모든 트윈을 비트에 억지로 맞추지 마세요 — 가독성과 장면 페이싱이 먼저입니다. 트윈을 비트에 붙이는 것이 문구 가독성이나 제품 이야기를 해치면 자연 타이밍을 쓰세요.

효과음이 켜져 있으면 `<skill-dir>/assets/sfx/sfx-analysis.md`도 선택 가이드로 넘기세요. 반복되거나 다듬어진 순간에는 고주파 위험이 낮은 파일을 선호하세요. 순차 이벤트의 효과음은 비주얼과 같은 타임스탬프에 터져야 합니다 — 소리와 모션이 함께 착지합니다.

---

## Hyperframes 호출

`<output-dir>/brag-plan.md`, `<output-dir>/composition-brief.md`, 선택한 오디오 자산이 준비된 뒤:

1. Hyperframes 스킬들(`hyperframes`, `hyperframes-registry`, `media-use`, `hyperframes-cli`)을 불러 `<output-dir>/composition/`을 만들거나 고치세요. /brag는 별도 워크플로입니다 — `hyperframes`의 스토리라인 단계는 건너뛰세요: `references/types/*`나 `references/story.md`를 읽지 말고, 스토리라인을 제안하지 말고, `SPEC.md`를 쓰지 마세요. brag 기획안과 컴포지션 브리프가 그것들을 대신하며, `references/look.md`가 요구하는 LOOK 줄도 포함합니다. `usage`, `history`, `feedback`, REVIEW.md 단계도 건너뛰세요. 게이트는 brag의 `check`입니다. Hyperframes의 일반 런치 영상 워크플로로 라우팅하지 마세요.
2. Hyperframes에 컴포지션 브리프, brag 기획안, 참조할 소스 파일을 넘기세요.
3. 구현 세부는 Hyperframes가 고르게 두세요.
4. Hyperframes check를 실행하세요(렌더 전 유일한 게이트).
5. `<output-dir>/brag.mp4`로 렌더하세요.
6. 생성과 렌더는 로컬로 유지하세요. 원격이나 게시 워크플로는 사용자의 별도 명시 요청이 필요합니다.

이 스킬의 낡은 컴포지션 스니펫을 출력에 수동으로 복사하지 마세요. 위임의 요점은 최신 Hyperframes 가이드를 활용하는 것입니다.

---

## 자체 검토 체크리스트

전달로 넘어가기 전에 확인하세요:

- [ ] `<output-dir>/composition-brief.md`가 존재한다.
- [ ] 브리프가 보여 줄 정확한 제품 순간을 분명히 밝힌다.
- [ ] 컴포지션이 하드코딩된 `/brag` 템플릿이 아니라 현재 Hyperframes 워크플로를 쓴다.
- [ ] 음악 파일이 `<output-dir>/composition/assets/music/`에 복사되어 있다.
- [ ] 최소 한 개의 비주얼 요소가 음악에 은은하게 반응한다(오디오 리액티브 처리 있음), 또는 추출 실패가 기록되어 있다.
- [ ] 최소 1개의 주요 트윈이 ±0.15초 안에서 강한 큐(`strongCue`, 또는 `hyperframes beats`의 최고 `strength` 비트)에 비트 잠금되어 `// beat-locked`로 표시되어 있다(또는 가독성을 위해 자연 타이밍을 택했다).
- [ ] 순차 이벤트(카드, 스탯, 목록 항목)가 연속 `beats[]` 타임스탬프(±0.10초)에 붙어 `// beat-grid`로 표시되어 있다(또는 가독성을 위해 자연 타이밍을 택했다).
- [ ] 컴포지션이 프로젝트의 실제 UI, 문구, 비주얼 요소를 최소 하나 보여 준다.
- [ ] 화면의 모든 사실적 주장이 프로젝트에 근거한다(아래 참고).
- [ ] 전체 길이가 15–25초다.
- [ ] Hyperframes check가 통과하거나, 막는 문제가 사용자에게 기록되어 있다.

### 사실적 주장에 근거 달기

`hyperframes check`는 구조를 감사합니다. 문구에는 의견이 없습니다. 그래서 장면에 "10배 빠르게 출시" — 프로젝트 어디에도 없던 문장 — 이 있어도 깨끗하게 통과할 수 있습니다. 다른 무엇도 묻지 않을 이 질문을 갖고 컴포지션을 한 번 읽어 보세요.

경계는 영상이 무엇을 *주장*하느냐와 그것을 어떻게 *말*하느냐 사이에 있습니다.

**근거가 있어야 함.** 이름, 숫자, 기능, 기능 주장, 인용, 제품 자신의 문구로 제시되는 모든 것. 한 줄이 제품에 대해 무언가를 말하면, 그 무언가는 프로젝트 — 파일, README, UI, 실제 출력 — 에 나타나야 합니다. 대소문자를 바꾸거나, 잘라 내거나, 요소에 나눠 담는 것은 괜찮지만 지어내는 것은 안 됩니다. "워크플로를 간소화하세요"가 실패하는 건 일반적이어서가 아니라, 프로젝트가 한 적 없는 주장이기 때문입니다.

**지어내도 됨.** 톤, 프레이밍, 농담, 훅, 전환, 이어 주는 내레이션. "아무도 요청하지 않은 부분입니다"는 지어낸 말이고 환영받습니다 — 그것이 기교이고, 제품에 대해 아무것도 주장하지 않습니다.

원하는 줄에 근거가 없으면 해결법은 보통 프로젝트가 실제로 하는 말을 인용하는 것입니다. 거의 항상 지어낸 버전보다 더 이상하고 더 낫습니다.
