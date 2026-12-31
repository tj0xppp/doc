# 🔧 STM32MP215F-DK SDK 설치 가이드

_Arm® Cortex®-A35 개발을 위한 크로스 컴파일 환경 구축 · ST 공식 Wiki 기반 한국어 해설_

---

## 📋 이 단계에서 하는 일

**SDK(Software Development Kit)**란, 내 PC(호스트 컴퓨터)에서 STM32MP215F-DK 보드(타깃)용 프로그램을 만들기 위한 **크로스 컴파일 도구 모음**입니다.

쉽게 말하면: "내 PC는 x86_64(또는 arm64)인데, 보드는 Cortex-A35(aarch64)야 → 보드에서 실행되는 바이너리를 PC에서 만들려면 특별한 컴파일러 세트가 필요해" → 그게 SDK입니다.

> ⚠️ **사전 조건:** Ubuntu 22.04 LTS (또는 20.04) 기반의 리눅스 호스트 PC가 필요합니다. 가상머신(VMware, VirtualBox, WSL2)도 사용 가능하지만 WSL2는 일부 USB 기능에 제한이 있을 수 있습니다.

---

## Step 1: 필수 패키지 설치

_Ubuntu 패키지_

> **💡 왜 필요한가요?** ST의 빌드 시스템은 **Yocto/OpenEmbedded** 기반입니다. 이 시스템이 내부적으로 수많은 리눅스 도구들을 사용하기 때문에, 사전에 Ubuntu에 필요한 패키지들을 설치해야 합니다.

### ① Yocto/OpenEmbedded 필수 패키지

SDK를 빌드하거나 Yocto 기반 Distribution Package를 사용할 때 필요한 핵심 도구들입니다.

```bash
# 패키지 목록 최신화
sudo apt-get update

# Yocto 빌드에 필요한 패키지 설치
sudo apt-get install gawk wget git git-lfs diffstat unzip texinfo \
  gcc-multilib chrpath socat cpio python3 python3-pip python3-pexpect \
  xz-utils debianutils iputils-ping python3-git python3-jinja2 \
  libsdl1.2-dev pylint xterm bsdmainutils libusb-1.0-0 bison flex

sudo apt-get install libssl-dev libgmp-dev libmpc-dev lz4 zstd

# Ubuntu 22.04 전용 (22.04 사용자만 실행)
sudo apt install libegl1-mesa
```

### ② Developer Package 빌드 도구

SDK를 이용해 애플리케이션이나 커널 모듈을 빌드할 때 사용하는 도구들입니다.

```bash
sudo apt-get install build-essential libncurses-dev libyaml-dev libssl-dev
```

> ✅ **build-essential**은 gcc, make 등 기본 컴파일 도구 묶음이고, **libncurses-dev**는 커널 설정 메뉴(menuconfig)에 필요합니다.

### ③ repo 도구 설치

`repo`는 Google이 만든 도구로, 여러 Git 저장소를 한 번에 관리할 때 사용합니다. Distribution Package 소스 다운로드에 필요합니다.

```bash
# python3를 기본 python으로 설정
sudo apt install python-is-python3

# repo 다운로드 및 설치
export REPO=$(mktemp /tmp/repo.XXXXXXXXX)
curl -o ${REPO} https://storage.googleapis.com/git-repo-downloads/repo

# GPG 서명 검증 (보안 확인)
gpg --recv-keys 8BB9AD793E8E6153AF0F9A4416530D5E920F5C65
curl -s https://storage.googleapis.com/git-repo-downloads/repo.asc \
  | gpg --verify - ${REPO} && install -m 755 ${REPO} ~/bin/repo
```

> ⚠️ `~/bin/` 디렉터리가 없으면 미리 `mkdir -p ~/bin`으로 생성하세요. 그리고 `~/bin`이 `PATH`에 있는지 확인하세요 (`echo $PATH`).

### ④ 기타 유틸리티

```bash
sudo apt-get install coreutils bsdmainutils sed curl bc lrzsz corkscrew \
  cvs subversion mercurial nfs-common nfs-kernel-server \
  libarchive-zip-perl dos2unix texi2html libxml2-utils
```

