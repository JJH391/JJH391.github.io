# 테스트는 다 통과했는데 버튼을 누르니 view is not defined

- **한 줄 요약**: 뽑기 버튼을 누르면 `Uncaught ReferenceError: view is not defined`가 나던 것. 원인은 다른 함수 안의 지역 변수를 쓴 것이고, 테스트가 그리기 코드를 안 불러와서 못 잡았다
- **무엇이 있었나**:
  1. 뽑기 화면을 추가했고 규칙 테스트는 모두 통과했다.
  2. 브라우저에서 뽑기 버튼을 누르자 연출이 나오지 않고 콘솔에 에러가 찍혔다.
  3. 연출 시작 시각을 담는 변수를 파일 전체에서 보이는 자리로 옮겨 고쳤다.
- **에러/로그 원문**:

```
Uncaught ReferenceError: view is not defined
    at drawGacha (http://localhost:8765/src/render.js:1127:22)
    at GR.draw (http://localhost:8765/src/render.js:833:38)
    at frame (http://localhost:8765/src/game.js:874:10)
```

- **원인**: `view`는 다른 함수 안의 지역 변수라 `drawGacha`에서는 보이지 않는다. 테스트는 `config.js`, `game.js`, `input.js`만 불러오고 `render.js`는 실행하지 않는다.
- **해결/결론**: 같은 파일의 바깥 범위에 `GACHA` 변수를 두었다. 커밋 `c2964f7`.
- **코드/명령어**:

```js
// 전
if (R && R.n !== view.gachaN) { view.gachaN = R.n; view.gachaAt = t; }

// 후
var GACHA = { n: 0, at: 0 };
if (R && R.n !== GACHA.n) { GACHA.n = R.n; GACHA.at = t; }
```

```js
// 테스트가 불러오는 파일(render.js가 없다)
['config.js', 'game.js', 'input.js'].forEach(function (f) { /* vm으로 실행 */ });
```
