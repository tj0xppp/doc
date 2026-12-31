# Git merge

## 기본 사용 방법

`branch` 명령으로 현재 활성화된 `branch`를 확인한다.

```sh
git branch
```

`main`, `port_layer`, `uart_layer` 총 3개의 `branch`가 있을 때 현재 활성화된 `branch`가 `uart_layer`인 경우 아래와 같이 `*` 모양으로 표시된다.

```
$ git branch
  main
  port_layer
* uart_layer
```

`uart_layer`에서 변경한 내용을 `port_layer`에 반영하려고 한다면 우선 `port_layer`로 `branch`를 이동한다.

```sh
git checkout port_layer
```

이동이 성공하면 아래와 같은 메시지가 나온다.

```
Switched to branch 'port_layer'
Your branch is up to date with 'origin/port_layer'.
```

`port_layer`에 변경사항이 있을 수도 있으니 먼저 `pull` 명령으로 local 저장소를 업데이트해준다.

```sh
git pull origin port_layer
```

local 저장소를 remote 저장소와 같은 상태로 만들어준 다음 `merge`를 진행한다.

```sh
git merge uart_layer
```

이렇게 하면 `uart_layer`의 변경사항이 모두 `port_layer`에 적용되고, 이 상태에서 `push`를 하게 되면 remote 저장소에 반영된다.

```sh
git push origin port_layer
```

---

## merge vs rebase 전략

### main branch의 변경을 하위 branch에 반영할 때

#### 혼자 작업하거나 아직 공개되지 않은 하위 브랜치 일때

```sh
git checkout [하위 브랜치 이름]
git rebase main
```

- 하위 브랜치의 고유 commit을 main 최신 commit 위로 다시 얹어 선형 히스토리를 만든다. (commit 해시는 새로 작성됨)

#### 이미 공개/공유된 하위 브랜치라면

```sh
git checkout [하위 브랜치 이름]
git merge main
```

- 공개한 commit을 rebase하면 협업자에게 혼란을 줄 수 있다.

### 하위 브랜치의 변경을 main branch에 반영할 때

```sh
git checkout [하위 브랜치 이름]
git rebase main
git checkout main
git merge [하위 브랜치 이름]
```

- rebase로 하위 브랜치를 main 위에 재배치한 뒤 main을 fast-forward로 앞당기는 전형적인 패턴
- 결과 내용은 merge와 같지만 히스토리가 더 깔끔하게 정리된다.
- remote 저장소에 적용하려면 push

```sh
git checkout main
git merge [하위 브랜치 이름]
```

- 히스토리를 그대로 남기고 싶다면 위처럼 단순 merge만 사용한다.
