`git init`으로 로컬 저장소를 만들었다면, 이제 **원격 저장소(remote repository)** 와 연동해서 push/pull을 할 수 있다.

---

### ✅ 1. 원격 저장소 URL 확인

예를 들어 원격 저장소 URL이 이렇다고 할게요:

- SSH 방식: `ssh://git@10.10.20.32:8022/embedded/stm32h533_cpp.git`
- 또는 HTTPS 방식: `https://10.10.20.32:8022/embedded/stm32h533_cpp.git`

---

### ✅ 2. 원격 저장소 등록하기

```sh
git remote add origin ssh://git@10.10.20.32:8022/embedded/stm32h533_cpp.git
```

확인:

```sh
git remote -v
```

출력 예:

```
origin  ssh://git@10.10.20.32:8022/embedded/stm32h533_cpp.git (fetch)
origin  ssh://git@10.10.20.32:8022/embedded/stm32h533_cpp.git (push)
```

---

### ✅ 3. 로컬 커밋 만들기

```sh
git add .
git commit -m "Initial commit"
```

---

### ✅ 4. 원격 저장소에 푸시하기

처음 푸시할 때는 브랜치 이름까지 명시해줘야 해요. 예를 들어 현재 브랜치가 `main`이라면:

```sh
git push -u origin main
```

`-u` 옵션은 "이 브랜치랑 origin/main이 연결된 거야"라는 설정까지 함께 해주는 거예요. 다음부터는 `git push`만 해도 자동으로 됩니다.

---

### 🔄 5. 이후 사용법 요약

- 변경사항 저장: `git add . && git commit -m "커밋 메시지"`
- 원격 저장소로 푸시: `git push`
- 원격 저장소에서 가져오기: `git pull`

---

필요하면 `clone` 대신 `init` + `remote add`로 작업할 수 있어서 협업이나 마이그레이션 시 유용해요.  
SSH 키 관련 문제가 있으면 아까처럼 SSH 설정 확인도 같이 해야 하고요.

원격 저장소에서 특정 브랜치를 사용하고 있다면 `main` 대신 그 브랜치 이름으로 push 해야 하니 그것만 주의하세요. 필요하면 브랜치도 같이 설정하는 방법도 알려드릴게요!