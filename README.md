# 잠깐야구 — 채널 소개 페이지

출퇴근길 잠깐 보는 KBO 브리핑 **잠깐야구**의 소개용 정적 웹사이트입니다.
서버·데이터베이스 없이 `index.html` 하나와 이미지 폴더(`assets/`)만으로 동작하고, **GitHub Pages**에 그대로 올려 무료로 공개할 수 있습니다.

---

## 1. 폴더 구성

```
jamkkan-yagu-site/
├── index.html          ← 페이지 전체 (스타일·스크립트 모두 이 파일 안에 있음)
├── README.md           ← 이 설명서
└── assets/
    ├── logo.webp / logo.png        채널 로고 (히어로 배지·헤더·카드)
    ├── logo-192.webp               작은 로고
    ├── favicon.ico / favicon-32.png / favicon-64.png / apple-touch-icon.png
    ├── banner.webp / banner.jpg    문구 없는 원본 배너 (히어로 배경)
    └── og-cover.jpg                링크 공유 미리보기용 배너 (1200×675)
```

- 모든 이미지 경로는 `./assets/...` **상대경로**라서 `https://아이디.github.io/저장소이름/` 같은 하위 주소에서도 깨지지 않습니다.
- 외부 CDN·폰트·스크립트를 불러오지 않습니다. 인터넷 없이 `index.html`을 더블클릭해도 그대로 보입니다.
- 이미지는 **잠깐야구 자체 로고·배너만** 사용했습니다. 경기 영상·선수 사진·구단 로고는 없습니다.

---

## 2. 내 컴퓨터에서 먼저 보기

`index.html` 파일을 더블클릭하면 브라우저에서 바로 열립니다.
(주소창에 `file:///...`로 뜨는 것은 정상이고, GitHub Pages에 올리면 `https://...` 주소가 됩니다.)

---

## 3. GitHub Pages에 올리기 (3단계)

처음이어도 아래 순서대로만 하면 됩니다. 준비물은 GitHub 계정 하나면 충분합니다.

### 1단계 — 빈 저장소 만들기

1. GitHub 오른쪽 위 **+** → **New repository** 클릭
2. **Repository name**에 원하는 영문 이름 입력 (예: `jamkkan-yagu`)
3. 공개 범위는 **Public** 선택 (무료 계정에서 Pages를 쓰려면 Public이어야 합니다)
4. 아래 **Add a README file**, **.gitignore**, **license**는 아무것도 체크하지 말고 **Create repository** 클릭

### 2단계 — 파일 올리기 (둘 중 편한 방법 하나)

**방법 A · 웹에서 끌어다 놓기 (가장 쉬움)**

1. 새로 만든 저장소 화면 가운데의 **uploading an existing file** 링크 클릭
2. 이 폴더(`jamkkan-yagu-site`) 안의 **`index.html`, `README.md`, `assets` 폴더**를 통째로 끌어다 놓기
   - `assets` 폴더째 넣어야 이미지 경로가 맞습니다. 파일만 꺼내지 마세요.
3. 아래 **Commit changes** 클릭

**방법 B · 명령어로 올리기 (익숙한 경우)**

```bash
cd jamkkan-yagu-site
git init
git add .
git commit -m "잠깐야구 소개 페이지"
git branch -M main
git remote add origin https://github.com/<내 깃허브 아이디>/<저장소 이름>.git
git push -u origin main
```

### 3단계 — Pages 켜기

1. 저장소 상단 **Settings** → 왼쪽 메뉴 **Pages**
2. **Build and deployment**에서
   - **Source**: `Deploy from a branch`
   - **Branch**: `main` / 오른쪽 폴더는 `/ (root)` 선택 → **Save**
3. 1~2분 기다린 뒤 **Visit site**를 누르거나 아래 주소를 엽니다.

```
https://<내 깃허브 아이디>.github.io/<저장소 이름>/
```

> 예: 아이디가 `choi`이고 저장소가 `jamkkan-yagu`라면 → `https://choi.github.io/jamkkan-yagu/`
>
> 저장소 이름을 `<아이디>.github.io`로 만들면 주소는 `https://<아이디>.github.io/`가 됩니다.

나중에 내용을 고칠 때는, 웹에서 그 파일을 다시 업로드(또는 수정)하고 **Commit changes**만 누르면 1~2분 안에 페이지에 반영됩니다.

---

## 4. 채널 링크 연결하기 — `CONFIG` 한 곳만 고치기

`index.html` 맨 아래 `<script>`의 첫 부분에 있습니다.

```js
const CONFIG = {
  youtube:   "https://youtube.com/@jamkkan_baseball",   // 예: "https://www.youtube.com/@잠깐야구"
  instagram: "https://www.instagram.com/jamkkan_baseball",   // 예: "https://www.instagram.com/잠깐야구"
  email:     "shchoi220913@gmail.com"    // 예: "hello@example.com"
};
```

