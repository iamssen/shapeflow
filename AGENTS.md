# shapeflow plugin 저장소

## plugin 버전

- 설치된 plugin은 `~/.claude/plugins/cache/shapeflow/shapeflow/{version}/`에 복사된 것을 쓴다. 이 폴더의 파일을 고쳐도 `version`이 같으면 Claude에 반영되지 않는다.
- `skills/`나 `.claude-plugin/` 아래를 고치면 같은 작업 안에서 `.claude-plugin/plugin.json`의 `version`을 올린다. 동작이 바뀌면 minor, 문구만 고치면 patch를 올린다.
- 작업 범위나 바꿀 곳을 정리할 때도 version 올리기를 항목에 넣는다.
- 반영 명령(`claude plugin marketplace update shapeflow`, `claude plugin update shapeflow@shapeflow`)은 사용자에게 안내만 하고, 사용자가 요청할 때만 실행한다. 반영 뒤에는 `/reload-plugins`나 새 세션이 필요하다.
