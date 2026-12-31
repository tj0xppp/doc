###### 설치
```bash
sudo apt install minicom
```

```bash
minicom
```

###### 설정
```bash
minicom -s
```
![[../../ZZ. 이미지/Pasted image 20250820194557.png]]
방향키로 Serial port setup까지 이동 후 Enter

![[../../ZZ. 이미지/Pasted image 20250820194635.png]]

맨 앞에 알파벳이 해당 메뉴로 이동하는 방법이다. Serial Device에 연결할 디바이스(`ls -l /dev/ttyUSB* 또는 ls -l /dev/ttyACM*` 명령으로 연결된 장치 확인 가능)를 입력하고 Hardware Flow Control을 그림과 같이 No로 변경하고 Enter

`Save Setup as dfl`로 이동해서 Enter를 눌러서 빠져나간다음 아래 명령으로 시리얼 접속 

```
minicom -D /dev/tty8 -b 115200
```