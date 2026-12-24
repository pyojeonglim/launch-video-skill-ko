# 오디오 레퍼런스

모든 효과음은 CC0(Kenney.nl, 퍼블릭 도메인)입니다. 번들 음악은 Sascha Ende(ende.app)의 CC BY 4.0이며 `assets/music/README.md`를 참고하세요. 사용자가 `--no-music`, `--no-sfx`를 넘겼거나, 필요한 자산이 없거나, 기획안이 침묵을 가장 강한 창작 선택으로 명시하지 않는 한 음악과 효과음은 기본으로 사용합니다.

매끄럽고 프로다운 결과 쪽으로 기울이세요: 세련된 음악 베드 하나와 잘 맞춘 효과음 몇 개가 보통 침묵보다 좋게 느껴집니다.

---

## Audio-reactive visuals

음악이 있을 때는 톤이 고요함이나 데드팬 절제를 요구하지 않는 한 은은한 오디오 리액티브 처리를 선호하세요. 비트 감지를 뜻하는 게 아닙니다. Hyperframes가 프레임별 오디오 데이터를 미리 추출해 RMS/주파수 대역 에너지로 기존 비주얼 요소를 조절할 수 있다는 뜻입니다.

좋은 활용:
- 히어로 글로우나 하늘의 온기가 RMS에 따라 살짝 숨 쉼
- 제품 카드, 폰, 지표 패널이 베이스에서 은은한 프레즌스를 얻음
- 더 강한 음악 순간에 제목, 인용, 로고에 부드러운 고음역 글로우
- 배경 깊이, 비네트, 빛 레이어가 베드와 함께 완만하게 부풀어 오름

피할 것:
- 파형 디스플레이, 이퀄라이저 막대, 음표 그래픽, 일반 비주얼라이저 그래픽
- 스트로빙, 강한 펄스, 가독성을 해치는 텍스트 스케일링
- 오디오 리액티비티를 좋은 장면 타이밍의 대체재로 쓰기
- 실제 비트 감지기가 없는데 정확한 비트/BPM 싱크를 주장하기

기획안 표기 제안:
```
Audio-reactive treatment: subtle; 음악 RMS/베이스로 히어로 글로우와 제품 카드 프레즌스가 숨 쉬게 한다. 파형/이퀄라이저 비주얼 없음.
```

Hyperframes 구현 참고: `media-use` 스킬이 관리하는 오디오 리액티브 가이드(`audio/references/captions/motion.md`; 그 스킬이 자기 파일을 찾게 두세요)를 따라 프레임별 오디오 데이터를 추출하고 컴포지션 타임라인 안에서 동기적으로 샘플링하세요. 그 파일은 캡션용이므로 빌드 타임 오디오 모듈레이션 패턴을 캡션 그룹이 아니라 브랜드 요소(글로우, 헤일로, 카드 프레즌스)에 적용하세요. 추출 헬퍼(`audio/scripts/extract-audio-data.py`)는 그 스킬에 들어 있습니다 — `/brag`는 제공하지 않으니 경로를 하드코딩하지 마세요.

---

## Asset paths

아래 모든 경로는 이 스킬의 디렉터리인 `<skill-dir>` 기준입니다(`SKILL.md`의 "스킬 디렉터리" 참고). 설치 방식마다 다르므로 `~/.claude/skills/brag/`라고 가정하지 말고 해석하세요.

효과음은 `<skill-dir>/assets/sfx/{casino,impact,interface,ui}/` 아래에 있고, 개별 키프레스 세트는 `<skill-dir>/assets/sfx/keyboard/` 아래에 있습니다.

음악은 `<skill-dir>/assets/music/`에 있습니다.

번들 음악 큐 프리셋은 음악 옆에 있습니다:

```text
<skill-dir>/assets/music/cues/<track-stem>.music-cues.md
<skill-dir>/assets/music/cues/<track-stem>.music-cues.json
```

효과음 분석은 효과음 라이브러리 옆에 있습니다:

```text
<skill-dir>/assets/sfx/sfx-analysis.md
<skill-dir>/assets/sfx/sfx-analysis.json
```

**중요: 렌더 전에 오디오 파일을 컴포지션 프로젝트로 복사하세요.** Hyperframes는 컴포지션 디렉터리에서 자산을 검증하고 제공합니다. 필요한 파일을 항상 먼저 `<output-dir>/composition/assets/`로 복사하세요:

