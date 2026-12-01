---
name: close
description: build/{id}에서 진행한 작업을 종결한다. 기록을 정리하고 shape/{id}를 shape/closed/{yyyy-MM-dd}-{id}로 옮긴 뒤 main으로 squash merge한다.
disable-model-invocation: true
argument-hint: [shape-id]
---

# shapeflow close

대상: $ARGUMENTS

이 Skill의 호출은 사용자가 확인을 마치고 main 반영을 요청했다는 뜻이다.

## 1. 대상 확인

- 인자가 없으면 현재 브랜치 `build/{id}`에서 id를 정한다.
- 커밋하지 않은 변경이 있으면 무엇인지 보여주고, 포함할지 묻는다.

## 2. 기록 정리 (`build/{id}` 브랜치에서)

- 코드로 알 수 없는 제약과 데이터 의미 등이 해당 SPEC.md에 반영됐는지 점검한다.
- 사람이 꼭 알아야 할 사용법이나 실행 방법이 바뀌었으면 README에 반영한다.
- 구현하면서 의뢰서와 달라진 점이나 직접 내린 주요 결정이 있으면 의뢰서 끝에 짧게 덧붙인다.
- 프로젝트의 CLAUDE.md나 AGENTS.md에 종결·병합 때 할 일이 적혀 있으면 따른다.
- 프로젝트에 검증 명령이 있으면 실행하고 결과를 확인한다.
- `git mv shape/{id} shape/closed/{yyyy-MM-dd}-{id}`로 옮긴다. 날짜는 오늘(종결일)이다.
- 정리한 내용을 커밋한다.

## 3. main으로 squash merge

1. main으로 전환하고 `git merge --squash build/{id}`를 실행한다.
2. 충돌이 나면 멈추고 충돌 내용을 보고한다.
3. 의뢰서를 바탕으로 이 작업 전체를 요약한 커밋 메시지를 써서 커밋한다. 프로젝트의 커밋 메시지 규칙이 있으면 따른다.

## 4. 마무리

- `build/{id}` 브랜치를 지울지 묻는다. squash merge한 브랜치라 `git branch -D`가 필요하다.
- push는 하지 않는다. 사용자가 요청할 때만 한다. 프로젝트에 따라 push가 곧 배포일 수 있다.
- main에 남은 커밋과 옮겨진 `shape/closed/` 경로를 보고한다.
