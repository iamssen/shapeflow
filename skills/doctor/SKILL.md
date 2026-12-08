---
name: doctor
description: 현재 프로젝트가 shapeflow 방법론에 맞는지 점검하고 처방한다. 디렉토리 구조, CLAUDE.md(또는 AGENTS.md)의 shapeflow 안내, 진행 중인 작업 상태를 확인한다.
disable-model-invocation: true
---

# shapeflow doctor

현재 프로젝트를 shapeflow 방법론에 비춰 점검하고 처방한다. 처음 적용할 때도, 평소 점검할 때도 쓴다.

## 방법론 요약

- **Shape (구상):** main의 `shape/{id}/`에서 사람과 AI가 의도를 구체화한다. 의뢰서는 `shape/{id}/README.md`이고, Claude Design 산출물 같은 첨부물을 같은 디렉토리에 둔다. 형식은 정하지 않는다. 여러 개를 동시에 진행해도 된다.
- **Build (구현):** `/shapeflow:build {id}`로 `build/{id}` 브랜치에서 구현한다. 그 작업의 Shape(`shape/{id}/`)가 아직 커밋되지 않았으면 main이 아니라 이 브랜치에서 커밋한다. 구현과 확인은 한 단계로 본다.
- **Close (종결):** `/shapeflow:close`로 `shape/{id}/`를 `shape/closed/{yyyy-MM-dd}-{id}/`로 옮기고 main으로 squash merge한다. 날짜는 종결일이다.
- **여러 저장소에 걸친 작업:** 주도 저장소가 의뢰서를 갖고 `/shapeflow:build`로 진행한다. 동반 저장소는 같은 id로 `build/{id}` 브랜치를 만들고, 그 브랜치의 `shape/{id}/README.md`에 주도 저장소와 id, 이 저장소에서 바꾸는 범위만 적는다. 반영할 때 같은 형식으로 `shape/closed/{yyyy-MM-dd}-{id}/`로 옮기고 main으로 squash merge한다.

이 Skill의 설명이 shapeflow의 현재 기준이다. 프로젝트 문서가 shapeflow를 다르게 설명하면 이전 버전으로 본다. 예를 들어 Check 단계, `shape/*` 브랜치, 시작일이 붙은 Shape 디렉토리 같은 것이다.

## 1. 구조 점검

기대하는 구조는 다음과 같다.

```
{project}/
  README.md                      # 사람의 진입점
  CLAUDE.md 또는 AGENTS.md
  shape/
    {id}/                        # 진행 중인 구상
    closed/
      {yyyy-MM-dd}-{id}/         # 종결한 작업
  code/                          # 구현 코드와 도구 설정. 내부는 논리적 구조 유지
    .../SPEC.md
```

git 저장소 루트를 기준으로 다음을 확인한다.

- **`code/`:** 있는지, 루트에 구현 코드나 `code/`로 옮길 수 있는 도구 설정이 남아 있는지 본다.
  - 루트에는 사람의 진입점과, 도구가 저장소 루트에서 찾아야 하는 파일만 둔다. `.claude/`, `.vscode/`, `.gitignore`, git hook 설정, Node 버전 파일, 사람이 실행하는 taskfile 같은 것이다.
  - `package.json`, tsconfig, lint 설정은 대개 `code/`로 옮길 수 있다.
- **`code/` 안의 구조:** 바꾸지 않는다. 논리적 구조는 Agent가 코드를 찾아갈 때도 도움이 된다.
- **`shape/closed/`:** 아래 이름이 `{yyyy-MM-dd}-{id}` 형식인지 본다.
- **SPEC:** `shape/`를 근거로 참조하지 않는지 본다. SPEC에는 코드로 알 수 없는 것만 둔다.

## 2. 안내 설치와 동기화

shapeflow가 Skill 밖에서도 유지되도록 프로젝트의 CLAUDE.md에 아래 안내를 둔다. 프로젝트가 AGENTS.md를 쓰면 그쪽에 둔다.

```markdown
## shapeflow

- 이 프로젝트는 shapeflow(Shape → Build → Close)를 따른다.
- main에서 코드 변경을 요청받았을 때, 그것이 버그 수정 같은 작은 변경이 아니라 무엇을 만들지 정해야 하는 작업이면 바로 구현하지 않는다. Shape로 정리하고 `/shapeflow:build`를 쓰도록 권한다. 사용자가 그대로 진행하라고 하면 따른다.
- `shape/{id}/`는 진행 중인 구상이고, `shape/closed/`는 요청할 때만 읽는다.
- `build/{id}` 브랜치에서는 `shape/{id}/README.md`가 의뢰서다.
- SPEC은 `shape/`를 근거로 삼지 않는다.
```

- **안내가 없으면:** 넣자고 제안한다.
- **`## shapeflow` 절이 있으면:** 위 내용과 비교한다. 다르면 현재 내용으로 바꾸자고 제안한다.
- **절 이름은 다르지만 shapeflow를 설명하는 내용이 있으면:** 이전 버전으로 보고, 위 절로 바꾸자고 제안한다. 단계, 브랜치, 디렉토리 규칙을 길게 설명하는 절이 이에 해당한다.
- **프로젝트에만 필요한 내용:** 검증 명령, 종결 때 할 일 같은 것은 안내 밖에 따로 두도록 처방한다.

사용자가 의도한 예외라고 하면 그대로 둔다.

## 3. 작업 상태 점검

- 종결됐는데 남아 있는 `build/*` 브랜치. main에 `shape/closed/*-{id}`가 있으면 종결된 것이다. 동반 저장소에서 반영을 마친 `build/{id}`도 같은 기준으로 본다.
- 대응하는 `shape/{id}/` 없이 있는 `build/{id}` 브랜치. Shape는 대개 main에 없고 `build/{id}` 브랜치에서 커밋되므로 브랜치 안을 함께 본다. 동반 저장소도 같다.
- 의뢰서(`README.md`)가 없거나 비어 있는 `shape/{id}/`
- 다른 저장소와 id를 가리키는 `shape/{id}/README.md`는 동반 저장소의 Shape로 보고 정상으로 둔다. 주도 의뢰서를 찾아 내용을 점검하지는 않는다.
- 이전 버전 규칙으로 만든 브랜치나 디렉토리. 예를 들면 `shape/*` 브랜치, 날짜로 시작하는 진행 중 Shape다.

## 보고와 처방

- 결과를 **맞는 것**, **고칠 것**, **판단이 필요한 것**으로 나눠 짧게 보고한다. 고칠 것과 판단이 필요한 것에는 어떻게 바꾸면 되는지 함께 적는다.
- 방법론은 유연한 개인 규칙이다. 프로젝트 사정상 다르게 두는 편이 합리적이면 그대로 두라고 말해도 된다. 다만 이전 버전의 shapeflow를 따르는 것은 예외로 보지 않고 업데이트 대상으로 처방한다.
- 고치는 것은 사용자가 요청한 것만 한다.
  - 안내 추가나 교체처럼 작은 변경은 제안하고 동의를 받으면 바로 한다.
  - `code/`로 옮기는 것처럼 큰 변경은 먼저 영향을 설명한다. import와 상대 경로, 실행 위치를 적은 문서, 스크립트와 hook의 경로, 배포·예약 실행 같은 운영 설정이 그 대상이다.

## 하지 않는 것

- **Shape가 충분한지 판단하는 것:** `/shapeflow:build`가 맡는다.
- **코드 품질 검토:** 이 Skill의 범위가 아니다.
- **문제를 알아서 고치는 것:** 처방만 하고, 고치는 것은 요청받은 것만 한다.
