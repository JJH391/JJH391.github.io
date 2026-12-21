# 맥에서 FAT32 USB로 복사했는데 diff가 모든 파일을 "Only in"으로 보여 줌

- **한 줄 요약**: 한글 파일을 FAT32 USB에 복사한 뒤 `diff -rq`로 비교하니 모든 파일이 양쪽에 "Only in"으로 나온 것. 원인은 한글 파일 이름의 유니코드 정규화 형식(NFC/NFD) 차이
- **무엇이 있었나**:
  1. 맥(APFS)의 `결선_준비` 폴더를 Finder로 FAT32 USB에 복사했다.
  2. 잘 복사됐는지 `diff -rq`로 비교했다.
  3. 같은 이름의 파일이 원본 쪽에도 "Only in", USB 쪽에도 "Only in"으로 나왔다.
  4. 파일 이름을 NFC로 정규화한 뒤 SHA-256 해시로 다시 비교했다. 20개 파일이 모두 "같음"이었다.
- **에러/로그 원문**:

```
Only in /Volumes/웹개발/하나원픽 컵 옮길거/결선_준비: 00_먼저_읽기.md
Only in /Users/jjh391/Desktop/공부/02_Home/10_공모전/하나원픽 공모전/결선_준비: 00_먼저_읽기.md
Only in /Volumes/웹개발/하나원픽 컵 옮길거/결선_준비: 01_기획서.md
Only in /Users/jjh391/Desktop/공부/02_Home/10_공모전/하나원픽 공모전/결선_준비: 01_기획서.md
...
Only in /Volumes/웹개발/하나원픽 컵 옮길거/결선_준비: ._00_먼저_읽기.md
```

```
   Volume Name:               웹개발
   File System Personality:   MS-DOS FAT32
```

- **원인**:
  - 화면에서는 똑같아 보이는 이름이 바이트로는 달랐다. NFC로 정규화하자 모든 파일이 짝을 찾았고, 내용 해시도 같았다.
  - 원본 쪽 이름은 NFC다(`01_기획서.md`, NFC, 15바이트로 확인).
  - 그러니 USB 쪽 이름은 NFC가 아니었다(NFD로 추정).
  - **확인 필요:** USB 쪽 이름이 NFD였는지는 USB를 다시 꽂아 `unicodedata.is_normalized('NFD', 이름)`으로 직접 확인해야 한다(글감 정리 때는 USB가 빠져 있어서 못 했다).
- **해결/결론**:
  - 복사 자체는 정상이었다. 한글 파일 이름을 비교할 때는 이름을 정규화하고 내용을 해시로 비교해야 한다.
  - 함께 보인 `._파일이름` 파일들은 원본에 없는 것으로, 맥이 FAT32에 복사할 때 남긴 것이다. 내용 비교에서는 빼고 셌다. 정확히 무엇인지(AppleDouble)는 **확인 필요**.
- **코드/명령어**:

```python
import os, hashlib, unicodedata as u
def files(r):
    out = {}
    for b, _, fs in os.walk(r):
        for f in fs:
            if f.startswith('.'): continue      # ._ 파일, .DS_Store 제외
            p = os.path.join(b, f)
            key = u.normalize('NFC', os.path.relpath(p, r))
            out[key] = hashlib.sha256(open(p, 'rb').read()).hexdigest()
    return out
a, b = files(SRC), files(USB)
for k in sorted(set(a) | set(b)):
    print('같음' if a.get(k) == b.get(k) else '다름', k)
```