> 현재는 위처럼 세 값이 모두 연결된 상태라 `준비 중` 배지가 보이지 않고 버튼이 바로 동작합니다. 주소를 바꾸려면 같은 자리의 값만 고치면 됩니다.

| 항목 | 채우면 이렇게 바뀝니다 |
| --- | --- |
| `youtube` | 헤더의 **구독하기**, 히어로·하단의 **유튜브에서 보기** 버튼이 새 탭으로 유튜브를 엽니다. 옆에 붙어 있던 `준비 중` 배지가 사라집니다. |
| `instagram` | 하단의 **인스타그램에서 보기** 버튼이 새 탭으로 인스타그램을 엽니다. `준비 중` 배지가 사라집니다. |
| `email` | 하단의 **문의 이메일 복사** 버튼이 주소를 클립보드에 복사하고 토스트로 알려 줍니다. `준비 중` 배지가 사라집니다. |

- 비워 두면(`""`) 버튼을 눌렀을 때 **“링크가 연결되면 여기서 바로 열립니다.”** 같은 안내가 잠깐 뜹니다. 없는 주소를 지어내지 않아도 페이지가 자연스럽게 보입니다.
- 주소는 `http://` 또는 `https://`로 시작하는 전체 주소를 넣으세요.
- 수정 후 저장 → GitHub에 다시 올리면(또는 Commit) 반영됩니다.

### 링크 공유 미리보기 이미지 (선택)

`index.html` 위쪽 `<head>`에 있는 이 두 줄은, 카카오톡·디스코드 등에 링크를 붙였을 때 나오는 미리보기 이미지입니다.

```html
<meta property="og:image" content="assets/og-cover.jpg">
```

배포 후에는 아래처럼 **전체 주소**로 바꿔 두면 미리보기 이미지가 어디서나 잘 나옵니다.

```html
<meta property="og:image" content="https://<아이디>.github.io/<저장소>/assets/og-cover.jpg">
```

---

## 5. 내용 고치기

| 바꾸고 싶은 것 | 위치 (`index.html` 안) |
| --- | --- |
| 에피소드 한 편 추가·수정 | `<!-- ================= EPISODES ================= -->` 아래 `<article class="ep-row" data-cat="...">` 한 덩어리를 복사해 고치기 |
| 에피소드 분류 | `data-cat` 값 — `hit`(타격) · `pit`(투수) · `run`(주루·수비) · `team`(팀·가치) |
| 필터 옆 편수 | 자동으로 다시 셉니다. (JS가 `.ep-row` 개수를 세어 `data-count` 자리에 표시) |
| 시리즈 카드 | `<!-- ================= SERIES ================= -->` 아래 `.series-card` |
| 발행 루틴 | `<!-- ================= SCHEDULE ================= -->` 아래 `.sched-card` |
| 제작 원칙 | `<!-- ================= PRINCIPLES ================= -->` 아래 `.principle` |
| 뒤집히는 카드의 앞·뒷면 문구 | `id="flipCard"` 안 `.face-front` / `.face-back` |
| 색상 | `<style>` 맨 위 `:root { --gold: ...; --emerald: ...; --navy-900: ...; }` |

> 에피소드 목록은 2026-12-31 기준 Google Drive `잠깐야구 / 2026-27 비시즌 / EP1~EP11` 폴더와 `잠깐야구 비시즌 콘텐츠 체크리스트` 편성표(81편)에서 확인한 내용만 담았습니다. 새 편이 나오면 위 표에 따라 한 줄씩 추가하면 됩니다.

---

## 6. 자주 걸리는 것

- **페이지가 404로 뜨면** — Settings → Pages에서 Branch가 `main` / `/ (root)`로 저장됐는지, 저장소가 Public인지 확인하고 1~2분 더 기다려 보세요.
- **이미지가 깨지면** — `index.html`과 같은 위치에 `assets` 폴더가 그대로 올라갔는지 확인하세요. (폴더 이름은 소문자 `assets`)
- **수정이 안 보이면** — 브라우저 새로고침(`Ctrl/Cmd + Shift + R`)으로 캐시를 지워 보세요.
- **한글이 다른 폰트로 보이면** — 이 페이지는 기기에 설치된 한글 폰트(Pretendard가 있으면 우선, 없으면 Apple SD Gothic Neo / Noto Sans KR / Malgun Gothic)를 순서대로 사용합니다. 어느 기기에서도 비슷하게 보입니다.

---

© 2027 잠깐야구 · KBO 공식 기록 기반 자체 제작 데이터 브리핑
