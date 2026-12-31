- 여러 Git 저장소를 관리하는 툴
- Repo 바이너리 파일 설치하기
```bash
mkdir -p ~/bin
curl https://storage.googleapis.com/git-repo-downloads/repo > ~/bin/repo
```

- Repo 파일에 실행 권한 부여
```bash
chmod a+x ~/bin/repo
```

- PATH 환경 변수 설정
```bash
export PATH=~/bin:$PATH
```


---
Repo를 `/usr/local/bin`처럼 이미 PATH에 등록된 경로에 설치하면 PATH를 따로 설정하지 않아도 된다.
