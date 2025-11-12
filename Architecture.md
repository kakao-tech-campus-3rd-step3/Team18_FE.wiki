# 📂 아키텍처 및 폴더 구조 (Architecture)

프로젝트의 전체적인 구조와 경로를 설명합니다.

## 1. 폴더 구조 (Folder Structure)
페이지 기반 폴더 구조(Page-based folder structur)를 따릅니다.

```
src
├── api                → 서버 통신 모듈(Axios 기반), 인증/초기화 로직 포함
├── App.tsx            → 루트 컴포넌트, 라우터 연결
├── constants          → 프로젝트 전역 상수 정의 (카테고리, 라우터 경로 등)
├── index.css           → 글로벌 스타일 (reset-css 등)
├── main.tsx           → 앱 진입점, React DOM 렌더링
├── mocks              → Mock API 및 테스트용 데이터
│   ├── client.ts
│   ├── handler        → API별 핸들러
│   └── repositories   → 데이터 리포지토리
├── pages              → 화면 단위 컴포넌트 (라우팅 기준)
│   ├── admin          → 관리자 페이지
│   └── user           → 일반 사용자 페이지
├── providers          → Context/Provider 및 Guard 컴포넌트
├── shared             → 재사용 컴포넌트, 상수, auth 토큰 등
│   └── components
├── styles             → Emotion 기반 스타일, 테마, 디자인 토큰
├── types              → TypeScript 타입 정의
├── utils              → 유틸리티 함수 모음
├── setupTests.ts      → 테스트 환경 설정
└── vite-env.d.ts      → Vite 환경 타입 정의
```

## 2. 라우트 경로 (Route Paths)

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
