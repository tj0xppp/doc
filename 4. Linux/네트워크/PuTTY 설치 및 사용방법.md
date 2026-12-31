##### PuTTY 설치 
```bash
sudo apt install putty
```

##### 시리얼 포트 연결 방법
```bash
putty -serial <포트> -sercfg <baudrate>,<데이터비트>,<패리티비트>,<Stop 비트>,<흐름제어>
```

```bash
pytty -serial /dev/ttyACM0 -sercfg 115200,8,n,1,N
```

##### unable to load font "server:fixed" 오류 대응
PuTTY를 설치하면 기본적으로 server:fixed 폰트로 고정되어 있다. 

```bash
putty
```
명령으로 putty GUI 프로그램을 실행한다. 

- `Window` -> `Fonts` 메뉴로 이동
- `Font used for ordinaty text` 메뉴에 폰트 설정이 `server:fixed`로 되어있는 것을 확인할 수 있다.
- `Change...` 버튼을 눌러 원하는 폰트를 선택한 다음 입력된 내용을 복사해 어딘가 보관해 놓는다. 
- 설정이 변경되는 것을 방지하기 위해 putty 설정 파일을 열어서 `Default setting`을 변경해준다.
```bash
nano ~/.putty/sessions/Default%20Settings
```

```bash
FontName=client:Monospace 10
FontHeight=10
```
- putty GUI에서 선택한 폰트와 폰트 크기를 입력하고 `Ctrl + X` 버튼을 누르고 `Y` -> `Enter`를 눌러 저장한 다음 [[#시리얼 포트 연결 방법]]에 따라 연결하면 된다.

##### 저장된 sessions 연결하기
```bash
putty -load <session 이름>
```

```bash
putty -load stlink
```

