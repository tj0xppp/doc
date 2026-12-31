> SDK 설치 완료 →● Hello World 앱 만들기→ 커널 빌드

# 🚀 Hello World GTK 앱 만들기

_크로스 컴파일 → 보드 전송 → 실행까지 · ST 공식 Wiki 기반 한국어 해설_

**진행 단계:** 📝 소스 작성 → **⚙️ Makefile** → 🔨 크로스 컴파일 → 📤 보드 전송 → ▶️ 실행 확인

---

## 📋 이 단계에서 하는 일

앞서 설치한 SDK를 실제로 활용해 **GTK 기반 Hello World GUI 애플리케이션**을 만들고, 보드에서 실행해봅니다.

전체 흐름: **① 소스 코드(C) 작성 → ② Makefile 작성 → ③ make로 크로스 컴파일 → ④ scp로 보드 전송 → ⑤ 보드에서 실행**

> ⚠️ **사전 조건:** 이전 단계에서 SDK가 정상 설치되어 있어야 합니다. 새 터미널을 열었다면 반드시 먼저 SDK를 활성화하세요: `source ~/STM32MPU_workspace/STM32MPU-Ecosystem-v6.2.0/Developer-Package/SDK/environment-setup-cortexa35-ostl-linux`

> **왜 GTK를 사용하나요?** STM32MP215F-DK 보드에는 **OpenSTLinux Weston 이미지**가 탑재되어 있습니다. 이 이미지에는 GTK3 라이브러리가 기본 포함되어 있어, 바로 GUI 앱을 실행할 수 있습니다. SDK 안에도 GTK3의 헤더/라이브러리가 들어 있어 크로스 컴파일이 가능합니다.

---

## Step 1: 작업 디렉터리 생성

_PC에서 실행_

> **💡 왜 이 경로인가요?** ST 권장 작업 디렉터리 구조를 따릅니다. SDK 설치 때와 동일한 루트(`STM32MPU_workspace`) 아래에 소스 코드를 정리하면, 이후 단계에서 경로 혼란 없이 진행할 수 있습니다.

```bash
# 소스 코드 최상위 폴더 생성
mkdir $HOME/STM32MPU_workspace/STM32MPU-Ecosystem-v6.2.0/Developer-Package/stm32mp2-openstlinux-26.02.18
mkdir $HOME/STM32MPU_workspace/STM32MPU-Ecosystem-v6.2.0/Developer-Package/stm32mp2-openstlinux-26.02.18/sources

# GTK 예제 프로젝트 폴더 생성 및 이동
mkdir $HOME/STM32MPU_workspace/STM32MPU-Ecosystem-v6.2.0/Developer-Package/stm32mp2-openstlinux-26.02.18/sources/gtk_hello_world_example/
cd $HOME/STM32MPU_workspace/STM32MPU-Ecosystem-v6.2.0/Developer-Package/stm32mp2-openstlinux-26.02.18/sources/gtk_hello_world_example/
```

생성 후 디렉터리 구조는 아래와 같습니다:

```
Developer-Package/
        ├── SDK/ # ← 이전 단계에서 설치한 SDK
        └── stm32mp2-openstlinux-26.02.18/
            └── sources/
                └── gtk_hello_world_example/ # ← 지금 만든 곳
                    ├── gtk_hello_world.c # STEP 2에서 생성
                    ├── Makefile # STEP 3에서 생성
                    └── gtk_hello_world # STEP 4 컴파일 후 생성됨
```

---

## Step 2: 소스 코드 작성 (gtk_hello_world.c)

_PC에서 실행_

> **💡 이 코드가 하는 일** GTK3로 작은 창을 하나 띄우고, "Hello World" 버튼을 배치합니다. 버튼을 클릭하면 터미널에 `Hello World`를 출력하고 창이 닫힙니다.

### 파일 생성: gtk_hello_world.c

아래 내용을 `gtk_hello_world_example/` 폴더 안에 **gtk_hello_world.c** 이름으로 저장합니다.

