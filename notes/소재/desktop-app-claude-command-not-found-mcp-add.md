# Claude 데스크톱 앱을 쓰는데 터미널에서 claude 명령이 안 됨

- **한 줄 요약**: MCP를 연결하려고 터미널에 `claude mcp add`를 쳤는데 명령이 없던 것. 데스크톱 앱 안에 든 실행 파일로 등록하니 연결됨
- **무엇이 있었나**:
  1. 게임 에디터가 알려 준 `claude mcp add ...` 명령을 터미널에 붙여 넣었는데 실행되지 않았다.
  2. `which claude`로 확인하니 설치된 명령이 없었다. Claude Code는 데스크톱 앱으로만 쓰고 있었다.
  3. 앱 폴더 안의 `claude` 실행 파일로 같은 명령을 실행하니 등록과 연결 확인이 됐다.
  4. 하지만 이미 열려 있던 대화에는 MCP 도구가 나타나지 않았다. 그 대화에서는 같은 주소로 HTTP(JSON-RPC) 요청을 직접 보내서 썼다.
- **에러/로그 원문**:

```
claude not found
```

```
Added HTTP MCP server oasisw with URL: https://hana.oasisw.ai/api/mcp to local config
oasisw: https://hana.oasisw.ai/api/mcp (HTTP) - ✔ Connected
```

- **원인**: 데스크톱 앱은 자기 폴더 안에 `claude` 실행 파일을 따로 갖고 있고, 이 맥의 터미널 PATH에는 `claude`가 없었다.
- **해결/결론**: 앱 안 실행 파일의 전체 경로로 등록했다. 토큰은 프로젝트 파일이 아니라 `~/.claude.json`에 저장된다. 글에 토큰 원문은 넣지 말 것.
- **코드/명령어**:

```bash
which claude
"$HOME/Library/Application Support/Claude/claude-code-fixed/a/claude.app/Contents/MacOS/claude" \
  mcp add --transport http oasisw https://hana.oasisw.ai/api/mcp --header "Authorization: Bearer <토큰>"
```
