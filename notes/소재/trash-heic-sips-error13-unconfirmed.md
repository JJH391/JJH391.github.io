# [확인 필요] 휴지통에 있는 사진을 터미널에서 열 수 없음

- **한 줄 요약**: `~/.Trash`에 있는 HEIC 사진을 sips로 변환하려니 `Error 13`, cp로 꺼내려니 `Operation not permitted`가 난 것. 원인은 확인 못 함
- **무엇이 있었나**:
  1. 휴지통에 있는 사진(`~/.Trash/IMG_9145.HEIC`)을 JPEG로 바꿔서 보려고 `sips`를 실행했다. 실패했다.
  2. `ls -la`로는 파일 크기와 날짜가 보였다.
  3. `file`과 `cp`는 둘 다 `Operation not permitted`로 실패했다.
  4. 사진을 채팅창에 직접 끌어다 놓거나 휴지통 밖으로 꺼내 달라고 했다.
- **에러/로그 원문**:

```
Error: Cannot extract image from file.
Error 13: an unknown error occurred
```

```
-rw-r--r--@ 1 jjh391  staff  3361251 Dec 19 11:51 /Users/jjh391/.Trash/IMG_9145.HEIC
/Users/jjh391/.Trash/IMG_9145.HEIC: cannot open: Operation not permitted
cp: /Users/jjh391/.Trash/IMG_9145.HEIC: Operation not permitted
```

- **원인**:
  - **확인 필요.** 파일 권한은 `rw-r--r--`이고 주인도 본인이라, 일반 권한 문제는 아니다.
  - 목록 보기(`ls`)는 되고 내용 읽기만 막혔다.
  - 맥의 개인정보 보호(TCC)가 휴지통 내용 읽기를 막은 것인지는 공식 문서와 "시스템 설정 → 개인정보 보호 및 보안"으로 확인해야 한다.
- **해결/결론**: 휴지통 밖(예: 바탕화면)으로 꺼낸 뒤 다시 읽는 방법으로 우회하기로 했다. 꺼낸 뒤 정말 되는지는 아직 확인하지 않았다.
- **코드/명령어**:

```bash
ls -la ~/.Trash/IMG_9145.HEIC
file ~/.Trash/IMG_9145.HEIC
sips -s format jpeg -Z 1600 ~/.Trash/IMG_9145.HEIC --out img.jpg
```
