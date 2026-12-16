# [확인 필요] CORS를 열었는데도 https 페이지에서 localhost fetch가 실패

- **한 줄 요약**: https 에디터 페이지에서 `http://localhost:8766` 파일을 가져오려다 Failed to fetch가 난 것. 원인은 확인하지 못함
- **무엇이 있었나**:
  1. 코드 파일을 에디터로 옮기려고 CORS 헤더를 붙인 로컬 서버를 열었다.
  2. 에디터 페이지에서 `fetch`하자 실패했다. 같은 서버의 그림을 `<img>`로 불러와도 실패했다.
  3. 에디터 페이지의 CSP를 확인했는데 헤더와 meta 태그 모두 없었다.
  4. 코드는 편집기에 붙여 넣고, 그림은 직접 끌어다 올리는 방법으로 바꿨다. 나중에 MCP를 연결한 뒤로는 코드를 MCP로 올렸다.
- **에러/로그 원문**:

```
TypeError: Failed to fetch
    at <anonymous>:1:16
```

- **원인**: **확인 필요.** CSP는 페이지에 없는 것으로 확인했다. 앱에 내장된 브라우저가 막은 것인지, 브라우저의 로컬 네트워크 접근 제한인지는 확인하지 않았다. 일반 Chrome에서 같은 요청을 해 보고 콘솔 메시지를 봐야 한다.
- **해결/결론**: 원인을 고친 것은 아니고 다른 방법으로 옮겼다. 파일이 똑같이 옮겨졌는지는 SHA-256으로 비교했다.
- **코드/명령어**:

```python
self.send_header('Access-Control-Allow-Origin', '*')
self.send_header('Access-Control-Allow-Private-Network', 'true')
```

```js
var r = await fetch('http://localhost:8766/src/audio.js');
```
