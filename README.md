# HARU

**하루 한 장씩, 면접 질문에 답해요.**

HARU는 매일 하나씩 면접 질문에 답하며 연습하는 앱입니다. AI가 희망 직무에 맞는 질문을 만들어 주고, 답변을 쓰면 점수와 함께 좋았던 점, 아쉬운 점, 더 나은 방향을 빨간펜처럼 첨삭해 줍니다. 연속 기록과 점수 흐름으로 실력이 느는 것도 확인할 수 있어요.

## 유저 플로우

```mermaid
flowchart TD
    start([앱 시작]) --> login[회원가입 / 로그인]
    login -->|구글로 처음 가입| job[직무 선택]
    login --> home[홈<br>연속 기록 · 점수 흐름 · 오늘의 목표]
    job --> home

    home --> tab{오늘 답변했나?}
    tab -->|아직| category[질문 유형 고르기]
    category --> generate[AI 질문 생성]
    generate --> write[답변 쓰기]
    write --> grade[AI 채점]
    grade --> result[첨삭 결과<br>점수 · 좋았던 점 · 아쉬운 점 · 개선 제안]

    tab -->|완료| done[오늘 완료]
    done --> detail[기록 상세]
    home --> record[기록 탭] --> detail

    result -->|다시 답하기| write
    detail -->|다시 답하기| write
```

- 정식 답변은 **하루에 한 번**, 같은 질문 다시 답하기는 하루 5번까지 할 수 있어요.
- 질문 생성이나 채점에 실패하면 다시 시도할 수 있어요.

## 주요 스택

| 구분 | 기술 |
|---|---|
| 앱 | Expo (React Native), Expo Router, TypeScript |
| 서버 | Node.js, Express |
| 데이터베이스 | MySQL 8 |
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