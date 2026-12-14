# HARU

**하루 한 장씩, 면접 질문에 답해요.**

HARU는 매일 하나씩 면접 질문에 답하며 연습하는 앱입니다. AI가 희망 직무에 맞는 질문을 만들어 주고, 답변을 쓰면 점수와 함께 좋았던 점, 아쉬운 점, 더 나은 방향을 빨간펜처럼 첨삭해 줍니다. 연속 기록과 점수 흐름으로 실력이 느는 것도 확인할 수 있어요.

👉 **웹에서 써 보기: https://yxo1in-client.expo.app**

## 유저 플로우

> 백엔드 개발자를 준비하는 취업 준비생 **지민**의 하루

### 1. 가입하기

구글 계정으로 로그인하고, 희망 직무로 **백엔드 개발자**를 고릅니다.

### 2. 홈 확인하기

홈에서 **3일 연속** 답변한 기록과 최근 점수를 보고, 오늘 질문에 답하러 갑니다.

### 3. 질문 받기

질문 유형 중 **기술**을 고르면 AI가 직무에 맞는 질문을 만들어 줍니다.

> "REST API 서버에 요청이 한꺼번에 몰릴 때, 어떻게 대처할 수 있는지 설명해 주세요."

마음에 안 들면 **다른 질문 받기**를 누를 수 있습니다.

### 4. 답변 쓰기

공책처럼 생긴 화면에 답변을 적고 제출합니다.

> "먼저 사용자별 요청 횟수를 제한하고, 자주 조회하는 데이터는 캐시에 저장해 DB 부담을 줄이겠습니다."

### 5. 첨삭 받기

잠시 기다리면 점수와 첨삭이 도착합니다.

> **78점**
>
> - ⭕ 좋았던 점: 요청 제한과 캐시라는 구체적인 방법을 제시했어요.
> - 🔺 아쉬운 점: 실제로 적용해 본 경험이 드러나지 않아요.
> - ✏️ 이렇게 바꿔보면: 프로젝트에서 캐시를 써서 응답 속도를 줄인 사례를 덧붙여 보세요.

### 6. 다시 답하기

첨삭을 반영해 같은 질문에 다시 답하니 **86점**, 원본보다 8점 올랐습니다.

### 7. 돌아보기

기록 탭에서 지난 답변과 점수 흐름을 확인합니다. 내일 0시가 지나면 새 질문에 답할 수 있습니다.

## 주요 스택

| 구분 | 기술 |
|---|---|
| 앱 | Expo (React Native), Expo Router, TypeScript |
| 서버 | Node.js, Express |
| 데이터베이스 | MySQL 8 (배포: TiDB Cloud) |
| 인증 | JWT, Google 로그인 |
| AI | Groq API (`openai/gpt-oss-120b`) |

## 폴더 구조

```
HARU
├── client                # 앱 (Expo)
│   ├── assets            # 이미지, 아이콘
│   └── src
│       ├── app           # 화면 (파일 이름이 곧 경로)
│       ├── components    # 공용 UI 컴포넌트
│       ├── constants     # 색, 폰트, 직무 목록
│       └── lib           # API 요청, 토큰 저장 등
└── server                # API 서버 (Express)
    ├── db                # 테이블 정의, 시드 데이터
    └── src
        ├── routes        # API
        ├── middleware    # 로그인 확인
        └── lib           # AI 질문 생성·채점, 날짜 계산
```

## 배포

| 구분 | 주소 | 서비스 | 배포 방식 |
|---|---|---|---|
| 웹 | https://yxo1in-client.expo.app | EAS Hosting | `client/` 가 main 에 푸시되면 GitHub Actions 가 자동 배포 |
| API 서버 | https://haru-server-umhj.onrender.com | Render (무료, 싱가포르) | main 에 푸시되면 Render 가 자동 배포 |
| DB | - | TiDB Cloud Starter (무료, 싱가포르) | 스키마 변경 시 직접 실행 |

```
브라우저 ──▶ 웹 (EAS Hosting) ──▶ API 서버 (Render) ──▶ DB (TiDB Cloud)
```

### 웹 (EAS Hosting)

- 워크플로: [`.github/workflows/deploy-web.yml`](.github/workflows/deploy-web.yml)
- `client/` 폴더가 바뀐 커밋이 main 에 올라가면 웹을 빌드해서 프로덕션에 배포합니다. Actions 탭에서 **Deploy web → Run workflow** 로 직접 돌릴 수도 있습니다.
- 필요한 값 (GitHub 저장소 Settings → Secrets and variables → Actions)

| 종류 | 이름 | 값 |
|---|---|---|
| Secret | `EXPO_TOKEN` | expo.dev → Account settings → Access tokens 에서 만든 토큰 |
| Variable | `EXPO_PUBLIC_API_URL` | API 서버 주소 |
| Variable | `EXPO_PUBLIC_GOOGLE_CLIENT_ID` | 구글 웹 클라이언트 ID |

> `EXPO_PUBLIC_*` 값은 빌드할 때 코드에 들어갑니다. 값을 바꿨다면 워크플로를 다시 돌려야 반영됩니다. 로컬 `client/.env` 는 로컬 개발용이고 배포에는 쓰이지 않습니다.

### API 서버 (Render)

- 설정: [`render.yaml`](render.yaml) (Blueprint). `server/` 를 `npm ci` 로 빌드하고 `npm start` 로 실행합니다.
- 상태 확인: `/api/health` 가 `{"db":"connected"}` 를 돌려주면 정상입니다.
- 환경변수는 Render 대시보드 → haru-server → Environment 에서 관리합니다.

| 이름 | 값 |
|---|---|
| `DB_HOST`, `DB_USER`, `DB_PASSWORD` | TiDB Cloud 의 Connect 화면에 나오는 값 |
| `DB_PORT` / `DB_NAME` / `DB_SSL` | `4000` / `haru` / `true` (render.yaml 에 고정) |
| `JWT_SECRET` | Render 가 자동 생성 |
| `GROQ_API`, `GOOGLE_CLIENT_ID` | `server/.env` 와 같은 값 |

> 무료 플랜이라 15분 동안 요청이 없으면 서버가 잠듭니다. 잠든 뒤 첫 요청은 50초 정도 걸릴 수 있습니다.

### DB (TiDB Cloud)

- MySQL 호환 클라우드 DB 입니다. 접속할 때 TLS 가 필요해서 `DB_SSL=true` 로 연결합니다.
- 테이블을 처음 만들 때는 `server` 폴더에서 TiDB 접속 정보를 넣고 `npm run db:init` 을 실행합니다. **모든 테이블을 지우고 다시 만드니** 운영 데이터가 있을 때는 실행하지 않습니다.

  ```powershell
  $env:DB_HOST="..."; $env:DB_PORT="4000"; $env:DB_USER="..."; $env:DB_PASSWORD="..."; $env:DB_SSL="true"
  npm run db:init
  ```

- TiDB 는 `CHECK` 제약을 기본으로 검사하지 않습니다. 값 검증은 서버 코드에서 합니다.

### 구글 로그인

- Google Cloud Console 의 OAuth 웹 클라이언트에서 **승인된 자바스크립트 원본**에 웹 주소(`https://yxo1in-client.expo.app`)가 등록되어 있어야 합니다. 빠져 있으면 `origin_mismatch` 오류가 납니다.
- 로컬에서 테스트할 때는 `http://localhost:8081` 도 등록합니다.