```c
#include <gtk/gtk.h>

/* 버튼 클릭 시 호출되는 콜백 함수 */
static void
print_hello (GtkWidget *widget, gpointer data)
{
  g_print ("Hello World\n");  // 터미널에 출력
}

/* 앱 활성화 시 호출 - 창/버튼 UI 구성 */
static void
activate (GtkApplication *app, gpointer user_data)
{
  GtkWidget *window;
  GtkWidget *button;
  GtkWidget *button_box;

  // 200x200 픽셀 크기의 창 생성
  window = gtk_application_window_new (app);
  gtk_window_set_title (GTK_WINDOW (window), "Window");
  gtk_window_set_default_size (GTK_WINDOW (window), 200, 200);

  button_box = gtk_button_box_new (GTK_ORIENTATION_HORIZONTAL);
  gtk_container_add (GTK_CONTAINER (window), button_box);

  // "Hello World" 버튼 생성
  button = gtk_button_new_with_label ("Hello World");
  
  // 클릭 시 print_hello 호출 (터미널 출력)
  g_signal_connect (button, "clicked", G_CALLBACK (print_hello), NULL);
  
  // 클릭 시 창 닫기
  g_signal_connect_swapped (button, "clicked", G_CALLBACK (gtk_widget_destroy), window);
  gtk_container_add (GTK_CONTAINER (button_box), button);

  gtk_widget_show_all (window);
}

int
main (int argc, char **argv)
{
  GtkApplication *app;
  int status;

  // GTK 앱 인스턴스 생성 및 실행
  app = gtk_application_new ("org.gtk.example", G_APPLICATION_DEFAULT_FLAGS);
  g_signal_connect (app, "activate", G_CALLBACK (activate), NULL);
  status = g_application_run (G_APPLICATION (app), argc, argv);
  g_object_unref (app);

  return status;
}
```

### 코드 핵심 구조 설명

|요소|설명|
|---|---|
|#include <gtk/gtk.h>|GTK3 라이브러리 헤더 포함. SDK의 sysroots 안에 있는 파일이 참조됩니다.|
|print_hello()|버튼 클릭 시 호출되는 콜백. `g_print()`는 GTK의 printf와 동일합니다.|
|activate()|앱 시작 시 자동 호출. 창(window)과 버튼(button)을 생성하고 배치합니다.|
|g_signal_connect()|GTK 시그널 연결. "clicked" 이벤트 발생 시 지정 함수를 호출합니다.|
|gtk_application_new()|GTK 앱 인스턴스 생성. 앱 ID는 "org.gtk.example"로 지정합니다.|

---

## Step 3: Makefile 작성

_PC에서 실행_

> **💡 Makefile이란?** `make` 명령을 실행할 때 어떤 파일을, 어떤 컴파일러로, 어떤 옵션으로 빌드할지 기술하는 설정 파일입니다. SDK 환경을 source한 상태에서 실행하면 자동으로 크로스 컴파일러(`aarch64-ostl-linux-gcc`)가 사용됩니다.

> ⚠️ **Makefile의 들여쓰기는 반드시 탭(Tab) 문자**를 사용해야 합니다! 스페이스로 들여쓰면 `Makefile:XX: *** missing separator. Stop.` 에러가 발생합니다. 메모장이나 gedit보다 `vi`, `nano`, VSCode 등을 사용하는 것이 안전합니다.

```makefile
PROG = gtk_hello_world
SRCS = gtk_hello_world.c

CLEANFILES = $(PROG)

# GTK3 컴파일/링크 옵션을 pkg-config로 자동 획득
CFLAGS += -Wall $(shell pkg-config --cflags gtk+-3.0)
LDFLAGS += $(shell pkg-config --libs gtk+-3.0)

all: $(PROG)

$(PROG): $(SRCS)
	$(CC) -o $@ $^ $(CFLAGS) $(LDFLAGS)

clean:
	rm -f $(CLEANFILES) $(patsubst %.c,%.o, $(SRCS))
```