---

## Step 2: MMC 파티션 설정 (최대 16개)

_시스템 설정_

> **💡 왜 필요한가요?** 리눅스는 기본적으로 MMC(eMMC/SD카드) 장치당 파티션을 최대 8개까지만 허용합니다. 그런데 STM32MP215F-DK 보드의 이미지는 **10개 이상의 파티션**을 사용합니다. 이 설정을 통해 최대 16개까지 허용하도록 변경합니다.

```bash
# /tmp에 설정 파일 생성 후 시스템 경로로 이동
echo 'options mmc_block perdev_minors=16' > /tmp/mmc_block.conf
sudo mv /tmp/mmc_block.conf /etc/modprobe.d/mmc_block.conf
```

> ℹ️ 이 설정은 `/etc/modprobe.d/`에 저장되므로 재부팅 후에도 유지됩니다. 설정을 적용하려면 재부팅하거나 `sudo modprobe -r mmc_block && sudo modprobe mmc_block`을 실행하세요.

---

## Step 3: SDK 다운로드 및 설치

_핵심 단계_

> **💡 SDK 파일이란?** ST가 미리 만들어둔 크로스 컴파일 툴체인 패키지입니다. 여기에는 **aarch64용 GCC 컴파일러, 링커, 라이브러리, 헤더파일** 등이 모두 포함되어 있어서 Yocto를 직접 빌드하지 않아도 바로 개발을 시작할 수 있습니다.

### ① st.com에서 SDK 파일 다운로드

