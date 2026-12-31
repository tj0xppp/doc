```bash
echo $PATH
```

출력 예시:

```bash
/usr/local/bin:/usr/bin:/bin:/usr/local/sbin:/usr/sbin:/home/user/bin
```

이렇게 콜론(`:`)으로 구분된 디렉터리 목록이 나오는데,  
여기 있는 경로들을 순서대로 검색해서 실행 파일을 찾습니다.

---

추가로 보기 편하게 줄바꿈해서 보려면:

```bash
echo $PATH | tr ':' '\n'
```

혹은 환경변수 전체에서 PATH만 찾으려면:

```bash
printenv PATH
```

또는

```bash
env | grep PATH
```

---
