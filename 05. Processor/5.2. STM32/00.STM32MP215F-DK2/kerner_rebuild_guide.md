> SDK 설치 → Hello World →● 커널 수정/빌드/적용 (마지막 단계)

# 🐧 Linux 커널 수정 · 빌드 · 보드 적용

_소스 다운로드 → 수정 → 크로스 빌드 → 보드 반영까지 · ST 공식 Wiki 기반 한국어 해설_

**진행 단계:** 📥 소스 다운로드 → **🛠️ 압축 해제 & 패치** → ⚙️ defconfig 설정 → 🔨 커널 빌드 → 📤 보드 적용 → ✅ 재부팅 확인

---

## 📋 이 단계에서 하는 일

지금까지 **SDK로 앱을 크로스 컴파일**하는 법을 배웠습니다. 이 마지막 단계에서는 한 단계 더 깊이 들어가 **Linux 커널 자체를 수정하고 다시 빌드**해서 보드에 적용합니다.

예시로 **디스플레이 드라이버에 로그 메시지를 추가**하는 간단한 수정을 진행합니다. 커널 소스 다운로드 → 패치 적용 → defconfig 설정 → 빌드 → scp 전송 → 재부팅 순으로 진행합니다.

> ⚠️ **사전 조건:** SDK가 설치되어 있어야 하며, 새 터미널에서는 반드시 먼저 source 해야 합니다:

`source ~/STM32MPU_workspace/STM32MPU-Ecosystem-v6.2.0/Developer-Package/SDK/environment-setup-cortexa35-ostl-linux`

> ⏱️ **빌드 시간 안내** 커널 전체 빌드는 PC 성능에 따라 **20분~1시간 이상** 소요될 수 있습니다. 처음 빌드 시 소스 다운로드(수백 MB)까지 포함하면 더 걸릴 수 있습니다. 충분한 시간을 확보하고 진행하세요.

---

## Step 1: 커널 소스 패키지 다운로드

_st.com 다운로드_

> **💡 Developer Package BSP란?** ST는 커널 소스를 **Developer Package(BSP 패키지)**로 제공합니다. 이 안에는 커널 원본 소스, ST 전용 패치 파일, 설정 fragment 파일이 모두 포함되어 있습니다. Yocto 전체를 빌드하지 않아도 커널만 별도로 빌드할 수 있도록 구성되어 있습니다.

### ① st.com에서 BSP 소스 패키지 다운로드

