# 4단계: 검증, 렌더, 전달

## 검증

```bash
cd <output-dir>/composition
npx hyperframes check   # brag의 렌더 전 유일한 게이트 — 보고되는 모든 오류를 고치세요
```

모든 오류를 고치세요. `check`는 brag의 렌더 전 유일한 게이트입니다 — 실행해서 보고되는 것을 모두 고치세요. WCAG 대비 실패도 포함입니다(경고가 아니라 오류로 게이트됩니다). 각 대비 발견에는 준수하는 색 제안이 함께 오니, 적용하거나 팔레트 계열 안에서 조정하고 `check`를 다시 실행하세요 — 대부분의 수정은 스크린샷이 필요 없습니다. 실제 텍스트에는 요소별 대비 예외구가 없습니다. 유일한 우회는 WCAG 검사 전체를 건너뛰는 `check --no-contrast`(전부 아니면 전무)이며, 경계선 요소 하나를 허용하는 방법이 아닙니다. 정확한 대비 임계값, 레이아웃 예외구, 보고 세부는 현재 hyperframes-cli의 `check` 가이드를 따르세요. `check`의 레이아웃 패스는 "모든 텍스트를 읽히게" 창작 법칙을 뒷받침합니다 — 보고되는 넘침을 고치세요.

대비 커버리지도 읽어 보세요. 컴포지션에 보이는 DOM 텍스트가 있는데 `0/0 text checks`가 보고되거나 검사된 요소가 0개면, `check`가 "passed"를 출력해도 대비는 검증되지 않은 것입니다. `npx hyperframes check --json`과 샘플 프레임을 살펴 무엇이 건너뛰어졌는지 찾으세요. 지원되지 않는 `oklch()` 색이 원인이면 해당 색을 동등한 sRGB hex 또는 `rgb()` 값으로 바꾸고, 팔레트가 여전히 맞는지 확인하고, `check`를 다시 실행하세요. 기대한 텍스트가 실제로 감사되고 대비 발견이 해결된 뒤에만 계속하세요. `--no-contrast`는 이 게이트를 충족하지 않습니다.

렌더 전 시각적 감 확인용으로 원하면 핵심 프레임을 캡처하세요:

```bash
npx hyperframes snapshot   # PNG 핵심 프레임
```

## 미리 보기

```bash
npx hyperframes preview
```

미리 보기가 실행 중이라고 사용자에게 알리고 localhost URL을 주세요. 렌더 전에 확인해 보라고 권하세요.

사용자가 승인하거나 렌더를 요청하면:

## 렌더

```bash
npx hyperframes render --output ../brag.mp4
```

`<output-dir>/brag.mp4`(컴포지션 디렉터리에서 한 단계 위)로 출력됩니다.

빠른 반복 렌더:
```bash
npx hyperframes render --quality draft --output ../brag.mp4
```

최종 전달:
```bash
npx hyperframes render --quality delivery --output ../brag.mp4
```

## 포스터 프레임 고르기

포스터는 영상이 재생되기 전에 보이는 스틸입니다 — 유휴 상태이거나 아직 재생하지 않았을 때 누구나 첫눈에 보는 것입니다. 날 첫 프레임이나 임의의 타임스탬프에 맡기지 마세요. 페이드, 전환 중간, 빈 인트로 배경, 반쯤 렌더된 텍스트에 걸립니다.

이 컴포지션을 직접 만들었으니 가장 강한 순간과 그것이 정확히 언제 오는지 이미 압니다 — 훅 줄, 히어로 공개, 마지막 로고. 그 비트의 **정지된** 지점을 고르세요: 텍스트가 다 들어오고, 나가기 전(스토리보드 타이밍이 안전 창을 알려 줍니다). 그런 다음 그 프레임 하나를 ffmpeg로 원본 해상도로 추출하세요. `<output-dir>/composition`에서:

```bash
# 가장 강한 정지 비트의 타임스탬프를 쓰세요, 예: 3.2s
ffmpeg -ss 3.2 -i ../brag.mp4 -frames:v 1 -q:v 2 ../brag.jpg
```

그 자체로 올릴 만한 프레임을 목표로 하세요("실물을 보여 주기" 법칙 — 어느 정지 프레임이든 공유할 만해야 합니다). 뽑은 프레임이 전환이나 애니메이션 중간에 걸리면 타임스탬프를 몇 십분의 일 초 움직여 다시 추출하세요.

### 포스터를 0번 프레임으로 굽기

