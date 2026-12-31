###### ARM 프로세서에 Linux 포팅 순서

1. Host PC에 Linux 설치하기
   일반적으로 VMware나 Vitual Box에 Ubuntu를 설치해 사용한다. 윈도우에서 WSL을 지원하기도 하지만 추천하지는 않는다.
   
2. 개발 보드 확보
   BeagleBone black등 ARM이 탑재된 MPU(CPU)가 실장된 개발보드 준비
   
3. [[#크로스 컴파일러 설치]]
   타겟 플랫폼(ARM, RISC-V, x86등)과 아키텍쳐(32bit, 64bit 등) 사양을 확인해 알맞는 컴파일러를 설치한다. 
   
4. 보드 BSP 준비
   U-boot, Kernel, Root Filesystem(Build root, Yocto 등)

5. Board Bring-up
   SD card, USB(DFU), UART, Ethernet등으로 BSP를 Flash 메모리에 Load
   


#### 크로스 컴파일러 설치
- 리눅스에 크로스 컴파일러가 설치되어 있는지 확인
- 아래 명령을 입력하면 설치 가능한 크로스 컴파일러 목록이 나타난다.
```bash
sudo apt search gcc-arm
```

```bach
gcc-arm-linux-gnueabi/jammy 4:11.2.0-1ubuntu1 amd64
  GNU C compiler for the armel architecture

gcc-arm-linux-gnueabihf/jammy 4:11.2.0-1ubuntu1 amd64
  GNU C compiler for the armhf architecture

gcc-arm-none-eabi/jammy 15:10.3-2021.07-4 amd64
  GCC cross compiler for ARM Cortex-R/M processors

gcc-arm-none-eabi-source/jammy,jammy 15:10.3-2021.07-4 all
  GCC cross compiler for ARM Cortex-R/M processors (source)

```

- 패키지 매니저로 크로스 컴파일러를 설치한다. 
- 명령을 입력하면 계속 진행여부가 몇차례 나오는데 `Y`를 입력하고 `Enter`를 눌러서 진행 
```bash
sudo apt install gcc-arm-none-eabi
```

		
