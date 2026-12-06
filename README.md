# 청연 스터디룸 · 인문대학 2호관 스터디실 예약

파일 한 장(`index.html`)으로 돌아가는 예약 사이트예요. Firebase 설정값을 넣기 전에는 **미리보기 모드**(브라우저에만 저장, 실제 예약 아님)로 열려요.

## 1. Firebase 프로젝트 만들기 (10분)
1. https://console.firebase.google.com 에서 프로젝트를 만들어요. (Google 애널리틱스는 꺼도 돼요.)
2. **Authentication → 시작하기 → 로그인 방법 → 이메일/비밀번호** 사용 설정.
3. **Firestore Database → 데이터베이스 만들기** → 위치 `asia-northeast3 (서울)` → 프로덕션 모드.
4. Firestore **규칙** 탭에 `firestore.rules` 내용을 그대로 붙여 넣고 게시.
5. **프로젝트 설정 → 내 앱 → 웹 앱(</>) 추가** → 나오는 `firebaseConfig` 값을 `index.html` 맨 아래 스크립트의 `firebaseConfig = { ... }` 자리에 붙여 넣기.

## 2. 운영 설정 (`index.html`의 `CONFIG`)
| 항목 | 기본값 | 설명 |
|---|---|---|
| `rooms` | `["스터디실"]` | 방이 여러 개면 이름을 추가. 2개 이상이면 시간 카드에 탭이 생겨요. |
| `openHour` / `closeHour` | 9 / 18 | 1시간 단위 슬롯 |
| `daysAhead` | 30 | 오늘부터 보여줄 날짜 수(최대 한 달) |
| `maxHoursPerBooking` | 3 | 1회 최대 연속 예약 시간 (초과 시 추가 예약 가능) |
| `closedWeekdays` | `[]` | 휴무 요일(0=일 … 6=토) |
| `allowedEmailDomain` | `""` | `"jbnu.ac.kr"`로 두면 학교 메일만 가입 가능 |

## 3. 배포
가장 쉬운 방법은 **Firebase Hosting**이에요. `index.html`과 `hero.webp`(첫 화면 아이콘 이미지)를 같은 폴더에 함께 올려야 해요.
```
npm i -g firebase-tools
firebase login
firebase init hosting   # public 폴더에 index.html 두기
firebase deploy
```
GitHub Pages, Netlify에 `index.html`만 올려도 돼요. 배포한 도메인은 Authentication → 설정 → **승인된 도메인**에 추가해 주세요.

## 4. 운영자 승인 절차
1. 회원가입 시 학생이 **최근 3개월 이내 발급된 재학증명서**(PDF 또는 이미지, 5MB 이하)를 첨부해요. 가입 직후 상태는 '승인 대기'이고, 이 상태에서는 예약할 수 없어요(서버 규칙으로도 막혀 있어요).
2. **운영자 지정(최초 1회)**: 본인도 사이트에서 먼저 가입한 뒤, Firebase 콘솔 → Authentication에서 내 계정의 UID를 복사해요. Firestore에 `admins` 컬렉션을 만들고 그 UID를 문서 ID로 한 빈 문서를 추가해요. 그리고 `users/{내 UID}` 문서의 `status`를 콘솔에서 `approved`로 바꿔요.
3. 운영자로 로그인하면 상단에 **관리자** 메뉴가 생겨요. '승인 대기' 탭에서 **확인 및 승인**을 누르면 증명서와 가입 정보(이름·학번·학과)가 나란히 보여요.
4. 대조 항목 3개(이름·학번 일치, 인문대학 학과 일치, 발급일 3개월 이내·재학 상태)를 모두 체크해야 **승인하기**가 눌려요. 맞지 않으면 사유를 골라 **반려하기**를 누르면, 학생 화면에 사유와 재제출 버튼이 표시돼요.
5. 승인하든 반려하든 **증명서 파일은 즉시 삭제**돼요. 사이트 개인정보 안내에도 그렇게 적혀 있어요.
6. '예약 명단' 탭에서 앞으로의 예약을 날짜별로 이름·학번·학과와 함께 보고, 필요하면 취소할 수 있어요.

> 증명서 파일은 Firebase Storage 대신 Firestore에 나눠 저장해요. Storage는 유료(Blaze) 요금제 등록이 필요하지만, 이 방식은 무료(Spark) 요금제로 동작해요.

## 5. 데이터 구조
- `users/{uid}`: studentId, name, dept, email, status(pending/approved/rejected), certUploaded, rejectReason, agreedPrivacyAt, createdAt
- `certificates/{uid}` + `chunks/{0..}`: 재학증명서 파일(승인·반려 시 삭제)
- `admins/{uid}`: 운영자 표시
- `reservations/{날짜_방번호_시각}`: uid, date, room, hour, createdAt → 문서 ID가 칸마다 하나라서 중복 예약이 원천적으로 막혀요.

## 6. 알아둘 점
- '1회 최대 3시간' 제한은 화면에서 막아요. 규칙(서버)에서는 강제하지 않아요.
- 개인정보는 임기 종료(2027년 11월) 시 `users` 컬렉션과 Authentication 계정을 일괄 삭제해 주세요. 사이트에 그렇게 고지돼 있어요.
