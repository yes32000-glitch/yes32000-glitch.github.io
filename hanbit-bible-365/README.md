# 한빛 말씀동행 365 — GitHub Pages 웹앱(PWA) + 구글 시트 패키지

## 파일 구성

| 파일 | 역할 |
| --- | --- |
| `index.html` | 웹앱 본문 (PWA). 상단 `const API_URL = "";`에 Apps Script 웹 앱 URL만 넣으면 실시간 동기화가 켜짐 |
| `hero.png` | 홈 상단 대문 사진 |
| `icon-192.png` · `icon-512.png` | 홈 화면에 추가(PWA)용 아이콘 (`hero.png` 가운데를 정사각형으로 잘라 만듦) |
| `manifest.webmanifest` | PWA 매니페스트 (앱 이름·테마색·아이콘) |
| `Code.gs` | Google Apps Script에 붙여 넣을 API 코드 (v7, doGet/doPost) |

## 구글 시트

- 이름: **한빛 말씀동행 365 현황**
- 주소: https://docs.google.com/spreadsheets/d/1cjGLuMnaxy49q89cvp2NfioIQuiVqBgyvosKs9XTK58/edit
- 시트 ID: `1cjGLuMnaxy49q89cvp2NfioIQuiVqBgyvosKs9XTK58`
- 탭
  - `통독기록` (A1:E1): 이름 · 구분코드 · 일차 · 완료여부 · 기록시각
  - `기도제목` (A1:G1): 이름 · 구분코드 · 공개범위 · 내용 · 기록시각 · 기도ID · 사진JSON
    (F가 빈 예전 행은 `legacy_행번호`로 일관되게 취급, G는 사진 공개 URL 배열의 JSON 문자열)
  - 드라이브 폴더 `한빛365_기도사진`: 기도제목 사진 저장 (최대 5장, `교회 공동체` 사진만 링크 공개·보기)
  - `기도응원` (A1:F1): 기도ID · 종류(`pray`|`comment`|`sg_comment`) · 이름 · 구분코드 · 내용 · 기록시각
    (없으면 자동 생성. `sg_comment` 행은 A열에 `sg_` + 나눔지 guideId 예: `sg_2026-12-27` 를 넣어 기도제목 행과 분리)
  - `교회소식` (A1:F1): 공지ID · 제목(선택) · 내용 · 작성자 · 작성시각 · 사진JSON
    (없으면 자동 생성. 사진은 `한빛365_기도사진` 폴더에 저장하고 링크 공개(보기)로 설정)
  - `설정` (A1:B4): A1=교회명 `한빛교회` / A2=연도 `2027`
    · A3=관리자이름, B3=관리자 이름 / A4=관리자코드, B4=관리자 구분코드 4자리(글자로 저장, 앞자리 0 유지)
    · 여러 명이면 `관리자이름2`·`관리자코드2` … 또는 `관리자목록` 한 칸에 `이름:코드;이름:코드`
    · 설정 탭 값은 어떤 공개 GET 응답에도 내보내지 않는다. 관리자 코드는 `index.html`·공개 저장소에 절대 넣지 않는다.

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
8. (v7) 사진이 실제로 저장되게 하려면 편집기 상단 함수 드롭다운에서 **`사진권한켜기`**를 선택해 1회 실행하고 `권한 검토 → 허용`을 누른다.
   (끝에 `_`가 붙은 내부 함수 `getPhotoFolder_` 등은 드롭다운에 보이지 않아 `사진권한켜기`를 대신 둔 것이다. `점검()`은 DriveApp을 부르지 않는다.)
   이후 **배포 관리 → 연필(수정) → 새 버전 → 배포**로 기존 주소를 유지한 채 새 버전을 올린다.

## API_URL 연결 후 GitHub Pages 배포

1. `index.html`의 `const API_URL = "";`에 위 `/exec` URL을 붙여 넣는다.
2. GitHub에 새 공개 저장소(예: `hanbit-bible-365`)를 만들고 이 폴더의 파일을 최상위(`main` 브랜치 루트)에 올린다.
3. 저장소 **Settings → Pages → Branch: main / (root)** 저장 → 잠시 뒤
   `https://yes32000-glitch.github.io/hanbit-bible-365/` 로 열린다.
4. 성도님 휴대폰에서 그 주소를 열고, 브라우저 메뉴의 **홈 화면에 추가**로 설치한다.

## API 요약 (v7)

- `GET {API_URL}?action=stats&name=홍길동&pin=1234`
  → `{ ok, church, year, totalMembers, todayDoneCount, avgPct, members:[{name,doneCount,pct,lastUpdated}], myDoneDays:[1,2,…], today, todayDay, updatedAt }`
