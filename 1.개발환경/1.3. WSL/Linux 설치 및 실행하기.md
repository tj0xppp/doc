- 현재 설치된 Linux 버전 확인하기
```powershell
wsl -l -v
```

- 출력 예
```powershell
   NAME                   STATE           VERSION
* Ubuntu-24.04           Running         2
  docker-desktop         Stopped         2
  docker-desktop-data    Stopped         2
```
- `NAME` : 설치된 배포판 이름
- `STATE` : 동작 상태
- `VERSION` : wsl의 버전(1, 2)
- `*` : 기본(default) 배포판. `wsl`만 입력했을 때 실행되는 배포판이다. 실행 여부는 `STATE`에서 확인한다. 

###### 다른 운영체제 설치하기
- `wsl --install -d [설치할 운영체제]`
```powershell
wsl --install -d Ubuntu-20.04
```

- 실행
```powershell
wsl -d Ubuntu-20.04
```

