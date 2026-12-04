# NEONDELVE (네온델브) — 한국어판

**채굴하고, 건설하고, 제작하고, 어둠에서 살아남아라.**

온통 빛나는 ASCII 문자로 그려지는 횡스크롤 샌드박스 게임입니다. 신스웨이브 하늘, 생체발광 동굴, 밤이면 나타나는 네온 크리처가 있는 세계에서 4개의 바이옴을 파고 내려가며, 더 단단한 광석을 부술 커터를 제작하고, 네온 비컨을 설치해 어둠 속 괴물을 막아내야 합니다.

이 저장소는 [hatedeb19-sudo/neondelve](https://github.com/hatedeb19-sudo/neondelve)의 **비공식 한국어 번역 포크**입니다. 원작 README는 [README.en.md](README.en.md)에 그대로 보존되어 있습니다.

**[▶ 브라우저에서 바로 플레이](https://sigco3111.github.io/neondelve/)** (설치 불필요). 또는 `index.html`을 다운로드해 여세요.

## 스크린샷 (한국어판)

![타이틀 화면](shots/ko-1-title.png)
![밤: 루멘 캐노피 지하를 파는 중](shots/ko-2-night.png)
![화물 + 제작기 화면](shots/ko-3-cargo.png)
![일시정지 화면](shots/ko-4-pause.png)

원작 스크린샷(영문): [1](shots/1-title.png) · [2](shots/2-sunset.png) · [3](shots/3-night.png) · [4](shots/4-caves.png)

## 조작법

| 키 | 동작 |
| --- | --- |
| `A` / `D` | 이동 |
| `W` / `Space` | 점프, 위로 수영 |
| 마우스 왼쪽 | 채굴, 공격 |
| 마우스 오른쪽 | 블록 설치, 먹기 |
| `1`–`9` / 휠 | 핫바 |
| `E` | 화물 + 제작기 (레시피를 Shift+클릭하면 최대 수량 제작) |
| `Esc` | 일시정지 |

## 진행 방법

**섬유 줄기**를 때려 **신스 판자**를 얻고, **그리드 현무암**을 캐서 **카본 커터**(티어 1)를 만드세요. 그러면 **볼트 광맥**을 캘 수 있고, **볼트 리퍼**(티어 2), **플라스마 광맥**, **플라스마 보어**(티어 3)를 거쳐 마침내 깊은 곳의 **에테르 광맥**까지 도달합니다.

밤의 크리처는 새벽이 되면 사라지고, 네온 비컨 근처에서는 생성되지 않습니다. 커패시터 진드기는 조심하세요. 폭발하면 지형도 당신도 함께 날아갑니다.

## 한국어판 변경 사항

- 블록 17종, 아이템 12종, 크리처 4종, 바이옴 4종의 이름과 팁 6개, 타이틀·HUD·화물·제작기·일시정지·사망 화면 등 모든 UI 문자열을 한국어로 번역했습니다.
- 블록/아이템 ID와 세이브 키는 원본 그대로라 원작과 세이브가 호환됩니다.
- JetBrains Mono에는 한글 글리프가 없어, 픽셀 감성이 어울리는 **Galmuri11**(실버오픈폰트라이선스 OFL 1.1, [quiple/galmuri](https://github.com/quiple/galmuri))을 한글 표기용으로 함께 담았습니다(`assets/fonts/`, 라이선스 전문 포함). 영문·숫자는 기존 JetBrains Mono, 한글은 Galmuri11로 렌더링됩니다.
- 세계를 그리는 ASCII 글리프와 게임 로직, 색상, 난이도는 원작과 동일합니다.

## 기술 정보

- 단일 자급자족 `index.html` — 서버 없이 `file://`로도 실행됩니다.
- 월드 생성, 플러드필 조명, 물리, 크리처 AI, 액체, 제작, 세이브/로드, CRT 블룸 렌더러를 포함한 순수 바닐라 JS 엔진(캔버스)입니다.
- 월드 콘텐츠(블록·아이템·레시피·크리처·바이옴·팁)는 `content.json`에 데이터로 분리되어 있고, `node build.js`가 템플릿(`src/template.html`)에 인라인해 `index.html`을 생성합니다.
- 테스트 훅: `index.html#play&seed=42&t=0.6&kit=1` — 타이틀을 건너뛰고 시드와 시간대를 지정하며 도구 세트를 지급합니다.

## 원작 제작 과정 (원작 README 기준)

두 AI 에이전트가 함께 만든 게임입니다.

- **Antigravity (Gemini 4 Neon)** — `content.json`의 월드 콘텐츠 설계 + 엔진 리뷰(버그 리포트가 수정 라운드로 이어짐).
- **Claude Code (Claude Opus 5.5)** — `src/template.html`의 엔진 작성.

Antigravity에 준 프롬프트와 원본 응답이 저장소에 보존되어 있습니다(`prompt_*.txt`, `agy_*.txt`).

## 라이선스 및 크레딧

- 원작: [hatedeb19-sudo/neondelve](https://github.com/hatedeb19-sudo/neondelve). 원 저장소에 LICENSE 파일이 없어, 이 한국어판은 **비공식 번역본**입니다. 원작자가 삭제를 요청하면 비공개로 전환합니다.
- 원작 크레딧: 엔진 Claude (Opus 5.5) · 월드 콘텐츠 Antigravity (Gemini 4 Neon).
- 한국어 번역: [sigco3111](https://github.com/sigco3111)
- Galmuri11 폰트: SIL Open Font License 1.1 ([전문](assets/fonts/OFL.txt)).
