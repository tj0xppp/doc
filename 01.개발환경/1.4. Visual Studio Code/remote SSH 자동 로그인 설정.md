# SSH Key 만들고 리눅스 서버에 저장하기

- PowerShell을 실행하고 아래 명령어를 입력
- "your_email@example.com" 여기에 "tjpark@10.10.20.23" 과 같이 자신의 "user@서버ip" 입력
```bash
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
```

- Enter 입력해서 다음으로 진행
```bash
PS C:\Users\tjpar> ssh-keygen -t rsa -b 4096 -C "tjpark@10.10.20.23"
Generating public/private rsa key pair.
Enter file in which to save the key (C:\Users\tjpar/.ssh/id_rsa):
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
```

- ssh key 생성 완료
- id_rsa.pub 파일이 생성된다. C:\Users\<사용자>\.ssh 폴더에서 확인 가능
```bash
Your identification has been saved in C:\Users\tjpar/.ssh/id_rsa
Your public key has been saved in C:\Users\tjpar/.ssh/id_rsa.pub
The key fingerprint is:
SHA256:F+WKYD8hugfHD8fi/2vWQ53AQvx3KXvCKEPzWE/8pOs tjpark@10.10.20.23
The key's randomart image is:
+---[RSA 4096]----+
|         .  .    |
|          oo     |
|      + ...oo   .|
|     + = =.+++.o.|
|    o = S B.=+*o |
|     = = * o.*oo |
|    . o . oo  +  |
|     . .  o o.   |
|        .+o..E   |
+----[SHA256]-----+
```

- 아래 명령으로 생성된 값을 확인
```bash
cat ~/.ssh/id_rsa.pub
```

- 아래 이미지와 같이 생성된 값 확인 가능하다.
- 아래 값을 복사해 리눅스 서버에서 사용한다. [[../../04. Linux/네트워크/SSH 키 생성|SSH 키 생성]]
![[../../ZZ. 이미지/{2EF9D250-B82B-4877-9524-AF8CC4F91B08}.png]]

- 리눅스 서버에 접속하고 아래 명령으로 폴더 생성
```bash
mkdir -p ~/.ssh
```

- 텍스트 에디터로 파일을 생성하고 열어서 ssh key 값 넣어주고 저장 
```bash
nano ~/.ssh/authorized_keys
```

- 권한부여
```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

# VS code 용 SSH config 설정 및 연결
- Ctrl + Shift + P 단축키로 Command Palette 열기
- Remote-SSH: Open SSH Configuration File 입력
![[../../ZZ. 이미지/{D63FB1FA-52C8-43F6-A0CC-9FF791025569} 1.png]]
- C:\Users\<사용자>\.ssh\config 선택 후 Enter
- 아래 이미지와 같이 수정 
![[../../ZZ. 이미지/{DB4E0948-F249-420D-B826-F1DC997CE97B}.png]]

![[../../ZZ. 이미지/{9188E1ED-6361-4E08-8F72-AE6B19FDF1DD}.png]]


![[../../ZZ. 이미지/{B574E1BC-26E7-4A1C-A693-78F3C7C6E2E2}.png]]
