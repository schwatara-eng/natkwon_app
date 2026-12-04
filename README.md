<div align="center">

<sub>SLIDE 01 / 09</sub>

# 📖 낱권

### 키워드에서 시작해, 책 한 권을 만든다.

이름·소재·분야만 넣으면 AI가 기획하고 쓰고, 분야별 판형으로 조판까지 하는 AI 출판 웹앱

`HTML` · `CSS` · `JavaScript` · `Node.js` · `Gemini` · `Supabase` · `Vercel`

[낱권 이용하기](https://natkwonapp.vercel.app/)

</div>

<br>

---

<sub>SLIDE 02 / 09</sub>

## 🔎 무엇을 하나

> **주인공 이름과 이야기 소재를 넣고 분야를 고르면, AI가 기획과 원고를 만든다.**

생성된 글은 분야별 판형으로 조판되어 표지와 본문을 웹에서 읽는다.
로그인하면 만든 책을 **내 책장**에 모아 두고, 미완성 원고나 그림을 이어서 만든다. 완성된 책은 **PDF**로 내려받는다.

```
입력 → 기획·원고 생성 → 판형 조판 → 내 책장 저장 → PDF 다운로드
이름·소재·분야   Gemini        분야별 판형     Google 로그인    html2canvas · jsPDF
```

<br>

---

<sub>SLIDE 03 / 09</sub>

## 📚 만들 수 있는 책 — 다섯 분야

<div align="center">

| 분야 | 열람 화면의 판형 | 제작 흐름 |
| :--- | :--- | :--- |
| **소설** | A5 148 × 210 mm | 1~2장을 먼저 읽고 나머지를 이어서 집필 |
| **에세이** | 사륙판 128 × 188 mm | 1인칭 산문 1~2편을 먼저 읽고 나머지를 이어서 집필 |
| **시** | 시집판 125 × 200 mm | 4편을 먼저 만들고 12편까지 완성 |
| **동화** | 135 × 195 mm | 이야기 설계·심사·집필·교정 후 표지와 장면 삽화 생성 |
| **그림책** | 정사각 215 × 215 mm | 글을 먼저 완성한 뒤 표지와 펼침면 삽화 생성 |

</div>

<br>

---

<sub>SLIDE 04 / 09</sub>

## 🧰 주요 기능

| 기능 | 내용 |
| :--- | :--- |
| **책 만들기** | 첫 화면에서 이름·소재·분야를 입력한다. 진행 단계가 표시되고, 중단한 작업은 저장된 단계부터 다시 시작한다 |
| **책 미리보기** | 분야별 예시를 본다. 열람 창에서 한 면 ↔ 펼침면 전환, 페이지 이동·확대·전체 화면 |
| **내 책장** | Google 계정으로 로그인해 저장된 책을 읽고, 제목·소개를 고치거나 미완성 책을 이어서 만든다 |
| **PDF 다운로드** | 표지·차례·본문을 열람 화면과 같은 조판으로 담는다. 만드는 동안 진행 쪽수를 표시한다 |
| **히어로 배경 영상** | PC·모바일에서 무음 자동재생을 시도한다. 차단되면 재생 버튼, 움직임 줄이기·데이터 절약 설정에서는 정지 이미지 |
| **관리자** | 회원·책 목록, 기획 시작·책 저장 집계, 일반 회원별 하루 한도 관리. 오류·중단 기록은 Supabase에 기록용 테이블을 설정하면 확인 |

<br>

---

<sub>SLIDE 05 / 09</sub>

## 🖨️ 완성된 책 PDF로 저장하기

**1.** Google 계정으로 로그인한 뒤 **마이페이지 → 내 책장**을 연다

**2.** 완성된 책 카드의 **PDF 다운로드**를 누른다 — 동화·그림책은 글과 그림을 모두 완성하면 버튼이 나타난다

**3.** 쪽별 생성이 끝나면 **책 제목을 파일명**으로 한 PDF가 저장된다

> 📐 PDF는 장르별 판형으로 생성된다.
>
> ⚠️ 화면을 이미지로 담는 방식이라 글자 선택·검색에는 제한이 있다. 그림을 불러오거나 PDF를 만드는 중 오류가 나면 안내 문구를 확인하고 다시 시도한다.

<br>

---

<sub>SLIDE 06 / 09</sub>

## 🛠️ 사용 기술

| 영역 | 구성 |
| :--- | :--- |
| 화면·조판 | HTML, CSS, JavaScript |
| 원고·삽화 생성 | Gemini, 선택적으로 Cloudflare Workers AI |
| 로그인·저장 | Supabase Auth, PostgreSQL, Storage |
| PDF 생성 | html2canvas, jsPDF |
| 서버·배포 | Node.js, Vercel 서버리스 API |

<sub>PDF 도구는 저장소의 `vendor/`에 포함되어 있고, 다운로드 버튼을 누를 때 불러온다.</sub>

<br>

---

<sub>SLIDE 07 / 09</sub>

## 💻 로컬 실행 · 생성 연결

Node.js와 Git이 필요하다. 별도의 패키지 설치나 빌드 과정은 없다. VS Code 터미널에서 순서대로 실행한다.

```powershell
git clone https://github.com/schwatara-eng/natkwon_app.git
cd natkwon_app
node dev-server.js
```

터미널에 주소가 뜨면 [http://localhost:3000](http://localhost:3000)을 연다. 첫 화면과 예시 책은 바로 보인다. 끄려면 `Ctrl+C`.

**로그인과 실제 책 생성은 아래 연결을 마친 뒤 쓴다**

**1.** Supabase SQL Editor에서 [supabase-schema.sql](supabase-schema.sql)을 실행한다 — 회원·책·생성 기록 테이블과 삽화 저장용 공개 버킷 `book-images`가 만들어진다

**2.** Supabase Auth에서 Google 로그인을 설정한다

| 설정 | 값 |
| :--- | :--- |
| Authentication → URL Configuration → **Redirect URLs** | `http://localhost:3000/` · `https://natkwonapp.vercel.app/` |
| **Site URL** (배포 서비스의 기본 로그인 복귀 주소) | `https://natkwonapp.vercel.app` |

**3.** 프로젝트 폴더에 `.env.local`을 만들고 값을 넣은 뒤 서버를 다시 실행한다

```dotenv
GEMINI_API_KEY=
SUPABASE_URL=
SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=

# 관리자 기능이 필요할 때 입력
ADMIN_EMAILS=
```

| 변수 | 쓰임 |
| :--- | :--- |
| `ADMIN_EMAILS` | 관리자 Google 계정 이메일. 여러 계정은 쉼표로 구분 |
| `DEFAULT_DAILY_LIMIT` | 일반 회원의 기본 한도. 기본값은 하루 3권 |
| `IMAGE_PROVIDER=cloudflare` · `CLOUDFLARE_ACCOUNT_ID` · `CLOUDFLARE_API_TOKEN` | 그림을 Cloudflare Workers AI로 만들 때 (기본은 글·그림 모두 Gemini) |

> 🔐 API 키와 서비스 역할 키는 서버 환경변수에만 두고 커밋하지 않는다.

<sub>이미 초기 스키마를 적용한 프로젝트에 관리자 오류·중단 기록을 추가하려면 [20261104_generation_events.sql](migrations/20261104_generation_events.sql)을 한 번 실행한다.</sub>

<br>

---

<sub>SLIDE 08 / 09</sub>

## 🗂️ 코드 구성 · 테스트

```
natkwon_app/
├─ index.html · style.css · script.js     책 만들기 화면, 조판과 열람, 내 책장과 관리자 화면
├─ api/generate.js · api/_storylint.js    원고와 삽화 생성, 동화·그림책 설계 및 원고 검사
├─ api/books.js · api/admin.js            저장과 열람, 계정과 관리자 기능
├─ dev-server.js · vercel.json            로컬 실행과 Vercel 설정
├─ images/ · fonts/                       이미지·영상과 웹 글꼴
└─ vendor/                                PDF 생성 도구와 관련 라이선스
```

**배포** — Vercel 프로젝트 설정에 로컬과 같은 환경변수를 등록한다

**테스트**

```powershell
node --test tests/books-admin.test.js tests/story-quality.test.js
```

<br>

---

<div align="center">

<sub>SLIDE 09 / 09</sub>

## ✅ 연결 문제 확인

</div>

- [ ] **로그인 페이지에 접속되지 않으면** — Supabase 대시보드에서 프로젝트 상태 확인. Paused라면 **Resume project**로 복구한 뒤 다시 로그인
- [ ] **로그인 후 로컬 주소로 이동하면** — Supabase의 Site URL과 Redirect URLs에 배포 주소가 올바르게 등록됐는지 확인
- [ ] **모바일에서 영상이 멈춰 있으면** — 재생 버튼을 누르고, 기기의 움직임 줄이기·데이터 절약 설정 확인

<div align="center">

<br>

**키워드 하나에서, 책 한 권까지.**

</div>
