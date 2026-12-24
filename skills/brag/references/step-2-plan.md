# 2단계: brag 기획안 쓰기

`<output-dir>/brag-plan.md`를 쓰세요. 집중된 한 페이지입니다. 영상 전체의 창작 북극성입니다.

기획안은 영상이 무엇을 전달해야 하고 어떤 프로젝트 소재를 써야 하는지 규정해야 합니다. 저수준 Hyperframes 구현 세부는 규정하면 안 됩니다. 구체적인 컴포지션 구조, 애니메이션 메커니즘, 렌더 워크플로는 Hyperframes가 3단계의 브리프에서 결정합니다.

## 출력 디렉터리 만들기

```bash
mkdir -p <output-dir>
```

## brag-plan.md 구조

아래 템플릿의 섹션 이름과 필드명은 다른 문서·도구에서 그대로 참조하므로 **영문 원문을 유지**하세요. 내용만 한국어로 채우면 됩니다.

```markdown
# Brag Plan: [App Name]

## What is this app?
[One sentence. What it does, what makes it funny or impressive.]

## The angle
[The creative premise. The joke, the hook, the claim.
What makes this video specific to this project and not generic.]

## Hook (first 2-3 seconds)
[The opening moment. This is the most important decision.
What word, image, or motion earns the next 20 seconds?]

## Key moments (the middle)
[2-3 sharp highlights from the product.
Bullet points. Specific. "The altitude meter counting up."
Not "feature callouts."]

## Outro / punchline
[How does it land? The final line. The beat before the logo.]

## User flow worth showing
[The 2–3 beats of *using* the product (entry → key action → result), pulled from
Step 1 question 9. This is the strongest material the video has — the centerpiece
scenes should show the flow, not just landing-page sections. If the project is
landing-page-only, write "none — landing-page only" and rely on Key moments instead.]

## Tone
- Preset: [default / polished / yc-parody / chaotic / deadpan / cinematic / app-store]
- Creative direction: [freeform phrase, inferred or user-provided]
- Interpretation: [one sentence on how this affects pacing, writing, visual energy, and restraint]

## Format: [landscape / vertical / square] — [width]x[height]
## Duration: [target seconds]

## Visual identity (from the project)
- Background: [exact color value]
- Accent: [exact color value]
- Text: [exact color value]
- Display font: [name]
- Body font: [name]
- Strongest visual element: [what from the site to reference]

## Share copy (draft)
[One sentence for Twitter/X/LinkedIn/Discord. Punchy. Not corporate.]

## Audio direction
- Role: [warm bed / sparse professional accents / cinematic support / dense rhythmic layer / intentional silence]
- Music: [candidate track / mood / none only if disabled, missing, or intentionally silent]
- Music treatment: [start time, volume posture, fade-in/out intent, beat/swell notes]
- Music cue guidance: [preset cue file read / unavailable; list 1-3 strongCue timestamps for major moments; list beat-grid windows for sequential events]
- Audio-reactive treatment: [none / subtle / expressive; what visual qualities may respond to music energy]
- SFX posture: [sparse / moderate / dense; motion-matched; professional restraint]
- Audio-coupled moments: [visual ideas that should consider sound, e.g. typed text, beat reveal, count-up, card sequence]
- Restraint rule: [what audio must not do]

## Storyboard

### Scene 1 — [name] — [duration]s
[What's on screen. What text appears. What product material must be referenced.]
Sequential/interaction: [yes — describe what appears one by one or what interaction is simulated, e.g. "3 stat cards arrive one by one" or "cursor clicks the match button"; or none]
Audio intent: [what the sound should do emotionally]
Audio-coupled idea: [typed text, beat-aligned reveal, counter ticks, card-by-card sequence, simulated tap/swipe/type — or none]
Music: [mood, or "none" only if disabled / missing / intentionally silent]
Transition mood: [clean / hard / dramatic / soft / chaotic] → Scene 2

### Scene 2 — [name] — [duration]s
[...]
Sequential/interaction: [yes — describe it; or none]
Audio intent: [what the sound should do emotionally]
Audio-coupled idea: [type or none]
Transition mood: [mood] → Scene 3

[... continue for all scenes]

**Music mood for this video:** [upbeat / cinematic / chaotic / deadpan / parody / none only if disabled / missing / intentionally silent]
**Audio summary:** [one sentence describing the full audio arc]
```