- `GET {API_URL}?action=prayers&name=홍길동&pin=1234`
  → `{ ok, prayers:[{ id, name, text, time, prayCount, myPrayed, isMine, comments:[{name,text,time}], photos:[url…] }], count, updatedAt }`
  · 공개범위가 `교회 공동체`인 기도제목만 최신순. `목회자만`·`비공개 메모`는 절대 포함하지 않음.
  · 구분코드(pin)는 어떤 응답에도 포함하지 않음.
  · `isMine`은 요청의 `name`+`pin`이 모두 일치하는 항목만 `true`(나머지는 `false`). 그래야 앱이 글쓴이 본인 카드에만 `수정`·`삭제` 버튼을 보여 줌.
  · `photos`는 그 기도제목의 사진 URL 목록(없으면 `[]`). 형식 `https://drive.google.com/thumbnail?id=FILE_ID&sz=w1200`.
- `GET {API_URL}?action=pastor_prayers&name=관리자이름&pin=0000` (v6 — 관리자 전용)
  → 성공: `{ ok, prayers:[{ id, name, text, createdAt, photos:[url…] }], count, updatedAt }`
  · `설정` 탭의 관리자 이름 + 구분코드가 **모두 정확히 일치할 때만** 응답. 서버에서만 권한 검증.
  · `공개범위 === "목회자만"` 행만 최신순. `비공개 메모`·`교회 공동체` 행은 절대 포함하지 않음.
  · `pin`(구분코드)은 응답에 포함하지 않음. 관리자 판정은 `목회자만` 조회에만 쓰이고 다른 action 권한은 바뀌지 않음.
  · 미설정·불일치: `{ ok:false, error:"관리자만 확인할 수 있어요." }` (관리자 코드·설정 값은 어떤 응답에도 내보내지 않음)
- `GET {API_URL}?action=sg_comments&guideId=2026-12-27` (v6 — 소그룹 나눔 공개 소감 댓글, 누구나)
  → `{ ok, guideId, comments:[{ name, text, time }], count, updatedAt }` (작성순, pin 없음)
  · `기도응원` 시트에 `sg_`+guideId / `sg_comment` 로 저장된 공개 소감만. 나눔지별로 분리.
  · 질문별 개인 메모는 앱 기기 `localStorage`(키 `hb365_sg_memo_<guideId>_s<섹션>_b<블록>_q<질문>`)에만 저장되고 서버로 오지 않음.
- `GET {API_URL}?action=news&name=한미연&pin=0000` (v6 — 교회소식, 누구나)
  → `{ ok, news:[{ id, title, text, createdAt, isPinned, photos:[url…] }], count, admin, updatedAt }`
  · 최신순. `admin`은 설정 탭 관리자 이름+구분코드가 일치할 때만 `true`(pin 등 값은 미포함).
  · `name`/`pin` 없이 호출하면 `admin:false`. `title`은 선택.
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
  - `{ action:"sg_comment", guideId, name, pin, text }` → `{ ok, stats, guideId, comments, count }` (v6 — 소그룹 나눔 공개 소감, 최대 300자)
  - `{ action:"news_add", name, pin, title?, text, photos?: [{ name, dataUrl }] }` → `{ ok, stats, id, photoCount, admin:true, news }` (v6 — **관리자만**)
    · `isPastorAdmin_(name, pin)` 불통과 시 `{ ok:false, error:"관리자만 교회소식을 올릴 수 있어요." }`
    · 사진은 `savePrayerPhotos_(photos, "교회 공동체", newsId)` 재사용(최대 5장, 링크 공개 VIEW), 내용 최대 2000자 · 제목 최대 80자
  - `{ action:"news_delete", name, pin, id }` → `{ ok, stats, id, deleted:true, admin:true, news }` (v6 — **관리자만**)
    · 연결된 사진 Drive 파일도 휴지통(`setTrashed(true)`, 실패해도 삭제는 계속)
  - `{ action:"news_edit", name, pin, id, title?, text }` → `{ ok, stats, id, news, count, admin:true }` (v7 — **관리자만**)
    · `교회소식` 시트에서 `id`(A열) 행의 제목(B열, 최대 80자)·내용(C열, 최대 2000자)만 수정. `사진JSON`(F열)·작성자(D열)·작성시각(E열)·ID(A열)는 그대로 유지.
    · `isPastorAdmin_(name, pin)` 불통과(틀린 pin·빈 pin·비관리자) 시 `{ ok:false, error:"관리자만 교회소식을 수정할 수 있어요." }`, 없는 ID·빈 내용은 `{ ok:false, error:"공지를 찾지 못했어요." }` / `"공지 내용을 입력해 주세요."`
  - `pray_toggle` / `prayer_comment`는 대상이 `교회 공동체` 기도제목일 때만 허용.