👉 [st.com 다운로드 페이지](https://www.st.com/en/embedded-software/stm32mp2dev.html#get-software)에서 자신의 PC 아키텍처에 맞는 파일을 받으세요.

```
SDK-x86_64-stm32mp2-openstlinux-6.6-yocto-scarthgap-mpu-v26.02.18.tar.gz
```

```
SDK-aarch64-stm32mp2-openstlinux-6.6-yocto-scarthgap-mpu-v26.02.18.tar.gz
```

### ② 작업 디렉터리 준비 (권장)

```bash
# ST 권장 작업 디렉터리 구조 생성
mkdir -p ~/STM32MPU_workspace/STM32MPU-Ecosystem-v6.2.0/Developer-Package/SDK
cd ~/STM32MPU_workspace/STM32MPU-Ecosystem-v6.2.0/Developer-Package
```

> ✅ 경로는 자유롭게 바꿀 수 있지만, 이후 명령어에서 `<working directory>`를 본인 경로로 교체해야 합니다. ST 권장 구조를 따르면 Wiki 명령어를 그대로 복붙할 수 있어 편합니다.

### ③ 압축 해제

```bash
# 다운로드한 파일이 있는 디렉터리로 이동 후
tar xvf SDK-x86_64-stm32mp2-openstlinux-6.6-yocto-scarthgap-mpu-v26.02.18.tar.gz
```

> ℹ️ `tar xvf`의 옵션 의미: **x**=압축 해제, **v**=파일 목록 출력(verbose), **f**=파일 지정. 파일이 크므로 시간이 걸립니다.

### ④ 설치 스크립트 실행 권한 부여

```bash
chmod +x stm32mp2-openstlinux-6.6-yocto-scarthgap-mpu-v26.02.18/sdk/\
st-image-weston-openstlinux-weston-stm32mp2.rootfs-x86_64-toolchain-\
5.0.15-openstlinux-6.6-yocto-scarthgap-mpu-v26.02.18.sh
```

> ℹ️ `chmod +x`는 파일에 실행 권한을 추가하는 명령입니다. 리눅스에서 다운로드된 스크립트 파일은 기본적으로 실행 권한이 없을 수 있습니다.

### ⑤ SDK 설치 스크립트 실행

```bash
# -d 옵션으로 SDK를 설치할 절대 경로 지정
./stm32mp2-openstlinux-6.6-yocto-scarthgap-mpu-v26.02.18/sdk/\
st-image-weston-openstlinux-weston-stm32mp2.rootfs-x86_64-toolchain-\
5.0.15-openstlinux-6.6-yocto-scarthgap-mpu-v26.02.18.sh \
  -d ~/STM32MPU_workspace/STM32MPU-Ecosystem-v6.2.0/Developer-Package/SDK
```

설치 중 아래와 같은 확인 메시지가 나옵니다. **Y**를 입력하고 Enter를 누르세요.

```
You are about to install the SDK to ".../Developer-Package/SDK". Proceed [Y/n]? Y
Extracting SDK.....................................................done
Setting it up...done
SDK has been successfully set up and is ready to be used.
Each time you wish to use the SDK in a new shell session, you need to source
the environment setup script e.g.
$ . .../Developer-Package/SDK/environment-setup-cortexa35-ostl-linux
```

---

## Step 4: 설치된 SDK 구조 확인

_선택사항_

> **💡 SDK 디렉터리 구조** 설치 후 SDK 디렉터리에는 아래와 같은 파일들이 있습니다. 각각의 역할을 알아두면 문제 발생 시 도움이 됩니다.

```
SDK/   ← SDK 설치 루트
        ├── environment-setup # 환경 설정 스크립트 (심볼릭 링크)
        ├── environment-setup-cortexa35-ostl-linux # ★ 핵심! 매 세션마다 source 해야 함
        ├── site-config-cortexa35-ostl-linux
        ├── sysroots/
        │   ├── cortexa35-ostl-linux/ # 타깃(보드)용 라이브러리, 헤더
        │   └── x86_64-ostl_sdk-linux/ # 호스트(PC)용 네이티브 빌드 도구
        └── version-cortexa35-ostl-linux # SDK 버전 정보
```

---

## Step 5: SDK 환경 활성화 및 검증

_🔴 중요_

> ⚠️ **새 터미널을 열 때마다 반드시 실행해야 합니다!** SDK 환경 설정 스크립트(source)는 현재 쉘 세션에만 유효하므로, 터미널을 닫고 다시 열면 다시 실행해야 합니다.

### ① SDK 환경 활성화

```bash
cd ~/STM32MPU_workspace/STM32MPU-Ecosystem-v6.2.0/Developer-Package
source SDK/environment-setup-cortexa35-ostl-linux
```

> ℹ️ `source`(또는 `.`)는 스크립트를 현재 쉘에서 실행하여 환경변수를 적용하는 명령입니다. `./script.sh`로 실행하면 서브쉘에서 실행되어 환경변수가 적용되지 않으니 반드시 `source`를 사용하세요.

### ② 환경 검증 (4가지 체크)

아래 4가지 명령으로 SDK가 올바르게 설정되었는지 확인합니다. 각 명령의 출력이 예시와 같아야 합니다.

**① 타깃 아키텍처 확인**

```bash
echo $ARCH
arm64  # 이렇게 출력되면 정상
```

**② 크로스 컴파일러 프리픽스 확인**

```bash
echo $CROSS_COMPILE
aarch64-ostl-linux-  # 이렇게 출력되면 정상
```

**③ C 컴파일러 버전 확인**

```bash
$CC --version
aarch64-ostl-linux-gcc (GCC) 13.4.0  # aarch64가 붙어야 정상!
```

**④ SDK 버전 확인**

```bash
echo $OECORE_SDK_VERSION
5.0.15-openstlinux-6.6-yocto-scarthgap-mpu-v26.02.18
```

> ⚠️ 위 명령 중 하나라도 예상 결과와 다르게 나오면, SDK를 삭제하고 처음부터 다시 설치하는 것이 가장 빠릅니다: `rm -rf ~/STM32MPU_workspace/.../SDK`

---

## 🎉 SDK 설치 완료!

이제 STM32MP215F-DK 보드용 Cortex-A35 애플리케이션을 크로스 컴파일할 수 있는 환경이 준비되었습니다.

```
다음 단계에서는 이 SDK를 이용해 **Hello World 애플리케이션**을 직접 만들어 보드에서 실행해봅니다.
```

- [다음 단계: Hello World 앱 만들기 →](https://wiki.st.com/stm32mpu/wiki/Getting_started/STM32MP2_boards/STM32MP215x-DK/Develop_on_Arm_Cortex-A35/Create_a_simple_hello-world_application)