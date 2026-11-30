<p align="center"><img src="dog-face.png" width="120" alt="플래닝펫 강아지"></p>

# 2026-2 소프트웨어시스템설계 11조

일정을 끝내면 경험치와 포인트를 받아 반려동물(강아지, 고양이)을 키우는 일정 관리 데스크톱 앱 **플래닝펫(Planning Pet)** 을 만드는 팀입니다.

플래닝펫 다운로드: **[planningpet.pages.dev](https://planningpet.pages.dev)**

## 저장소

| 저장소 | 무엇인가 | 왜 있나 |
|---|---|---|
| [planning-pet-app](https://github.com/2026-2-software-system-design-11/planning-pet-app) | 플래닝펫 본 저장소. Java 21, Swing 데스크톱 앱과 설계 문서 | 팀이 만드는 앱의 코드와 문서를 한곳에서 이슈와 PR로 관리한다 |
| [planning-pet-landing](https://github.com/2026-2-software-system-design-11/planning-pet-landing) | 플래닝펫 소개와 다운로드 페이지([planningpet.pages.dev](https://planningpet.pages.dev)). 정적 HTML이고 Cloudflare Pages에 올린다 | 사람들이 검색으로 찾아와 버튼 하나로 설치 파일을 받게 한다 |
| [ko-chrono-java](https://github.com/2026-2-software-system-design-11/ko-chrono-java) | "다음주 화요일 오후 3시" 같은 한국어 문장에서 날짜와 시각을 읽는 Java 라이브러리. [ko-chrono](https://github.com/jwn7/ko-chrono)(TypeScript)를 옮겼다 | 플래닝펫에서 문장으로 일정을 넣을 때 쓰려고 따로 만들었다. 아직 앱에 연결하지 않았다 |
| [.github](https://github.com/2026-2-software-system-design-11/.github) | 이슈와 PR 템플릿, 커밋 규칙, CI 검사. 이 첫 화면 글도 여기 있다 | 모든 저장소가 같은 규칙으로 일하게 한다 |
| planning-pet (비공개) | 아이디어 확인용으로 한 번에 만든 첫 앱 | 프로토타입으로 남겨 둔다. 지금 코드와 문서는 planning-pet-app에서 새로 쓴다 |

## 일하는 방법

이슈 → 작업 브랜치 → develop으로 PR → 릴리스 PR(develop → main). 규칙 전체는 [CONTRIBUTING.md](https://github.com/2026-2-software-system-design-11/.github/blob/develop/CONTRIBUTING.md)에 있습니다.
