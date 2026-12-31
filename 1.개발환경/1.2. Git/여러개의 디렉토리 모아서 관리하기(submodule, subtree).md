좋아요. “A 저장소 안의 5개 하위 디렉토리”를 **각각 독립 저장소로 분리**하고, A에는 **모아서 참조**하려면 대표적으로 두 가지 방식이 있어요.

- **방식 1: Submodule** (A는 각 저장소의 커밋 포인터만 가리킴) ← _가장 흔함_
    
- **방식 2: Subtree** (A가 각 저장소의 내용을 복사해 포함, 외부 없이도 빌드 쉬움)
    

아래는 **히스토리를 보존**하면서 디렉토리를 쪼개는 방법까지 포함한 “끝까지 되는” 절차입니다.

---

# 방법 A) Submodule로 분리 + A에서 모으기 (권장)

## 0) 준비: 현재 디렉토리 이름들

```
arm_cortexM33_cmsis_dsp
common_src
components
drivers
Products
```

## 1) 각 디렉토리의 히스토리만 추출해 새 원격에 푸시

`git subtree split`을 쓰면 **해당 디렉토리의 커밋 히스토리만** 분리할 수 있어요.

> ✦ 원격 새 저장소 URL들은 미리 만들어 두세요:  
> 예) `https://github.com/you/arm_cortexM33_cmsis_dsp.git` 등

A 저장소 루트에서:

```bash
# 공통: 최신 상태
git fetch --all
git switch main   # 또는 master

# 1) arm_cortexM33_cmsis_dsp
git subtree split --prefix=arm_cortexM33_cmsis_dsp -b split/arm
git push https://github.com/you/arm_cortexM33_cmsis_dsp.git split/arm:main

# 2) common_src
git subtree split --prefix=common_src -b split/common_src
git push https://github.com/you/common_src.git split/common_src:main

# 3) components
git subtree split --prefix=components -b split/components
git push https://github.com/you/components.git split/components:main

# 4) drivers
git subtree split --prefix=drivers -b split/drivers
git push https://github.com/you/drivers.git split/drivers:main

# 5) Products
git subtree split --prefix=Products -b split/Products
git push https://github.com/you/Products.git split/Products:main
```

> `main` 대신 새 저장소의 기본 브랜치 이름에 맞춰 주세요(예: `master`).

## 2) A에서 기존 폴더 제거하고 Submodule로 연결

A 저장소에선 폴더를 지우고 **서브모듈로 교체**합니다.

```bash
# A 루트에서
git rm -r arm_cortexM33_cmsis_dsp common_src components drivers Products

# 서브모듈로 추가
git submodule add https://github.com/you/arm_cortexM33_cmsis_dsp.git arm_cortexM33_cmsis_dsp
git submodule add https://github.com/you/common_src.git common_src
git submodule add https://github.com/you/components.git components
git submodule add https://github.com/you/drivers.git drivers
git submodule add https://github.com/you/Products.git Products

git commit -m "Split folders into submodules"
git push
```

### 사용/클론 시

```bash
# 처음 클론할 때
git clone --recursive <A_repo_URL>

# 이미 받았다면
git submodule update --init --recursive
```

> 장점: 각 모듈을 독립적으로 버전/리뷰/권한 관리 가능.  
> 단점: 서브모듈 초기화/업데이트 단계를 CI/개발자들이 챙겨야 함.

---

# 방법 B) Subtree로 분리 + A에서 모으기 (외부 의존 없이 빌드 쉬움)

위의 1) 단계(디렉토리별 히스토리 추출 및 새 원격 푸시)는 동일합니다.  
이후 A에서 **서브모듈 대신 subtree로 포함**하면 A만으로도 빌드가 됩니다.

A 루트에서 (폴더 삭제 후 포함):

```bash
git rm -r arm_cortexM33_cmsis_dsp common_src components drivers Products
git commit -m "Remove in-repo copies before subtree add"

# subtree add (초기 반입)
git subtree add --prefix=arm_cortexM33_cmsis_dsp https://github.com/you/arm_cortexM33_cmsis_dsp.git main --squash
git subtree add --prefix=common_src              https://github.com/you/common_src.git              main --squash
git subtree add --prefix=components              https://github.com/you/components.git              main --squash
git subtree add --prefix=drivers                 https://github.com/you/drivers.git                 main --squash
git subtree add --prefix=Products                https://github.com/you/Products.git                main --squash
```

- **업데이트 받을 때**:  
    `git subtree pull --prefix=<폴더> <원격URL> <브랜치> --squash`
    
- **업데이트 보낼 때**:  
    `git subtree push --prefix=<폴더> <원격URL> <브랜치>`
    

> 장점: A 하나만으로 동작(개발자/CI가 서브모듈 신경 안 써도 됨).  
> 단점: 코드가 A에 “복사”되어 커밋이 커지고, 쌍방 업데이트 절차가 서브모듈보다 덜 직관적.

---

# Add 한 submodule 분리하기

```git
# A 루트에서 실행
git submodule deinit -f <submodule-path>
git rm -f <submodule-path>            # 워킹트리에서도 폴더 삭제됨
rm -rf .git/modules/<submodule-path>  # 남은 메타데이터 정리

git commit -m "Remove submodule <submodule-path>"
git push
```
<submodule-path> 는 실제 폴더의 경로 