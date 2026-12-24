---
name: close
description: build/{id}에서 진행한 작업을 종결한다. 기록을 정리하고 shape/{id}를 shape/closed/{yyyy-MM-dd}-{id}로 옮긴 뒤 main으로 squash merge한다. design/{id}에서 실행하면 구현을 미루고 Shape만 main에 합친다.
disable-model-invocation: true
argument-hint: [shape-id]
---

# shapeflow close

대상: $ARGUMENTS

이 Skill의 호출은 사용자가 확인을 마치고 main 반영을 요청했다는 뜻이다.

`build/{id}`에서는 1~4단계로 작업을 종결한다. `design/{id}`에서는 아래 "`design/{id}`에서 Shape만 합치기"를 따른다.

여러 저장소에 걸친 작업이면 이 Skill은 주도 저장소의 Close만 다룬다. 동반 저장소의 반영은 Close가 이끌지 않는다. 동반 저장소는 `/shapeflow:build`의 "여러 저장소에 걸친 작업"에 적힌 같은 형식으로, 사용자가 요청할 때 따로 반영한다. 반영 순서에 따라 동반 저장소가 아직 반영되지 않았어도 Close할 수 있다.

## 1. 대상 확인

- 인자가 없으면 현재 브랜치 `build/{id}`나 `design/{id}`에서 id를 정한다.
- 커밋하지 않은 변경이 있으면 무엇인지 보여주고, 포함할지 묻는다.

## 2. 기록 정리 (`build/{id}` 브랜치에서)

- 프로젝트에 SPEC.md가 있으면, 결과물만 보고 알 수 없는 제약과 데이터 의미 등이 해당 SPEC.md에 반영됐는지 점검한다.
- 사람이 꼭 알아야 할 사용법이나 실행 방법이 바뀌었으면 README에 반영한다.
- 구현하면서 의뢰서와 달라진 점이나 직접 내린 주요 결정이 있으면 의뢰서 끝에 짧게 덧붙인다.
- 동반 저장소가 있으면 저장소별로 반영됐는지, 아직 남았는지를 의뢰서의 진행 기록에 적는다.
- 프로젝트의 CLAUDE.md나 AGENTS.md에 종결·병합 때 할 일이 적혀 있으면 따른다.
- 프로젝트에 검증 명령이 있으면 실행하고 결과를 확인한다.
- `shape/closed/`가 없으면 만든 뒤, `git mv shape/{id} shape/closed/{yyyy-MM-dd}-{id}`로 옮긴다. 날짜는 오늘(종결일)이다.
- 정리한 내용을 커밋한다.

## 3. main으로 squash merge

1. main으로 전환하고 `git merge --squash build/{id}`를 실행한다.
2. 충돌이 나면 멈추고 충돌 내용을 보고한다.
3. 의뢰서를 바탕으로 이 작업 전체를 요약한 커밋 메시지를 써서 커밋한다. 프로젝트의 커밋 메시지 규칙이 있으면 따른다.

## 4. 마무리

- `build/{id}` 브랜치를 지울지 묻는다. squash merge한 브랜치라 `git branch -D`가 필요하다.
- push는 하지 않는다. 사용자가 요청할 때만 한다. 프로젝트에 따라 push가 곧 배포일 수 있다.
- main에 남은 커밋과 옮겨진 `shape/closed/` 경로를 보고한다.
- 아직 반영하지 않은 동반 저장소가 있으면 함께 알린다.

## `design/{id}`에서 Shape만 합치기

Shape는 정리됐지만 구현을 나중으로 미루는 경우다. 아직 구현하지 않아 끝난 작업이 아니므로 `shape/{id}/`를 `shape/closed/`로 옮기지 않는다. SPEC·README 반영과 검증 명령처럼 구현을 전제로 한 2단계의 기록 정리도 하지 않는다.

1. `shape/{id}/`에 커밋하지 않은 변경이 있으면 커밋한다.
2. main으로 전환하고 `git merge --squash design/{id}`를 실행한다. 충돌이 나면 멈추고 충돌 내용을 보고한다.
3. Shape를 요약한 커밋 메시지를 써서 커밋한다. 프로젝트의 커밋 메시지 규칙이 있으면 따른다.
4. `design/{id}` 브랜치를 지울지 묻는다. 이어서 진행할 때는 main에서 새로 시작하므로 지우는 것을 권한다. squash merge한 브랜치라 `git branch -D`가 필요하다.
5. push는 하지 않는다. 사용자가 요청할 때만 한다.
6. main에 남은 커밋을 보고하고, `shape/{id}/`가 진행 중인 상태로 남았다고 알린다. 구현은 `/shapeflow:build {id}`로 시작하고, Shape를 더 다듬으려면 `/shapeflow:design {id}`를 쓴다고 안내한다.
