# shapeflow

기획·디자인·백엔드·프론트엔드처럼 직군으로 나누던 작업을 주체(사람과 Agent)와 단계로 다시 나누고, 코드보다 의도의 형태를 먼저 잡는 개인 작업 방법론입니다.
엄격하게 따르는 규칙이 아니라 유연하게 적용하는 개인 규칙입니다.

## 단계

| 단계 | 주체 | 하는 일 | 명령 |
|---|---|---|---|
| **Shape** (구상) | 사람 + AI | main의 `shape/{id}/`에서 채팅, Claude Design, 프로토타입처럼 실제 구현보다 가벼운 변경으로 의도를 구체화합니다. 의뢰서(`README.md`)와 첨부물을 남깁니다. 여러 개를 동시에 진행해도 됩니다 | 없음 (커지면 `/shapeflow:design {id}`) |
| **Build** (구현) | Agent (사람이 확인하며 오감) | `build/{id}` 브랜치에서 의뢰서가 가리키는 결과물(코드, 디자인, 문서 등)을 고칩니다. 그 작업의 Shape(`shape/{id}/`)가 아직 커밋되지 않았으면 main이 아니라 이 브랜치에서 커밋합니다. 구현과 확인은 한 단계로 봅니다 | `/shapeflow:build {id}` |
| **Close** (종결) | Agent (사람이 요청) | `shape/{id}/`를 `shape/closed/{yyyy-MM-dd}-{id}/`로 옮기고, 기록을 정리한 뒤 main으로 squash merge합니다 | `/shapeflow:close` |

프로젝트 구조가 방법론에 맞는지는 `/shapeflow:doctor`로 언제든 점검합니다.

## 큰 Shape

Shape는 기본적으로 main에서 커밋하지 않고 진행합니다. 의뢰서가 여러 번 바뀌거나 디자인 시안이 쌓일 만큼 커지면 `/shapeflow:design {id}`로 `design/{id}` 브랜치에 옮겨 자유롭게 커밋합니다. 별도 단계가 아니라 Shape를 브랜치에서 진행하는 방식이므로, 여기서는 `shape/{id}/`만 고칩니다.

- **바로 구현할 때:** 같은 브랜치에서 `/shapeflow:build {id}`를 실행합니다. 브랜치 이름이 `build/{id}`로 바뀌고, 디자인 커밋까지 Close에서 하나로 합쳐집니다.
- **구현을 미룰 때:** 같은 브랜치에서 `/shapeflow:close`를 실행합니다. `shape/{id}/`를 `shape/closed/`로 옮기지 않고 main으로 squash merge합니다. 나중에 main에서 `/shapeflow:build {id}`로 구현합니다.

## 여러 저장소에 걸친 작업

한 작업이 여러 저장소를 함께 바꿔야 하면 저장소를 주도와 동반으로 나눕니다. 관계는 작업마다 정하고, 반영 순서는 정하지 않습니다. **Shape 파일 형식과 branch 형식만 모든 저장소에서 똑같이 지킵니다.**

- **주도 프로젝트:** 변경을 주도하는 저장소입니다. 여기서 Shape를 만들고 `/shapeflow:build {id}`로 시작합니다. 의도·범위·결정·진행 기록을 담은 의뢰서는 여기 하나만 둡니다.
- **동반 프로젝트:** 함께 고쳐야 하는 저장소입니다. skill을 실행하지 않고, 주도 저장소의 Agent가 같은 id로 `build/{id}` 브랜치와 `shape/{id}/README.md`를 만듭니다. 이 README에는 주도 저장소와 id, 이 저장소에서 바꾸는 범위만 적습니다.
- **반영:** 각 저장소의 반영(`shape/closed/`로 옮기고 main으로 squash merge)과 push는 사용자가 요청할 때 저장소마다 따로 진행합니다. 동반 저장소가 먼저 반영될 수도, 나중에 반영될 수도 있습니다. `/shapeflow:close`는 주도 저장소만 종결합니다.
- 커밋 메시지, 검증 명령, push가 배포인지 같은 것은 각 저장소의 CLAUDE.md·AGENTS.md를 따릅니다.

## 프로젝트 구조

```
{project}/
  README.md                      # 사람의 진입점
  shape/
    {id}/                        # 진행 중인 구상: 의뢰서(README.md)와 첨부물
    closed/
      {yyyy-MM-dd}-{id}/         # 종결한 작업 (날짜는 종결일)
  ...                            # 결과물: 프로젝트마다 다름 (예: code/, design/, 루트의 작업 파일)
```

- shapeflow가 정하는 것은 `shape/`뿐입니다. 결과물이 어디에 있는지는 프로젝트 구조와 의뢰서가 정하고, 결과물 안의 구조는 그대로 둡니다.
- 결과물 파일로 루트가 지저분해져 `README.md`와 `shape/`가 묻히면 결과물을 디렉토리로 모읍니다.
- `shape/{id}/`의 첨부물(Claude Design 산출물, 프로토타입 등)은 의도를 담은 기록이라 종결한 뒤에는 바꾸지 않습니다. 계속 유지하는 디자인은 `design/` 같은 결과물에 둡니다.
- 결과물만 보고 알 수 없는 제약을 SPEC.md에 적어 두는 프로젝트도 있습니다. shapeflow는 SPEC.md를 강제하지 않고, 있으면 Build와 Close에서 함께 고칩니다. SPEC은 `shape/`를 근거로 삼지 않습니다.

## 설치

```bash
claude plugin marketplace add ~/Workspace/shapeflow
```

```bash
claude plugin install shapeflow@shapeflow
```

설치한 plugin은 version별로 복사해 두고 쓰므로, 이 폴더를 고친 뒤에는 `.claude-plugin/plugin.json`의 `version`을 올리고 업데이트해야 반영됩니다.

```bash
claude plugin marketplace update shapeflow
```

```bash
claude plugin update shapeflow@shapeflow
```

업데이트한 뒤 세션에서 `/reload-plugins`를 실행하거나 세션을 다시 시작합니다.