맨 `.mp4`에는 `poster` 속성이 없습니다 — 모든 플레이어와 플랫폼이 자기 유휴 썸네일을 고르고, 거의 모두 **0번 프레임**을 잡습니다. Slack, Twitter/X, Discord는 서버에서 썸네일을 다시 만들며 내장 커버 아트 메타데이터를 무시합니다. 그래서 모든 곳의 유휴 이미지를 확실히 제어하는 유일한 방법은 0번 프레임 자체가 포스터가 되게 하는 것입니다.

**0번 프레임의 픽셀만** `brag.jpg`로 교체하고 다른 모든 프레임과 타이밍은 그대로 두세요 — 같은 길이, 같은 프레임 수, 오디오는 그대로 통과. 30fps에서 포스터는 인트로가 흐르기 전 1/30초 보이므로 재생 중에는 감지되지 않지만 모든 썸네일 수집기가 보는 것입니다. `<output-dir>`에서:

```bash
ffmpeg -y -i brag.mp4 -i brag.jpg \
  -filter_complex "[0:v][1:v]overlay=0:0:enable='eq(n,0)'[v]" \
  -map "[v]" -map "0:a?" -c:v libx264 -crf 18 -preset slow -pix_fmt yuv420p \
  -c:a copy -movflags +faststart brag.poster.mp4 \
  && mv brag.poster.mp4 brag.mp4
```

포스터(`brag.jpg`)는 같은 렌더에서 뽑았으니 영상과 크기가 같고, 오버레이가 정확히 맞습니다. `brag.jpg`를 옆에 두세요 — 업로드를 받는 플랫폼(Instagram, TikTok, YouTube, Facebook, LinkedIn 포스트 에디터)의 커스텀 썸네일 자산이자, brag를 임베드하는 `<video>`(갤러리 카드, 사용자 사이트)의 `poster="brag.jpg"` 이미지입니다.

## 공유 문구 쓰기

`<output-dir>/share-copy.txt`를 쓰세요.

공유 문구는:
- 최대 1–3문장
- Twitter/X, LinkedIn, Discord에 그대로 올릴 수 있게
- 프로젝트에 구체적으로 — "공유하게 되어 신나요" 같은 일반 문구 없이
- brag 영상 톤에 맞게

`share-copy.txt`가 표준 단일 캡션입니다. 멀티 플랫폼 변형, 긴 런칭 노트, Product Hunt 문구를 이 파일에 넣지 마세요.

변형이 유용하면 별도 선택 파일에 쓰세요:

```text
<output-dir>/share-copy-variants.md
```

### 톤별 공유 문구

**`default`:**
```
Made [App Name]. It's [what it does, in the project's own absurd terms].
[The best line from the product.]
```

**`polished`:**
```
Introducing [App Name]: [clean one-liner from the site].
Built with [stack if notable].
```

**`yc-parody`:**
```
We built [App Name] to solve [problem stated completely seriously].
[Deadpan feature or stat.]
```

**`chaotic`:**
```
[ALL CAPS CLAIM].
[App Name] is [wildly overstated description].
Link below.
```

**`deadpan`:**
```
I made [App Name].
It [what it does].
```

**`cinematic`:**
```
[App Name].
[Tagline from the site, verbatim or lightly adapted.]
```

**`app-store`:**
```
[App Name] is now live.
[Feature 1], [Feature 2], and [Feature 3] — all in one place.
```

### 예시: Taxi for Taxis

```
Every day, taxis carry us. But who carries the taxis?
Taxi for Taxis: the ride-hailing app for ride-hailing assets.
Available in 12 metros.
```

## 최종 출력 구조

이 단계가 끝나면 `<output-dir>/`에는 다음이 있어야 합니다:

```
<output-dir>/
  brag.mp4                — 렌더된 영상
  brag.jpg                — 포스터(베스트 프레임, <video poster>용)
  brag-plan.md            — 기획안과 스토리보드
  composition-brief.md    — Hyperframes 핸드오프 브리프
  share-copy.txt          — 공유 캡션
  composition/            — Hyperframes 프로젝트
    index.html
    ...
```

## 사용자에게 알리기

모두 끝난 뒤 사용자에게 알리세요:
- 영상이 어디 있는지(`<output-dir>/brag.mp4`)
- 공유 문구가 어디 있는지
- 영상이 창작적으로 무엇을 하는지 한 문장
- 선택: 장면 하나를 다시 굴리기, 톤 바꾸기, 다른 앵글 시도해 보기를 제안
