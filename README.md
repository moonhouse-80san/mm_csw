# 부기 탁구클럽 회원 관리 앱 (mm_csw)

탁구클럽 회원·스케줄·회비를 관리하는 웹 앱(PWA)입니다. `cm-csw`와 같은 구조에 **수정·삭제 잠금** 기능을 더한 판입니다.

| 항목 | 내용 |
| --- | --- |
| 종류 | 웹 앱 (PWA, HTML/CSS/JS) |
| 데이터 | Firebase Realtime Database (`members`, `settings`) |
| 배포 경로 | 웹서버 `/mm_csw/` (`etc/manifest.json`의 `start_url`) |
| 저작자 | 문부기 (moonhouse) |

## 이 앱은 무엇인가

- 클럽 회원 목록 등록·수정·삭제, 이름·전화번호 검색, 등록일순·이름순·코치별 정렬
- 회원별 레슨 스케줄 입력과 주간·캘린더 보기
- 월회비와 입금 내역 관리
- 코치별 회원 보기
- 카메라로 회원 사진 촬영·업로드
- **잠금 기능**: 일정 시간이 지나면 입력·수정·삭제가 잠기고, 비밀번호를 넣어야 다시 고칠 수 있습니다. (기본 60분, `js/lock.js`)

## 폴더 구조

```
mm_csw/
├─ index.html              # 앱 화면 전체
├─ css/
│  ├─ base.css   member.css   schedule.css   calendar.css
│  ├─ coach.css  camera.css   responsive.css
│  └─ lock.css             # 잠금 안내·툴팁
├─ js/
│  ├─ base.js              # Firebase 초기화·데이터 로드/저장
│  ├─ lock.js              # 잠금 상태·비밀번호 해제
│  ├─ member.js  form.js  schedule.js  calendar.js
│  ├─ coach.js   settings.js  camera.js  modal.js
├─ etc/
│  ├─ manifest.json        # PWA 매니페스트
│  └─ icon-192x192.png
└─ sw.js                   # 서비스 워커
```

> `cm-csw`와 비교하면 `login.js` / `login.css` 대신 `lock.js` / `lock.css`가 들어 있습니다. 로그인 화면 없이 바로 쓰고, 고칠 때만 잠금을 푸는 방식입니다.

## 준비하기 (다른 클럽용으로 쓸 때)

1. Firebase 콘솔에서 프로젝트를 만들고 **Realtime Database**를 생성합니다.
2. 프로젝트 설정 > 내 앱(웹)의 Firebase 구성 값을 복사합니다.
3. `js/base.js`의 `firebaseConfig` 값을 바꿉니다.
4. `index.html`에도 같은 구성 값이 들어 있으면 함께 바꿉니다.
5. `etc/manifest.json`의 `name`, `short_name`, `start_url`을 사이트에 맞게 고칩니다.
6. `js/lock.js`의 잠금 시간(기본 `60 * 60`초)과 해제 비밀번호를 원하는 값으로 바꿉니다.

## 올리고 설치하기

1. 이 폴더를 웹서버의 `/mm_csw/` 에 업로드합니다. (HTTPS 필수)
2. `https://내사이트/mm_csw/` 를 열고 브라우저의 "앱 설치"/"홈 화면에 추가"로 설치합니다.
3. 파일을 수정한 뒤에는 `sw.js`의 `CACHE_NAME` 버전을 올려야 폰에 반영됩니다.

## 주의 사항

- **Realtime Database 보안 규칙을 반드시 설정하세요.** Firebase 구성 값은 공개되어 있고, 규칙이 열려 있으면 누구나 회원 정보를 읽고 고칠 수 있습니다.
- 잠금은 화면에서 입력을 막는 장치입니다. DB에 직접 접근하는 요청까지 막지는 못하므로, 실제 보호는 Firebase 보안 규칙으로 해야 합니다.
- 잠금 해제 비밀번호를 잊으면 `js/lock.js`의 값을 직접 고쳐 다시 올려야 합니다.
- 로그인 계정 관리가 없으므로, 여러 사람이 함께 쓰는 기기에서는 잠금 시간을 짧게 두는 편이 좋습니다.
- 회원 개인정보를 다루므로 백업과 접근 권한 관리가 필요합니다.
