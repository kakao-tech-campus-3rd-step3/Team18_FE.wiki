# 개발 규칙

이 문서는 원활한 협업을 위해 우리 팀이 함께 지키는 개발 규칙을 정의합니다.

---

## 1. Git & 버전 관리

코드 충돌을 방지하고 작업 내역을 명확하게 관리합니다.

### **Branch 전략**

- `main`: **배포용** 브랜치. 오직 `develop` 브랜치만 병합(Merge)합니다.  
- `develop`: **개발 중심** 브랜치. 모든 기능은 이 브랜치를 기준으로 작업합니다.  
- `feature/{기능이름}`: **기능 개발** 브랜치.  
  (예: `feature/login`, `feature/calendar`)

### **커밋 메시지 규칙**

- **형식**: `타입: 제목`
- **주요 타입**
  - `feat`: 새로운 기능 추가  
  - `fix`: 버그 수정  
  - `refactor`: 코드 리팩토링  
  - `style`: 코드 스타일 수정 (포맷팅 등)  
  - `docs`: 문서 수정  
  - `test`: 테스트 코드 관련  
  - `chore`: 빌드, 패키지 매니저 설정 등  

### **Pull Request (PR) & 리뷰**

- 모든 코드는 `feature` 브랜치에서 `develop` 브랜치로 **Pull Request**를 통해 병합합니다.  
- PR 생성 시 **템플릿**에 맞춰 작업 내용을 간결하게 작성합니다.  
- `develop` → `main` 병합은 **리뷰 후 진행**합니다.

---

## 2. 코드 스타일 및 품질

모든 코드는 일관된 스타일과 품질을 유지합니다.

- **포맷팅 (Prettier)**  
  → 저장 시 **자동으로 코드가 정렬**되도록 설정합니다.

- **린팅 (ESLint)**  
  → `npm run lint` 명령어를 통해 잠재적인 오류를 수시로 확인합니다.

- **타입스크립트 (TypeScript)**  
  → `any` 타입 사용을 최대한 지양하고, 공통 타입은 `src/types` 폴더에서 관리합니다.

### **명명 규칙**

코드의 역할을 명확히 하기 위해 아래 규칙을 따릅니다.

| 구분 | 형식 | 예시 |
|------|------|------|
| **컴포넌트** | PascalCase | `ProductDetail.tsx` |
| **파일/폴더 (일반)** | kebab-case | `user-info-provider.ts` |
| **파일 (훅)** | camelCase | `useAuth.ts` |
| **변수, 함수** | camelCase | `const itemCount = 5;` |
| **상수** | UPPER_SNAKE_CASE | `const API_KEY = '...';` |
| **타입, 인터페이스** | PascalCase | `interface UserInfo { ... }` |

---

