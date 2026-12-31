
## submodule 관리
### 1. 제품 repo에 submodule 추가 
 - components repo를 제품 repo에 submodule로 추가
```bash
git submodule add <저장소 url>
```

- 상태 확인 및 반영
```bash
git status
git add -A
git commit -m "add component as a submodule"
git push origin main
```

### 2. 협업자(또는 새로운 환경)에서 Clone
- submodule이 포함된 repo를 새로운 환경에서 clone 받을 때는 `--recursive` 옵션이 필요하다
```bash
git clone --recursive <repository_url>
```

### 3. submodule 업데이트가 필요한 경우
```bash
git submodule update --remote --merge
```

### 4. 제품 repo에서 submodule을 수정한 경우 
- submodule 디렉토리 내에서 commit, push
```bash
git add -A
git commit -m "fix: submodule 내 소스 코드 수정"
git push origin main
```

- 제품 repo로 이동해서 현재 submodule도 commit, push 해줘야 한다.
```bash
git add -A
git commit -m "chore: update submodule pointer to latest commit"
git push origin main
```
> Submodule 내부에서 push를 하지 않고 제품 repo만 push할 경우 다른 협업자가 clone 받았을 때 해당 commit을 찾을 수 없어서 에러가 발생한다. 
> submodule push -> 제품 repo push 순서를 지켜야 한다.
---
## West (Manifest) 관리
### 1. West Workspace 초기화 및 Manifest 작성

West는 `west.yml` 파일에 정의된 대로 모든 레포지토리를 자동으로 내려받습니다. 최상위 폴더(Workspace)에 `west.yml`을 아래와 같이 작성합니다.

```YAML
manifest:
  remotes:
    - name: gitlab
      url-base: https://your-gitlab-url.com/stm32  # 최상위 그룹 URL

  projects:
    # 서브그룹 내 제품 레포지토리
    - name: cms3p
      remote: gitlab
      path: a2550/cms3p
      revision: main
    - name: cms2p
      remote: gitlab
      path: a2550/cms2p
      revision: main

    # 공통 레포지토리 (Group 직속)
    - name: component
      remote: gitlab
      path: libs/component
      revision: main
    - name: common_src
      remote: gitlab
      path: libs/common_src
      revision: main

  self:
    path: manifest-repo
```
### 2. 협업자(또는 새로운 환경)에서 프로젝트 받기
- 서브모듈의 `recursive clone` 대신 `west init`과 `update`를 사용
```bash
# 1. manifest 저장소 초기화
west init -m <manifest_repo_url>
# 2. 모든 프로젝트(cms3p, components 등) 동기화
west update
```

### 3. 프로젝트 업데이트 (Sync)
- 다른 팀원이 `component` 저장소에 코드를 올렸을 때 내 로컬 전체를 최신화
``` bash
west update
```

### 4. 제품 repo/Submodule 수정 및 Push
- 수정하고자 하는 repo로 이동
```bash
cd libs/component 
git add -A
git commit -m "fix: component 수정"
git push origin main
```
> **한꺼번에 상태 확인하기 (West의 강점)** 모든 저장소의 변경 사항을 한눈에 확인할 수 있다

```bash
west status
```

---

## West vs Submodule 차이점 (정리)
- **Submodule:** 제품 repo가 submodule의 **특정 커밋(Hash)**을 기억 (강한 종속성)
- **West:** Manifest 파일이 **어떤 브랜치/리비전**을 가져올지 결정 (중앙 집중식 관리)
    
### 제품 repo 관점에서
West를 사용하면 `cms3p` 저장소 안에 `component`가 들어가는 구조가 아니라, **동일 레벨** 혹은 **지정된 path**에 병렬로 깔끔하게 배치됩니다. 제품 repo에서는 상대 경로로 `../libs/component`와 같이 참조해 빌드