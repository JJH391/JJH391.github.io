---
title: style 속성 안에 큰따옴표로 글꼴 이름을 넣으면 속성이 끊겨 글자가 작고 검게 나온 것
date: 2026-12-24
description: PPTX를 HTML로 다시 그려 확인하는 스크립트에서 style="font-family:"..."처럼 글꼴 이름을 큰따옴표로 감쌌더니 속성값이 중간에서 끊겨 글자 크기와 색이 전부 빠진 원인을 정리합니다.
tags: [버그, HTML, CSS, 디버깅]
draft: false
---

PPTX 파일을 다시 읽어 HTML로 그려보는 확인용 스크립트를 만들었습니다. 실행해보니 글자가 전부 아주 작고 검게 나왔습니다.

PPTX 내부의 XML을 열어서 확인해보니 글자 크기(`sz`)와 색(`srgbClr`) 값 자체는 정상이었습니다. 문제는 HTML로 그리는 쪽에 있었습니다. 화면만 깨졌을 뿐 에러 메시지는 따로 뜨지 않았습니다.

## 원인: style 속성 안의 큰따옴표가 속성 값을 끝내버린다

글꼴·크기·색을 한 번에 넣으려고 다음과 같은 형태의 `style` 문자열을 만들고 있었습니다.

```python
fam = '"Apple SD Gothic Neo"'
style = f'font-family:{fam};font-size:{size}px;color:{color}'
# → style="font-family:"Apple SD Gothic Neo";font-size:...;color:..."
```

글꼴 이름에 공백이 있어서(`Apple SD Gothic Neo`) 따옴표로 감쌌는데, 이때 바깥의 `style="..."`와 안쪽의 `"Apple SD Gothic Neo"`가 같은 큰따옴표를 쓰게 됐습니다. 브라우저 입장에서는 `style` 속성 값이 `font-family:` 뒤에 나오는 첫 번째 큰따옴표에서 끝나버립니다. 그 뒤에 이어지는 `Apple SD Gothic Neo";font-size:...;color:...`는 속성 값 바깥의 일반 텍스트로 취급되어 무시됩니다.

결과적으로 실제 적용된 스타일은 빈 `font-family` 하나뿐이고, 크기와 색은 브라우저 기본값(검은색, 기본 크기)으로 떨어졌습니다. HTML 속성 파싱은 이렇게 깨져도 예외를 던지지 않고 조용히 잘못된 결과만 내놓습니다.

## 해결: 속성 안에서는 작은따옴표 사용

바깥 속성을 감싸는 큰따옴표와 안쪽 글꼴 이름을 감싸는 따옴표의 종류를 다르게 했습니다.

```python
# 전
fam = '"Courier New"' if mono else '"Apple SD Gothic Neo"'

# 후
fam = "'Courier New'" if mono else "'Apple SD Gothic Neo'"
```

CSS 문법에서 `font-family` 값은 작은따옴표로 감싸도 되므로, 글꼴 이름을 작은따옴표로 바꾸면 바깥 `style="..."`의 큰따옴표와 겹치지 않습니다.

## 정리

- HTML 속성 값을 큰따옴표로 감쌀 때, 그 안에 또 큰따옴표가 들어가면 속성 값이 거기서 끊긴다
- 끊긴 뒤에 이어지는 내용은 속성 바깥의 의미 없는 텍스트로 취급되어 조용히 무시되고, 에러는 뜨지 않는다
- 공백이 있는 글꼴 이름처럼 값 안에 따옴표가 필요한 경우, 바깥 속성과 다른 종류의 따옴표(작은따옴표)를 쓰면 충돌을 피할 수 있다
- 화면이 깨졌는데 로그에 에러가 없다면, 문자열을 조합하는 과정에서 따옴표가 중첩되지 않았는지부터 확인해볼 만하다
