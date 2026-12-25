---
title: HTML 발표자료를 Chrome headless로 슬라이드 크기 PDF로 뽑기
date: 2026-12-25
description: 1920×1080 HTML 슬라이드를 페이지당 한 장짜리 PDF로 변환하면서, 한글 웹폰트와 링크가 실제로 PDF 안에 들어갔는지 확인한 방법을 정리합니다.
tags: [HTML, CSS, Chrome, PDF]
draft: false
---

## 슬라이드 크기와 배경색 유지: @page와 print-color-adjust

브라우저의 인쇄 스타일은 기본적으로 배경색을 지우고 페이지 크기도 임의로 정합니다. 슬라이드 크기를 고정하고 배경을 살리려면 다음 CSS가 필요했습니다.

```css
@page { size: 1920px 1080px; margin: 0 }
body > section { width:1920px; height:1080px; overflow:hidden; break-after:page }
* { -webkit-print-color-adjust: exact; print-color-adjust: exact }
```

`break-after: page`로 섹션마다 페이지를 나누고, `print-color-adjust: exact`로 배경색이 인쇄 시에도 그대로 남게 했습니다.

## Chrome headless로 PDF 뽑기

```bash
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new --disable-gpu \
  --no-pdf-header-footer --virtual-time-budget=15000 --run-all-compositor-stages-before-draw \
  --print-to-pdf=deck.pdf "file://$PWD/deck_print.html"
```

`--virtual-time-budget=15000`은 웹폰트가 늦게 로드되는 경우를 대비한 값입니다. 폰트 로딩이 끝나기 전에 PDF를 찍으면 폴백 글꼴로 렌더링될 수 있어서, 폰트 쪽에는 `font-display: block`도 같이 지정했습니다.

## 글꼴이 실제로 PDF에 들어갔는지 확인하기

PDF 바이너리 안의 `/FontName`을 직접 꺼내서 확인했습니다.

```python
import re; b = open('deck.pdf','rb').read()
print(re.findall(rb'/FontName\s*/([^\s/]+)', b))
```

결과는 다음과 같이 나왔습니다.

```
[b'AAAAAA+NotoSansKR-Thin', ..., b'GAAAAA+BlackHanSans-Regular', ..., b'XBAAAA+CourierNewPSMT']
```

가변 글꼴(variable font)이라 이름이 `NotoSansKR-Thin` 하나로만 나왔지만, 화면에서 보이는 굵기 자체는 정상적으로 출력됐습니다. 이름이 하나로 뭉쳐 나온다고 해서 다른 굵기가 적용 안 된 것은 아니라는 뜻입니다.

## 링크가 그대로 남았는지 확인하기

`<a href>`로 넣은 링크가 PDF 안에서도 클릭 가능한 링크(`/URI`)로 남는지도 같은 방식으로 확인했습니다.

```python
print(re.findall(rb'/URI\s*\(([^)]*)\)', b))
```

별도 설정 없이도 `<a href>`는 PDF의 `/URI` 주석(annotation)으로 그대로 변환되어 있었습니다.

## 정리

- `@page { size: ...; margin: 0 }`와 `break-after: page`로 슬라이드 크기와 페이지 구분을 고정할 수 있다
- 배경색이 PDF에서 사라지는 건 인쇄 시 배경 생략이 기본값이기 때문이며, `print-color-adjust: exact`로 막을 수 있다
- 웹폰트가 실제로 PDF에 들어갔는지는 PDF 바이너리의 `/FontName`을 정규식으로 꺼내서 확인할 수 있다
- 가변 글꼴은 굵기별로 다른 이름이 나오지 않을 수 있으나, 그것이 곧 굵기 미적용을 의미하지는 않는다
- `<a href>` 링크는 별도 처리 없이도 PDF의 `/URI` 주석으로 남는다
- 웹폰트 로딩이 늦을 때는 `--virtual-time-budget`과 `font-display: block`으로 로딩 완료 전 캡처를 피할 수 있다
