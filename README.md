# 포근한 발자국

반려동물 쇼핑, 펫줍, 펫쇼츠를 한곳에 담는 Cloudflare 기반 프로젝트입니다. Astro 웹과 Hono API를 별도 앱으로 운영해 추후 Flutter 앱도 같은 API를 사용합니다.

## 폴더 구조

- `apps/web`: Astro 프론트엔드와 Cloudflare Workers 설정
- `apps/api`: Hono API Worker, D1·Drizzle·Zod 설정

웹과 API는 각각 독립적으로 실행하고 배포합니다. Flutter 앱은 배포된 Hono API 주소를 사용합니다.

## 데이터 모델 초안

`users`와 `pets`는 `user_pets` 연결 테이블을 통한 N:N 관계입니다. 한 사용자가 여러 반려동물과 연결되고, 한 반려동물도 여러 사용자와 연결될 수 있습니다. 연결 행에는 관계 유형(`owner`, `family_member`, `caregiver`)과 대표 반려동물 여부를 저장합니다.

## 시작하기

1. Node.js 22.12 이상을 준비하고 루트에서 의존성을 설치합니다: `npm install`
2. Hono API의 `apps/api/wrangler.jsonc`에서 D1 `database_id`를 실제 Cloudflare D1 ID로 바꿉니다.
3. 마이그레이션을 생성합니다: `npm run db:generate`
4. 로컬 D1에 적용합니다: `npm run db:migrate:local`
5. 별도 터미널에서 `npm run dev:api`와 `npm run dev:web`을 실행합니다.

API는 `/api/health` 상태 확인 경로와 추후 Ollama 연동을 위한 `/api/ai/assist` 자리표시자를 포함합니다. Ollama 호출은 아직 연결하지 않았습니다.
