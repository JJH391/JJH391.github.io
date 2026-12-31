---
title: 휴지통에 있는 HEIC 사진을 sips로 열려니 Error 13, cp로 꺼내려니 Operation not permitted가 난 것
date: 2026-12-31
description: 맥 휴지통(~/.Trash)에 있는 HEIC 파일을 sips로 변환하거나 cp로 꺼내려니 둘 다 실패한 문제. 파일 권한은 정상인데 읽기만 막힌 상황과, 원인을 확인하지 못한 채 휴지통 밖으로 꺼내 우회하기로 한 과정을 정리합니다.
tags: [macOS, 권한, 휴지통]
draft: false
---

맥 휴지통(`~/.Trash`)에 있는 HEIC 사진을 JPEG로 바꾸려고 `sips`를 실행했더니 실패했고, 파일을 휴지통 밖으로 꺼내려고 `cp`를 실행해도 실패했다.

## 무엇이 있었나

1. 휴지통에 있는 사진(`~/.Trash/IMG_9145.HEIC`)을 JPEG로 바꿔서 보려고 `sips`를 실행했다. 실패했다.
2. `ls -la`로는 파일 크기와 날짜가 보였다.
3. `file`과 `cp`는 둘 다 `Operation not permitted`로 실패했다.

실제 출력은 다음과 같았다.

```
Error: Cannot extract image from file.
Error 13: an unknown error occurred
```

```
-rw-r--r--@ 1 jjh391  staff  3361251 Dec 19 11:51 /Users/jjh391/.Trash/IMG_9145.HEIC
/Users/jjh391/.Trash/IMG_9145.HEIC: cannot open: Operation not permitted
cp: /Users/jjh391/.Trash/IMG_9145.HEIC: Operation not permitted
```

실행했던 명령은 다음과 같다.

```bash
ls -la ~/.Trash/IMG_9145.HEIC
file ~/.Trash/IMG_9145.HEIC
sips -s format jpeg -Z 1600 ~/.Trash/IMG_9145.HEIC --out img.jpg
```

## 권한은 정상인데 읽기만 막힌 것 (확인 필요)

`ls -la` 결과를 보면 파일 권한은 `rw-r--r--`이고 소유자도 본인 계정(`jjh391`)이다. 일반적인 유닉스 권한 문제라면 이 상태에서 읽기가 막힐 이유가 없다.

그런데 실제로는 다음과 같은 차이가 있었다.

- **목록 보기(`ls`)** — 된다. 파일 크기와 수정 날짜가 보인다.
- **내용 읽기(`file`, `cp`)** — 둘 다 `Operation not permitted`로 막힌다.

맥의 개인정보 보호(TCC, Transparency Consent and Control)가 터미널 앱의 휴지통 접근을 막고 있을 가능성이 있다. 다만 이 부분은 공식 문서와 "시스템 설정 → 개인정보 보호 및 보안" 화면을 직접 확인해야 하는데, 아직 확인하지 못했다. **원인은 확인 필요.**

## 우회: 휴지통 밖으로 꺼내기 (결과 미확인)

휴지통 안에서 직접 읽는 대신, 파일을 휴지통 밖(예: 바탕화면)으로 꺼낸 뒤 다시 읽는 방법으로 우회하기로 했다. 다만 이 방법으로 실제로 `sips` 변환이 되는지는 이 글을 정리하는 시점까지 확인하지 않았다.

## 정리

- 휴지통에 있는 파일에서 `ls`는 되는데 `file`이나 `cp` 같은 내용 읽기 명령만 `Operation not permitted`로 실패한다면, 파일 자체의 유닉스 권한이 아니라 다른 층위의 접근 제어(예: TCC)를 의심해 볼 수 있다. 다만 이번 경우에는 그 원인을 공식적으로 확인하지는 못했다.
- 우회 방법으로는 파일을 휴지통 밖으로 꺼낸 뒤 다시 접근하는 방법을 시도하기로 했으나, 실제로 되는지는 아직 확인하지 못했다.
