# shapeflow

기획·디자인·백엔드·프론트엔드처럼 직군으로 나누던 작업을 주체(사람과 Agent)와 단계로 다시 나누고, 코드보다 의도의 형태를 먼저 잡는 개인 작업 방법론입니다.
엄격하게 따르는 규칙이 아니라 유연하게 적용하는 개인 규칙입니다.

## 단계

| 단계 | 주체 | 하는 일 | 명령 |
|---|---|---|---|
| **Shape** (구상) | 사람 + AI | main의 `shape/{id}/`에서 채팅, Claude Design, 프로토타입처럼 실제 구현보다 가벼운 변경으로 의도를 구체화합니다. 의뢰서(`README.md`)와 첨부물을 남깁니다. 여러 개를 동시에 진행해도 됩니다 | 없음 |
| **Build** (구현) | Agent (사람이 확인하며 오감) | Shape를 main에 커밋하고 `build/{id}` 브랜치에서 구현합니다. 구현과 확인은 한 단계로 봅니다 | `/shapeflow:build {id}` |
| **Close** (종결) | Agent (사람이 요청) | `shape/{id}/`를 `shape/closed/{yyyy-MM-dd}-{id}/`로 옮기고, 기록을 정리한 뒤 main으로 squash merge합니다 | `/shapeflow:close` |

프로젝트 구조가 방법론에 맞는지는 `/shapeflow:doctor`로 언제든 점검합니다.

## 프로젝트 구조

```
{project}/
  README.md                      # 사람의 진입점
  shape/
    {id}/                        # 진행 중인 구상: 의뢰서(README.md)와 첨부물
    closed/
      {yyyy-MM-dd}-{id}/         # 종결한 작업 (날짜는 종결일)
  code/                          # 구현 코드와 도구 설정. 내부는 논리적 구조 유지
    .../SPEC.md                  # 코드로 알 수 없는 것만, 기능별 디렉토리에
```

## 설치

```bash
claude plugin marketplace add ~/Workspace/shapeflow
```

```bash
claude plugin install shapeflow@shapeflow
```

marketplace를 폴더로 등록했으므로 이 폴더를 고친 뒤 세션에서 `/reload-plugins`를 실행하면 반영됩니다.
