# 구조도 (Architecture Map)

Storyboard 모노레포가 어떻게 생겼는지 네 장의 그림으로 설명합니다. 세 앱(CLI · 데스크톱 · VSCode 확장)이 하나의 엔진을 어떻게 쓰는지, 패키지마다 무엇을 맡는지, 어떤 데이터가 어디를 오가는지가 주제입니다. 글로 된 규칙은 저장소의 `.claude/rules/`와 `ARCHITECTURE.md`에 있고, 이 페이지는 그 그림판입니다.

읽는 순서는 1 → 2 → 4 → 3을 권합니다. 1장에서 전체 모양과 의존 방향을 잡고, 2장에서 각 패키지가 왜 따로 있는지 보고, 4장에서 앱마다 다른 껍질을 비교한 뒤, 3장은 "어떤 파일이 어디서 나와 어디로 가는가"가 필요할 때 찾아보는 표입니다.

기준 커밋: `main` 4668f141 (2026-10-30). 숫자(매니저 8개, 매니저 동사 64개, 씬 단계 9개, 장편 단계 8개, IPC 메서드 44개, 웹뷰 RPC 33개 등)는 그 시점의 코드에서 센 값입니다.

## 1. 전체 지도

세 앱 → `story-app` → `story-engine` → `story-ai` → `story-model` 순으로 의존합니다. 앱은 `StoryboardApplication`의 매니저 동사만 부르고, `story-app`이 엔진 객체 그래프를 한 번 조립하며, 엔진은 포트(인터페이스)를 통해서만 디스크·AI·설정에 닿습니다. 오른쪽 주황 열이 저장소 밖의 세상(git, 워크스페이스 디스크, Notion/Obsidian, LLM API, `~/.storyboard`)입니다.

![전체 지도](images/architecture/overall-map.png)

- 실선 아래 화살표: 앱이 엔진 동사를 부르는 방향(요청 객체 → 결과 `{ok | failed | cancelled}`).
- 점선 위 화살표: 엔진이 앱에 되묻는 흐름(진행 보고 · 승인 요청 · 일시정지 · prompter 질문).
- 세 앱이 엔진을 쓰는 방식은 같고, 다른 것은 입구(명령 클래스 / IPC 라우터 / 명령·프로바이더)와 어댑터(Node fs / Node fs / `vscode.workspace.fs`)뿐입니다.

## 2. 패키지 역할 카드

패키지는 빌드 없이 TypeScript 소스를 그대로 내주고, 앱이 각자 번들합니다. 공개 계약은 각 패키지의 `index.ts`(`story-model`은 `/contracts` 엔트리도)뿐입니다.

![패키지 역할 카드](images/architecture/package-roles.png)

## 3. 데이터: 워크스페이스 파일과 두 파이프라인

모든 상태는 워크스페이스 폴더의 파일입니다. 앱 셋이 같은 코덱으로 쓰므로 바이트가 같고, `.storyboard/memory`는 커밋되어 장편 연속성을 나르고, `.storyboard/cache`는 git이 무시하는 작업장입니다. 오른쪽은 장편 파이프라인(8단계)과 씬 파이프라인(9단계)이 단계마다 무엇을 읽고 무엇을 쓰는지입니다.

![데이터와 파이프라인](images/architecture/data-and-pipelines.png)

## 4. 앱 내부

각 앱 안에서 요청이 어떤 층을 지나 엔진에 닿고 무엇이 되돌아오는지입니다. 초록 글씨가 경계를 건너는 데이터입니다.

![앱 내부](images/architecture/app-internals.png)

- CLI: argv → `CommandDispatcher` → 명령 클래스 → 매니저 동사 → `CommandOutcome`(stdout 결과 · stderr 진행 · 종료코드).
- 데스크톱: renderer `invoke` → preload → main `ipcRouter`(zod) → 서비스 → 매니저 동사 → DTO와 `run.changed` 이벤트.
- VSCode 확장: 웹뷰 RPC → presentation(명령 · 프로바이더) → 매니저 동사 → 진단 · 진행 · 승인 대화상자.

## 갱신 방법

그림은 HTML 페이지를 헤드리스 Chrome으로 찍은 것입니다. 구조가 바뀌면 숫자와 상자를 고친 뒤 같은 방법으로 다시 찍고, 이 페이지의 기준 커밋을 올립니다.