👉 [st.com 다운로드 페이지](https://www.st.com/en/embedded-software/stm32mp2dev.html#get-software)에서 아래 파일을 받습니다:

```
en.SOURCES-stm32mp2-openstlinux-6.6-yocto-scarthgap-mpu-v26.02.18.tar.gz
# STM32MP2 전체 시리즈(MP21x/MP23x/MP25x)에 공통으로 사용되는 BSP 소스 패키지입니다
```

### ② 소스 패키지 압축 해제

```bash
# Developer-Package 폴더로 이동
cd $HOME/STM32MPU_workspace/STM32MPU-Ecosystem-v6.2.0/Developer-Package

# 소스 패키지 압축 해제 (시간이 걸립니다)
tar xvf en.SOURCES-stm32mp2-openstlinux-6.6-yocto-scarthgap-mpu-v26.02.18.tar.gz
```

### ③ 커널 소스 디렉터리로 이동

```bash
cd stm32mp2-openstlinux-26.02.18/sources/ostl-linux/linux-stm32mp-6.6-stm32mp-r1-r0
```

이 폴더 안에는 다음과 같은 파일들이 있습니다:

```
linux-stm32mp-6.6-stm32mp-r1-r0/
        ├── linux-6.6.x.tar.xz # 커널 원본 소스 (STEP 2에서 압축 해제)
        ├── *.patch # ST 전용 패치 파일들 (STEP 2에서 적용)
        ├── fragment-*.config # STM32MP2 전용 설정 fragment (STEP 3에서 사용)
        └── README.HOW_TO.txt # ST의 빌드 가이드 원본 (참고용)
```

> ✅ `README.HOW_TO.txt`에는 ST가 직접 작성한 빌드 절차가 담겨 있습니다. 이 가이드의 내용도 이 파일을 기반으로 합니다. 원문이 궁금하다면 참고하세요.

---

## Step 2: 커널 소스 압축 해제 & ST 패치 적용

_PC에서 실행_

> **💡 왜 패치를 따로 적용하나요?** ST는 Linux 커널 공식 소스에 STM32MP 하드웨어 지원을 위한 **추가 코드(패치)**를 별도로 관리합니다. 커널 원본 소스(.tar.xz)를 압축 해제한 후, ST 전용 패치(.patch)를 하나씩 적용해야 완전한 STM32MP 커널 소스가 됩니다.

### ① 커널 원본 소스 압축 해제

```bash
# 현재 위치: linux-stm32mp-6.6-stm32mp-r1-r0/ 폴더 안
tar xf linux-6.6.*.tar.xz
cd linux-6.6.*   # 압축 해제된 커널 소스 폴더로 이동
```

### ② ST 패치 일괄 적용

```bash
# 상위 폴더의 *.patch 파일을 순서대로 적용
for p in `ls -1 ../*.patch`; do
    patch -p1 < $p
done
```

> ℹ️ `patch -p1`은 패치 파일에 기록된 경로에서 첫 번째 디렉터리 구성 요소를 제거하고 적용합니다. 각 패치가 `patching file ...` 메시지와 함께 적용되면 정상입니다.

---

## Step 3: 빌드 출력 디렉터리 설정 & defconfig 구성

_PC에서 실행_

> **💡 OUTPUT_BUILD_DIR이란?** 커널 빌드 시 생성되는 오브젝트 파일(.o), 설정 파일(.config), 최종 이미지를 **소스 트리와 분리된 별도 폴더**에 저장하는 것이 권장됩니다. 이렇게 하면 소스 폴더가 깨끗하게 유지되고, 여러 설정으로 동시에 빌드하는 것도 가능합니다.

### ① 빌드 출력 폴더 생성 & 환경변수 설정

```bash
# 빌드 결과물 저장 폴더 경로 변수 설정
export OUTPUT_BUILD_DIR=$HOME/STM32MPU_workspace/STM32MPU-Ecosystem-v6.2.0/Developer-Package/stm32mp2-openstlinux-26.02.18/build/linux-stm32mp

# 폴더 생성
mkdir -p ${OUTPUT_BUILD_DIR}
```

### ② defconfig + fragment 설정 병합

STM32MP2는 ARM64용 defconfig에 STM32MP2 전용 fragment 설정을 병합하는 방식을 사용합니다.

```bash
# 1단계: 기본 defconfig 적용 (STM32MP2용 기본 설정)
make O="${OUTPUT_BUILD_DIR}" defconfig fragment*.config

# 2단계: ST fragment 설정 파일들을 .config에 병합
for f in `ls -1 ../fragment*.config`; do
    scripts/kconfig/merge_config.sh -m -r -O ${OUTPUT_BUILD_DIR} \
        ${OUTPUT_BUILD_DIR}/.config $f
done

# 3단계: 새 옵션에 대해 기본값 자동 적용 (yes ''는 모든 질문에 기본값 선택)
(yes '' || true) | make oldconfig O="${OUTPUT_BUILD_DIR}"
```

|명령|역할|
|---|---|
|defconfig|ARM64 기본 커널 설정 생성. STM32MP2의 기반이 되는 최소 설정입니다.|
|fragment*.config|STM32MP2 전용 추가 설정(Wi-Fi, USB, 보안 등)을 병합합니다.|
|merge_config.sh|여러 config 파일을 충돌 없이 하나로 합쳐주는 ST 제공 스크립트입니다.|
|make oldconfig|새 커널 버전에서 추가된 옵션들에 기본값을 자동으로 지정합니다.|

---

## Step 4: 커널 소스 수정 (예시: 드라이버에 로그 추가)

_핵심 예시_

> **💡 이 예시가 하는 일** STM32MP2의 DRM(디스플레이) 드라이버 probe 함수에 로그 메시지를 추가합니다. 커널 수정이 보드에 정상 반영되었는지 `dmesg` 명령으로 확인할 수 있는 검증 가능한 예시입니다.

### 수정 대상 파일 찾기

```bash
# STM32MP DRM 드라이버 파일 위치 확인
find . -name "*.c" | xargs grep -l "stm_drm_platform_probe" 2>/dev/null
# 보통: drivers/gpu/drm/stm/drv.c
```

### drv.c 파일에 로그 한 줄 추가

vi 또는 선호하는 편집기로 `drivers/gpu/drm/stm/drv.c`를 열고 아래와 같이 수정합니다:

```c
static int stm_drm_platform_probe(struct platform_device *pdev)
{
    struct device *dev = &pdev->dev;
    struct drm_device *ddev;
    int ret;

    /* ↓ 이 한 줄을 추가합니다 ↓ */
    DRM_INFO("Simple example - %s\n", __func__);

    ddev = drm_dev_alloc(&drv_driver, dev);
    [...]
```

> ℹ️ `DRM_INFO()`는 DRM 서브시스템용 커널 로그 출력 매크로입니다. 일반 커널 코드에서는 `pr_info()` 또는 `dev_info()`를 사용합니다. 이 메시지는 부팅 후 `dmesg`에서 확인할 수 있습니다.

---

## Step 5: 커널 빌드

_시간 소요 큼_

> **💡 빌드 대상 설명** ARM64(aarch64)용으로 빌드합니다. 커널 이미지(Image.gz), vmlinux(디버그용), DTB(Device Tree Blob), 그리고 커널 모듈(.ko)을 순서대로 빌드합니다.

### ① 빌드 이미지 타입 설정

```bash
# SDK의 $ARCH 변수 확인 후 이미지 타입 결정
# arm(32bit) → uImage / arm64(aarch64) → Image.gz
[ "${ARCH}" = "arm" ] && imgtarget="uImage" || imgtarget="Image.gz"
export IMAGE_KERNEL=${imgtarget}
echo $IMAGE_KERNEL   # → Image.gz  (STM32MP215F는 arm64이므로)
```

### ② 커널 이미지 + DTB 빌드

```bash
# 커널 이미지(Image.gz), 디버그용 vmlinux, Device Tree Blob 빌드
# -j$(nproc): CPU 코어 수만큼 병렬 빌드 (속도 향상)
make -j$(nproc) ${IMAGE_KERNEL} vmlinux dtbs O="${OUTPUT_BUILD_DIR}"
```

### ③ 커널 모듈 빌드

```bash
make -j$(nproc) modules O="${OUTPUT_BUILD_DIR}"
```

### ④ 모듈 설치 (로컬 디렉터리에)

```bash
# install_artifact 폴더에 설치 (보드에 직접 설치하는 것이 아님!)
make modules_install \
    INSTALL_MOD_PATH="${OUTPUT_BUILD_DIR}/install_artifact" \
    O="${OUTPUT_BUILD_DIR}"
```

### ⑤ 커널 이미지 복사

```bash
# install_artifact/boot/ 폴더에 Image.gz와 DTB 파일 복사
mkdir -p "${OUTPUT_BUILD_DIR}/install_artifact/boot"
cp ${OUTPUT_BUILD_DIR}/arch/arm64/boot/${IMAGE_KERNEL} \
    ${OUTPUT_BUILD_DIR}/install_artifact/boot/
cp ${OUTPUT_BUILD_DIR}/arch/arm64/boot/dts/st/*.dtb \
    ${OUTPUT_BUILD_DIR}/install_artifact/boot/
```

### ⑥ 모듈 심볼릭 링크 정리

```bash
# modules 폴더 안의 심볼릭 링크 제거 (scp 전송 시 문제 방지)
find ${OUTPUT_BUILD_DIR}/install_artifact/lib/modules -name "source" -o -name "build" \
    | xargs rm -f
```

> ✅ 빌드가 완료되면 `${OUTPUT_BUILD_DIR}/install_artifact/boot/`에 **Image.gz**와 **.dtb** 파일이, `install_artifact/lib/modules/`에 커널 모듈(.ko)들이 있어야 합니다.

---

## Step 6: 보드로 전송 (scp)

_네트워크 필요_

> **💡 무엇을 전송하나요?** 커널 이미지(Image.gz), DTB 파일은 보드의 `/boot/` 파티션에, 커널 모듈(.ko)들은 `/lib/modules/`에 전송합니다. 두 가지 모두 업데이트해야 커널과 모듈 버전이 일치합니다.

### ① install_artifact 디렉터리로 이동

```bash
cd ${OUTPUT_BUILD_DIR}/install_artifact
```

### ② 커널 이미지 & DTB 전송

```bash
# <보드 IP>를 실제 IP로 교체하세요
scp -r boot/* root@<보드 IP 주소>:/boot/

# 예시:
scp -r boot/* root@192.168.1.100:/boot/
```

### ③ 커널 모듈 전송

```bash
# 커널 모듈 전송 (-r: 재귀적으로 폴더 전송)
scp -r lib/modules/* root@<보드 IP 주소>:/lib/modules/
```

### ④ 보드에서 모듈 의존성 재생성

보드 콘솔(SSH 또는 시리얼)에서 실행:

```bash
# 새 모듈에 맞게 modules.dep, modules.symbols 재생성
depmod -a
```

> ℹ️ `depmod -a`는 모듈 간 의존관계 파일(`modules.dep`)을 재생성합니다. 새 커널 모듈을 설치한 후 반드시 실행해야 `modprobe`가 정상 동작합니다.

---

## Step 7: 보드 재부팅 & 결과 확인

_보드 콘솔에서_

> **💡 왜 재부팅이 필요한가요?** 커널 이미지와 모듈을 교체했더라도 현재 실행 중인 커널은 기존 것입니다. 재부팅해야 새 커널이 로드됩니다. 재부팅 후 `dmesg`로 STEP 4에서 추가한 로그 메시지가 출력되는지 확인합니다.

### ① 보드 재부팅

```bash
reboot
```

### ② 커널 버전 확인

```bash
uname -r
# 새로 빌드한 커널 버전이 출력되어야 합니다
6.6.x-stm32mp-r1
```

### ③ 추가한 로그 메시지 확인 (핵심!)

```bash
# DRM 드라이버 probe 메시지 검색
dmesg | grep -i "Simple example"

# 성공 시 아래와 같이 출력됩니다:
[    2.834xxx] drm drm0: Simple example - stm_drm_platform_probe
```

> ✅ 위 메시지가 보이면 **커널 수정 → 빌드 → 적용이 성공**한 것입니다! 커널 소스를 원하는 대로 수정하고 같은 과정을 반복하면 됩니다.

### ④ 모듈 로딩 테스트 (선택사항)

```bash
# 새 모듈이 정상적으로 로드되는지 확인
lsmod   # 현재 로드된 모듈 목록
modprobe <모듈명>   # 특정 모듈 직접 로드 테스트
```

---

## ❓ 자주 발생하는 문제 & 해결법

_트러블슈팅_

### 문제 1: 재부팅 후 보드가 부팅하지 않음

커널 이미지나 DTB 전송이 잘못되었거나 빌드가 불완전한 경우입니다.

```
# 보드 시리얼 콘솔에서 U-Boot 메뉴 진입 후 이전 커널로 부팅
# 또는 ST 플래싱 툴로 원본 이미지 재플래싱 후 재시도
```

> ⚠️ 커널을 잘못 빌드/전송하면 보드가 부팅 불가 상태가 될 수 있습니다. 처음에는 반드시 위 예시처럼 **최소한의 수정(로그 한 줄 추가)**으로 테스트하는 것을 권장합니다.

### 문제 2: dmesg에 "Simple example" 메시지가 없음

```
# 1. 정말 새 커널이 로드되었는지 확인
uname -r

# 2. /boot/에 파일이 제대로 전송되었는지 확인
ls -la /boot/

# 3. 수정한 소스 파일 경로가 맞는지 재확인
# 4. make 후 Image.gz가 갱신되었는지 확인 (타임스탬프)
ls -la ${OUTPUT_BUILD_DIR}/arch/arm64/boot/Image.gz
```

### 문제 3: make 중 "*** No rule to make target" 에러

SDK source를 하지 않았거나 OUTPUT_BUILD_DIR이 올바르지 않은 경우입니다.

```
# SDK 재활성화 후 변수 재확인
source ~/STM32MPU_workspace/.../SDK/environment-setup-cortexa35-ostl-linux
echo $ARCH          # → arm64
echo $CROSS_COMPILE # → aarch64-ostl-linux-
echo $OUTPUT_BUILD_DIR
```

### 문제 4: scp 후 모듈 버전 불일치 경고

```
# 커널 이미지와 모듈이 같은 빌드에서 나왔는지 확인
# 반드시 make → modules_install → scp를 세트로 실행해야 합니다
# 보드에서:
depmod -a   # 모듈 의존성 재생성
```

---

## 🎉 Getting Started 시리즈 완료!

**SDK 설치 → Hello World 앱 빌드 → 커널 수정/빌드/적용**까지

STM32MP215F-DK 보드의 Cortex-A35 개발 기초 과정을 모두 완료했습니다.

이제 커널 드라이버 작성, 디바이스 트리 수정, 전용 앱 개발 등 본격적인 개발을 시작할 준비가 되었습니다.

- [← 이전: Hello World 앱](https://wiki.st.com/stm32mpu/wiki/Getting_started/STM32MP2_boards/STM32MP215x-DK/Develop_on_Arm_Cortex-A35/Create_a_simple_hello-world_application)
- [다음 단계 보기 (What's next) →](https://wiki.st.com/stm32mpu/wiki/Getting_started/STM32MP2_boards/STM32MP215x-DK/What%27s_next)