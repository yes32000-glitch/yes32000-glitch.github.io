# 한빛 말씀동행 365 — GitHub Pages 웹앱(PWA) + 구글 시트 패키지

## 파일 구성

| 파일 | 역할 |
| --- | --- |
| `index.html` | 웹앱 본문 (PWA). 상단 `const API_URL = "";`에 Apps Script 웹 앱 URL만 넣으면 실시간 동기화가 켜짐 |
| `hero.png` | 홈 상단 대문 사진 |
| `icon-192.png` · `icon-512.png` | 홈 화면에 추가(PWA)용 아이콘 (`hero.png` 가운데를 정사각형으로 잘라 만듦) |
| `manifest.webmanifest` | PWA 매니페스트 (앱 이름·테마색·아이콘) |
| `Code.gs` | Google Apps Script에 붙여 넣을 API 코드 (v5, doGet/doPost) |

## 구글 시트

- 이름: **한빛 말씀동행 365 현황**
- 주소: https://docs.google.com/spreadsheets/d/1cjGLuMnaxy49q89cvp2NfioIQuiVqBgyvosKs9XTK58/edit
- 시트 ID: `1cjGLuMnaxy49q89cvp2NfioIQuiVqBgyvosKs9XTK58`
- 탭
  - `통독기록` (A1:E1): 이름 · 구분코드 · 일차 · 완료여부 · 기록시각
  - `기도제목` (A1:G1): 이름 · 구분코드 · 공개범위 · 내용 · 기록시각 · 기도ID · 사진JSON
    (F가 빈 예전 행은 `legacy_행번호`로 일관되게 취급, G는 사진 공개 URL 배열의 JSON 문자열)
  - 드라이브 폴더 `한빛365_기도사진`: 기도제목 사진 저장 (최대 5장, `교회 공동체` 사진만 링크 공개·보기)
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

## API 요약 (v5)

- `GET {API_URL}?action=stats&name=홍길동&pin=1234`
  → `{ ok, church, year, totalMembers, todayDoneCount, avgPct, members:[{name,doneCount,pct,lastUpdated}], myDoneDays:[1,2,…], today, todayDay, updatedAt }`
- `GET {API_URL}?action=prayers&name=홍길동&pin=1234`
  → `{ ok, prayers:[{ id, name, text, time, prayCount, myPrayed, isMine, comments:[{name,text,time}], photos:[url…] }], count, updatedAt }`
  · 공개범위가 `교회 공동체`인 기도제목만 최신순. `목회자만`·`비공개 메모`는 절대 포함하지 않음.
  · 구분코드(pin)는 어떤 응답에도 포함하지 않음.
  · `isMine`은 요청의 `name`+`pin`이 모두 일치하는 항목만 `true`(나머지는 `false`). 그래야 앱이 글쓴이 본인 카드에만 `수정`·`삭제` 버튼을 보여 줌.
  · `photos`는 그 기도제목의 사진 URL 목록(없으면 `[]`). 형식 `https://drive.google.com/thumbnail?id=FILE_ID&sz=w1200`.
- `POST {API_URL}` · `Content-Type: text/plain;charset=utf-8` · 본문 JSON
  - `{ action:"toggle", name, pin, day, done }` → `{ ok, stats }`
  - `{ action:"prayer", name, pin, scope, text, photos?: [{ name, dataUrl }] }` → `{ ok, stats, prayerId, photoCount, prayers }`
    · `photos`는 최대 5장(초과분은 앞 5장만 저장). `교회 공동체` 사진만 링크 공개(보기), `목회자만`·`비공개 메모` 사진은 공유하지 않음. `photoCount`는 실제 저장된 사진 수.
  - `{ action:"pray_toggle", name, pin, prayerId }` → `{ ok, stats, prayers }` (이미 눌렀으면 해제)
  - `{ action:"prayer_comment", name, pin, prayerId, text }` → `{ ok, stats, prayers }` (댓글 최대 300자)
  - `{ action:"prayer_edit", name, pin, prayerId, text }` → `{ ok, id, text, stats, prayers }` (v5 — `이름`+`pin`이 모두 일치하는 본인 글만 내용 수정, 1~1000자)
    · 남의 글이거나 없는 ID면 `{ ok:false, error:"본인이 작성한 기도제목만 수정할 수 있습니다." }`
  - `{ action:"prayer_delete", name, pin, prayerId }` → `{ ok, id, deleted:true, stats, prayers }` (v5 — 본인 글만 삭제)
    · 같이 지우는 것: `기도응원`의 같은 `prayerId` 행(응원·댓글) 전부, 사진 Drive 파일은 휴지통(`setTrashed(true)`, 실패해도 삭제는 계속)
    · 남의 글이거나 없는 ID면 `{ ok:false, error:"본인이 작성한 기도제목만 삭제할 수 있습니다." }`
  - `pray_toggle` / `prayer_comment`는 대상이 `교회 공동체` 기도제목일 때만 허용.
- 구분코드(pin, 뒷자리 4자리)는 `members`·`prayers` 어느 응답에도 포함되지 않는다.
- `doGet?action=ping` 으로 연결 확인 가능.