### Makefile 주요 요소 설명

|요소|설명|
|---|---|
|$(CC)|SDK 활성화 시 자동으로 `aarch64-ostl-linux-gcc`로 설정됨. 별도 지정 불필요.|
|pkg-config --cflags gtk+-3.0|GTK3 컴파일에 필요한 인클루드 경로(-I) 등을 자동으로 반환. SDK의 pkg-config가 타깃용 경로를 알려줍니다.|
|pkg-config --libs gtk+-3.0|GTK3 링크에 필요한 라이브러리(-l, -L) 옵션을 자동 반환.|
|$@|현재 타깃 이름 (여기서는 `gtk_hello_world`)|
|$^|모든 의존 파일 목록 (여기서는 `gtk_hello_world.c`)|
|-Wall|모든 컴파일러 경고를 표시. 초보자에게 권장되는 옵션.|

> ℹ️ SDK를 source하면 `$CC`, `$CFLAGS`, `pkg-config` 경로 등이 모두 타깃(보드)용으로 자동 설정됩니다. 그래서 일반 PC용 gcc가 아닌 aarch64용 gcc로 컴파일됩니다.

---

## Step 4: 크로스 컴파일 (make)

_SDK 활성화 필수_

> **💡 크로스 컴파일이란?** 내 PC(x86_64)에서 보드(aarch64)에서 실행할 바이너리를 만드는 것입니다. SDK를 source한 상태에서 `make`를 실행하면 자동으로 aarch64용 gcc가 사용됩니다.

> ⚠️ SDK를 source하지 않으면 일반 gcc(x86_64용)로 컴파일되어 보드에서 실행이 되지 않습니다. 꼭 확인하세요: `echo $CC` → `aarch64-ostl-linux-gcc ...` 가 나와야 정상

```bash
# SDK가 활성화된 터미널에서 실행 (cd로 프로젝트 폴더 안에 있어야 함)
make
```

정상적으로 실행되면 아래와 비슷한 출력이 나오며, **gtk_hello_world** 실행 파일이 생성됩니다:

```
aarch64-ostl-linux-gcc -o gtk_hello_world gtk_hello_world.c -Wall \
  -pthread -I/...SDK.../cortexa35-ostl-linux/usr/include/gtk-3.0 ... \
  -lgtk-3 -lgdk-3 -lpangocairo-1.0 ...
```

### 빌드된 바이너리 확인

```bash
# 생성된 파일 확인 - aarch64용인지 확인!
file gtk_hello_world
# 출력 예시:
gtk_hello_world: ELF 64-bit LSB pie executable, ARM aarch64, ...
```

> ✅ `ARM aarch64`라고 나오면 크로스 컴파일이 정상적으로 된 것입니다. `x86-64`라고 나오면 SDK source를 하지 않은 것입니다.

---

## Step 5: 보드로 파일 전송 (scp)

_네트워크 필요_

> **💡 scp란?** SSH 기반 파일 복사 명령입니다. PC에서 네트워크(이더넷)로 연결된 보드에 파일을 전송할 수 있습니다. 보드와 PC가 같은 네트워크에 연결되어 있어야 합니다.

### ① 보드 IP 주소 확인

보드의 시리얼 콘솔 또는 SSH 터미널에서 아래 명령으로 IP를 확인합니다:

```bash
ip addr show eth0
# 또는
ifconfig eth0
# "inet 192.168.x.x" 부분이 보드의 IP 주소입니다
```

### ② PC에서 보드로 파일 전송

```bash
# <보드 IP>를 실제 IP 주소로 교체하세요 (예: 192.168.1.100)
scp gtk_hello_world root@<보드 IP 주소>:/usr/local

# 예시:
scp gtk_hello_world root@192.168.1.100:/usr/local
```

