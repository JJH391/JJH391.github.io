# 맥에서 timeout 명령이 없다고 나옴

- **한 줄 요약**: 안 끝나는 테스트를 `timeout 60`으로 끊으려 했더니 맥에서 command not found가 난 것. 백그라운드 실행과 kill로 대신함
- **무엇이 있었나**: 위의 멈춘 테스트를 60초에 끊으려고 `timeout 60 node tests/run.js`를 실행했는데 명령 자체가 없었다. 셸 기능만으로 60초 제한을 만들어 다시 실행했다.
- **에러/로그 원문**:

```
(eval):1: command not found: timeout
```

- **원인**: 이 맥에는 `timeout` 명령이 깔려 있지 않다. 글감 정리 때 `which timeout`으로 다시 확인했고 `timeout not found`가 나왔다.
- **해결/결론**: 백그라운드로 실행하고 1초마다 살아 있는지 확인하다가, 60초가 지나면 그 프로세스만 끝낸다.
- **코드/명령어**:

```bash
node tests/run.js > t.out 2>&1 &
PID=$!
for i in $(seq 1 60); do sleep 1; kill -0 $PID 2>/dev/null || break; done
kill $PID 2>/dev/null
tail -1 t.out
```
