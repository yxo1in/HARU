# HARU

**하루 한 장씩, 면접 질문에 답해요.**

HARU는 매일 하나씩 면접 질문에 답하며 연습하는 앱입니다. AI가 희망 직무에 맞는 질문을 만들어 주고, 답변을 쓰면 점수와 함께 좋았던 점, 아쉬운 점, 더 나은 방향을 빨간펜처럼 첨삭해 줍니다. 연속 기록과 점수 흐름으로 실력이 느는 것도 확인할 수 있어요.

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
