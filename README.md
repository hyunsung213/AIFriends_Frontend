<!-- portfolio:features:start -->
## AIFriends — 어르신을 위한 AI 말벗·마음 정리

> 60대 이상 사용자와 음성으로 대화하며 기억을 쌓고 주간 마음 리포트를 만드는 AI 말벗 서비스임

혼자 지내는 60대 이상 사용자가 AI와 말하듯 대화하고, 대화에서 나온 내용을 본인이 승인한 기억으로만 남기는 서비스다. 사용자는 기분을 고르고 음성으로 이야기하면 AI가 승인된 기억을 검색해 말투에 맞춰 답하고, 대화가 끝나면 요약과 주간 리포트를 받는다. 위험 발언 감지와 진단 표현 제한 같은 안전 장치를 백엔드에 두었다. 프론트엔드와 백엔드를 별도 저장소로 나누어 구현했다.

- **기간:** 2026.07.08 – 2026.07.10
- **형태:** 개인 프로젝트
- **내 역할:** 프론트엔드·백엔드 저장소 커밋 전부(8/8)
- **진행 상태:** 동작하는 프로토타입
- **저장소:** [AIFriends_Frontend](https://github.com/hyunsung213/AIFriends_Frontend) (프론트엔드) · [AIFriends_Backend](https://github.com/hyunsung213/AIFriends_Backend) (백엔드)
- **이 저장소:** 프론트엔드

### 주요 기능

#### 사용자 · 온보딩

- **회원가입·로그인** — 이메일·비밀번호로 가입·로그인하고 JWT 액세스/리프레시 토큰을 발급받는다. 비밀번호는 bcrypt로 해싱하며, 로그인·가입 실패 시 서버 중단·자격 증명 오류 같은 구체적인 메시지를 보여 준다.
- **온보딩** — 첫 진입 때 호칭과 말투, 기억 저장 동의 여부를 단계별로 받아 프로필로 저장한다.
- **설정** — 호칭, AI 말투, 대화 기록 저장 동의 상태를 보여 주고 대화 기록 전체 삭제·로그아웃 메뉴를 둔다.

#### AI 대화

- **기분 선택** — '그냥 이야기하고 싶어요', '마음이 조금 허전해요', '잠들기 전에' 등 5가지 중 오늘의 대화 분위기를 고르고 대화를 시작한다.
- **음성 대화** — 브라우저에서 녹음한 음성을 서버로 올리면 Gemini로 받아쓰고 같은 대화 흐름으로 답을 만든다. AI 답변은 브라우저 음성 합성(TTS)으로 읽어 주고 마이크 권한 안내 화면이 있다.
- **텍스트 대화** — 음성 외에 텍스트 메시지로도 대화하며, 응답에 사용된 기억 목록(usedMemories)과 위험 단계가 함께 반환된다.
- **저장·나가기** — 대화 중 나가기 버튼을 누르면 저장 여부를 묻는 모달이 뜨고, 저장하면 대화를 종료해 요약 화면으로 이동한다.

#### 기억 · 개인화

- **기억 후보 승인** — 대화 종료 시 LLM이 기억 후보를 뽑고, 사용자가 승인한 항목만 장기 기억으로 저장한다. 저장 동의를 끈 사용자는 저장되지 않는다.
- **RAG 기억 검색** — 승인되고 삭제되지 않은 기억만 임베딩(pgvector 코사인 거리)으로 검색해 답변 프롬프트에 넣는다. pgvector가 없으면 키워드 기반 검색으로 대체한다.
- **기억 유형 분류** — 핵심·의미·절차적·일화적 기억 등 11가지 유형으로 저장하고 중요도를 매긴다. 프롬프트에는 유형 라벨을 붙여 전달한다.
- **지난 이야기 관리** — 저장된 기억 목록을 보고 항목별로 삭제할 수 있다.
- **대화 요약** — 대화가 끝나면 오늘의 마음, 많이 나온 이야기, 내일 해볼 작은 행동을 요약 화면으로 보여 준다.

#### 리포트 · 안전

- **주간 마음 리포트** — 한 주의 한 줄 요약, 자주 나온 마음, 좋았던 순간, 다음 주 작은 제안을 보여 주며 서버에서 생성·재생성한다.
- **위험 발언 감지** — '죽고 싶다' 등 고위험 문구는 규칙으로 먼저 감지해 LLM 대신 119·가족 연락을 권하는 고정 안전 응답을 돌려준다. 중간 위험 문구도 단계로 기록한다.
- **진단 표현 제한** — AI 답변에서 우울증·치매 같은 진단 용어를 치환하고, 리포트는 '관찰된 대화 경향' 중심으로 쓴다.
- **대화 신호 기록** — 대화 문장에서 수면·기분 관련 표현을 규칙으로 찾아 PHQ-9·GDS·GAD-7·PSS 항목 형태로 저장하고, 음성의 말속도·휴지 횟수를 대본 기반으로 추정해 함께 저장한다. 진단이 아닌 관찰용이라고 메타데이터에 명시한다.

#### 운영 · 개발 도구

- **데모 페르소나 시드** — 가상 사용자(1952년생)의 기억·요약된 대화·감정 기록·주간 리포트를 한 번에 만드는 시드 스크립트로 데모를 바로 시연한다.
- **API 보호** — Zod 요청 검증, Helmet, CORS, rate limit, Pino 로깅을 적용하고 커밋에서 프런트 도메인 CORS와 Render 빌드 설정을 조정했다.

### 구조

- 프론트엔드: Next.js 14(App Router) + React 18 + TypeScript + Tailwind CSS + Zustand + Axios + Framer Motion — 큰 글씨 모바일 화면, 음성 녹음·TTS
- 백엔드: Node.js + Express + TypeScript — REST API(인증·온보딩·대화·기억·리포트), JWT, multer 음성 업로드, ffmpeg-static
- DB: PostgreSQL(Supabase) + Prisma, pgvector 임베딩 검색
- AI/외부 API: Gemini API — 대화·기억 후보(빠른 모델), 요약·주간 리포트(품질 모델), 임베딩, 음성 받아쓰기
- 배포: Render 빌드 설정(백엔드)

### 기술 스택

`Next.js` · `React` · `TypeScript` · `Tailwind CSS` · `Zustand` · `Express` · `Prisma` · `PostgreSQL` · `pgvector` · `Gemini API` · `JWT` · `Zod`

<!-- portfolio:features:end -->

This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app).

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.
