---
name: design
description: 큰 Shape를 design/{id} 브랜치에서 자유롭게 커밋하며 진행한다. main의 shape/{id}를 브랜치로 옮겨 시작하거나, 이미 있는 design/{id}를 이어간다.
disable-model-invocation: true
argument-hint: <shape-id 또는 shape 디렉토리 경로>
---

# shapeflow design

대상: $ARGUMENTS

Shape는 기본적으로 main의 `shape/{id}/`에서 커밋하지 않고 진행한다. 의뢰서가 여러 번 바뀌거나 디자인 시안이 쌓일 만큼 커지면 이 Skill로 `design/{id}` 브랜치에서 진행한다. 별도 단계가 아니라 Shape를 브랜치에서 진행하는 방식이다.

## 1. 대상 정하기

- 인자가 경로면 마지막 디렉토리 이름을 id로 쓴다.
- 인자가 없으면 진행 중인 `shape/{id}/` 목록을 보여주고 묻는다.
- `design/{id}` 브랜치가 이미 있으면 새로 시작하지 않는다. 그 브랜치에서 의뢰서와 커밋을 읽고 3단계부터 이어간다.
- 새 작업이면 id를 제안하고, 2단계에서 브랜치를 만든 뒤 `shape/{id}/README.md`부터 만든다.

## 2. 브랜치와 커밋

1. main에서 `design/{id}` 브랜치를 만들어 전환한다.
2. `shape/{id}/`에 커밋하지 않은 변경이 있으면 커밋한다. 이미 커밋되어 있으면 커밋하지 않는다.
3. 커밋하지 않은 다른 Shape나 변경은 커밋하지 않고 working tree에 그대로 둔다.

Shape가 충분한지는 묻지 않는다. 그 판단은 `/shapeflow:build`가 맡는다.

## 3. 진행

- 의뢰서, 시안, 프로토타입을 `shape/{id}/`에 둔다. 코드나 `design/` 디렉토리 같은 결과물은 고치지 않는다. 결과물은 Build에서 고친다.
- 의도가 바뀌면 의뢰서를 먼저 고친다. 의뢰서의 형식은 정하지 않는다.
- `design/{id}` 브랜치의 커밋은 이 Skill 호출로 허락된 것으로 본다. 적절한 단위로 알아서 커밋한다. 프로젝트의 커밋 메시지 규칙이 있으면 따른다.

## 4. 마무리 안내

Shape가 충분해지면 같은 브랜치에서 이어 갈 수 있는 두 가지를 안내한다.

- **바로 구현할 때:** `/shapeflow:build {id}`. `design/{id}`가 `build/{id}`로 바뀌고 커밋이 그대로 이어진다.
- **구현을 나중으로 미룰 때:** `/shapeflow:close`. `shape/{id}/`를 진행 중인 상태로 main에 합친다.
