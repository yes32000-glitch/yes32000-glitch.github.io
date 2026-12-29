# 한빛 말씀동행 365 — GitHub Pages 웹앱(PWA) + 구글 시트 패키지

## 파일 구성

| 파일 | 역할 |
| --- | --- |
| `index.html` | 웹앱 본문 (PWA). 상단 `const API_URL = "";`에 Apps Script 웹 앱 URL만 넣으면 실시간 동기화가 켜짐 |
| `hero.png` | 홈 상단 대문 사진 |
| `icon-192.png` · `icon-512.png` | 홈 화면에 추가(PWA)용 아이콘 (`hero.png` 가운데를 정사각형으로 잘라 만듦) |
| `manifest.webmanifest` | PWA 매니페스트 (앱 이름·테마색·아이콘) |
| `Code.gs` | Google Apps Script에 붙여 넣을 API 코드 (doGet/doPost) |

## 구글 시트

- 이름: **한빛 말씀동행 365 현황**
- 주소: https://docs.google.com/spreadsheets/d/1cjGLuMnaxy49q89cvp2NfioIQuiVqBgyvosKs9XTK58/edit
- 시트 ID: `1cjGLuMnaxy49q89cvp2NfioIQuiVqBgyvosKs9XTK58`
- 탭
  - `통독기록` (A1:E1): 이름 · 구분코드 · 일차 · 완료여부 · 기록시각
  - `기도제목` (A1:F1): 이름 · 구분코드 · 공개범위 · 내용 · 기록시각 · 기도ID
    (F가 빈 예전 행은 `legacy_행번호`로 일관되게 취급)
  - `기도응원` (A1:F1): 기도ID · 종류(`pray`|`comment`) · 이름 · 구분코드 · 내용 · 기록시각
    (없으면 자동 생성)
  - `설정` (A1:B2): 교회명 `한빛교회` / 연도 `2027`

## Apps Script 붙여넣기·배포 (사람이 하는 단계)

1. 위 스프레드시트를 연다.
2. 메뉴 **확장 프로그램(Extensions) → Apps Script**를 누른다.
3. 편집기에 있는 기본 코드(`function myFunction() {}`)를 모두 지우고 `Code.gs` 전체를 붙여넣는다.
4. 💾 **저장**을 누른다.
5. 오른쪽 위 **배포(Deploy) → 새 배포(New deployment)** → 유형 선택(⚙) **웹 앱(Web app)**
   - 설명: `한빛 말씀동행 365 API`
   - 실행 계정(Execute as): **나(Me)**
   - 액세스 권한(Who has access): **모든 사용자(Anyone)**
6. **배포** → Google 계정 선택 → “Google에서 확인하지 않은 앱” 안내가 나오면 **고급(Advanced) → (프로젝트 이름)으로 이동 → 허용(Allow)**.
7. 표시되는 **웹 앱 URL**(`https://script.google.com/macros/s/…/exec`)을 **전체 복사**한다.

## API_URL 연결 후 GitHub Pages 배포

1. `index.html`의 `const API_URL = "";`에 위 `/exec` URL을 붙여 넣는다.
2. GitHub에 새 공개 저장소(예: `hanbit-bible-365`)를 만들고 이 폴더의 파일을 최상위(`main` 브랜치 루트)에 올린다.
3. 저장소 **Settings → Pages → Branch: main / (root)** 저장 → 잠시 뒤
   `https://yes32000-glitch.github.io/hanbit-bible-365/` 로 열린다.
4. 성도님 휴대폰에서 그 주소를 열고, 브라우저 메뉴의 **홈 화면에 추가**로 설치한다.

## API 요약 (v3)

- `GET {API_URL}?action=stats&name=홍길동&pin=1234`
  → `{ ok, church, year, totalMembers, todayDoneCount, avgPct, members:[{name,doneCount,pct,lastUpdated}], myDoneDays:[1,2,…], today, todayDay, updatedAt }`
- `GET {API_URL}?action=prayers&name=홍길동&pin=1234`
  → `{ ok, prayers:[{ id, name, text, time, prayCount, myPrayed, comments:[{name,text,time}] }], count, updatedAt }`
  · 공개범위가 `교회 공동체`인 기도제목만 최신순. `목회자만`·`비공개 메모`는 절대 포함하지 않음.
  · 구분코드(pin)는 어떤 응답에도 포함하지 않음.
- `POST {API_URL}` · `Content-Type: text/plain;charset=utf-8` · 본문 JSON
  - `{ action:"toggle", name, pin, day, done }` → `{ ok, stats }`
  - `{ action:"prayer", name, pin, scope, text }` → `{ ok, stats, prayerId, prayers }`
  - `{ action:"pray_toggle", name, pin, prayerId }` → `{ ok, stats, prayers }` (이미 눌렀으면 해제)
  - `{ action:"prayer_comment", name, pin, prayerId, text }` → `{ ok, stats, prayers }` (댓글 최대 300자)
  - `pray_toggle` / `prayer_comment`는 대상이 `교회 공동체` 기도제목일 때만 허용.
- 구분코드(pin, 뒷자리 4자리)는 `members`·`prayers` 어느 응답에도 포함되지 않는다.
- `doGet?action=ping` 으로 연결 확인 가능.
