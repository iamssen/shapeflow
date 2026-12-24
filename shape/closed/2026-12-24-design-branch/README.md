# 큰 Shape를 브랜치에서 진행하기 (design-branch)

Shape나 디자인 작업이 클 때 `design/{id}` 브랜치에서 자유롭게 커밋하며 진행하고, 그대로 Build로 이어 간 뒤 Close에서 한 번에 squash merge합니다. 구현을 나중으로 미루면 Shape만 main에 합칠 수도 있습니다.

## 배경

지금 Shape는 main에서 커밋하지 않고 진행하며, `/shapeflow:build`가 `build/{id}` 브랜치를 만들 때 처음 커밋합니다. 작은 Shape에는 잘 맞지만 길어지면 문제가 생깁니다.

- Build 전까지 커밋할 곳이 없어 이력도 백업도 없이 파일로만 남습니다. 디자인 시안까지 쌓이면 되돌리거나 비교하기 어렵습니다.
- 그래서 main에 커밋하게 되면 main에 Shape의 중간 커밋이 쌓입니다. lens의 `status`(Health를 대체하는 새 앱)에서 실제로 의뢰서 커밋 2개가 main에 쌓여 취소했습니다. 이 작업은 의뢰서가 여러 번 바뀌었고, 앞으로 디자인 시안도 여러 개 만들 예정입니다.

## 흐름

| 단계 | 작은 Shape (지금과 같음) | 큰 Shape |
| --- | --- | --- |
| Shape | main의 `shape/{id}/`, 커밋하지 않음 | `/shapeflow:design {id}` → `design/{id}` 브랜치에서 자유롭게 커밋 |
| Build | `/shapeflow:build {id}` → main에서 `build/{id}`를 만들고 Shape를 커밋 | `/shapeflow:build {id}` → `design/{id}`의 이름을 `build/{id}`로 바꾸고 이어서 구현 |
| Close | `build/{id}`를 main으로 squash merge | 같음. 디자인 커밋까지 하나로 합쳐짐 |
| Build를 미룰 때 | 해당 없음 | `design/{id}`에서 `/shapeflow:close` → `shape/{id}/`를 그 자리에 둔 채 main으로 squash merge |

디자인은 별도 단계가 아니라 Shape를 브랜치에서 진행하는 방식입니다. 단계는 지금처럼 Shape → Build → Close 셋입니다.

## 결정

- **선택해서 씁니다.** Shape는 기본적으로 지금처럼 main에서 진행합니다. 작업이 커지면 그때 `/shapeflow:design {id}`로 옮깁니다. 브랜치에서 진행하면 여러 Shape를 동시에 진행할 때 전환이나 worktree가 필요하기 때문입니다.
- **브랜치 이름은 `design/{id}`입니다.** Git은 브랜치 이름에 `:`를 허용하지 않아 `design:{id}`는 쓸 수 없습니다. `shape/{id}`는 디렉토리 경로와 같아 `git log shape/{id}` 같은 명령이 "애매한 인자" 오류로 끝나고, 이전 버전의 `shape/*` 브랜치와도 구분되지 않습니다.
- **작업 하나에 브랜치는 하나입니다.** Build를 시작할 때 새 브랜치를 만들지 않고 `design/{id}`의 이름을 바꿉니다. 커밋이 그대로 이어지므로 Close는 지금 있는 브랜치 하나만 main에 합치면 됩니다.
- **Shape만 먼저 main에 합칠 수 있습니다.** Shape는 정리됐지만 Build를 나중으로 미루는 경우입니다. `design/{id}`에서 Close하면 `shape/closed/`로 옮기지 않습니다. 아직 구현하지 않아 끝난 작업이 아니기 때문입니다. main에 진행 중인 Shape로 남고, 나중에 `/shapeflow:build {id}`로 구현하거나 `/shapeflow:design {id}`로 더 다듬습니다.
- **`/shapeflow:design`의 호출을 `design/{id}` 브랜치 커밋의 허락으로 봅니다.** `/shapeflow:build`와 같은 방식입니다. Agent가 적절한 단위로 알아서 커밋합니다.
- **결과물은 고치지 않습니다.** 브랜치에서 진행해도 Shape이므로 의뢰서, 시안, 프로토타입을 `shape/{id}/`에 둡니다. 코드나 `design/` 같은 결과물은 Build에서 고칩니다.
- **드문 상황을 위한 규칙은 두지 않습니다.** 혼자 순서대로 진행하는 개인용 규칙입니다. 브랜치가 엉키거나 그동안 main이 바뀌는 것 같은 일은 생겼을 때 Agent가 git 상태를 보고 처리합니다.

## 바꿀 곳

### `skills/design/SKILL.md` (추가)

다른 skill처럼 `disable-model-invocation: true`로 두어 사용자만 실행합니다.

- **대상 정하기:** 인자의 처리(경로, 생략)는 `build`와 같습니다. `design/{id}`가 이미 있으면 그 브랜치에서 의뢰서와 커밋을 읽고 이어서 진행합니다. 새 작업이면 id를 제안하고 의뢰서부터 만듭니다.
- **시작:** main에서 `design/{id}`를 만들고, `shape/{id}/`에 커밋하지 않은 내용이 있으면 커밋합니다. 다른 Shape나 변경은 커밋하지 않고 working tree에 그대로 둡니다. Shape가 충분한지는 묻지 않습니다. 그 판단은 `build`가 맡습니다.
- **진행:** 위 결정의 커밋 규칙과 결과물을 고치지 않는 규칙을 따릅니다. 의도가 바뀌면 의뢰서를 먼저 고칩니다.
- **마무리 안내:** Shape가 충분해지면 같은 브랜치에서 `/shapeflow:build {id}`로 이어 가거나, Build를 미루려면 `/shapeflow:close`로 Shape만 main에 합칠 수 있다고 안내합니다.

