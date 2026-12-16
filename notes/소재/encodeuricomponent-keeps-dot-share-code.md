# encodeURIComponent는 점(.)을 바꾸지 않는다

- **한 줄 요약**: 점(.)으로 이어 붙인 공유 코드에 이름을 encodeURIComponent로 넣었는데, 이름에 점이 있으면 코드가 깨지던 것. 원인은 encodeURIComponent가 점을 그대로 두는 것
- **무엇이 있었나**:
  1. 친구에게 보내는 "도전장 코드"를 `GR2.스테이지.난이도.이름.점수.별.경로...`처럼 점으로 이어 만들었다.
  2. 이름은 `encodeURIComponent`로 감싸서 넣었다.
  3. 코드를 다시 읽다가, 이름에 점이 있으면 칸이 하나 늘어난다는 걸 발견했다. 실제 사용 중에 난 에러가 아니라 코드 검토로 찾은 버그다.
  4. 고친 뒤 테스트의 이름을 `별 친구`에서 `별.친구~`로 바꿔 왕복(만들기 → 읽기)을 확인했다.
- **에러/로그 원문**: 에러 메시지는 없다. 읽는 함수가 칸 수가 다르면 `null`을 돌려준다. 아래는 글감 정리 때 앞부분 6칸만으로 다시 확인한 결과다.

```
encodeURIComponent("별.친구~")  →  %EB%B3%84.%EC%B9%9C%EA%B5%AC~
이름이 "별.친구"일 때 칸 수: 7
이름이 "별친구"일 때 칸 수: 6
```

- **원인**: `encodeURIComponent`는 `.`을 이스케이프하지 않는다(위 출력에서 점이 그대로 남아 있다). 읽는 쪽은 `split('.')` 뒤 칸 수를 검사하므로, 칸이 하나 많아지면 잘못된 코드로 처리된다.
- **해결/결론**: 점만 직접 `%2E`로 바꿨다. `decodeURIComponent`가 `%2E`를 점으로 되돌려서 읽는 쪽은 고칠 필요가 없었다. 커밋 `9d22188`.
- **코드/명령어**:

```js
// 전
encodeURIComponent(g.save.name)
// 후
encodeURIComponent(g.save.name).replace(/\./g, '%2E')

// 읽는 쪽
var parts = str.split('.');
if (parts.length !== 7 + C.rounds || parts[0] !== 'GR2') return null;
```
