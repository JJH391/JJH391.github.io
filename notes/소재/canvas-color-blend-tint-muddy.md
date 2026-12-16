# Canvas에서 캐릭터 색을 바꿨더니 탁해짐

- **한 줄 요약**: 파란 캐릭터 위에 반투명 색을 덮었더니 딸기색·레몬색이 탁해진 것. `globalCompositeOperation = 'color'`로 바꾸니 깨끗하게 나옴
- **무엇이 있었나**:
  1. 파란 슬라임 그림 한 장으로 여러 색 캐릭터를 만들려고 했다.
  2. 처음에는 `source-atop`으로 반투명 색을 덮었다. 원래 파란색과 섞여 탁하게 보였다.
  3. `color` 섞기로 바꾸고 화면에서 다시 확인했다.
- **에러/로그 원문**: 없음(화면으로 확인)
- **원인**: `source-atop`으로 반투명 색을 덮으면 밑의 파란색이 남아서 두 색이 섞인다. `color`는 밑그림의 밝기는 두고 색만 새 색으로 바꾼다.
- **해결/결론**: `color`로 칠하고 `source-atop`으로 살짝 덧칠한 다음, `destination-in`으로 원래 캐릭터 모양만 남긴다. 커밋 `6748dae`.
- **코드/명령어**:

```js
x.drawImage(IMG.player, 0, 0, w, w);
x.globalCompositeOperation = 'color';
x.fillStyle = it.color;
x.fillRect(0, 0, w, w);
x.globalCompositeOperation = 'source-atop';
x.fillStyle = hexA(it.color, C.shop.tint * 0.3);
x.fillRect(0, 0, w, w);
x.globalCompositeOperation = 'destination-in';
x.drawImage(IMG.player, 0, 0, w, w);
```
