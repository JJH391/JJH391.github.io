# `<details>` 아코디언의 "모두 닫기" 버튼이 폰에서 안 먹었다는 제보
- **한 줄 요약**: 폰 페이지의 "모두 닫기" 버튼이 동작하지 않는다는 제보를 받고, 버튼을 항상 보이는 상단에 고정 + `removeAttribute('open')` 사용 + 한 번에 하나만 열리게 바꾼 것 (정확한 원인은 못 찾음)
- **무엇이 있었나**: 첫 버전은 `d.open=false`로 모두 닫는 버튼을 목록 맨 아래에 뒀고, 사용자가 폰에서 안 된다고 알려줬다. 그 버전은 브라우저 패널에서 직접 눌러 보지 않았다. 새 버전은 버튼을 상단 고정 영역으로 옮기고, `removeAttribute('open')`과 `open=false`를 둘 다 쓰고, 하나를 열면 나머지를 닫는 `toggle` 이벤트 처리를 추가했다. 폰 크기로 띄운 브라우저 패널에서 질문을 열고 "모두 닫기"를 눌러 닫히는 것을 확인했다.
- **에러/로그 원문**: 없음
- **원인**: **확인 필요.** 원래 버전이 안 먹은 이유는 확정하지 못했다(버튼이 화면 맨 아래에 있었던 점, 하단 고정 내비 버튼과 겹쳤을 가능성 등은 가설일 뿐, 재현해서 확인하지 않음).
- **해결/결론**: 상단 고정 + 열림 하나만 유지 방식으로 패널에서 동작 확인.
- **코드/명령어**:
```js
function closeAll(){
  document.querySelectorAll('#ql details').forEach(d => { d.removeAttribute('open'); d.open = false; });
}
ql.addEventListener('toggle', e => {
  const t = e.target;
  if (t.open) ql.querySelectorAll('details').forEach(d => { if (d !== t) d.open = false; });
}, true);
```
