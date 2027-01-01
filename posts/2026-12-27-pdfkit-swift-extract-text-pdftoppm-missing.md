---
title: PDF를 읽는 도구가 안 열려서 Swift PDFKit으로 글자를 뽑은 것 — pdftoppm 없을 때의 우회
date: 2027-01-01
description: 제출용 PDF의 쪽별 텍스트를 확인하려 했는데 읽기 도구가 pdftoppm 미설치로 PDF를 열지 못했던 문제를, macOS 기본 PDFKit을 Swift 스크립트로 직접 호출해 우회한 과정을 정리합니다.
tags: [PDF, Swift, macOS]
draft: false
---

제출용 PDF의 쪽별 글자를 하나하나 확인해야 하는 상황이었다. 읽기 도구로 PDF를 열려고 했지만 내용을 가져오지 못했다.

## 무엇이 있었나

1. 읽기 도구로 PDF를 열려고 했는데, PDF를 이미지로 바꿔 보여주는 과정에 쓰이는 `pdftoppm`이 설치돼 있지 않아 내용을 가져오지 못했다.
2. macOS에 기본으로 들어 있는 PDFKit을 Swift 스크립트로 직접 불러서, 쪽마다 `page.string`으로 텍스트를 뽑았다.

당시 터미널에 남은 에러 메시지 원문은 대화 기록에 남아 있지 않다. 확인된 원인은 `pdftoppm` 미설치뿐이다.

## 원인: 읽기 도구가 PDF를 이미지로 바꾸는 과정에서 걸림

읽기 도구가 PDF 내용을 보여주려면 먼저 PDF를 이미지로 바꾸는 과정을 거치는데, 이 과정에 `pdftoppm`이 필요하다. 이 맥에는 `pdftoppm`이 설치돼 있지 않아서 그 단계에서 막혔다.

## 해결: macOS 기본 PDFKit으로 텍스트만 뽑기

`pdftoppm`을 새로 설치하는 대신, macOS에 기본으로 들어 있는 PDFKit 프레임워크를 Swift 스크립트로 직접 호출해서 쪽별 텍스트를 뽑는 방법을 썼다. PDFKit은 macOS 기본 프레임워크라 추가 설치가 필요 없다.

```swift
import PDFKit
let d = PDFDocument(url: URL(fileURLWithPath: CommandLine.arguments[1]))!
for i in 0..<d.pageCount { print("=== p\(i+1)"); print(d.page(at:i)!.string ?? "") }
```

```bash
swiftc t.swift -o t && ./t portfolio.pdf
```

쪽마다 `=== p1`, `=== p2`처럼 구분자를 찍고 그 아래에 해당 쪽의 텍스트를 출력하는 방식이다.

이 방법에는 한 가지 한계가 있다. PDFKit의 `page.string`은 글자만 뽑아낼 뿐, 그 쪽이 실제로 어떻게 생겼는지(이미지, 레이아웃, 표 등 화면 자체)는 보여주지 않는다. 쪽별 글자 내용만 필요한 상황에는 맞지만, 쪽의 화면까지 봐야 하는 상황이라면 이 방법만으로는 부족하다.

## 정리

- 읽기 도구가 PDF를 열지 못할 때는, PDF를 이미지로 바꾸는 과정(`pdftoppm` 등)에 필요한 도구가 빠져 있는지부터 의심해볼 수 있다
- macOS에서는 `pdftoppm`을 새로 설치하지 않아도, 기본 프레임워크인 PDFKit을 Swift 스크립트로 불러 쪽별 텍스트만 뽑아낼 수 있다
- 단, 이 방법은 글자만 뽑는 방법이라 쪽의 화면(이미지·레이아웃)은 확인할 수 없다는 한계가 있다