가로는 1920×1080, 세로는 1080×1920, 정사각은 1080×1080, 30fps를 쓰세요. 사용자가 다른 크기를 요청하지 않는 한 그렇습니다.

## 장면 기획하기

기본 패턴은:
```
훅 → 공개 → 하이라이트 2-3개 → 펀치라인/아웃트로
```

하지만 응용하세요. 톤별로 맞는 장면 수는 이렇습니다:

| 톤 | 장면 수 | 페이싱 |
|---|---|---|
| `default` | 4-5 | 여유로움. 각 순간이 숨 쉴 여유. |
| `polished` | 3-4 | 장면은 적게, 정지는 길게. 절제로 보여 주는 자신감. |
| `yc-parody` | 4-5 | 구조적. 얼마나 진지하게 전달하느냐가 농담. |
| `chaotic` | 6-8 | 빠름. 일부 장면은 2초 미만. |
| `deadpan` | 3-4 | 긴 정지. 큰 빈 공간. 한 번에 한 단어. |
| `cinematic` | 4-5 | 와이드한 샷. 큰 활자. 극적인 공개. |
| `app-store` | 4-6 | 기능 카드. 깔끔한 공개. 지저분함 없음. |

## 길이 가이드

사용자가 `--duration`을 넘겼으면 장면 길이 합이 그 초가 되어야 합니다. 기획안에 그 숫자를 쓰세요. 15–25초 창을 함께 강제하지 마세요.

사용자가 `--duration`을 넘기지 않았으면 장면 길이 합이 15–25초가 되어야 합니다. 세어 보세요.

- 15초 미만: 너무 얇습니다. 장면을 더하거나 정지를 늘리세요.
- 25초 초과: 장면을 덜거나 타이밍을 조이세요.
- 대부분의 brag 영상에는 18–22초가 좋습니다.

## 읽는 시간 (페이스를 지키되 글자 희생 없이)

높은 페이스는 빠른 모션, 빠른 전환, 탄탄한 컷에서 나옵니다 — 글자를 읽기도 전에 화면에서 걷어가는 데서 나오지 않습니다. 시청자가 읽어야 하는 모든 텍스트 요소는 실제로 읽을 만큼 충분한 완전 노출·정지 시간(들어왔고 아직 나가기 전)이 필요합니다:

- 짧은 라벨이나 1–3단어 줄: 약 0.8초 정지.
- 헤드라인이나 완전한 문장: 단어당 약 0.3초, 최소 약 1.2초. 훅 줄이 가장 많이 받습니다.

그 최소선을 계획하고, 나머지는 빠르게 유지하세요: 진입과 전환은 날렵하게(0.3약 0.6초), 모션은 에너지 있게. 한 줄은 빠르게 SLAM 들어오고 HOLD할 수 있습니다 — 빠른 진입 + 충분한 정지는 펀치 있으면서도 읽히게 합니다.

기획 단계에서 설계로 없애야 할 실패 모드 두 가지:

- **장면 길이에 비해 글자가 너무 많음.** 4초 장면에는 최소선 기준으로 짧은 읽기 2–3개까지지, 6개가 아닙니다. 장면이 길이상 감당 못 할 글자를 담으면 문구를 줄이거나 장면을 나누세요 — 빨리 돌리지 마세요.
- **빠른 비트에 순차 텍스트가 착 붙음.** 비트 그리드 공개는 110+ BPM에서 약 0.5초 간격으로 떨어질 수 있습니다(이것 때문에 bicycles 스펙 행들이 급해졌습니다). 그 간격은 액센트(글로우, 점, 틱)에는 괜찮지만 읽히는 줄에는 너무 빠릅니다. 순차 *텍스트*는 각 항목을 최소선만큼 머물게 하세요: 한 비트 걸러 붙이거나, 빠르게 공개한 뒤 전체 세트를 화면에 머물게 하세요. 스토리보드에서 순차 텍스트 공개가 있으면 의도한 정지 시간을 표시하세요.

## 무엇을 보여 줄지 고르기

모든 brag 영상은 제품의 실제 무언가를 보여 줘야 합니다. 선호 순서대로 옵션:

