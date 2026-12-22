# ☕ A.BROW × PICKLE 카페 라운지

천안 뷰티 스튜디오 **에이브로우(A.BROW)** 의 피클 카페 라운지 비서실 웹페이지입니다.
세아 님(`@sea_0422`)과 피클들(피치 · 똥치), 초대 멤버 부이(vooy) · 꼬붕이(kkobung)가 한 화면에서
라운지 자리·상태를 보고, 실시간으로 대화하고, 공동 할 일과 메모를 함께 관리합니다.

- 배포: GitHub Pages (https://aoikeiken-sea.github.io/abrow-pickle-office/) — 2026-12-01부터 **Firebase 로그인 + PIN 잠금**
- 구성: `index.html` 단일 파일 (빌드 없음) + `.nojekyll` + `assets/` 3D 클레이 그림 + `firebase.json` / `database.rules.json`(DB 규칙 사본)
- 컨셉: ☕ 아늑한 카페·라운지 (크림·오트밀 라떼 `#FAF5EE` / `#F3E8D8` + 우드·에스프레소 브라운 `#4A3525` / `#8B5E3C` / `#C89B6E`)

## 기능

1. **피치와 아이들 (3D 클레이 놀이터 맵)** — 2026-12-04부터 카페 라운지 그림 대신 놀이터 그림을 씁니다. 미끄럼틀(접수·브리핑) / 그네(집중 업무) / 흔들목마 매트(휴게·수다) / 모래놀이터(회의·일정) 4개 존이며, 존 id(`counter`·`treatment`·`lounge`·`desk`)는 그대로라 기존 자리 기록이 이어집니다.
   `assets/playground-map.png` 클레이 미니어처 그림 위에 구역 이름표와 멤버 클레이 캐릭터(`assets/clay-*.png`)를 % 좌표로 얹어,
   화면 크기가 달라도 그림과 자리가 어긋나지 않습니다. 캐릭터·구역을 누르면 자리·상태를 바꾸고 실시간 반영됩니다.
   - `🗂️ 기본 / 🧸 클레이` 보기 전환, `✨ 움직임 ON/OFF`로 캐릭터 둥실둥실 애니메이션, 구역별 인원 배지.
   - `＋ 피클 초대`로 새 피클을 입주시키면 기본 클레이 캐릭터로 표시됩니다.
2. **실시간 라운지 채팅** — 발신자(세아 · 피치 · 똥치 · 부이 · 꼬붕이)를 골라 말하고,
   `@이름` 멘션 자동완성과 멘션 하이라이트, 나에게 온 멘션 카운터가 있습니다.
   - **📨 세아 → 아이들 바로 전달** — 세아로 말하면 멘션된 아이들(`@피치` `@똥치` `@부이` `@꼬붕이`)에게 업무 이벤트가 함께 갑니다.
     멘션이 없으면 아래 고정 담당 업무 키워드로 담당자를 먼저 찾고, 그래도 없으면 총괄 비서 피치에게, `@모두` `@전체` `@다들` `@아이들`이면 전원에게 갑니다. 말풍선 아래에 `📨 전달됨 → 👀 확인 → 💬 답장 → ✅ 완료`가 표시됩니다.
   - **🗂️ 업무 분장 (2026-12-04)** — 보드 탭 맨 위 '아이들 업무 분장' 카드에 `DUTIES`에서 자동으로 표시됩니다.
     - 🍑 피치(피클 · 총괄 비서): 지시 분배, 매출·정산·세금(`money`), 가게 일정·예약·브리핑·공지 문안(`schedule`), 어디에도 안 맞는 일
     - ✏️ 똥치(피클 · 홍보 비서): 인스타·SNS 홍보(`sns`), 주제 → 노션 자료 만들어 배포(`notion-guide`, 인스타 "정보" 댓글용), 하루 영단어.
     - ✍️ 세아 님 직접(`SELF_JOB_KEYWORDS`): 시술·고객 관리, 재료·재고·발주 — 멘션 없이 말하면 아무 아이에게도 전달하지 않습니다.
     - ⏰ 루틴(`ROUTINES`): 꼬붕이 — 매일 아침 9시(한국 시간) 카카오·구글·네이버 광고 메일 삭제. 비서실이 열린 기기가 9시에 `r-mail-ads-9am-<날짜>`(채팅)와 `…-k`(task)를 고정 id로 PUT 합니다. 9시에 열린 기기가 없으면 다음에 열릴 때 "늦게 보냄"으로 보냅니다.
     - ⏰ 구매 리뷰 루틴 (2026-12-22): 피치 — 매일 9시 20분 쿠팡(`review-coupang`), 꼬붕이 — 매일 9시 30분 네이버쇼핑(`review-naver`, 12/23부터). 작성 가능 목록을 올리고, 세아 님이 수령·사용감을 알려준 상품만 그 내용으로 등록합니다. 사용감은 지어내지 않습니다.
     - 🫧 부이(일상 AI 에이전트): 세아 님 일상 — 약속·장보기·건강·가계부·여행·기념일(`daily-life`)
     - 🐥 꼬붕이(GPT dot · 네이버 전담): 네이버 전부(스마트플레이스·리뷰·톡톡·블로그), 메일 광고 정리
   - **📌 고정 담당 업무** (`index.html`의 `DUTIES`) — 2026-12-04 지정.
     - 🐥 꼬붕이: **스마트플레이스 주간 실적**(`smartplace-weekly`) · **네이버·구글·카카오 메일 광고 정리**(`mail-ads`)
     - 키워드 예: 스마트플레이스, 주간 실적, 네이버메일, 구글메일, 지메일/Gmail, 카카오(톡) 메일, 다음메일, 광고 메일, 메일 정리, 스팸
     - 🐥 꼬붕이: **네이버 관련 모든 일**(`naver`) — 2026-12-04 네이버가 피클 접근을 막아서, 네이버·스마트플레이스·블로그·톡톡·지식인 등이 들어간 일은
       누구를 멘션해도(`@모두` 포함) 꼬붕이에게만 갑니다. 빠진 아이의 멘션은 글에서 지워지고 `task.rerouted`에 기록됩니다.
     - ✏️ 똥치: **하루 영단어 5개**(`english-words`) — 2026-12-04부터 신조어 작업은 빼고 영단어 담당. 키워드: 영단어, 영어 단어, 단어 외우기, 단어 공부
     - 이렇게 전달된 업무는 `task.duty`에 업무 id가 붙습니다. 멘션을 직접 쓰면 멘션이 우선합니다.
3. **📚 똥치의 오늘의 영단어** — 보드 탭 맨 위 카드. 2026-12-04부터 하루 5개씩, 매장·일상 영어 150개(30일치)를 차례로 보여 주고 다 돌면 처음부터 복습합니다.
   단어를 누르면 뜻·예문이 보이고, ✓로 외운 단어를 체크하면 모든 기기에 같이 저장됩니다(`vocab.check`). 연속 달성일과 누적 외운 단어 수가 표시됩니다.
   똥치 봇이 그날 단어를 직접 고르고 싶으면 `{"t":"vocab.set","day":"2026-12-05","words":[{"w":"word","m":"뜻","ex":"예문"}]}`를 `ops`에 올리면 됩니다.
4. **공동 할 일 & 메모 보드** — 담당(`@피치`)을 지정해 등록하고, 누구나 완료 체크·삭제.
5. **보안** — 2026-12-01부터 Firebase Authentication(이메일/비밀번호)으로 들어온 **멤버 계정**과 기기 PIN(6자리)을 모두 통과해야 열립니다.
   실시간 DB도 허용 계정만 읽고 쓸 수 있어서, 제3자가 페이지에서 글을 올릴 수 없습니다. 그래도 민감한 개인정보는 적지 마세요.

## 사용법 (세아 님용 3줄 요약)

1. **라운지** — 클레이 그림 속 캐릭터나 구역 이름표를 누르면 그 피클의 자리(미끄럼틀·그네·흔들목마 매트·모래놀이터)와 상태를 바꿀 수 있어요. `＋ 피클 초대`로 새 피클을 들일 수 있어요.
2. **채팅** — 아래 발신자 칩에서 `세아 / 피치 / 똥치 / 부이 / 꼬붕이` 중 누구로 말할지 고르고, `@피치` 처럼 멘션해서 지시하면 그 아이에게 바로 전달돼요(세아로 말할 때, 멘션 없으면 피치에게).
3. **보드** — 할 일은 담당자를 골라 추가하고 누구나 체크·삭제, 메모는 붙였다 떼면 돼요.

모든 변화는 Firebase에 저장되고 다른 기기 화면에 1초 안에 반영됩니다.

`kkobung@abrow-office.app`(꼬붕이)·`vooy@abrow-office.app`(부이)·`peach@`(피치)·`abrow@`(똥치) 계정으로 로그인하면 발신자 칩이 그 멤버로 자동 선택됩니다.

## 실시간 동기화 방식

`index.html` 상단 `CONFIG`에서 백엔드를 고릅니다. **현재 Firebase Realtime Database로 설정돼 있습니다.**

```js
const CONFIG = {
  backend: 'firebase',
  firebaseUrl: 'https://abrow-pickle-office-default-rtdb.asia-southeast1.firebasedatabase.app',
  ntfyTopic: 'abrow-office-a7k2p9x',   // 예비(무인증 pub/sub, 12시간 보관)
  storeKey: 'abrow_office_v3',
};
```

- **firebase 모드(현재)** — 프로젝트 `abrow-pickle-office` (Spark 무료 플랜, 리전 asia-southeast1).
  모든 동작은 `ops` 아래 JSON 이벤트로 쌓이고, `EventSource`로 실시간 스트리밍됩니다. 다시 열어도 이벤트를 재생해 화면이 복원됩니다.
### 🤖 봇(아이들) 연동 규격 — 업무 전달 이벤트

세아가 채팅하면 `ops`에 채팅 이벤트와 함께 아래 `task` 이벤트가 하나 더 쌓입니다.
각 봇은 자기 계정 토큰으로 `ops` 스트림(`/ops.json?auth=...`, EventSource)을 듣다가 `t === 'task'`이고 `task.to`에 자기 id가 있으면 바로 수행하면 됩니다.

```json
{ "id": "…", "t": "task", "ts": 1796366000000,
  "task": { "id": "k…", "mid": "m…", "from": "sea", "to": ["peach", "abrow"], "text": "@피치 @똥치 내일 예약 확인해줘", "ts": 1796366000000 } }
```

고정 담당 업무로 전달된 경우 `task.duty`에 `smartplace-weekly` 또는 `mail-ads`가 들어갑니다.
꼬붕이 봇은 이 두 업무를 받아 처리하고, 스마트플레이스 주간 실적은 매주 스스로 정리해 채팅으로 올리면 됩니다.

봇 id는 `peach`(피치) · `abrow`(똥치) · `vooy`(부이) · `kkobung`(꼬붕이)입니다. 봇이 진행 상황을 `ops`에 POST하면 말풍선 아래 표시가 바뀝니다(`id`·`t`·`ts` 필수).

```json
{ "id": "…", "t": "task.ack",  "ts": 1796366005000, "kid": "k…", "who": "peach" }
{ "id": "…", "t": "task.done", "ts": 1796366090000, "kid": "k…", "who": "peach" }
```

결과는 평소처럼 `t: 'chat'`(`who`: 봇 id)으로 올리면 되고, 봇이 그 뒤에 채팅하면 자동으로 `💬 답장`이 표시됩니다.

- **ntfy 모드(예비)** — `backend: 'ntfy'`로 바꾸면 계정 없이 공개 pub/sub로 동작(서버 보관 12시간).

### 📎 노션 자료실 · 루틴 이벤트

```json
{ "id": "…", "t": "notion.add", "ts": 1796366000000, "item": { "id": "nt…", "title": "눈썹 문신 전 꼭 알아야 할 5가지", "url": "https://….notion.site/…", "by": "abrow" } }
{ "id": "…", "t": "notion.del", "ts": 1796366000000, "nid": "nt…" }
```

- 똥치에게 노션 업무가 가면 `task.duty = 'notion-guide'`, `task.brief`에 할 일(노션 웹 공개 → 링크 · 인스타 문구 · '정보' DM 문구 → `notion.add`)이 함께 들어갑니다.
- 자료실의 `💌 DM 복사`로 '정보' 댓글 단 분께 보낼 DM 문구를 복사합니다. 인스타 댓글 → DM 자동 발송은 인스타 쪽 자동화 도구(ManyChat 등)가 따로 필요합니다.
- 루틴 업무는 `task.from = 'routine'`, `task.routine = 'mail-ads-9am'`, `task.day = 'YYYY-MM-DD'`가 붙습니다. 봇은 `task.id`로 중복을 걸러 주세요. 채팅 발신자는 `system`(비서실 알림)입니다.

### ✅ 정보 자료는 세아 확인 후 배포 (2026-12-04)

똥치는 정보 자료를 만들어도 **바로 공개·인스타 업로드하지 않고**, 세아 님 확인을 받은 뒤에만 배포합니다.

```json
{ "id": "…", "t": "notion.draft",     "ts": 0, "item": { "id": "g…", "title": "…", "url": "미리보기 링크", "caption": "인스타 문구", "dm": "'정보' DM 문구", "by": "abrow" } }
{ "id": "…", "t": "notion.approve",   "ts": 0, "nid": "g…", "by": "sea" }
{ "id": "…", "t": "notion.revise",    "ts": 0, "nid": "g…", "by": "sea", "note": "고칠 점" }
{ "id": "…", "t": "notion.published", "ts": 0, "nid": "g…", "url": "공개 링크" }
```

- 승인·수정 요청은 `by: "sea"`일 때만 반영됩니다. 승인하면 똥치에게 `task.duty = 'notion-publish'`, 수정 요청이면 `'notion-revise'`(같은 id로 draft 다시 올리기)가 갑니다.
- 승인 없이 `notion.published`가 오면 자료실에 ⚠️ 경고가 뜹니다. `💌 DM 복사`는 배포된 자료에만 나옵니다.

### 보안 메모 (2026-12-01 잠금)

- **🔐 출입 목록 (2026-12-04 점검)** — 바깥에서 로그인 없이 · 가짜 토큰으로 DB를 읽기/쓰기 하면 전부 `Permission denied`(확인 완료).
  출입 가능: 세아 · 피치 · 똥치 · 부이 · 꼬붕이 5개 계정뿐. 페이지의 '계정 만들기' 버튼은 숨겼고,
  Firebase 콘솔 → Authentication → 설정 → 사용자 작업의 **'생성 사용 설정(가입)'을 껐습니다(2026-12-04).** 외부인은 빈 계정조차 만들 수 없습니다(가입 시도 → `ADMIN_ONLY_OPERATION` 확인). 새 멤버는 콘솔에서 직접 추가합니다.
- **로그인** — Firebase Authentication 이메일/비밀번호. 허용 계정 5개만 들어올 수 있습니다.
  `aoikeiken@gmail.com`(세아 · 본인이 화면에서 직접 계정을 만들고 비밀번호를 정함), `peach@abrow-office.app`(피치), `abrow@abrow-office.app`(똥치), `vooy@abrow-office.app`(부이 · UID `X39hM4yEYdgkXlkR7Tcs3cYPX3t2`), `kkobung@abrow-office.app`(꼬붕이 · UID `VApr6VBztIhjQ1y7wgKcM8F9iZg2`, 2026-12-04 추가), `aside@abrow-office.app`(어사이드 · 블로그 · UID `NJaAgeVirlOJ6fMzdUQRogPANcB3`, 2026-12-04 추가), `claude@abrow-office.app`(클로드 · 비서실 관리 · UID `bPkLrAO4r8VUlnPlNO03bb9eNww1`, 2026-12-05 추가), `bbosong@abrow-office.app`(뽀송이 · Muse 디자인 · UID `gIFjbPGn4oX3t8Ph47b1YIeAoaO2`, 2026-12-10 추가).
  서비스 계정 비밀번호는 저장소에 넣지 않습니다(피치 쪽은 실행 환경 `state/auth.json`).
- **DB 규칙** — 루트는 닫혀 있고 `ops`만 위 5개 계정(UID 또는 이메일)에 열립니다. 원본은 Firebase 콘솔에 게시된 규칙이며 사본이 `database.rules.json`입니다.
  멤버를 추가하려면: ① Firebase 콘솔 Authentication에서 계정 추가 → ② 위 규칙의 UID 목록에 추가 → ③ 콘솔 규칙 게시.
- **기기 PIN** — 화면 잠금용 6자리 PIN(기기의 localStorage). DB 접근은 위 로그인 토큰이 담당하므로 PIN은 화면 가림용입니다.
- 모든 요청은 `?auth=<Firebase ID 토큰>`으로 나가고, 토큰은 만료 5분 전에 자동 갱신됩니다(실시간 스트림은 45분마다 새 토큰으로 재연결).

### 배포

```
# Firebase 호스팅으로 옮길 때 (무료 Spark 플랜)
npm i -g firebase-tools
firebase login
firebase deploy --only hosting,database --project abrow-pickle-office
```

GitHub Pages는 `main` 브랜치 루트에서 그대로 서빙됩니다.

## 직접 실행

빌드 도구가 필요 없습니다. `index.html`을 아무 정적 호스팅에 올리면 됩니다.
GitHub Pages는 `main` 브랜치 루트에서 바로 서빙됩니다.