```bash
# 로컬 자산 디렉터리 만들기
mkdir -p <output-dir>/composition/assets/sfx/interface <output-dir>/composition/assets/sfx/impact <output-dir>/composition/assets/sfx/casino <output-dir>/composition/assets/sfx/ui
mkdir -p <output-dir>/composition/assets/music

# 쓸 파일만 복사 (라이브러리 전체가 아님)
cp <skill-dir>/assets/sfx/interface/bong_001.ogg <output-dir>/composition/assets/sfx/interface/
cp <skill-dir>/assets/sfx/impact/impactBell_heavy_000.ogg <output-dir>/composition/assets/sfx/impact/
cp <skill-dir>/assets/music/happy-beats-business-moves-vol-1-by-ende-dot-app.mp3 <output-dir>/composition/assets/music/
```

그다음 컴포지션 HTML에서 경로는 **`composition/` 디렉터리 기준**입니다:
```
assets/sfx/interface/bong_001.ogg
assets/sfx/impact/impactBell_heavy_000.ogg
assets/music/happy-beats-business-moves-vol-1-by-ende-dot-app.mp3
```

절대 경로(`/Users/...`로 시작)는 절대 쓰지 마세요 — 렌더러에서 조용히 실패합니다.

---

## SFX library — approved files

패밀리 효과음(casino, impact, interface, ui)은 `sfx/` 바로 아래에 있고, 개별 키프레스 세트는 `sfx/keyboard/`에 있습니다.

파일을 고르기 전에 `sfx-analysis.md`를 읽으세요 — 용도별로 더 안전한 선택지를 나열하고 고주파 위험이 높은 파일을 표시해 둡니다. 다듬어지거나 반복되는 순간에는 HF 위험 낮음/중간을 선호하고, 위험 높은 파일은 아주 작은 단발 액센트나 chaotic 톤에 남겨 두세요.

### `keyboard/` — 개별 키프레스 사운드

CC0 단일 키프레스 WAV 32개(`keypress-001.wav` – `keypress-032.wav`). 각각 속도와 성격이 조금씩 다른 키 소리입니다. 글자별 타이핑 애니메이션에 쓰세요 — 세트 전체에서 무작위로 골라 반복 글자가 로봇처럼 들리지 않게 하세요.

이 wav들은 `sfx-analysis.json` 항목이 아닙니다. 그 파일은 `casino/`, `impact/`, `interface/`, `ui/`의 `.ogg` 228개를 다룹니다. 키프레스는 파일명으로 고르세요.