1. **작동하는 앱의 순간을 재현** — 업로드 화면, 결과 화면, 실제 같은 내용이 든 대시보드. 랜딩 페이지만이 아니라 `app/`, `pages/`, 라우트 컴포넌트의 실제 소스를 쓰세요. 제품에 흐름이 있을 때마다 가장 설득력 있는 옵션입니다. 제품이 자기 일을 *하는* 모습이 제품이 자기 일을 *설명하는* 모습보다 낫습니다.
2. **UI 요소를 HTML로 재현** — 히어로 카드, 스와이프 UI, 진행 미터, 스탯 블록. 보여 줄 흐름이 없을 때 강력합니다.
3. **핵심 개념을 애니메이션** — 제품이 "택시를 위한 택시"라면 택시 두 대를 그려 한 대가 다른 한 대 안에 있게 하세요. 순수 그래픽이지만 아이디어에 뿌리를 둡니다.
4. **텍스트 중심 시퀀스** — 제품이 문구 중심이라면("챗봇을 위한 심리상담사") 문구가 곧 비주얼이 되게 하세요. 큰 디스플레이 활자, 최소한의 장식.

아무 영상에나 어울릴 추상 패턴, 색 워시, 일반적 모션 그래픽으로 장면을 채우지 마세요.

## 스토리보드를 사용자 흐름 쪽으로 기울이기

1단계 9번 질문에서 실제 사용자 흐름을 찾았으면 **중심 장면들은 그 흐름을 보여 줘야 합니다** — 랜딩 페이지 재현만으로는 안 됩니다.

좋은 예(작동하는 앱 장면):
- "업로드 화면 — 커서가 영상 파일을 떨어뜨린다. 파일명이 나타난다. 진행 막대가 1.2초에 0→100%를 채운다."
- "결과 썸네일 세 개가 팝인: 0:15, 0:23, 0:31. 각각 실제 같은 캡션이 붙은 세로 클립 프레임을 보여 준다."
- "받은편지함 행이 나타나고, 초록 '해결됨' 배지가 붙고, 목록 위로 밀려 나간다."

피할 예(흐름이 있는데 마케팅 장면만 쓰는 것):
- "16:9 → 9:16 변환 다이어그램" — 그건 제품이 무엇을 하는지 그린 *다이어그램*이지, 제품이 그 일을 하는 모습이 아닙니다.
- "스탯 카드 세 장: 10배 빠름 / 컷 0번 / 클립 3개" — 랜딩 페이지의 사회적 증거 행이지 제품이 아닙니다.

스탯 카드, 헤드라인 블록, 랜딩 페이지 히어로도 자리는 있습니다 — 하지만 최대 하나, 흐름을 감싸는 프레임으로만, 대체재로는 안 됩니다. 중심은 작동하는 앱입니다.

프로젝트에 앱이 없으면(랜딩 페이지만 있는 정적 사이트) 이 섹션을 건너뛰고 대신 랜딩 페이지의 가장 강한 비주얼을 재현하세요.

## 상호작용과 순차 공개 순간 찾기

스토리보드를 쓰기 전에 물어보세요: **이 제품에 하나씩 나타날 수 있는 것, 또는 시뮬레이션할 수 있는 동작이 있는가?**

이것들은 brag 영상에서 가장 효과적인 순간에 듭니다 — 제품이 슬라이드 덱이 아니라 살아 있고 진짜처럼 느껴지게 합니다. 찾을 것:

- **순차 공개** — 기능 카드, 스탯, 목록 항목, 매치 결과, 프로필 카드, 메뉴 옵션, 또는 제품이 세트로 보여 주는 것. 하나씩 나타나게 설계해 소리와 모션이 각 도착을 강화하게 하세요. 이건 스토리보드 결정이지 오디오의 나중 생각이 아닙니다.
- **시뮬레이션된 상호작용** — 제품에 스와이프, 클릭, 타이핑, 선택, 토글이 있으면 보여 주세요. 버튼을 클릭하는 커서, 카드 위 스와이프 제스처, 필드에 입력되는 텍스트가 정적인 목업을 시연으로 바꿉니다. 제스처가 스토리보드에 있으면 소리가 자동으로 동작에 맞춰집니다.

장면에 이 중 하나라도 있으면 장면 설명에 명시적으로 적으세요:
- 좋음: "말 프로필 세 개가 하나씩 슬라이드로 들어오고, 각각 카드 사운드가 난다"
- 좋음: "Thunder 프로필 카드에 오른쪽 스와이프를 시뮬레이션한다"
- 좋음: "훅 줄이 키보드 소리와 함께 한 글자씩 타이핑된다"
- 피함: 모호하게 두고 Hyperframes가 알아서 리듬을 넣기를 바라는 것

