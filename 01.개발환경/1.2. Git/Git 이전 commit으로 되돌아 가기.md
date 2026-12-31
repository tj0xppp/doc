
아래 명령으로 commit SHA, commit 로그를 확인 할 수 있다.
```git
git log --oneline
```

SHA는 Git 서버의 History에서 복사 가능하다.

commit SHA 확인 후 목적에 따라 commit을 이동시킨다.

---

## 1. **커밋 상태만 임시로 되돌리고 싶을 때 (HEAD만 이동)**

### 방법: `git checkout` 또는 `git switch`

- **명령어**:
    
    ```bash
    git checkout 커밋해시
    ```
    
    또는
    
    ```bash
    git switch --detach 커밋해시
    ```
    
- **결과**:
    
    - 작업 트리를 특정 커밋 상태로 변경합니다.
    - **새 커밋은 불가능**하며, 상태를 확인하거나 테스트할 때 사용합니다.
    - `HEAD`가 "분리된 상태(detached HEAD)"로 이동합니다.
- **복구**: 원래 브랜치로 돌아오려면:
    
    ```bash
    git checkout 브랜치이름
    ```
    

---

## 2. **현재 브랜치를 이전 커밋으로 되돌리기 (변경 사항은 스테이징에 유지)**

### 방법: `git reset --soft`

- **명령어**:
    
    ```bash
    git reset --soft 커밋해시
    ```
    
- **결과**:
    - 해당 커밋 이후의 **모든 변경 사항은 스테이징 상태**로 남아있습니다.
    - 이전 커밋으로 이동하면서, 변경 사항을 다시 커밋할 수 있습니다.

---

## 3. **현재 브랜치를 이전 커밋으로 되돌리기 (변경 사항은 작업 디렉토리에 유지)**

### 방법: `git reset --mixed` (기본 동작)

- **명령어**:
    
    ```bash
    git reset 커밋해시
    ```
    
    또는
    
    ```bash
    git reset --mixed 커밋해시
    ```
    
- **결과**:
    - 해당 커밋 이후의 **모든 변경 사항은 작업 디렉토리로 이동**합니다.
    - 변경 사항은 **스테이징되지 않은 상태**로 유지됩니다.

---

## 4. **현재 브랜치를 완전히 이전 커밋으로 덮어쓰기 (변경 사항까지 삭제)**

### 방법: `git reset --hard`

- **명령어**:
    
    ```bash
    git reset --hard 커밋해시
    ```
    
- **결과**:
    - 지정한 커밋 이후의 커밋은 브랜치에서 사라지고, 커밋하지 않은 변경 사항은 **완전히 삭제**됩니다.
    - 사라진 커밋은 `git reflog`로 해시를 찾아 되돌릴 수 있지만, 커밋하지 않은 변경 사항은 복구할 수 없으니 주의해야 합니다.

---

## 5. **이전 커밋으로 이동한 후 새 브랜치 생성**

- 커밋 상태를 유지하고 새 브랜치를 생성하려면:
    
    ```bash
    git checkout -b 새브랜치이름 커밋해시
    ```
    

---

## 6. **현재 커밋을 되돌리는 새 커밋 추가**

### 방법: `git revert`

- **명령어**:
    
    ```bash
    git revert 커밋해시
    ```
    
- **결과**:
    - 지정한 커밋을 되돌리는 **새로운 커밋**이 생성됩니다.
    - 기존 기록은 유지하면서 되돌리고 싶을 때 사용합니다.

---

### 예시

1. 현재 커밋 히스토리 확인:
    
    ```bash
    git log --oneline
    ```
    
    결과:
    
    ```
    abc123 Commit 3
    def456 Commit 2
    ghi789 Commit 1
    ```
    
2. `Commit 2`(해시: `def456`)로 돌아가려면:
    
    - **임시로 이동**:
        
        ```bash
        git checkout def456
        ```
        
    - **완전히 덮어쓰기**:
        
        ```bash
        git reset --hard def456
        ```
        

---

## 7. local 커밋 강제로 되돌리고 remote branch에 적용하기
```git
# 0) 현재 로컬 main이 되돌아간 상태인지 확인
git log --oneline -n 3

# 1) 원격과 충돌 없도록 최신 참조만 받아둠(선택)
git fetch origin

# 2) 원격 main을 강제로 덮어쓰기 (권장)
git push --force-with-lease origin main
# (대안) 진짜 강제
# git push --force origin main

```

### 참고

- `git reset --hard`는 위험할 수 있으니, 사용 전 반드시 변경 사항을 백업하거나 확인하세요.
- 되돌리기 전에 커밋 해시는 `git log` 명령으로 확인하세요.