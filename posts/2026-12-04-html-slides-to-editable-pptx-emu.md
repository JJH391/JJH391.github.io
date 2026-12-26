---
title: HTML 슬라이드를 수정 가능한 PPTX로 옮기기 — 위치를 재서 EMU로 바꾸기
date: 2026-12-26
description: 슬라이드를 통째로 그림으로 넣는 대신, 브라우저에서 getBoundingClientRect()로 잰 위치·크기를 EMU로 바꿔 python-pptx로 글상자·도형·표를 다시 만든 방법을 정리합니다.
tags: [PPTX, HTML, python-pptx, Chrome headless]
draft: false
---

## 1px를 EMU로 바꾸기

PPTX의 좌표 단위는 EMU(English Metric Unit)입니다. 16:9 슬라이드 너비는 12,192,000 EMU이고, 기준 슬라이드 폭을 1920px로 잡으면 다음 식이 나옵니다.

```
12,192,000 EMU ÷ 1920px = 1px당 6350 EMU
```

```python
E = lambda px: Emu(int(round(px * 6350)))
```

Chrome headless에서 `--dump-dom`으로 페이지를 연 뒤, 측정 스크립트로 각 요소의 `getBoundingClientRect()` 값을 JSON으로 뽑고, 이 JSON을 위 식으로 EMU 좌표로 바꿔 python-pptx에 넘겼습니다.

## 글자 크기와 줄 간격 변환

글자 크기는 `px × 0.5 = pt`로 변환했습니다 (예: 28px → 14pt).

줄 간격은 CSS의 `line-height`(px) 값에 같은 0.5를 곱해 "고정 간격(pt)"으로 넣었습니다. python-pptx에서는 `line_spacing`에 `Pt()` 값을 지정하면 PPTX의 `lnSpc/spcPts` 요소로 들어갑니다.

```python
p.line_spacing = Pt(line_height_px * 0.5)        # 고정 줄 간격
run.font.size = Pt(font_px * 0.5)
```

## 카드 둥근 모서리와 한글 글꼴

카드처럼 둥근 모서리가 있는 도형은 python-pptx의 `adjustments[0]`으로 모서리 반경을 지정합니다. 이 값은 절대 px가 아니라 도형의 짧은 변에 대한 비율이라, 다음과 같이 계산했습니다.

```
adjustments[0] = radius / min(w, h)
```

한글이 지정한 글꼴로 나오게 하려면 라틴 문자용 태그(`a:latin`)만으로는 부족해서, 동아시아 문자용 태그(`a:ea`)도 함께 넣어야 했습니다.

```python
rPr = run._r.get_or_add_rPr()
for tag in ('a:latin', 'a:ea', 'a:cs'):
    el = rPr.find(qn(tag)) or etree.SubElement(rPr, qn(tag))
    el.set('typeface', 'Malgun Gothic')
```

## 그림으로 남긴 부분

SVG 그림과 CSS 그라데이션 띠는 도형으로 다시 만들지 않고, 고화질 PNG에서 그 영역만 잘라 그림으로 넣는 방식을 그대로 썼습니다.

## 하이퍼링크와 확인하지 않은 것

텍스트에 걸린 하이퍼링크는 `run.hyperlink.address`로 넣었습니다. 링크 글자색은 PPTX 테마의 `a:hlink` 색 값을 바꿔서 지정했습니다.

파워포인트에서 링크 자체가 클릭되어 열리는 것은 확인했지만, **바꾼 글자색이 실제로 적용됐는지는 확인하지 않았습니다.** 이 부분은 사실로 단정하지 않습니다.

## 정리

- 슬라이드를 그림 한 장이 아니라 수정 가능한 요소로 옮기려면, 브라우저에서 잰 위치(px)를 EMU로 환산하는 과정이 필요하다
- 16:9 기준 1920px 폭에서는 1px = 6350 EMU
- 글자 크기와 줄 간격은 모두 px × 0.5로 pt 변환, 줄 간격은 "고정 간격"으로 넣는다
- 둥근 모서리 도형의 `adjustments[0]`은 절대 길이가 아니라 짧은 변에 대한 비율이다
- 한글 글꼴을 지정하려면 `a:latin`뿐 아니라 `a:ea` 태그도 같이 넣어야 한다
- SVG나 그라데이션처럼 도형으로 재현하기 어려운 요소는 그림으로 잘라 넣는 방식을 유지했다
- 하이퍼링크 색 변경처럼 확인하지 않은 부분은 확인된 것처럼 적지 않는다