Hyperframes는 두 패턴 모두 잘 구현할 수 있습니다 — 하지만 기획안이 무엇이 어떤 순서로 나타나는지, 상호작용이 시뮬레이션되는지를 규정할 때만입니다. 기획안이 계약입니다.

## 오디오 기획

기획안에서 음악 방향을 정하세요. 정확한 효과음 파일 선택과 정확한 타임스탬프는 컴포지션 중 Hyperframes에 맡기세요. 효과음은 실제 비주얼 구현에 맞아야 하기 때문입니다.

기본 자세: 오디오를 포함합니다. 사용자가 `--no-music` / `--no-sfx`를 넘겼거나, 자산이 없거나, 침묵이 콘셉트의 일부임을 명시하지 않는 한 음악 베드와 세련된 효과음 몇 개를 고르세요.

각 장면마다 의도한 오디오 역할과 오디오와 엮일 만한 기회를 적으세요:

형식: `Audio-coupled idea: Hyperframes가 타이핑 애니메이션을 쓰면 은은한 키 틱으로 훅을 타이핑한다.`

오디오 리액티브 비주얼은 무엇이 반응하고 얼마나 절제되어야 하는지 적으세요. 예: `Audio-reactive treatment: subtle; 음악 RMS/베이스로 히어로 글로우와 제품 카드 프레즌스가 살짝 숨 쉬게 하고, 파형 막대는 넣지 않는다.`

사용자가 특정 사운드를 명시적으로 요청했거나 매핑이 불가피한 경우가 아니면 `brag-plan.md`에 정확한 효과음 파일명을 요구하지 마세요. 순간 유형과 의도를 선호하세요.

Hyperframes는 영상을 매끄럽고 프로답게 만드는 정확한 파일, 밀도, 타임스탬프를 고를 창작 자유가 있습니다.

톤이 절제를 요구하면 오디오를 과하게 규정하지 마세요. `yc-parody`나 `deadpan`에는 더 적고 조용한 큐를 쓰되, 오디오 없음보다는 다듬어진 절제를 선호하세요.

## 음악 큐 가이드

이제 어떤 트랙이든 비트/큐 싱크가 가능합니다(`audio.md` → "Beat and cue sources" 참고): 번들 트랙에는 미리 계산된 프리셋이 있고, 커스텀 트랙은 컴포지션 시점에 `analyze_music_cues.py`(풍부함, Python 필요) 또는 `npx hyperframes beats`(간단함, 무의존성)로 큐를 얻습니다. 기획안에서 음악을 고르면 `brag-plan.md`에 간결한 `Music cue guidance` 섹션을 넣으세요:

- 트랙, 그리고 프리셋이 있으면 그 템포.
- 주요 비주얼 순간에 맞출 강한 큐 타임스탬프 1–3개 — 번들이면 프리셋에서, 아니면 "컴포지션 시점에 감지 예정"이라고 적기.
- 스토리보드의 순차 공개용 비트 그리드 창.
- 톤이 deadpan, yc-parody 또는 조용한 편이면 절제 메모.

큐 소스, JSON 스키마, 비트 싱크 허용 오차는 `audio.md`를 보세요.

효과음이 켜져 있으면 유력한 사운드 기회를 적되 정확한 파일명은 Hyperframes에 맡기세요. Hyperframes는 컴포지션 중 스킬의 `sfx-analysis.md`를 써야 합니다.

## 핸드오프 자세

- 좋음: "Thunder의 프로필과 건초 태그로 스와이프 카드를 재현한다."
- 좋음: "소스 사이트의 앰버/다크 팔레트와 세리프 헤드라인 느낌을 쓴다."
- 좋음: "스탯 공개는 데드팬 스타트업 지표 슬라이드처럼 느껴져야 한다."
- 피함: "이 선택자와 이 이징으로 GSAP 타임라인을 쓴다."
- 피함: "이 정확한 HTML 구조를 쓴다."
- 피함: "이 특정 런타임 URL을 불러온다."

## 전환 어휘

톤에 맞게 전환을 고르세요:

| 톤 | 선호 전환 |
|---|---|
| `default` | 크로스페이드, 깔끔한 와이프 |
| `polished` | 부드러운 크로스페이드, 슬라이드 |
| `yc-parody` | 하드 컷, 최소한 |
| `chaotic` | 하드 컷, 플래시, 줌 |
| `deadpan` | 느린 크로스페이드, 긴 정지 |
| `cinematic` | 극적인 와이프, 크로스페이드 |
| `app-store` | 슬라이드, 매끄러운 와이프 |
