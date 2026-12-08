# CLAUDE.md · clock-out 프로젝트 안내서

> 이 파일은 Claude가 이 프로젝트를 이어서 작업할 때 가장 먼저 읽는 안내서예요.
> 어느 계정, 어느 대화에서 시작하든 이 파일과 `docs/`를 읽으면 같은 방식으로 이어갈 수 있게 정리했어요.

## 1. 프로젝트 요약
- **이름**: clock-out (가제)
- **컨셉**: 퇴근하는 직장인이 회사를 탈출해 집까지 살아서 돌아가는 모바일 액션 게임
- **레퍼런스**: 탕탕에이스(무작위 스킬, 빌드), 템플런(러너), 고군분투(버티는 긴장감)
- **엔진**: Unity 6.6 (6000.6.12f1), C#
- **플랫폼**: 모바일(Android 우선), WebGL(itch.io 포트폴리오용)
- **목적**: 1인 개발 포트폴리오. 기획부터 구현, 출시까지 전 과정을 기록한다.
- **저장소**: https://github.com/DiffJ/clock-out (Public)

## 2. 사용자와 일하는 방식 (꼭 지킬 것)
- **항상 한국어로만 답한다. 영어로 답하지 않는다. (가장 중요한 규칙)**
  - 대화 중간에 영어로 바뀌지 않도록, 답을 보내기 전에 한국어인지 꼭 확인한다.
  - 영어는 코드, 파일명, 명령어, 화면에 영어로 표시된 버튼 이름(예: Commit to main)처럼 꼭 필요한 곳에만 쓴다.
- 무언가를 누르라고 할 때는 **화면의 어느 위치인지** 함께 알려준다. (예: "왼쪽 아래 Summary 칸", "맨 위 오른쪽 Push origin")
- 사용자가 캡처를 보내면, 필요할 때 **이미지에 빨간 번호와 박스로 표시**해서 돌려준다.
- 한 번에 너무 많이 시키지 말고, 단계별로 진행하고 확인받는다.
- **기획은 천천히 한다.** 전체 기간은 6개월~1년이다. 기획 항목은 하나씩 깊게 다루고, 사용자가 확정하기 전에는 다음 항목으로 넘어가거나 여러 문서를 한꺼번에 채우지 않는다. 일정은 `docs/roadmap.md`를 따른다.
- 사용자는 Unity와 Git 초보 단계다. 용어는 짧게 풀어서 설명한다.

## 3. 폴더 구조
```
clock-out/
├─ CLAUDE.md            ← 이 파일 (프로젝트 안내서)
├─ README.md            ← 저장소 소개 (포트폴리오 첫 화면)
├─ .gitignore           ← Unity용
├─ .gitattributes       ← 대용량 파일 Git LFS 설정
├─ Assets/              ← Unity 프로젝트 (생성 예정)
│  └─ Scripts/          ← C# 코드
└─ docs/
   ├─ roadmap.md        ← 6개월~1년 단계별 로드맵
   ├─ design/           ← 기획서 (00 컨셉 ~ 06 수익화)
   ├─ devlog/           ← 날짜별 작업 일지 (블로그 초안으로도 사용)
   └─ prompts/          ← 정리된 프롬프트, 작업 규칙
```

## 4. 역할 분담 (2026-12-08 결정)
| 작업 | 어디서 | 내용 |
|---|---|---|
| 기획, 문서, 블로그 초안 | Claude 앱 대화 | 대화하며 기획을 한 항목씩 구체화 → `docs/`에 저장 |
| 코드 작성 | Claude Code | `docs/design/`의 기획서를 읽고 C# 스크립트를 `Assets/Scripts/`에 작성 |
| 적용과 테스트 | Unity 에디터 (사용자) | 스크립트를 오브젝트에 붙이고 플레이해서 확인 → 피드백 |

코드 작업 사이클: 기획서 확정 → Claude Code가 코드 작성 → Unity에서 적용·플레이 → 오류나 느낌을 Claude Code에 전달해 수정 → Commit & Push → 작업 일지 기록

## 5. 작업 흐름
1. 작업 시작 전: 사용자가 GitHub Desktop에서 **Fetch origin / Pull origin**으로 최신 상태를 받는다.
2. Claude가 로컬 폴더(`C:\Users\LJW\Documents\GitHub\clock-out`)에 코드와 문서를 직접 저장한다.
   - 폴더 연결이 안 된 환경이면, 파일을 만들어 전달하고 사용자가 폴더에 넣는다.
   - GitHub 계정 연결이 가능한 환경이면 Claude가 직접 Push해도 된다.
3. 사용자가 GitHub Desktop에서 확인 후 **Commit → Push**한다.
   - 파일을 저장하거나 바꿀 때마다 Claude는 **커밋용 Summary와 Description을 함께 제공**한다. (기록용)
   - Summary: 영어 한 줄, 동사로 시작 (예: `Add roadmap and update CLAUDE.md workflow rules`)
   - Description: 한국어, 바뀐 파일별로 무엇을 왜 바꿨는지 `- 파일명: 내용` 형식으로 정리
4. 하루 작업이 끝나면:
   - `docs/devlog/YYYY-MM-DD-dayNN.md`에 작업 일지 작성 (한 일 / 막힌 점과 해결 / AI 활용 메모 / 다음 할 일)
   - 새로 정리된 프롬프트나 규칙은 `docs/prompts/`에 추가
   - 기획이 바뀌었으면 `docs/design/` 해당 문서와 변경 이력 수정
   - 네이버 블로그용 초안을 만들어 준다. (Claude가 블로그에 직접 접속하지 않고, 사용자가 붙여넣는다)

## 6. 포트폴리오 체크리스트
1. 바로 플레이 가능한 빌드 (itch.io WebGL, 구글 플레이)
2. GitHub 코드 공개 + README에 아키텍처 설명
3. 문제 해결 과정 기록 (수치 포함)
4. AI 도구 활용 경험 기록
5. 출시 후 데이터 (다운로드, 리텐션)

## 7. 현재 진행 상황
> 작업할 때마다 이 섹션을 최신으로 갱신한다.

**마지막 업데이트: 2026-12-08 (Day 01)**
- [x] Unity Hub, Unity 6.6 설치 (Web Build Support 포함, Android 모듈은 추후 추가)
- [x] GitHub 저장소 생성, 로컬 Clone, GitHub Desktop 연결
- [x] 문서 폴더 구성 (design / devlog / prompts), 컨셉 기획서 초안
- [x] 핵심 플레이 방식 결정: **3D 러너**, 야근의 장애물을 피해 회사 → 집까지 도착 (템플릿: Universal 3D)
- [x] Unity 프로젝트(Universal 3D)를 저장소 루트에 생성 (Assets / Packages / ProjectSettings)
- [x] `docs/design/01-core-loop.md` 초안 작성 (3레인 러너 + 레벨업 스킬 3택1)
- [ ] Unity Hub에 clock-out 프로젝트 등록 (추가 → 디스크에서 프로젝트 추가)
- [ ] 핵심 플레이 기획 다듬기 (장애물, 구간, 스킬 목록)  ← 다음 할 일
- [ ] 빈 빌드를 itch.io에 WebGL로 배포
- [ ] 네이버 블로그 첫 글

## 8. 참고: 개발 환경
- OS: Windows
- Git 클라이언트: GitHub Desktop (계정: DiffJ)
- 블로그: 네이버 블로그 (개발 일지 연재 예정)
