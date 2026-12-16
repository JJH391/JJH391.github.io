# 에디터 화면에는 내 게임이 안 보이는데 Launch에는 나온다

- **한 줄 요약**: OasisW 에디터를 열면 회색 상자와 바닥만 보이고 게임이 안 나오던 것. 게임이 고장 난 게 아니라, 스크립트가 Launch할 때 실행되면서 화면을 만드는 구조였다
- **무엇이 있었나**:
  1. "게임 만들러 가기"로 에디터를 열었더니 상자, 바닥, 카메라만 있었다.
  2. 장면을 조회해 보니 물체는 Camera, Light, Box, Plane뿐이었고, 게임 스크립트 `ghostRun`은 Camera에 붙어 있었다.
  3. Launch로 열면 게임 메뉴가 정상으로 나왔다.
  4. 필요 없는 Box, Plane, Light를 지운 뒤에도 게임은 그대로 실행됐다.
- **에러/로그 원문**: 에러는 없음. 장면 조회 결과:

```
Camera True ['camera', 'script']
Light True ['light']
Box True ['render']
Plane True ['render']
```

- **원인**: 게임은 3D 물체가 아니라 2D 캔버스다. `ghostRun`의 `initialize`가 실행될 때 캔버스를 만들어 화면 위에 덮는다. 편집 화면은 장면에 놓인 물체만 보여 준다.
- **해결/결론**: 확인은 편집 화면이 아니라 Launch로 한다. 3D 장면은 가려지니까 그리지 않게 껐다.
- **코드/명령어**:

```js
GhostRun.prototype.initialize = function () {
  if (window.__ghostRunStarted) return;
  window.__ghostRunStarted = true;
  try { this.app.autoRender = false; } catch (e) { /* 무시 */ }
  GR.start(document.body);   // 여기서 2D 캔버스를 만든다
};
```
