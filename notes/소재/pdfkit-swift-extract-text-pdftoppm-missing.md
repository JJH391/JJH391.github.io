# PDF를 읽는 도구가 안 열려서 Swift PDFKit으로 글자를 뽑은 것
- **한 줄 요약**: 파일 읽기 도구로 PDF 내용을 못 열었는데(`pdftoppm` 없음), macOS 기본 PDFKit으로 쪽별 텍스트를 뽑아서 해결한 것
- **무엇이 있었나**: 제출본 17쪽 PDF의 쪽별 글자를 확인해야 했다. 읽기 도구로 PDF를 열려 했지만 `pdftoppm`이 설치돼 있지 않아 렌더링이 안 됐다. Swift 스크립트로 PDFKit의 `page.string`을 쪽마다 출력해서 텍스트를 얻었다. 그 텍스트로 슬라이드에 적힌 제목·키워드를 대본에 맞춰 넣었다.
- **에러/로그 원문**: 원문 없음 (대화에 남아 있지 않음). 원인으로 확인된 것은 `pdftoppm` 미설치뿐.
- **원인**: 읽기 도구가 PDF를 이미지로 바꾸려면 `pdftoppm`이 필요했는데 이 맥에 없었음.
- **해결/결론**: PDFKit은 macOS에 기본으로 있어서 추가 설치 없이 텍스트 추출 가능. 단, 이 방법은 글자만 뽑고 화면(이미지)은 못 본다.
- **코드/명령어**:
```swift
import PDFKit
let d = PDFDocument(url: URL(fileURLWithPath: CommandLine.arguments[1]))!
for i in 0..<d.pageCount { print("=== p\(i+1)"); print(d.page(at:i)!.string ?? "") }
```
```bash
swiftc t.swift -o t && ./t portfolio.pdf
```
