- `samba`설치
```bash
sudo apt-get install samba
```

- 사용자 계정 등록
```bash
sudo smbpasswd -a [사용자 계정 입력]
New SMB password: [사용자 비밀 번호 입력]
Retype new SMB password: [비밀번호 재입력]
Added user [사용자 계정]
```


- samba 환경설정
```bash
sudo vi /etc/samba/smb.conf
```

- .conf 파일에 아래 내용 입력
```
[share] # [] 대괄호는 섹션을 정의, 윈도우에서 접근할 때 폴더 이름이 세션안의 문자열로 보인다. 보이고 싶은 이름을 적으면 된다.
commnet = samba shared directory # 간단한 공유폴더 설명
path = /home/tjpark # 공유 디렉토리 경로
read only = no # 읽기전용 설정
writable = yes # 쓰기전용 설정 
guest ok = no # 다른 사용자들도 이용할 수 있도록 설정 
valid users = tjpark # 공유 디렉토리를 이용할 수 있는 사용자 계정
create mask = 0777 # 파일 허가권 
directory mask = 0777 # 디렉토리 허가권 
browsable = yes # 파일목록 공개여부
```

- smb.conf 수정사항 적용을 위한 samba 재시작
```bash
sudo /etc/init.d/smbd restart
```







---
###### smbpasswd 명령어
```bash

```bash
smbpasswd [option] [username]
```

- 옵션 
```bash
options:
  -L                   local mode (must be first option)
  -h                   print this usage message
  -s                   use stdin for password prompt
  -c smb.conf file     Use the given path to the smb.conf file
  -D LEVEL             debug level
  -r MACHINE           remote machine
  -U USER              remote username (e.g. SAM/user)
extra options when run by root or in local mode:
  -a                   add user
  -d                   disable user
  -e                   enable user
  -i                   interdomain trust account
  -m                   machine trust account
  -n                   set no password
  -W                   use stdin ldap admin password
  -w PASSWORD          ldap admin password
  -x                   delete user
  -R ORDER             name resolve order
```