**출처:** [Keyboard Soundpack #1](https://opengameart.org/content/keyboard-soundpack-1-typing-and-single-keystrokes) by unicae_games — CC0

### `interface/` — UI 사운드

| 파일 | 성격 | 용도 |
|---|---|---|
| `click_001–005.ogg` | 날카롭고 정밀 | 버튼 탭, CTA, 모든 탭 동작 |
| `glitch_002.ogg`, `glitch_004.ogg` | 디지털 왜곡 | 기술/AI 순간, chaotic 액센트 |
| `error_005–006.ogg` | 부정적 버즈 | 코믹한 실패, 틀린 답 |
| `switch_001–002.ogg`, `switch_004–007.ogg` | 토글 스위치 | 기능 켜짐, 이진 상태 |
| `drop_001–003.ogg` | 부드러운 드롭 | 요소 착지, 부드러운 배치 |
| `bong_001.ogg` | 깊은 종 | 극적인 발표 — 아껴 쓰기 |
| `select_008.ogg` | 선택 클릭 | 내비게이션, 항목 포커스 |

### `impact/` — 임팩트 사운드

더 물리적이고 시네마틱합니다. 큰 순간과 전환에 좋습니다.

| 파일 | 성격 | 용도 |
|---|---|---|
| `impactSoft_medium_000–004.ogg` | 중간 부드러운 쿵 | 주요 공개, 하드 전환 — 가장 안전한 패밀리 |
| `impactSoft_heavy_000–004.ogg` | 무겁고 부드러운 쿵 | 코믹 보넥, 무게감, 우스꽝스러운 순간 |
| `impactBell_heavy_000.ogg`, `_003.ogg`, `_004.ogg` | 깊게 울리는 종 | 시네마틱 공개, 로고 쾅, 극적 순간 |
| `impactPunch_heavy_000–004.ogg` | 무거운 펀치 | 공격적 비트, chaotic 톤 |
| `impactPunch_medium_000–004.ogg` | 중간 펀치 | 임팩트 강조 |
| `impactWood_light_000–004.ogg` | 가벼운 나무 노크 | 따뜻하고 유기적인 탭 |
| `impactWood_medium_000–004.ogg` | 나무 노크 | 더 따뜻한 액센트 |
| `impactWood_heavy_000–004.ogg` | 무거운 나무 히트 | 시네마틱 무게 |
| `impactPlank_medium_000–004.ogg` | 판자 철썩 | 코믹한 물리 순간 |
| `impactPlate_heavy_000–004.ogg` | 금속 판 쾅 | 큰 히트, 공격적 |
| `impactPlate_light_000–004.ogg` | 가벼운 금속 판 | 알림, 맑은 액센트 |
| `impactPlate_medium_000–004.ogg` | 중간 판 | 중간 무게 액센트 |
| `impactTin_medium_000–004.ogg` | 양철 캔 히트 | 기발함, 로파이 순간 |
| `impactGeneric_light_000–004.ogg` | 일반 가벼운 히트 | 다용도 작은 액센트 |
| `impactMetal_medium_000–004.ogg` | 금속 탭 | 중간 액센트 |
| `impactMetal_heavy_000.ogg`, `_002.ogg`, `_004.ogg` | 무거운 금속 쨍 | 공격적 히트 |
| `impactMetal_light_002–003.ogg` | 가벼운 금속 핑 | 작은 알림 |
| `impactGlass_light_001–003.ogg` | 가벼운 유리 짤랑 | 반짝임, 섬세한 성취 |
| `impactGlass_medium_000.ogg`, `_002.ogg`, `_004.ogg` | 유리 탭 | 중간 무게 액센트 |
| `impactGlass_heavy_002.ogg` | 유리 깨짐 | chaotic 히트 |
| `impactMining_001.ogg` | 채굴 타격 | 산업적, 무거움 |
| `footstep_wood_000.ogg`, `_001.ogg`, `_002.ogg`, `_004.ogg` | 부드러운 나무 발소리 | 가벼운 탭, 스텝스루·스크롤 액센트 |

다른 `footstep_*` 파일(wood `_003`, concrete, grass, snow, carpet)은 승인되지 않았습니다.

### `casino/` — 카드와 칩 사운드

특정적이지만 스와이프/딜/스택 순간에 아주 좋습니다.

| 파일 | 성격 | 용도 |
|---|---|---|
| `card-slide-1–8.ogg` | 카드 미끄러짐 | 스와이프 동작, 콘텐츠 슬라이드인 |
| `card-place-1–4.ogg` | 카드 놓기 | 항목 착지, 카드 등장 |
| `card-fan-1–2.ogg` | 카드 부채꼴 펼침 | 여러 항목 순차 등장 |
| `card-shove-1–4.ogg` | 카드 밀치기 | 힘 있는 카드 모션 |
| `card-shuffle.ogg` | 셔플 | 모션이 있는 전환 |
| `chip-lay-1–3.ogg` | 칩 놓기 | 지표 배치/확정 |
| `chips-stack-1–6.ogg` | 칩 쌓기 | 카운터 증가, 스태킹 애니메이션 |
| `chips-collide-1–4.ogg` | 칩 부딪힘 | 축하, 무게 있는 성공 |
| `chips-handle-1–4.ogg`, `chips-handle-6.ogg` | 칩 다루기 | 가벼운 칩 이동 |
| `dice-shake-1–3.ogg` | 주사위 흔들기 | 빌드업, 기대감 |
| `dice-grab-1–2.ogg` | 주사위 집기 | 줍기, 빠른 동작 |
| `dice-throw-1–3.ogg` | 주사위 던지기 | chaotic/무작위 순간 |
| `die-throw-1–4.ogg` | 주사위 하나 던지기 | 더 가벼운 무작위 액센트 |
| `cards-pack-open-1–2.ogg` | 팩 열기 | 공개, 제품 런칭 순간 |

### `ui/` — 클릭과 스위치

| 파일 | 성격 | 용도 |
|---|---|---|
| `click1–5.ogg` | 다양한 클릭 톤 | 버튼 탭, interface 클릭보다 깔끔함 |
| `mouseclick1.ogg` | 마우스 클릭 | 커서 상호작용 시뮬레이션 |
| `rollover1–2.ogg`, `rollover4–5.ogg` | 호버/롤오버 | 은은한 호버 피드백, 아주 부드러운 액센트 |
| `switch1–38.ogg` (대부분 변형) | 스위치 변형들 | 토글, 모드 변경 — 성격으로 고르기 |

---

## Tone → SFX energy

| 톤 | 에너지 | 접근 |
|---|---|---|
| `default` | 중간 | 핵심 순간에 효과음 3-5개. 팝인에 `interface/click` 또는 `interface/drop_*`, 성공에 `impactBell_heavy_000`, 공개에 `impactSoft_medium`. |
| `polished` | 최소지만 존재 | 아주 은은한 효과음 2-3개. 부드러운 액센트에 `interface/bong_001`. 완만한 공개에 `interface/drop_001`. 공격적인 것 없음. |
| `yc-parody` | 드물지만 존재 | 절제된 큐 2-3개. 건조한 공개 히트 하나(`impactSoft_medium`), UI/카드 액센트 하나, 맞으면 로고 페이오프 하나. |
| `chaotic` | 밀도 높음 | 매 비트마다 효과음, 때로는 겹치게. `impact/impactPunch_heavy`, `interface/glitch_002`, `casino/dice-throw`, `impact/impactMetal_heavy`를 섞기. |
| `deadpan` | 아주 드묾 | 조용한 음악 베드 하나 + 건조한 큐 1-2개를 선호. 완전한 침묵은 기획안이 침묵이 농담이라고 명시했을 때만. |
| `cinematic` | 큰 것 2-3개 | 히어로 순간에 `impactBell_heavy_000` 또는 `_004`. 공개에 `impactSoft_medium`. 아웃트로에 `impactBell_heavy_003`. |
| `app-store` | 일관된 가벼운 레이어 | 기능 카드마다 `interface/drop_*` 또는 `interface/click_*`. 아웃트로에 `impactBell_heavy_000`. 모두 볼륨 0.65-0.75. |

---

## Moment → sound heuristics

Hyperframes용 예시로 쓰세요, 고정 레시피가 아닙니다. 소리는 편집을 강화해야지 자기에게 주목을 끌면 안 됩니다.

| 순간 유형 | 좋은 사운드 패밀리 | 메모 |
|---|---|---|
| 카드/항목 순차 열림 | `casino/card-slide-*`, `casino/card-place-*`, `casino/card-fan-*`, `interface/drop_*` | 제스처에 맞추기. 카드 스택은 카드 소리, 부드러운 제품 그리드는 드롭 소리. 밀도 높은 시퀀스는 첫·마지막·리듬상 중요한 항목만 액센트. |
| 큰 공개 / 페이오프 | `impact/impactBell_heavy_000`, `_003`, `_004`, `impact/impactSoft_medium_*`, `interface/bong_001` | 공개가 착지할 때 짧은 발표 스타일 큐 하나. 짧게 유지. |
| 텍스트 팝 / 타이핑 문구 | `keyboard/keypress-*.wav`(무작위), `interface/drop_*` | 글자별 타이핑 애니메이션은 글자마다 `keyboard/`에서 무작위 파일. 부드러운 라벨 팝인은 `drop_001` 또는 `drop_002`. 문구가 빽빽하면 줄이거나 건너뛰기. |
| 시뮬레이션된 사용자 동작 | `interface/click_*`, `interface/select_008`, `interface/switch_*`, `ui/mouseclick1`, `ui/switch*` | 영상에 커서, 탭, 버튼, 토글, 스와이프, 선택이 보이면 상호작용 사운드 사용. 보이는 동작에 맞추기. |
| 성공 / 완료 | `impact/impactBell_heavy_000`, `_003`, `_004`, `casino/chips-collide-*` | 승인, 매치, 지표, 완료된 흐름, 최종 CTA에 긍정 액센트. |
| chaotic 또는 코믹 비트 | `interface/glitch_002`, `interface/glitch_004`, `interface/error_005–006`, `impact/impactPunch_heavy_*`, `casino/dice-throw-*` | 더 크거나 이상한 큐는 감당할 수 있는 톤에 아껴 두기. |

애매하면 더 적은 큐를 더 좋은 타이밍으로 고르세요. 귀여운 소리 모음보다 영상 전체에 일관된 소닉 팔레트를 선호하세요.

---

## Timing rules

이 규칙은 Hyperframes가 컴포지션을 구현하고 모션 타이밍을 알 때 적용됩니다:

- 효과음은 애니메이션의 **시작**에 맞추기, 끝이 아님
- 진입 팝: 요소의 첫 가시 프레임 0.0–0.1초 전
- 전환: 전환 시작 시각
- 성공 딩: 지표/스탯이 완전히 보이는 순간
- 스태거드 요소: 보통 첫·마지막·가장 강한 비트만 액센트. 모든 항목에 스코어를 붙이는 건 그 리듬이 의도적이고 깔끔할 때만

컴포지션 표기:
```
Scene 2 — Reveal — 3s
  "Horse Tinder" scales in at 0.3s  →  SFX: impact/impactSoft_medium_001 at 0.2s
  Tagline fades up at 0.8s          →  (no SFX, let the reveal carry)
  Transition at 3.0s                →  SFX: interface/drop_001 at 2.9s
```

---

## Music

### Available tracks

모든 트랙은 ende.app의 "Happy Beats / Business Moves"입니다. 업비트, 깔끔, 기업 인접. 여러 톤에 두루 좋습니다.

| 파일명 | 길이 | 성격 | 어울리는 톤 |
|---|---|---|---|
| `happy-beats-business-moves-vol-1-by-ende-dot-app.mp3` | 2:44 | 풀 업비트 트랙, 가장 에너지 넘침 | `default`, `app-store` |
| `happy-beats-business-moves-vol-9-by-ende-dot-app.mp3` | 1:54 | 중간 에너지, 살짝 더 여유 | `default`, `yc-parody` |
| `happy-beats-business-moves-vol-10-by-ende-dot-app.mp3` | 1:00 | 콤팩트 루프, 펀치 있음 | `default`, `chaotic` |
| `happy-beats-business-moves-vol-11-by-ende-dot-app.mp3` | 1:28 | 따뜻하고 비즈니스 느낌 | `yc-parody`, `app-store` |
| `happy-beats-business-moves-vol-12-by-ende-dot-app.mp3` | 1:58 | 안정적이고 깔끔 | `polished`, `cinematic` |

`deadpan` 톤: vol-12를 아주 낮은 볼륨(0.12-0.18)으로 선호. 기획안이 명시적으로 침묵을 고를 때만 음악을 건너뛰기.

### In a composition

파일을 복사한 뒤(위 Asset paths 참고), `composition/` 기준 상대 경로로 참조하세요:

```html
<audio id="bg-music" data-start="0" data-duration="[total]" data-track-index="10" data-volume="0.35" src="assets/music/happy-beats-business-moves-vol-1-by-ende-dot-app.mp3"></audio>
```

볼륨: 일반 음악 베드는 0.3-0.4. deadpan이나 아주 절제된 패러디는 0.12-0.22. 0.5를 넘기지 마세요. 효과음은 0.55-0.85, polished/deadpan은 더 부드럽게.

음악 파일이 없으면 건너뛰고 렌더 후 사용자에게 알리세요.

### Beat and cue sources

비트 싱크에는 큐 소스가 필요합니다. 세 가지가 있고, 환경이 지원하는 가장 풍부한 것을 쓰세요. 비트 싱크는 이제 번들 트랙이 아닌 **어떤** 트랙에도 동작합니다. 아무 트랙용 두 방법(2, 3)은 요구 사항이 서로 다릅니다 — 2는 Python이 필요하고 3은 최신 Hyperframes가 필요하므로, 하나가 안 되면 보통 다른 하나가 커버합니다.

1. **번들 트랙 → 미리 계산된 프리셋 (가장 풍부, 즉시, 의존성 없음).** 번들 트랙에는 큐 메타데이터가 함께 있습니다. 맞는 마크다운 요약을 읽고, JSON 경로를 `composition-brief.md`에 넘기세요:

```text
<skill-dir>/assets/music/cues/<track-stem>.music-cues.md
<skill-dir>/assets/music/cues/<track-stem>.music-cues.json
```

2. **아무 트랙 → 확장 분석 (커스텀 트랙에 가장 풍부; Python 필요, Hyperframes 버전 무관).** 커스텀 트랙이거나 번들 트랙을 새로 분석하려면 오디오 파일에 `analyze_music_cues.py`를 실행하세요. 어떤 트랙에든 같은 풍부한 큐 JSON/Markdown을 만듭니다. `uv`로 실행하면 `<skill-dir>/scripts/pyproject.toml`에서 의존성(`librosa`, `numpy`, `scipy`, `soundfile`)을 자동 설치합니다 — 수동 `pip install` 불필요:

```bash
uv run --project <skill-dir>/scripts \
  python <skill-dir>/scripts/analyze_music_cues.py <track>.mp3 \
  --output-json <output-dir>/composition/assets/music/cues/<stem>.music-cues.json \
  --output-md  <output-dir>/composition/assets/music/cues/<stem>.music-cues.md
```

`hyperframes beats`(3번)를 쓸 수 없을 때(예: 구버전으로 고정된 Hyperframes)의 폴백입니다. `uv`도 Python 의존성도 없으면 3번을 쓰세요.

3. **아무 트랙 → `hyperframes beats` (간단, Python 불필요; Hyperframes ≥ 0.6.99 필요).** 음악이 컴포지션에 연결된 뒤 실행하세요:

```bash
npx hyperframes beats <output-dir>/composition
```

트랙별 비트 파일을 씁니다: 비트별 타이밍과 정규화된 `strength`(0-1)가 있는 비트 그리드이지만 별도 `strongCues` 배열은 없습니다 — 그래서 "강한" 비트는 `strength`가 가장 높은 것들로 도출하세요. (정확한 출력 경로는 현재 hyperframes-cli의 `beats` 가이드 참고.) `beats`는 Hyperframes 0.6.99에서 추가되었으니 구버전 고정 설치에는 없습니다 — 2번(스크립트) 또는 아래 `unavailable` 표기로 폴백하세요.

프리셋과 `analyze_music_cues.py`는 풍부한 스키마를 공유합니다:

- `duration`, `tempo`
- `beats`: `time`과 정규화된 `intensity`가 있는 비트 그리드 포인트
- `strongCues`: 트랙 전체에서 가장 값진 착지 순간 최대 64개, 시간순, `time`·`intensity`·`kind`(`strong_beat` / `onset_peak`)
- `windowStrongCues`(새 분석만): 요청한 창 안에서 가장 강한 큐, 강한 순, 최대 `--top-cues`(기본 10)개. 마크다운의 "Strong Cues In Window"가 같은 목록을 보여 줍니다.
- `scoring`: 특징과 정규화 메타데이터

트랙의 한 구간을 보려면 `--window-start`와 `--window-duration`(기본 0과 25)을 넘기세요. 그러면 `windowStrongCues`가 64개 상한 전에 뽑은 그 구간의 가장 강한 큐를 나열합니다. 구버전 프리셋에는 없습니다: `strongCues`를 창으로 필터링하고, 쓸 만한 게 없으면 분석기를 다시 실행하세요.

`hyperframes beats`는 더 단순한 하한입니다: 비트별 strength가 있는 평범한 비트 그리드, strong-cue 배열 없음.

기획 규칙(어떤 소스를 쓰든 적용):

- 큐 메타데이터는 타이밍을 편향시키는 데 쓰고, 지배하지는 않게.
- 주요 공개는 강한 큐 쪽으로 약 `±0.15s` 안에서 움직일 수 있음.
- 작은 진입은 가까운 비트 포인트에 약 `±0.10s` 안에서 정렬할 수 있음.
- 15–25초 영상당 강한 큐 잠금 1–3개.
- 문구 가독성, 장면 페이싱, 제품 이야기를 해치는 큐는 무시.
- deadpan이나 절제가 강한 톤은 큐를 드물게, 조용하게, 또는 마지막 로고까지 아껴 두기.

큐/비트 메타데이터는 Hyperframes 오디오 리액티브 비주얼의 대체재가 아닙니다: 비트/스웰 타이밍을 돕고, 오디오 리액티브 데이터는 은은한 비주얼 속성이 음악에 맞춰 숨 쉬게 돕습니다.

소스가 없으면(프리셋 없음, Python 의존성 없음, `hyperframes beats`도 실행 안 함) 이렇게 쓰세요:

```text
Music cue guidance: unavailable; continue without beat/cue sync.
```

### Adding SFX elements

음악 베드는 낮은 트랙에 두고, 겹치는 효과음마다 오름차순으로 자기 track-index를 주세요(예: 음악 10, 효과음 11부터). 겹치는 오디오끼리 track-index를 공유하지 마세요.

```html
<audio id="sfx-1" data-start="0.2" data-duration="1" data-track-index="11" data-volume="0.80" src="assets/sfx/interface/drop_001.ogg"></audio>
```

각 `<audio>` 클립은 현재 hyperframes Data Attributes + Video/Audio 계약(`data-track-index`, `data-volume`, `data-start`, `data-duration`)대로 연결하세요. `/brag`는 위 볼륨 정책과 트랙 할당 관례만 맡고, 클립 스키마는 Hyperframes가 맡습니다.
