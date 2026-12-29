# 그림그림

## 기술 스택

| 분류          | 기술               |
| ------------- | ------------------ |
| 언어          | TypeScript 7       |
| 라이브러리    | React 19           |
| 빌드 도구     | Vite 8             |
| 린트 / 포맷   | Oxlint, Prettier   |
| 커밋 검사     | Husky, lint-staged |
| CI            | GitHub Actions     |
| 패키지 매니저 | npm                |
| 실행 환경     | Node.js 26         |
| 스타일링      | Tailwind CSS       |

## 코드 컨벤션

- 패키지명은 전체 소문자, 클래스명은 파스칼 케이스, 변수나 매서드명은 카멜케이스
- Commit Convention 준수
- 브랜치 전략 준수
- PR 기반 코드 리뷰 진행

### 🌳branch 규칙

```
main
 └── dev
      └── feat/*
```

깃허브 Branch protection rules 설정

- main 직접 작업 금지
- dev 직접 작업 금지
- feature 브랜치 생성 후 작업
- PR을 통해 dev 브랜치 병합

### 🧷 커밋 컨벤션

| Type       | Description                                              |
| :--------- | :------------------------------------------------------- |
| `feat`     | 새로운 기능 추가                                         |
| `fix`      | 버그 수정                                                |
| `docs`     | 문서 수정 (README, API 문서 등)                          |
| `style`    | 코드 의미에 영향을 주지 않는 변경 (포맷팅, 오타 수정)    |
| `refactor` | 코드 리팩토링 (기능 변경 없이 코드 구조 개선)            |
| `test`     | 테스트 코드 추가 및 수정                                 |
| `chore`    | 빌드 업무, 패키지 매니저 설정 변경, `.gitignore` 수정 등 |

### 💬 PR 컨벤션과 코드리뷰

- 이슈 등록 및 이슈 번호 활용
- 머지 전 코드래빗 리뷰와 1명 이상의 코드 리뷰 후 승인 필요
- PR 생성시 템플릿에 적합하게 작성
