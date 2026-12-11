# 결과물 위치를 강제하지 않기 (output-targets)

shapeflow가 강제하는 것은 `shape/`(와 `build/{id}` 브랜치)뿐이어야 합니다. Shape가 무엇을 바꾸는지는 프로젝트와 작업마다 다르므로, `code/` 같은 결과물 위치는 강제하지 않습니다.

## 배경

지금은 여러 곳이 `code/`를 전제합니다.

| 위치 | 내용 |
|---|---|
| `skills/doctor/SKILL.md` 1단계 | `code/`가 있는지 보고, 루트의 구현 코드와 도구 설정을 `code/`로 옮기라고 처방합니다. 방법론 설명과 다르면 이전 버전으로 보기 때문에 예외로 두기도 어렵습니다 |
| `skills/build/SKILL.md` 4단계 | "의뢰서를 기준으로 `code/` 안에서 구현한다" |
| `README.md` 프로젝트 구조 | `code/`와 `code/.../SPEC.md`가 고정 항목입니다 |
| SPEC.md (build, close, doctor) | SPEC 위치가 `code/` 아래로 묶여 있습니다 |
| doctor의 CLAUDE.md 안내 | "main에서 코드 변경을 요청받았을 때" |

이 저장소도 `code/` 없이 루트의 `README.md`와 `skills/`가 결과물입니다. multi-project 작업(`shape/closed/2026-12-07-multi-project/`)에서 "이 저장소에는 `code/`가 없어 루트를 고쳤다"고 따로 적어야 했습니다.

## 다뤄야 하는 경우

1. **Shape → `code/`:** 어떻게 코딩할지 Shape로 정하고 `code/`에 반영합니다. 지금 구조 그대로입니다.
2. **Shape(Claude Design 포함) → `design/` + `code/`:** 디자인을 어떻게 바꿀지 Shape로 정하고 `design/`과 `code/`에 반영합니다.
3. **`code/`, `design/` 없이 작업 파일:** 문서, 설정, skill 같은 작업 파일을 Shape에 따라 고칩니다. 이 저장소가 여기에 해당합니다.

## 원칙

- 모든 프로젝트에서 지키는 것은 `shape/{id}/` → `shape/closed/{yyyy-MM-dd}-{id}/`와 `build/{id}` 브랜치 형식뿐입니다.
- 결과물이 어디에 있는지는 프로젝트 구조와 의뢰서가 정합니다. shapeflow는 결과물 디렉토리 이름을 정하지 않습니다.
- 결과물 안의 구조는 바꾸지 않습니다. 지금 `code/` 안의 구조에 적용하던 규칙을 결과물 전반으로 넓힙니다.
- `shape/{id}/`의 첨부물(Claude Design 산출물, 프로토타입 등)은 의도를 담은 기록입니다. Close할 때 `shape/closed/`로 옮겨지고 더 바뀌지 않습니다. 계속 유지되는 결과물(`design/` 등)과는 다릅니다.
- `code/`를 이미 쓰는 프로젝트는 그대로 맞는 구조로 남습니다. 다시 옮길 일이 없어야 합니다.

## 바꿀 곳 (예상)

- `README.md`
  - 프로젝트 구조에서 `shape/`만 고정하고, 나머지는 "결과물: 프로젝트마다 다름(예: `code/`, `design/`, 루트의 작업 파일)"으로 바꿉니다.
  - Shape 첨부물과 유지되는 결과물의 차이를 한 줄로 적습니다.
- `skills/build/SKILL.md` 4단계
  - "`code/` 안에서 구현한다"를 "의뢰서가 가리키는 결과물을 고치고, 결과물 안의 기존 구조를 따른다"로 바꿉니다.
  - 2단계에서 의뢰서로 어떤 결과물을 바꾸는지 알 수 있는지도 봅니다.
- `skills/doctor/SKILL.md`
  - 기대 구조에서 `code/`를 고정 항목에서 뺍니다.
  - `code/`가 있는지, 루트의 파일을 `code/`로 옮길 수 있는지 처방하는 항목을 뺍니다.
  - 대신 루트가 결과물 파일로 지저분해져 의도(`README.md`, `shape/`)가 묻히고 구현이 지나치게 많아 보이면, 결과물을 디렉토리로 모으는 정리를 권장합니다. 디렉토리 이름은 정하지 않습니다. 보고와 처방 절의 "`code/`로 옮기는 것처럼 큰 변경"도 이 정리를 가리키도록 고칩니다.
  - CLAUDE.md 안내의 "코드 변경"을 결과물 전반을 가리키는 말로 바꿉니다.
  - 방법론 요약에 원칙의 첫 줄을 반영합니다.
- SPEC.md (`README.md`, build, close, doctor): 강제하지 않습니다.
  - `README.md`와 doctor의 프로젝트 구조에서 SPEC.md를 고정 항목에서 뺍니다.
  - build 4단계와 close 2단계의 SPEC 반영·점검은 "프로젝트에 SPEC이 있으면"으로 바꿉니다.
  - "SPEC은 `shape/`를 근거로 삼지 않는다"는 SPEC이 있을 때의 규칙으로 남깁니다.
- `.claude-plugin/plugin.json`: `version`을 0.4.0으로 올립니다.

## 결정

- **루트 정리:** 결과물로 루트가 지저분해져 의도가 묻히고 구현이 지나치게 많아 보이면 doctor가 정리를 권장합니다. 그렇지 않으면 루트에 결과물이 있어도 그대로 둡니다.
- **SPEC.md:** 강제하지 않습니다. 프로젝트에 있으면 build·close가 반영하고 점검합니다.

## 하지 않는 것

- 결과물 디렉토리 목록을 설정 파일이나 CLAUDE.md에 선언하게 하는 것
- `code/`를 쓰는 기존 프로젝트를 다른 구조로 옮기라고 처방하는 것
- 단계 이름 Build(구현)를 바꾸는 것
- Claude Design 같은 외부 도구에 결과물을 반영하는 절차를 shapeflow에 넣는 것

## 구현하며 정한 것

- build는 프로젝트에 SPEC.md가 없으면 새로 만들지 않는다.
- doctor는 `code/`나 SPEC.md를 필수 구조로 설명하는 문서를 이전 버전으로 본다. 프로젝트가 실제로 `code/`나 SPEC.md를 쓰는 것은 이전 버전으로 보지 않는다.
- doctor의 CLAUDE.md 안내에서는 "코드 변경"만 "변경"으로 바꾸고, "SPEC은 `shape/`를 근거로 삼지 않는다" 줄은 그대로 두었다.
- 이 작업과 함께, skill을 고치면 plugin version을 올린다는 규칙을 담은 저장소 `CLAUDE.md`를 추가했다. plugin version은 0.4.0으로 올렸다.