- 구분코드(pin, 뒷자리 4자리)는 `members`·`prayers` 어느 응답에도 포함되지 않는다.
- `doGet?action=ping` 으로 연결 확인 가능.
- 앱 홈 화면 성경책 히어로 그림 바로 아래 · `오늘의 성경통독` 제목 위에 `교회소식` 공지를 제목만 초슬림 2줄 리스트로 미리 보여 준다. `sortNewsList`로 `📌` 고정 공지를 항상 맨 위에 두고 최대 2건, 각 줄은 [📌] + 제목 1줄 말줄임(제목이 없으면 본문 첫 줄) + ›, 카드 상단에 `교회소식` 라벨 + `전체 보기 →`를 둔다. 본문·사진·댓글·이전 공지 접힘은 홈 카드에 표시하지 않으며(교회소식 시트 안에서 전부 그대로 제공), 공지 0건이면 숨김, 줄을 누르면 교회소식 시트의 해당 공지로 이동·강조한다.
- 홈 화면 `함께 나누는 기도` 미리보기는 교회소식과 같은 슬림 1줄 리스트(최대 2건)다. 각 줄은 작성자 이름(굵게) + 기도제목 1줄 말줄임 + 사진이 있으면 작은 `📷` + `🙏 N` 배지 + `›`, 줄을 누르면 `openPrayerDetail(id)`로 기도제목 시트의 해당 기도로 이동·강조한다. 본문 전체·사진·응원·댓글·수정/삭제는 기도제목 시트 안에서 그대로 제공한다.
- 홈 화면 `함께 나누는 묵상` 미리보기는 `함께 나누는 기도` 바로 위에 같은 슬림 1줄 리스트(최신 2건)로 놓인다. 오늘·선택 일차·어제·그제(1일차 이상, 중복 제거 최대 4개 일차)의 `sg_comments`(`med_day_XXX`)를 병렬 조회해 최신순 2건만 보여 주고, 각 줄은 작성자 이름(굵게) + 묵상 1줄 말줄임 + 우측 `N일차` + `›`, 줄을 누르면 `openMeditationDetail(day)`로 통독 탭 해당 일차 `오늘의 묵상 노트`로 이동·강조한다. 공개 묵상이 없으면 "아직 나눈 묵상이 없습니다. 오늘의 본문을 읽고 첫 묵상을 남겨 보세요." 안내(누르면 오늘의 묵상 노트로 이동), `전체 보기 →`는 `openMeditationHome()`이다. 통독 탭에서 공개 묵상을 새로 나누면 홈 미리보기도 바로 갱신된다.
- 홈 화면 `공동체 읽기 현황`은 `참여 N명 · 오늘 M명 완료` / `평균 P%` + 7px 진행률 바(`#1F4A3C`) + 기준 한 줄의 슬림 요약 카드다. `더보기 →`로 기존 공동체 통독 시트(`openSheet('community')`)를 연다.
- `통독` 탭의 `오늘의 묵상 노트`는 완료 체크·성경플랫폼 링크 바로 아래에 있다. `나만 보기`는 `localStorage["hanbit365_meditation_notes_v1"]`에 일차별로 자동 저장(달력에 작은 점 표시), `교회 공동체와 나누기`는 v7 서버의 `sg_comments`/`sg_comment`를 `guideId = "med_day_" + pad3(day)`(예: `med_day_001`)로 재사용한다. 최대 300자, 개인 메모와 분리 저장(나누기 버튼을 눌렀을 때만 서버로 전송)한다.
- `관리자 메뉴 → 관리자 대시보드`에는 **전체 참여 회원** 요약 줄(`총 N명 · 통독 M명 · 기도/묵상 나눔 K명`)과 **회원 목록 (N명)** 이 있다. 통독(`stats.members`)·함께 나누는 기도(글·댓글)·목회자만 기도제목(관리자 조회 성공 시 수치만)·공개 묵상 캐시(`med_day_XXX`)를 이름 기준으로 중복 제거해 `buildAdminMemberDirectory()`가 한 목록으로 모으고, 각 행은 이름 + 최근 활동 시각 + 활동 칩(`통독 10일 (3%)` · `기도 2` · `목회자 기도 1` · `댓글 3` · `묵상 1`) + 통독 진도가 있으면 얇은 진행률 바를 보여 준다. `lastActive` 최신순(시각 없으면 뒤) → `readingDays` 큰 순 → 이름 가나다순으로 정렬한다. 새로고침(`refreshAdminDashboard`)과 관리자 시트 열기는 `stats`·`prayers`·`pastor_prayers`와 함께 `loadHomeMeditation()`도 병렬로 불러 갱신한다(Apps Script 수정 없음, 기존 v7 GET API만 사용). 구분코드(pin)는 집계·화면 어디에도 표시하지 않는다.
- 홈 첫 화면 상단 히어로(성경책 이미지) 우상단에 **공개 총 회원 수 알약 배지**(`👥 총 회원 N명`, `#community-total`)를 작게 띄운다. 배지를 누르면 `openSheet('community')` 공동체 현황이 열린다(관리자 대시보드 아님). 이 수는 공개 출처(`stats.members`·함께 나누는 기도 글/댓글 작성자·로드된 공개 묵상 작성자)만 이름 기준 중복 제거해 세며(`buildPublicMemberDirectory`), **`목회자만` 기도제목은 절대 포함하지 않는다**. `refreshStats()`·`loadCommunityPrayers()`·`loadHomeMeditation()` 응답이 올 때마다 `updateHomeMemberTotal()`이 즉시 갱신한다. `공동체 읽기 현황` 슬림 카드는 기존(`참여 N명 · 오늘 M명 완료 / 평균 P%`) 그대로 둔다.
