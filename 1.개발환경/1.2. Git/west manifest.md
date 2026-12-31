##  1. Manifest란?
### 1.1 개념
- **Manifest**는 “제품 빌드에 필요한 여러 Git 저장소(repo)를 **어떤 버전(tag/commit)** 으로, **어떤 폴더(path)** 에 배치할지”를 적어 둔 **조합 명세서(레시피)** 입니다.
- 제품이 `제품 repo + components + common_src (+ bootlet …)` 처럼 여러 repo의 조합으로 빌드될 때, manifest가 그 조합을 **파일 1개로 고정(pinning)** 해줍니다.

### 1.2 효과(왜 쓰나)
- **재현 가능한 빌드(Reproducible Build)**: “그때 그 조합”을 언제든 다시 만들 수 있음
- **버전 통제(Pinning)**: 제품이 공통 repo의 `main`을 무조건 따라가지 않고, **태그(vX.Y.Z) 또는 특정 커밋**으로 안정적으로 고정
- **업데이트를 의식적으로 관리**: 공통 버전 변경은 manifest 수정 MR로 관리 → 영향 추적/롤백이 쉬움

### 1.3 west와의 관계
- `west.yml`은 **west 도구가 읽는 manifest 파일 형식(YAML)** 입니다.
- `.west/` 디렉토리는 **워크스페이스(workspace) 상태를 저장하는 관리 폴더**이며, `west.yml`마다 생기는 것이 아니라 **워크스페이스당 1개** 생깁니다.
---
## 2. West란?
- **west**는 `west.yml`(manifest)을 읽어서, 필요한 repo들을 **checkout / update** 해주는 **워크스페이스 관리 도구**입니다.
- `west.yml` = “무엇을 가져올지 적은 설정” `west` = “설정대로 실제로 가져와서 맞추는 실행기”
---
## 3 West 설치 방법 (Windows + Git Bash 기준)
### 3.1 Python / pip 확인
먼저 Python이 있는지 확인:
```bash
python --version
```

pip가 없는 경우(“No module named pip”):

```bash
python -m ensurepip --upgrade
python -m pip --version
```
### 3.2 west 설치
```bash
python -m pip install --user west
```
설치 확인:
```bash
west --version
```
### 3.3 (중요) `west: command not found`가 나오면 PATH 문제
설치는 되어있는데 경로를 찾지 못하는 경우
```bash
python -m site --user-base 
```
출력 예 : C:/Users/tjpar/.local

위 경로에서 west.exe 파일 찾아서 path에 등록 
```bash
export PATH="$PATH:/c/Users/tjpar/.local/bin"
```

```bash
which west
/c/Users/tjpar/.local/bin/west
```

```bash
west --version
West version v1.5.0
```

west path를 영구적용하기
```bash
echo 'export PATH="$PATH:/c/Users/tjpar/.local/bin"' >> ~/.bashrc
source ~/.bashrc
```
> Git Bash 시작 시 `.bash_profile`이 `.bashrc`를 로드하지 않는 환경이면, 아래 한 줄로 `.bash_profile`을 만들어두면 편합니다.

```bash
echo '[[ -f ~/.bashrc ]] && source ~/.bashrc' > ~/.bash_profile
```

---
## 4 West 사용 방법
### 4.1 west.yml 파일 작성
```yaml
# a2550_cms3p/west.yml
manifest:
  version: "0.10"                                           # west manifest 버전

  remotes:
    - name: origin                                           # remote 이름
      url-base: "http://10.10.20.32/embedded/mcu_repo_test" # remote URL (로컬 서버 주소)

  projects:
    - name: components
      remote: origin
      repo-path: "components"
      revision: "v1.0.2"          # <-- components에서 사용할 tag (없으면 main 또는 commit SHA)
      path: "components"
 
    - name: common_src
      remote: origin
      repo-path: "common_src"
      revision: "main"          # <-- common_src에서 사용할 tag
      path: "common_src"
```
> `west.yml`파일은 제품 저장소에 위치 시킨다.

![[../../{A292883B-B3BF-4233-9DF7-54B9D787196E}.png]]


### 4.2 west 초기화 
- `.yml`파일이 위치한 경로에서 아래 명령을 실행
```bash
west init -l
```
 >상위 경로에 `.west` 폴더가 생긴다.
  `-l` 옵션이 없으면 Zephyr RTOS가 clone 된다.
  
