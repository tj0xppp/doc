### 🛠️ Ubuntu 22.04 ARM 라이브러리 설치 정석

#### 1. 아키텍처 추가 및 소스 리스트 수정

우분투는 기본적으로 자신의 아키텍처(x86_64) 패키지만 보려고 합니다. ARM용 서버를 강제로 등록해줘야 합니다.

Bash

```
# 1. armhf 아키텍처 활성화
sudo dpkg --add-architecture armhf

# 2. 소스 리스트 파일 열기
sudo nano /etc/apt/sources.list
```

#### 2. 소스 리스트에 ARM 포트 서버 추가

파일 맨 아래에 다음 내용을 복사해서 붙여넣으세요. (22.04 Jammy 기준)

Plaintext

```
deb [arch=armhf] http://ports.ubuntu.com/ubuntu-ports jammy main restricted universe multiverse
deb [arch=armhf] http://ports.ubuntu.com/ubuntu-ports jammy-updates main restricted universe multiverse
```

#### 3. 업데이트 및 설치

이제 다시 시도하면 404 에러 없이 설치됩니다.

Bash

```
sudo apt update
sudo apt install libgpiod-dev:armhf
```

---