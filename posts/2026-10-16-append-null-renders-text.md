---
title: element.append(null)이 화면에 "null" 글자를 찍는다 — ParentNode.append()가 값을 텍스트로 바꾸는 동작
date: 2026-12-15
description: cond ? el : null 형태의 값을 그대로 append()에 넘겼을 때 화면에 "null" 텍스트가 찍히는 이유를, ParentNode.append()의 동작과 필터링 코드로 정리합니다.
tags: [버그, JavaScript, DOM, 디버깅]
draft: false
---

화면 하나를 점검하다가 특정 칠판 화면 아래에 "null"이라는 글자가 그대로 찍혀 있는 것을 발견했습니다. 해당 화면은 `open(title, boardCanvas(v), v.uv ? h(...) : null)` 형태로 호출되고 있었고, `open()` 내부에서는 이 값들을 `modal().append(..., ...body)`로 넘기고 있었습니다.

## 원인: ParentNode.append()는 Node가 아닌 값을 문자열로 바꾼다

[`ParentNode.append()`](https://developer.mozilla.org/en-US/docs/Web/API/ParentNode/append) 는 인자로 Node가 아닌 값이 들어오면 문자열로 변환해 텍스트 노드로 추가합니다. `null`을 넘기면 `String(null)`인 `"null"`이 텍스트 노드가 되어 화면에 그대로 나타납니다.

같은 프로젝트에서 엘리먼트를 만들 때 쓰는 `h()` 도우미 함수는 자식 목록에서 `null`과 `false`를 걸러내고 있었습니다. 하지만 `open()` 함수는 전달받은 `body` 배열을 그대로 `append()`에 넘기고 있어서, `h()`가 걸러내는 조건과 같은 필터가 없었습니다. `v.uv ? h(...) : null`처럼 조건이 거짓일 때 `null`을 반환하는 코드가 `open()`을 거치면서 걸러지지 않은 채 `append()`에 도달한 것입니다.

## 해결

`open()`에서 `append()`에 넘기기 전에 `body` 배열을 필터링하도록 고쳤습니다.

```js
modal().append(
  h('header', { class: 'm-head' }, /* ... */),
  ...body.filter((b) => b != null && b !== false && b !== ''),
);
```

`!= null`로 `null`과 `undefined`를 함께 걸러내고, `false`와 빈 문자열도 같은 자리에서 제외합니다.

## 정리

- `ParentNode.append()`는 Node가 아닌 값을 문자열로 바꿔 텍스트 노드로 넣는다. `append(null)`은 `"null"` 텍스트가 된다
- 조건식이 `null`을 반환하는 패턴(`cond ? el : null`)을 쓸 때는, 그 값이 거치는 모든 경로에서 필터링이 되는지 확인해야 한다. 같은 프로젝트 안에서도 `h()`는 걸러내고 `open()`은 걸러내지 않는 식으로 경로별로 다를 수 있다
- 수정은 `append()`에 넘기기 직전에 `body.filter((b) => b != null && b !== false && b !== '')`를 추가하는 것
