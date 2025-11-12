## 라우트 경로 (Route Paths)

각 페이지별 라우트 경로를 정리합니다.

### 관리자(Admin)

| 이름                     | 경로                                  | 설명               |
| ------------------------ | ------------------------------------- | ------------------ |
| DASHBOARD                | clubs/:clubId/dashboard               | 관리자 대시보드    |
| APPLICATION_DETAIL       | clubs/:clubId/applicants/:applicantId | 지원서 상세        |
| CLUB_EDIT                | clubs/:clubId/edit                    | 동아리 수정 페이지 |
| APPLICATION_FORM_BUILDER | clubs/:clubId/application/form/create | 신청 폼 생성       |

### 공통(Common)

| 이름          | 경로                | 설명                    |
| ------------- | ------------------- | ----------------------- |
| MAIN          | /                   | 메인 페이지             |
| APPLICATION   | clubs/:clubId/apply | 특정 동아리 신청 페이지 |
| CLUB_DETAIL   | clubs/:clubId       | 동아리 상세 페이지      |
| LOGIN         | login               | 로그인 페이지           |
| CALLBACK      | login/redirect      | 로그인 콜백             |
| SIGNUP        | signup              | 회원가입 페이지         |
| NOTICE_LIST   | notices             | 공지사항 목록           |
| NOTICE_DETAIL | notices/:noticeId   | 공지사항 상세           |