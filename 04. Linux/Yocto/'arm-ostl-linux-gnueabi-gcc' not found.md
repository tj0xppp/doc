정상적으로 설치되고, 환경변수에도 등록 되어 있는데 실행하지 못하는 경우

```bash
which arm-ostl-linux-gnueabi-gcc
```
위 명령으로 컴파일러는 실행했을 때 반응이 없다면 실행되지 않은 상태다.

아래 명령으로 컴파일러 실행을 위해 필요한 패키지 확인 
```bash
ldd /home/tjpark/STMicroelectronics/sdk/sysroots/x86_64-ostl_sdk-linux/usr/bin/arm-ostl-linux-gnueabi/arm-ostl-linux-gnueabi-gcc
```

`ldd` `<컴파일러가 설치된 경로>`


```bash
/home/tjpark/STMicroelectronics/sdk/sysroots/x86_64-ostl_sdk-linux/usr/bin/arm-ostl-linux-gnueabi/arm-ostl-linux-gnueabi-gcc: /lib/x86_64-linux-gnu/libc.so.6: version `GLIBC_2.38' not found (required by /home/tjpark/STMicroelectronics/sdk/sysroots/x86_64-ostl_sdk-linux/usr/bin/arm-ostl-linux-gnueabi/arm-ostl-linux-gnueabi-gcc)
/home/tjpark/STMicroelectronics/sdk/sysroots/x86_64-ostl_sdk-linux/usr/bin/arm-ostl-linux-gnueabi/arm-ostl-linux-gnueabi-gcc: /lib/x86_64-linux-gnu/libc.so.6: version `GLIBC_2.35' not found (required by /home/tjpark/STMicroelectronics/sdk/sysroots/x86_64-ostl_sdk-linux/usr/bin/arm-ostl-linux-gnueabi/arm-ostl-linux-gnueabi-gcc)
/home/tjpark/STMicroelectronics/sdk/sysroots/x86_64-ostl_sdk-linux/usr/bin/arm-ostl-linux-gnueabi/arm-ostl-linux-gnueabi-gcc: /lib/x86_64-linux-gnu/libc.so.6: version `GLIBC_2.32' not found (required by /home/tjpark/STMicroelectronics/sdk/sysroots/x86_64-ostl_sdk-linux/usr/bin/arm-ostl-linux-gnueabi/arm-ostl-linux-gnueabi-gcc)
/home/tjpark/STMicroelectronics/sdk/sysroots/x86_64-ostl_sdk-linux/usr/bin/arm-ostl-linux-gnueabi/arm-ostl-linux-gnueabi-gcc: /lib/x86_64-linux-gnu/libc.so.6: version `GLIBC_2.33' not found (required by /home/tjpark/STMicroelectronics/sdk/sysroots/x86_64-ostl_sdk-linux/usr/bin/arm-ostl-linux-gnueabi/arm-ostl-linux-gnueabi-gcc)
/home/tjpark/STMicroelectronics/sdk/sysroots/x86_64-ostl_sdk-linux/usr/bin/arm-ostl-linux-gnueabi/arm-ostl-linux-gnueabi-gcc: /lib/x86_64-linux-gnu/libc.so.6: version `GLIBC_2.34' not found (required by /home/tjpark/STMicroelectronics/sdk/sysroots/x86_64-ostl_sdk-linux/usr/bin/arm-ostl-linux-gnueabi/arm-ostl-linux-gnueabi-gcc)
/home/tjpark/STMicroelectronics/sdk/sysroots/x86_64-ostl_sdk-linux/usr/bin/arm-ostl-linux-gnueabi/arm-ostl-linux-gnueabi-gcc: /lib/x86_64-linux-gnu/libc.so.6: version `GLIBC_2.36' not found (required by /home/tjpark/STMicroelectronics/sdk/sysroots/x86_64-ostl_sdk-linux/usr/bin/arm-ostl-linux-gnueabi/arm-ostl-linux-gnueabi-gcc)
	linux-vdso.so.1 (0x00007ffd9a14d000)
	libm.so.6 => /lib/x86_64-linux-gnu/libm.so.6 (0x00007f0db9e89000)
	libc.so.6 => /lib/x86_64-linux-gnu/libc.so.6 (0x00007f0db9c97000)
	/home/tjpark/stm32mp/stm32mp1-openstlinux-6.6-yocto-scarthgap-mpu-v24.11.06/sdk/home/tjpark/stm32mp/stm32mp1-openstlinux-6.6-yocto-scarthgap-mpu-v24.11.06/sdk/sysroots/x86_64-ostl_sdk-linux/lib/ld-linux-x86-64.so.2 => /lib64/ld-linux-x86-64.so.2 (0x00007f0db9fed000)

```

GLIBC_2.32 ~ 2.38 사이의 버전이 필요한데 찾지 못한다고 나온다. 

```bash
sudo apt install libc6
sudo apt upgrade lib6
```

설치가 되지 않은 경우는 `install`명령으로 설치하고, 이미 설치된 경우 `upgrade` 명령으로 설치해준다. 

