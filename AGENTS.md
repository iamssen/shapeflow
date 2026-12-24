# shapeflow plugin 저장소

## plugin 버전

- 이 폴더를 marketplace로 등록해 쓰므로 Claude Code는 복사본이 아니라 이 폴더의 파일을 직접 읽는다. 따로 업데이트하지 않아도 고친 내용이 반영된다.
- 이미 열려 있는 세션은 이전 내용을 그대로 쓴다. 새 내용을 쓰려면 그 세션에서 `/reload-plugins`를 실행하거나 새 세션을 연다. 사용자에게 이것만 안내한다.
- `skills/`나 `.claude-plugin/` 아래를 고치면 같은 작업 안에서 `.claude-plugin/plugin.json`의 `version`을 올린다. 동작이 바뀌면 minor, 문구만 고치면 patch를 올린다.
- 작업 범위나 바꿀 곳을 정리할 때도 version 올리기를 항목에 넣는다.
