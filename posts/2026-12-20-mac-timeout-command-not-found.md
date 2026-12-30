---
title: 맥에서 timeout 명령이 없다고 나옴 — 셸 기능으로 60초 제한 만들기
date: 2026-12-30
description: 안 끝나는 테스트를 timeout 60으로 끊으려다 맥에 timeout 명령 자체가 없다는 걸 확인한 것. 백그라운드 실행과 kill로 대신한 방법을 정리합니다.
tags: [디버깅, 쉘, 고스트런]
draft: false
---

"고스트 런" 개발 중 안 끝나는 테스트를 60초에서 끊으려고 `timeout 60 node tests/run.js`를 실행했는데, 맥에서는 이 명령 자체가 없었습니다.

## 무엇이 있었나

테스트가 멈춘 상태를 끊어보려고 아래 명령을 실행했습니다.

```bash
timeout 60 node tests/run.js
```

실행하자 아래 에러가 떴습니다.

```
(eval):1: command not found: timeout
```

## 원인

`timeout`은 GNU coreutils에 들어 있는 명령입니다. 맥의 기본 셸 환경에는 이 coreutils가 깔려 있지 않아서, 리눅스나 GNU 계열 환경에서 쓰던 `timeout 60 ...` 형태의 명령이 그대로 통하지 않습니다.

## 해결

별도 패키지를 설치하는 대신, 셸 기능만으로 같은 효과를 냈습니다. 프로세스를 백그라운드로 실행해두고, 1초 간격으로 살아 있는지 확인하다가 60초가 지나면 그 프로세스를 끝내는 방식입니다.

```bash
node tests/run.js > t.out 2>&1 &
PID=$!
for i in $(seq 1 60); do sleep 1; kill -0 $PID 2>/dev/null || break; done
kill $PID 2>/dev/null
tail -1 t.out
```

`kill -0`은 실제로 신호를 보내지 않고 해당 PID의 프로세스가 아직 살아 있는지만 확인합니다. 살아 있으면 반복문이 계속 돌고, 프로세스가 먼저 끝나면 `break`로 빠져나옵니다. 60번(= 60초)을 다 채웠는데도 살아 있으면 `kill $PID`로 직접 끝냅니다.

## 정리

- `timeout` 명령은 GNU coreutils 소속이라 맥 기본 환경에는 없을 수 있다.
- 별도 설치 없이도, 백그라운드 실행(`&`) + `$!`로 PID 저장 + `kill -0`으로 생존 확인 + `kill`로 종료하는 조합이면 셸 기능만으로 같은 타임아웃 동작을 만들 수 있다.
- `command not found` 에러가 나면 그 명령이 어떤 패키지에 속하는지부터 확인하면, 설치할지 대체 방법을 쓸지 판단이 빨라진다.
</content>
