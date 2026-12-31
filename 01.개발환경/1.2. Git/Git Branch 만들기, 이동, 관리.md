### 1. Branch 생성

Branch를 생성하고자 하는 Repository에서 Git bash 실행 후 아래 명령어 입력
```git
git branch "브랜치 이름"
```

예를 들어 `new_layer`라는 branch를 만들려면
```git
git branch new_layer
```

**`git branch` 명령으로 local 저장소에 생성된 branch를 확인 할 수 있고, 현재 활성화 된 Branch앞에 `*` 표시가 되어있다. git 서버(remote)의 branch는 `git branch -r` 명령으로 확인한다. branch 이름에는 공백을 사용할 수 없다.**


### 2. Branch로 이동(checkout)

Branch를 생성한 뒤 해당 Branch로 이동하려면 아래 명령어 입력
```git
git checkout "브랜치 이름"
```


### 3. Branch를 생성하면서 바로 이동

`checkout`의 `-b` 옵션을 사용
```git
git checkout -b "브랜치 이름"
```


### 4. Branch를 git 서버로 Push
`Local`에서 만든 Branch는 git 서버로 `push` 해야 한다.
```git
git push -u origin "브랜치 이름"
```

`git branch -r` 명령으로 git 서버에 Branch 목록 확인

생성한 Branch를 local에서만 작업하고 싶다면 push하지 않으면 된다.

### 5. Branch 삭제
```git
git branch -d [브랜치명]
```
- -D 옵션을 사용하면 강제 삭제 할 수 있다.

```git
git push --delete origin [브랜치명]
```




[[Git merge|Git merge 하는 방법]]
