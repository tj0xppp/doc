### tty ?
**teletypewriter**의 약자로 초기 컴퓨터 시스템에서 사용되던 **전신 타자기 터미널**을 의미한다. 현대 시스템에서는 텍스트 기반의 입력과 출력을 처리하는 **가상 터미널**, **시리얼 통신 포트**를 지칭하는 용어로 사용된다. 

### 현대 시스템에서 tty의 의미
#### 터미널 디바이스 
- Linux(UNIX)에서 사용자 입출력을 처리하는 가상 장치
- 물리적인 키보드와 화면, 네트워크를 통해 연결되는 터미널을 나타낸다.

- 리눅스에서 연결된 모든 tty 장치를 표시(명령어 사용 예시)
```bash
ls /dev/tty*
/dev/tty    /dev/tty14  /dev/tty20  /dev/tty27  /dev/tty33  /dev/tty4   /dev/tty46  /dev/tty52  /dev/tty59  /dev/tty8       /dev/ttyS12  /dev/ttyS19  /dev/ttyS25  /dev/ttyS31
/dev/tty0   /dev/tty15  /dev/tty21  /dev/tty28  /dev/tty34  /dev/tty40  /dev/tty47  /dev/tty53  /dev/tty6   /dev/tty9       /dev/ttyS13  /dev/ttyS2   /dev/ttyS26  /dev/ttyS4
/dev/tty1   /dev/tty16  /dev/tty22  /dev/tty29  /dev/tty35  /dev/tty41  /dev/tty48  /dev/tty54  /dev/tty60  /dev/ttyprintk  /dev/ttyS14  /dev/ttyS20  /dev/ttyS27  /dev/ttyS5
/dev/tty10  /dev/tty17  /dev/tty23  /dev/tty3   /dev/tty36  /dev/tty42  /dev/tty49  /dev/tty55  /dev/tty61  /dev/ttyS0      /dev/ttyS15  /dev/ttyS21  /dev/ttyS28  /dev/ttyS6
/dev/tty11  /dev/tty18  /dev/tty24  /dev/tty30  /dev/tty37  /dev/tty43  /dev/tty5   /dev/tty56  /dev/tty62  /dev/ttyS1      /dev/ttyS16  /dev/ttyS22  /dev/ttyS29  /dev/ttyS7
/dev/tty12  /dev/tty19  /dev/tty25  /dev/tty31  /dev/tty38  /dev/tty44  /dev/tty50  /dev/tty57  /dev/tty63  /dev/ttyS10     /dev/ttyS17  /dev/ttyS23  /dev/ttyS3   /dev/ttyS8
/dev/tty13  /dev/tty2   /dev/tty26  /dev/tty32  /dev/tty39  /dev/tty45  /dev/tty51  /dev/tty58  /dev/tty7   /dev/ttyS11     /dev/ttyS18  /dev/ttyS24  /dev/ttyS30  /dev/ttyS9

```

- /dev/tty : 현재 사용중인 터미널
- /dev//tty0 : 첫 번째 물리적 콘솔
- /dev/ttyn : n 번째 물리적 콘솔


#### 시리얼 포트
- 연결된 시리얼 통신 장치
```bash
ls /dev/ttyS*
```
- 시리얼 장치 표시 
```bash
/dev/ttyS0   /dev/ttyS11  /dev/ttyS14  /dev/ttyS17  /dev/ttyS2   /dev/ttyS22  /dev/ttyS25  /dev/ttyS28  /dev/ttyS30  /dev/ttyS5  /dev/ttyS8
/dev/ttyS1   /dev/ttyS12  /dev/ttyS15  /dev/ttyS18  /dev/ttyS20  /dev/ttyS23  /dev/ttyS26  /dev/ttyS29  /dev/ttyS31  /dev/ttyS6  /dev/ttyS9
/dev/ttyS10  /dev/ttyS13  /dev/ttyS16  /dev/ttyS19  /dev/ttyS21  /dev/ttyS24  /dev/ttyS27  /dev/ttyS3   /dev/ttyS4   /dev/ttyS7
```

- USB to Serial 장치 
```bash
ls /dev/ttyUSB*
```

- USB CDC 장치(가상 COM 포트)
```bash
ls /dev/ttyACM*
```

#### tty 디바이스 파일 종류
| 디바이스 파일  | 설명                                        |
|:-------------- | ------------------------------------------- |
| /dev/tty       | 현재 사용 중인 터미널.                      |
| /dev/ttyS*     | 하드웨어 시리얼 포트(RS-232).               |
| /dev/ttyUSB*   | USB-to-Serial 장치.                         |
| /dev/ttyACM*   | USB CDC 장치 (가상 COM 포트).               |
| /dev/pts/*     | 네트워크 기반 가상 터미널 (SSH, Telnet 등). |
| /dev/tty[0-9]* | 가상 콘솔 (로컬 텍스트 모드).               |