### `skills/build/SKILL.md`

- **3단계:** `design/{id}`에서 시작하는 경우를 더합니다.
  1. 구현을 시작할지 묻고 동의를 받습니다. 지금과 같습니다.
  2. 커밋하지 않은 `shape/{id}/`의 변경이 있으면 커밋합니다.
  3. `git branch -m design/{id} build/{id}`로 이름을 바꾸고 구현으로 넘어갑니다.
- main에서 시작하는 지금의 경로는 그대로 둡니다. Shape만 먼저 합친 작업도 이 경로로 시작합니다. `shape/{id}/`가 이미 커밋되어 있으면 다시 커밋하지 않는 규칙이 지금도 있습니다.

### `skills/close/SKILL.md`

- `build/{id}`에서 실행하는 지금의 절차는 바꾸지 않습니다.
- `design/{id}`에서 실행하면 Shape만 main에 합칩니다.
  1. 커밋하지 않은 `shape/{id}/`의 변경이 있으면 커밋합니다. `shape/closed/`로 옮기지 않고, 구현을 전제로 한 기록 정리(SPEC, README, 검증 명령)는 하지 않습니다.
  2. main으로 squash merge하고, Shape를 요약한 메시지로 커밋합니다.
  3. `design/{id}` 브랜치를 지울지 묻습니다. 나중에 main에서 새로 시작하므로 지우는 것을 권합니다.
  4. Shape가 진행 중인 상태로 main에 남았고, `/shapeflow:build {id}`로 구현을 시작할 수 있다고 알립니다.
- frontmatter의 `description`과 첫 설명에도 이 경우를 반영합니다.

### `skills/doctor/SKILL.md`

- 방법론 요약의 구조, Shape, Build, Close에 `design/{id}`를 반영합니다.
- 프로젝트 안내문(`## shapeflow`)에서 의뢰서를 설명하는 줄을 `design/{id}`와 `build/{id}` 모두로 넓히고, `design/{id}`에서는 `shape/{id}/`만 고친다고 적습니다.

### 그 밖

- `README.md`: 단계 표와 설명에 큰 Shape의 진행 방식을 반영합니다.
- `.claude-plugin/plugin.json`: 동작이 바뀌므로 `version`을 0.5.0으로 올립니다.

## 완료 기준

임시 git 저장소에서 다음을 확인합니다.

- main에 커밋하지 않은 `shape/{id}/`가 `design/{id}`로 옮겨져 커밋되고, 다른 변경은 working tree에 남습니다.
- `design/{id}`가 `build/{id}`로 바뀌고 디자인 커밋이 이어집니다.
- `build/{id}`에서 Close하면 main에는 커밋 하나만 남습니다.
- `design/{id}`에서 Close하면 main에 커밋 하나만 남고 `shape/{id}/`가 그 자리에 있으며, 거기서 `/shapeflow:build {id}`를 시작할 수 있습니다.
- `design/{id}` 없이 main에서 바로 `/shapeflow:build`를 시작하는 지금의 경로가 그대로 동작합니다.

## 하지 않는 것

- 모든 Shape를 브랜치에서 진행하게 하는 것
- Shape가 커졌는지 자동으로 판단해 브랜치로 옮기는 것
- worktree를 만들거나 관리하는 것
- shapeflow를 쓰는 다른 프로젝트의 `AGENTS.md`를 함께 고치는 것. 안내문은 반영한 뒤 각 프로젝트에서 `/shapeflow:doctor`로 맞춥니다.

## 반영한 뒤 이어질 일

lens의 `status`에서 처음 씁니다. 이 의뢰서의 범위가 아니라 lens에서 따로 합니다.

1. plugin을 0.5.0으로 업데이트합니다.
2. lens의 `AGENTS.md`를 고칩니다. shapeflow 안내문을 맞추고, 커밋 표에 `design/{id}`를 추가하고, "의뢰서를 main에 커밋하는 것"이라는 옛 설명을 바로잡습니다.
3. `/shapeflow:design status`로 main에 커밋하지 않고 둔 `shape/status/`를 브랜치로 옮깁니다.

## 정하지 않은 것

- 중단한 디자인의 처리. 제안: 규칙을 두지 않고, 남길 가치가 있을 때만 사용자가 정합니다. 브랜치를 지우면 기록도 사라집니다.

## 구현하며 정한 것

- `build`는 `design/{id}`의 이름을 먼저 바꾼 뒤, 커밋하지 않은 `shape/{id}/`의 변경을 커밋합니다. 의뢰서에 적은 순서와 반대지만 결과가 같고, main에서 시작하는 경로와 커밋 단계를 함께 쓸 수 있습니다.
- `design/{id}`에서 Close하는 절차는 기존 1~4단계에 섞지 않고 `close` skill 끝에 별도 절로 두었습니다.
- Shape만 먼저 합친 작업은 main에 커밋이 두 개 남습니다. Shape를 합칠 때 하나, 구현을 종결할 때 하나입니다.
- 완료 기준은 임시 저장소에서 skill에 적힌 git 절차를 직접 실행해 확인했습니다. 새 skill을 Claude에서 호출해 보는 것은 lens의 `status`에서 처음 합니다.
