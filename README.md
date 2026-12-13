# Manta Ray — 사진작가 포트폴리오

사진작가 가오리(Manta Ray)의 공식 포트폴리오 사이트입니다. Next.js App Router와 Cloudinary로 만들었고,
작가가 사진을 올리면 사이트가 따라 갱신되는 구조입니다.

- 라이브: https://mantaray02.vercel.app
- 작업 폴더별 페이지: `portraits`, `projects`, `commissions`, `about`, `upload-guide`

## 화면

- **홈** — 대표작이 서로 다른 속도로 흐르는 세로 3열 마키. 중앙 오버레이에서 카테고리로 들어갑니다.
- **갤러리** — 사진 비율(세로·가로·정사각)에 맞춰 자동으로 정렬되는 그리드. 모바일은 1~2열, 데스크톱은 3~4열.
- **라이트박스** — 사진을 누르면 전체화면으로 열리고, `←` `→`로 이동, `Esc`로 닫습니다. 순번과 캡션이 함께 나옵니다.
- **작가 정보·문의** — 소개, 경력, 인스타그램·메일 링크.

## 사진 관리

어드민 CMS나 DB 없이 Cloudinary 미디어 라이브러리 폴더에 사진을 올리면 사이트에 반영됩니다.
Cloudinary 설정이 없으면 `public/work/*.svg` 자리표시자로 화면이 비지 않게 동작합니다.

## 보안·운영 설정

- `next.config.ts`에서 CSP, HSTS, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`,
  `Permissions-Policy`(카메라·마이크·결제 차단)를 헤더로 내려보냅니다.
- `middleware.ts`가 요청마다 `x-request-id`를 만들어 로그를 따라갈 수 있게 합니다.
- 잘못된 요청은 `src/lib/errors`의 공통 처리로 응답합니다.

## 실행

```bash
npm install
cp .env.example .env.local
npm run dev
```

`.env.local`(Vercel에서는 프로젝트 환경 변수)

```
NEXT_PUBLIC_SITE_URL=https://mantaray02.com
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=
REVALIDATE_SECRET=        # 선택: /api/revalidate 웹훅용
```

## 구조

```
src/app/          페이지와 API 라우트 (home, portraits, projects, commissions, about, upload-guide)
src/features/     화면 단위 컴포넌트 (home, gallery, works, about, navigation)
src/components/   공통 요소 (커서, 링크, 카테고리 배너)
src/lib/          Cloudinary 연동, 로거, 에러 처리
src/hooks/        스크롤 잠금, Esc 키 처리
```

## 배포

Vercel에 연결해 쓰고 있습니다. 커스텀 도메인은 `mantaray02.com`으로 옮길 예정입니다.