> ℹ️ 처음 연결 시 `Are you sure you want to continue connecting (yes/no)?` 메시지가 나옵니다. **yes**를 입력하세요. 보드 기본 root 비밀번호는 없거나 공백입니다(Enter 입력).

> ✅ `/usr/local`은 OpenSTLinux에서 사용자가 설치한 프로그램을 넣는 표준 경로입니다. 이 위치는 시스템 파티션과 별개라 펌웨어 업데이트 후에도 보존될 수 있습니다.

---

## Step 6: 보드에서 실행

_보드 콘솔에서_

> **💡 왜 root가 아닌 weston 유저로 실행하나요?** GTK는 **Wayland 디스플레이 서버(Weston)**에 연결해야 GUI 창을 띄울 수 있습니다. Weston은 `weston` 유저 권한으로 실행 중이기 때문에, GUI 앱도 반드시 `weston` 유저로 실행해야 합니다. root로 실행하면 `Cannot open display` 에러가 발생합니다.

### 보드 콘솔(SSH 또는 시리얼)에서 실행

```bash
# 전송된 폴더로 이동
cd /usr/local/

# weston 유저 권한으로 실행 (-l: 로그인 쉘, -c: 명령 실행)
su -l weston -c "/usr/local/gtk_hello_world"
```

### 실행 결과

보드 화면에 아래와 같은 GTK 창이 나타납니다:

"Hello World" 버튼을 클릭하면 창이 닫히고 콘솔에 아래 메시지가 출력됩니다:

```
Hello world
```

> ✅ 여기까지 완료되면 **크로스 컴파일 → 전송 → 실행**의 전체 개발 사이클을 한 번 완성한 것입니다! 이제 소스를 수정하고 `make` → `scp` → 실행을 반복하면서 개발을 진행할 수 있습니다.

---

## ❓ 자주 발생하는 문제 & 해결법

_트러블슈팅_

### 문제 1: make 실행 시 "pkg-config: command not found"

SDK를 source하지 않은 것입니다.

```
source ~/STM32MPU_workspace/.../SDK/environment-setup-cortexa35-ostl-linux
make clean && make
```

### 문제 2: scp 시 "Connection refused"

보드와 PC가 같은 네트워크인지, 보드에 SSH 서버가 실행 중인지 확인합니다.

```
systemctl status sshd   # SSH 서버 상태 확인
systemctl start sshd    # 필요시 시작
```

### 문제 3: 보드에서 "Cannot open display" 에러

root로 직접 실행했거나 Weston이 실행 중이지 않은 것입니다.

```
# Weston 실행 여부 확인
ps aux | grep weston

# weston 유저로 실행 (su -l 옵션 필수)
su -l weston -c "/usr/local/gtk_hello_world"
```

### 문제 4: 빌드된 파일이 보드에서 "Exec format error"

크로스 컴파일이 되지 않은 것입니다 (x86용으로 빌드됨). `file gtk_hello_world`로 아키텍처를 확인하세요.

```
file gtk_hello_world
# "ARM aarch64"가 나와야 함 → "x86-64"면 SDK 재source 후 재빌드
make clean && make
```

---

## 🎉 Hello World 앱 실행 성공!

PC에서 크로스 컴파일한 GTK 앱을 STM32MP215F-DK 보드에서 직접 실행했습니다.

```
이제 **소스 수정 → make → scp → 실행** 사이클로 실제 앱 개발을 시작할 수 있습니다.

다음 단계에서는 **Linux 커널을 직접 수정하고 재빌드**하는 방법을 배웁니다.
```

- [← 이전: SDK 설치](https://wiki.st.com/stm32mpu/wiki/Getting_started/STM32MP2_boards/STM32MP215x-DK/Develop_on_Arm_Cortex-A35/Install_the_SDK)
- [다음: 커널 수정/빌드 →](https://wiki.st.com/stm32mpu/wiki/Getting_started/STM32MP2_boards/STM32MP215x-DK/Develop_on_Arm_Cortex-A35/Modify,_rebuild_and_reload_the_Linux_kernel)