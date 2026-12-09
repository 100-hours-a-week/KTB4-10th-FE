# KGB | Korea Guide Book — Frontend

KGB는 국내 관광지와 행사를 탐색하고, 여행 일정과 취향에 맞는 AI 여행 가이드북을 만드는 서비스입니다. 이 저장소는 카카오 로그인과 취향 선택부터 지도 탐색, 가이드북 생성·조회, 알림까지 제공하는 모바일 중심 웹 앱입니다.

카카오테크 부트캠프 4기 10팀

[서비스 시작하기](https://kguidebook.site/) · [서비스 소개](https://kguidebook.site/about) · [로컬에서 실행하기](#로컬에서-실행하기) · [개발 문서](#개발-문서)

## 주요 기능

| 지도 탐색 | 행사 정보 | 가이드북 목록 | 가이드북 뷰어 |
| --- | --- | --- | --- |
| <img src="./public/assets/about/06-map.jpg" width="160" alt="관광 장소와 행사 핀이 표시된 지도"> | <img src="./public/assets/about/01-event-explore.jpg" width="160" alt="검색과 지역·월 필터가 있는 행사 정보 목록"> | <img src="./public/assets/about/02-guidebook-list.jpg" width="160" alt="생성한 여행 가이드북과 PDF 저장 버튼이 있는 목록"> | <img src="./public/assets/about/03-guidebook-viewer.jpg" width="160" alt="종로 예술 산책 데이트 여행 가이드북 표지"> |

*이미지는 서비스 소개에 사용한 대표 화면입니다.*

- **지도·행사 탐색** — 카카오 지도에서 주변 관광지를 찾거나 지역명·콘텐츠를 검색합니다. 행사 목록에서는 지역·월 필터와 검색을 사용하고, 관심 있는 장소와 행사를 즐겨찾기에 저장합니다.
- **AI 가이드북** — 여행지, 날짜, 동행, 취향을 바탕으로 가이드북을 만듭니다. 완성된 가이드북은 뷰어에서 읽고 브라우저 인쇄 기능으로 PDF 저장할 수 있습니다.
- **알림·설정** — 생성 완료 등 서비스 알림을 알림 목록과 인앱 SSE로 확인합니다. 지원 환경에서 웹 앱 설치와 권한 설정을 마치면 Web Push도 받을 수 있습니다. [PWA 및 Web Push 안내](docs/V1/PWA-Web-Push.md)

## 팀원

| AI | 풀스택 | 클라우드·인프라 |
| --- | --- | --- |
| [Sian](https://github.com/sian056) | [Justin](https://github.com/dwkim0512) | [Ayden](https://github.com/taejun-J) |
| [Orbit](https://github.com/KIMDONGWOOK12) | [Jun](https://github.com/Yonduss) | [Mia](https://github.com/sim16065) |

## 저장소 활용

| 저장소 | 역할 |
| --- | --- |
| 프런트엔드 (이 저장소) | React 웹 앱, 카카오 지도, 가이드북 뷰어, 인앱 알림 및 Web Push 수신 |
| [백엔드](https://github.com/100-hours-a-week/KTB4-10th-BE/tree/dev) | Spring Boot API, 카카오 OAuth·세션, 관광 데이터 및 가이드북 생성 관리 |
| [AI 서버](https://github.com/100-hours-a-week/KTB4-10th-AI) | 여행 일정 및 가이드북 HTML 생성, 진행·결과 콜백 |
| [인프라](https://github.com/100-hours-a-week/KTB4-10th-Cloud) | 배포 환경 및 GitOps 구성 |

## 로컬에서 실행하기

Node.js **24**를 권장합니다(`.nvmrc` 기준). `package.json`의 최소 요구 버전은 Node.js 22.12와 npm 10입니다.

### 1. 백엔드 준비

[BE 로컬 실행 가이드](https://github.com/100-hours-a-week/KTB4-10th-BE/tree/dev#로컬에서-실행하기)에 따라 DB와 Redis를 준비하고 BE를 `http://localhost:8080`에 실행합니다. [헬스 체크](http://localhost:8081/actuator/health)로 상태를 확인할 수 있습니다. 지도와 행사 목록을 데이터와 함께 보려면 BE 가이드의 관광 데이터 적재 단계도 진행합니다. 가이드북 생성까지 체험하려면 BE 가이드에 따라 AI 서버도 실행합니다.

### 2. 프런트엔드 설정 및 실행

FE 저장소 루트에서 의존성을 설치하고 [환경 변수 예시](.env.example)를 복사합니다. 이미 `.env.local`이 있으면 기존 파일을 사용합니다.

```bash
npm ci
cp .env.example .env.local
```

| 환경 변수 | 로컬 설정 |
| --- | --- |
| `VITE_API_BASE_URL` | 빈 값으로 두면 Vite가 `/api` 요청을 `http://localhost:8080`으로 전달합니다. |
| `VITE_KAKAO_MAP_APP_KEY` | 지도 사용 시 카카오 앱의 **JavaScript 키**를 넣고 JS SDK 도메인에 `http://localhost:5173`을 등록합니다. |
| `VITE_SENTRY_DSN` | 선택 항목입니다. 로컬 오류 수집이 필요한 경우에만 설정합니다. |

`VITE_` 변수는 브라우저에 노출되므로 공개 가능한 값만 넣습니다. 시크릿과 실제 환경 파일은 Git에 커밋하지 않습니다.

```bash
npm run dev
```

[localhost:5173](http://localhost:5173)을 엽니다. 로그인 세션을 테스트할 때 브라우저와 BE 설정에 동일하게 `localhost`를 사용합니다.

### 3. 카카오 로그인

카카오 앱의 로그인 Redirect URI에 `http://localhost:8080/api/v1/auth/oauth/callback/kakao`를 등록하고, REST API 키와 Client Secret은 BE에 설정합니다. BE의 FE 복귀 주소는 다음과 같습니다.

```dotenv
OAUTH_SUCCESS_REDIRECT_URI=http://localhost:5173/auth/complete
OAUTH_FAILURE_REDIRECT_URI=http://localhost:5173/auth/error
```

FE는 BE의 카카오 인가 경로로 이동합니다. 로그인 후 회원 상태에 따라 취향 선택 또는 지도로 이동하며, API 요청에는 세션 쿠키를 포함합니다. 상태 변경 요청은 BE의 CSRF 계약을 따릅니다. [API 연동 현황](docs/V1/API-연동-현황.md)

## 기술 구성

- **앱** — React 19, TypeScript, Vite, React Router, Axios
- **웹 앱** — 모바일 중심 SPA, 안전 영역 대응, Web App Manifest, Service Worker
- **지도·알림** — Kakao Maps JavaScript SDK, SSE, Web Push
- **검증** — Vitest, Testing Library, Oxlint

모바일에서는 기기 너비를 사용하고, 데스크톱과 태블릿에서는 앱 셸을 화면 중앙에 표시합니다. 지원 대상으로 최신 Chrome, Safari, Edge를 고려하며 설치와 Web Push 동작은 브라우저·OS 지원 범위에 따릅니다.

```text
src/
├── app/       # 앱 라우팅과 세션 진입 흐름
├── features/  # 인증, 지도, 행사, 가이드북, 알림 등 기능 모듈
├── pages/     # 공통 화면
├── shared/    # 공통 API, 설정, UI, 유틸리티
├── styles/    # 전역 스타일
└── test/      # 테스트 공통 설정
public/        # 정적 자산, 매니페스트, Service Worker
```

## 개발 명령어

```bash
npm run typecheck
npm run lint
npm test -- --run
npm run test:coverage
npm run build
npm run preview
```

GitHub Actions에서 FE를 검증하며, 배포는 `dev`에서 스테이징, `main`에서 운영으로 연결됩니다. FE 빌드의 `dist/`를 S3에 올리고 CloudFront 캐시를 갱신합니다. [스테이징 워크플로](.github/workflows/frontend-cd-staging.yml) · [운영 워크플로](.github/workflows/frontend-cd.yml)

## 개발 문서

[프런트엔드 GitHub Wiki](https://github.com/100-hours-a-week/KTB4-10th-FE/wiki)에서 주제별 문서를 찾아볼 수 있습니다.

- [사용자 흐름](docs/V1/유저-플로우.md) · [API 연동 현황](docs/V1/API-연동-현황.md)
- [프런트엔드 개발 표준](docs/V1/프론트엔드-개발-표준.md) · [성능 최적화 방안](docs/V1/성능-최적화-방안.md)
- [PWA 및 Web Push](docs/V1/PWA-Web-Push.md) · [관측성과 운영](docs/V1/관측성-운영.md)
- [V1 문서 목차](docs/V1/README.md) · [이슈·PR 워크플로](.agents/skills/references/github-workflow.md)
