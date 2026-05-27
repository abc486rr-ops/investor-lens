# 5인의 거장이 보는 지금 시장 (Investor Lens)

> 같은 시장을 5명의 세계적 투자자(워런 버핏 · 피터 린치 · 레이 달리오 · 캐시 우드 · 하워드 막스) 관점으로 다시 보는 단일 페이지 웹 대시보드.

**라이브 페이지**: GitHub Pages 활성화 후 자동 생성됨 (예: `https://USERNAME.github.io/REPO/`)

## 구조

```
.
├── index.html                       # 메인 페이지 (Tailwind CDN + 바닐라 JS)
├── data/
│   ├── market_snapshot.json         # 시장 데이터 (지수, 금리, 금, 한국 시장)
│   └── investor_decisions.json      # 5인의 매수/보유/매도 판단
└── research/                        # 5인 투자 철학 상세 리서치
    ├── 01_buffett.md
    ├── 02_lynch.md
    ├── 03_dalio.md
    ├── 04_wood.md
    └── 05_marks.md
```

`index.html`은 JSON 데이터를 임베드한 정적 페이지이므로 별도 빌드/서버 없이 동작합니다.

## 로컬 미리보기

```bash
# Python 3
python3 -m http.server 8000
# → http://localhost:8000/
```

## GitHub Pages 배포

1. 이 폴더를 새 GitHub 저장소(public)로 push.
2. 저장소 Settings → Pages → Source: `Deploy from a branch` → Branch: `main` / `/(root)` → Save.
3. 1-2분 후 `https://USERNAME.github.io/REPO/` 에서 접속 가능.

## 아임웹에 임베드하는 법

아임웹 에디터 → 코드 추가 위젯 (또는 자유 위젯) → 아래 HTML 삽입:

```html
<iframe
  src="https://USERNAME.github.io/REPO/"
  width="100%"
  height="2600"
  frameborder="0"
  style="border:0; border-radius:12px;"
  loading="lazy"></iframe>
```

`USERNAME/REPO` 부분은 실제 본인 GitHub 경로로 변경하세요.

## 데이터 업데이트 (Phase A: 수동)

`data/*.json` 파일을 직접 수정해 commit/push하면 GitHub Pages가 자동 반영합니다.

다만 `index.html`이 JSON 데이터를 임베드한 형태이므로, JSON 변경 후 `index.html` 의 `const DATA = [...]` / `const MARKET_CONTEXT = "..."` 부분도 함께 업데이트해야 합니다.

> Phase B(자동화): GitHub Actions로 매일 시장 데이터를 fetch하여 JSON·HTML 자동 갱신 — 별도 셋업 단계에서 추가.

## 면책

본 페이지는 교육·시각화 목적이며 투자 권유가 아닙니다. 매수/매도 결정은 본인 책임입니다.
