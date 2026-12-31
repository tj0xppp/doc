###### 클라이언트 설치
```bash
sudo apt install tftp
```
- 일반적으로 TFTP 클라이언트 프로그램만 제공
- tftp 명령으로 tftp 서버에 파일을 업로드/다운로드 할 수 있다.
- 클라이언트용으로 사용

###### 서버 설치
```bash
sudo apt install tftp-hpa
```
- HPA(Henrik Persson Avellan) TFTP 서버와 클라이언트 구현체
- tftp-hpa에는 서버와 클라이언트가 포함되어 있다.

```bash
sudo apt install tftpd-hpa
```
- 서버 데몬/서비스

tftp 서버로 구성하기 위해서는 [[#서버 설치]]로 진행해야 한다.

###### 사용방법
- 상태확인
```bash
systemctl status tftpd-hpa
○ tftpd-hpa.service - LSB: HPA's tftp server
     Loaded: loaded (/etc/init.d/tftpd-hpa; generated)
     Active: inactive (dead) since Wed 2025-09-03 22:29:07 KST; 3s ago
       Docs: man:systemd-sysv-generator(8)
    Process: 1043 ExecStart=/etc/init.d/tftpd-hpa start (code=exited, status=0/SUCCESS)
    Process: 2310 ExecStop=/etc/init.d/tftpd-hpa stop (code=exited, status=0/SUCCESS)
        CPU: 38ms

 9월 03 21:54:43 ubuntu systemd[1]: Starting LSB: HPA's tftp server...
 9월 03 21:54:43 ubuntu tftpd-hpa[1043]:  * Starting HPA's tftpd in.tftpd
 9월 03 21:54:43 ubuntu tftpd-hpa[1043]:    ...done.
 9월 03 21:54:43 ubuntu systemd[1]: Started LSB: HPA's tftp server.
 9월 03 22:29:07 ubuntu systemd[1]: Stopping LSB: HPA's tftp server...
 9월 03 22:29:07 ubuntu tftpd-hpa[2310]:  * Stopping HPA's tftpd in.tftpd
 9월 03 22:29:07 ubuntu tftpd-hpa[2310]:    ...done.
 9월 03 22:29:07 ubuntu systemd[1]: tftpd-hpa.service: Deactivated successfully.
 9월 03 22:29:07 ubuntu systemd[1]: Stopped LSB: HPA's tftp server.
```

- 실행/종료
```bash
systemctl start tftpd-hpa
systelctl stop tftpd-hpa
```
