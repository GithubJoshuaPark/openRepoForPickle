# AGENTS.md — AI Agent 세미나 발표 사이트 작업 지침서 (전역 + 특화 규칙)

이 문서는 로컬 PC에서 `git clone` 후 LLM 코딩 에이전트가 즉시 연속 작업을 수행할 수 있도록 정리한 정본 지침서입니다.

---

## 0. 전역규칙 최우선 항목 (절대 준수)

1. **GitHub 원격 저장소 소유자 전용 메뉴 절대 접근 금지**: GitHub 원격 저장소의 `Settings`, `Environments`, `Secrets`, `Pages` 설정, `Collaborators`, `Branches` 보호 규칙 등 **소유자(Owner) 사용 메뉴는 절대 접근하지 않는다.** 배포·업로드는 `main` 브랜치 파일 업로드(`/upload/main`)와 공개 URL·raw 파일 확인만 수행하며, 저장소 설정 변경이 필요할 때는 직접 접근하지 않고 사용자에게 요청한다.

---

## 1. 프로젝트 개요 & 현재 상태

- **프로젝트명**: AI Agent 전략·기술 세미나 발표 사이트 (`[PKL:PRJ:open-repo-for-pickle]`)
- **라이브 URL**: https://githubjoshuapark.github.io/openRepoForPickle/
- **GitHub 저장소**: `GithubJoshuaPark/openRepoForPickle` (`main` 브랜치 · GitHub Pages 루트 배포)
- **연동 대시보드**: `GithubJoshuaPark/pickle-prjs-dash-board` (`data/dashboard.json`)
- **내용**: 15장 분량의 AI Agent 전략/기술 세미나 슬라이드 ("AI Agent = Reasoning RPA", UiPath 재조명, Foundation Model vs Agent 기업, AEO·MCP 인터넷 유통 변화)

---

## 2. 전역규칙 (Global Rules)

1. **단계적 원자적 개발**: 슬라이드 내용이나 스타일 수정 전 변경 범위를 정리하고, 390×844 모바일 및 데스크톱 화면에서 제목 줄바꿈·넘침이 없는지 확인합니다.
2. **OG 미리보기 & 이중 검증**: `og-image.png`(1200×630) 및 OG/Twitter 메타태그를 유지하고, 배포 후 HTTP 200·MD5 일치·콘솔 에러 0건을 확인한 뒤 `pickle-prjs-dash-board/data/dashboard.json`을 동기화합니다.

---

## 3. 세미나 발표 사이트 특화 규칙

- **단일 파일 구조**: `index.html`에 15장 슬라이드 요약·발표 대본 토글·목차·키보드(`←`/`→`) 및 터치 스와이프 내비게이션이 들어 있습니다.
- **타이포그래피**: 짙은 남색 배경 + 인디고·스카이 강조색, `.slide-title` 모바일 `word-break: keep-all`을 유지해 제목이 어색하게 끊기지 않게 합니다.

---

## 4. 빠른 시작

```bash
git clone https://github.com/GithubJoshuaPark/openRepoForPickle.git
cd openRepoForPickle
python3 -m http.server 8080
```
