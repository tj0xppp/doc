`echo` 명령어는 텍스트를 터미널에 출력하는데 사용된다.  shell 스크립트 파일에서 메세지를 출력하거나 변수 값을 출력하기도 한다.

```bach
echo [옵션][텍스트 및 문자열]
```

- 터미널에 문자열을 그대로 출력한다. 
```
echo "Hello echo"
Hello echo
```

- 환경변수를 확인하는데도 사용된다.
```bash
echo $CROSS_COMPLIE
arm-linux-gnueabi
```