```bash
west init -l --mf cms3p.yml
```
> west init 명령은 기본적으로 `west.yml`파일을 탐색한다.
> `--mf` 옵션으로 사용자가 지정한 파일 이름을 사용할 수 있다.

```bash
west update
```
> `west.yml` 파일에 작성된 저장소가 clone 된다. 
> project를 항상 최신 상태로 유지하고 싶다면 `revision`에 main을 입력하고, 특정 버전을 사용하도록 하려면 tag이름이나 commit SHA를 입력한다. manifest에서는 tag 사용을 권장한다. 

### 4.3 제품 개발 중 components 수정하기
- `git pull` 명령으로 components의 repo내용을 모두 가져오고 자유롭게 작업이 가능하다. 모든 작업이 완료된 다음 `west` 에 정의한 tag로 돌아가길 원하면 `west update` 명령을 입력하면 `west`파일에 정의된 tag로 되돌아갈 수 있다.

### 4.4 import
- 각 제품마다 보유한 `west.yml`을 통합 관리하는 기능이다.
- stm32/a2550/cms2p, stm32/a2550/cms3p 두 저장소에 각각 `west.yml`파일을 작성해 놓고 stm32/a2550/west 경로에 하위 `west`파일을 `import`할 `west`파일을 작성한다. 
```yml
manifest:
  version: "0.10"

  remotes:
    - name: remote
      url-base: "http://10.10.20.32/embedded/mcu_repo_test"
  self:
    import:
      - file: ../cms2p/product/cms2p.yml
        path-prefix: cms2p

      - file: ../cms3p/product/cms3p.yml
        path-prefix: cms3p
```
> stm32/a2550/west 경로에서 `west init -l` 실행하면 각 `west.yml`에 작성된 내용대로 manifest 구성이 완료된다.

#### 4.5 특정 저장소만 update
```yml
west update <project name>
```
> `.yml`파일에 작성한 project name을 입력하면 해당 project만 `.yml`에 정의된 tag로 되돌릴 수 있다.



---
## 5. git submodule vs. west manifest 
## 5.1 Git Submodule vs West Manifest 핵심 정리
### 구조적 차이: "수직적 종속" vs "수평적 연합"
- **Git Submodule (수직적):** 메인 저장소 폴더 **내부**에 외부 저장소가 귀속되는 형태입니다. 부모-자식 관계가 형성되어 구조적으로 종속됩니다.
- **West Manifest (수평적):** 워크스페이스라는 공통 폴더 안에 내 프로젝트와 외부 라이브러리가 **나란히(Sibling)** 배치됩니다. 각 저장소는 독립적인 인격을 가집니다.
### 수정 및 커밋 워크플로우 (가장 큰 차이점)
- **Git Submodule:** * 하위 모듈 코드를 수정하면, 해당 모듈에서 커밋을 한 뒤 **메인 저장소에서도 "버전이 변경됨"을 다시 커밋**해야 합니다. (이중 관리 발생)
- **West Manifest:** * 나란히 놓인 컴포넌트 저장소에서 코드를 수정하고 커밋하면 그걸로 끝입니다. 메인 프로젝트는 `west.yml`에 적힌 규칙에 따라 독립된 저장소를 참조할 뿐, 매번 세세한 커밋 번호를 추적하며 이중 커밋을 요구하지 않습니다.
### 관리 효율성 비교

| **구분**    | **Git Submodule** | **West Manifest**         |
| --------- | ----------------- | ------------------------- |
| **결속력**   | 강한 결합 (특정 해시값 고정) | 유연한 결합 (브랜치, 태그 가능)       |
| **의존성**   | 수동 관리 (명령어 복잡)    | 자동 관리 (`west update`로 종결) |
| **다중 참조** | 각 프로젝트마다 개별 커밋 필요 | 한 번의 수정으로 여러 프로젝트 공유 용이   |

### Manifest가 유리한가?
- **깔끔한 저장소:** 내 레포지토리에는 실제 내가 짠 코드와 설계도(`west.yml`)만 남으므로 관리가 매우 가볍습니다.
- **환경 재현성:** 새 컴퓨터나 다른 환경에서 `west init`과 `update` 명령어만으로 즉시 동일한 개발 환경을 복구할 수 있습니다.    
- **확장성:** 나중에 Zephyr RTOS나 대규모 오픈소스 라이브러리를 도입할 때, 복잡한 의존성 문제를 `import` 한 줄로 해결할 수 있습니다.