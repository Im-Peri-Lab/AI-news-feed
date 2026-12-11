# 현재 상태

마지막 업데이트: 2026-12-11 (반영한 마지막 PR: #38)

## 리스크·미확인
- CI(GitHub Actions)가 없다. PR 검증은 Vercel 검사와 로컬 `npm run lint`·`npm run build`에 의존한다. 자동 테스트 코드는 리포에서 찾지 못했다.
- 프로덕션 환경변수 등록 상태와 Edge Config 실제 데이터는 리포에서 확인할 수 없다(미확인).

## 현재 기능
- 뉴스 수집: `api/news.ts` — Google News RSS + Naver 뉴스 검색 API(키 없으면 Google만), KST 날짜 필터, 중복 제거, 태그 매칭(#38에서 영문 키워드 뒤 한글 조사·소문자 접두 약어 경계 수정).
- AI 브리핑: `api/briefing.ts` — Gemini 기반 고정 마크다운 브리핑, 기사 원문 링크 연결.
- 태그·카테고리 CRUD: `api/tags*`, `api/categories*` — Vercel Edge Config에 저장, 색은 저장된 카테고리 색이 단일 기준(#31).
- 링크 리다이렉트: `api/r.ts` (http/https만 허용).
- 프론트(`src/`): 뉴스 피드, 날짜 이동, 태그 필터·관리, 브리핑, 맨 위로 버튼, 다크모드, 공유/복사(Kakao 포함).
- 앱 아이콘·파비콘: 네이비/핑크 A 심볼(#34, #36).
- 배포: Vercel, 공개 주소 `https://ai-news-feed-v2.vercel.app`. 로컬 개발 서버는 `api/*` 핸들러를 그대로 재사용한다(#27).

## 다음 작업 후보
- README.md를 사람용 개요로 교체(규칙은 적지 않는다).
- PR에서 `npm run lint`·`build`를 돌리는 GitHub Actions CI 추가
