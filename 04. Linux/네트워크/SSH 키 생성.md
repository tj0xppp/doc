```bash
ssh-keygen -t -rsa -b 4096 "your email"
```
- `your email`에 계정 정보 입력
- github에서 사용할 SSH키를 생성할 경우 git 계정 email 입력

```bash
Generating public/private rsa key pair.
Enter file in which to save the key (/home/tjpark/.ssh/id_rsa): 
```
- ssh키 저장 경로를 묻는 메시지
- 기본 값은 `/home/tjpark/.ssh/id_rsa`
-  `Enter`입력해 설정 종료

```bash
Enter passphrase (empty for no passphrase): 
Enter same passphrase again: 
```
- ssh키에 암호 생성여부를 묻는 메시지
- 설정하지 않는것을 권장한다. 
-  `Enter`입력해 설정 종료

```bash
Your identification has been saved in /home/tjpark/.ssh/id_rsa
Your public key has been saved in /home/tjpark/.ssh/id_rsa.pub
The key fingerprint is:
SHA256:C4cjtCoIc9Q7A+pdwknDLgN6qeomXSnRQ2Yl6FEmFKw taejun310@gmail.com
The key's randomart image is:
+---[RSA 4096]----+
| o+++..          |
|  =++.           |
|.ooXo            |
|Eo*+=o .         |
|=o+**++ S        |
|+==.=+ + .       |
|+o.+    .        |
|oo.              |
|=.               |
+----[SHA256]-----+
```
- ssh 키 생성 완료

***

- SSH 키 확인하기
```bash
cat ~/.ssh/id_rsa.pub
```

