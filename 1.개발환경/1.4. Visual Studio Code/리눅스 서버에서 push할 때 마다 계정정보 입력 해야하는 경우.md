# 1. SSH Key 등록
- 리눅스에서 ssh키 생성하고 gitlab에 등록
```bash
ssh-keygen -t ed25519 -C "tj.park@rootech.com"
```

- 생성된 Key 확인
```bash
cat ~/.ssh/id_ed25519.pub
```
- 출력된 값을 복사해서 gitlab 서버에 등록해야 한다.

![[../../ZZ. 이미지/{65C55329-B021-410B-A72B-065C50829B71}.png]]
- SSH Keys 메뉴에서 Add new key 선택해 등록 메뉴로 이동 
![[../../ZZ. 이미지/{82E4B5D7-8C57-4723-B62D-1D7653B4768D}.png]]
- Key에 생성된 SSH키 값 입력하고 SSH주소로 clone 받으면 계정, 비밀번호 입력 없이 push가 가능하다.



# 2. 당장 push 때마다 ID/비번 안 치고 쓰고 싶다면 (우회 방법)

SSH 쪽이 서버 설정 문제로 막혀 있다고 가정하고,  
**지금 구조에서 바로 쓸 수 있는 가장 현실적인 방법**은 HTTPS + credential helper 입니다.

1. remote 를 다시 HTTPS 로 돌려놓고:
```bash
git remote set-url origin http://10.10.20.32/embedded/cpu_fw/a2500/mastercpu/application.git
```    
2. 이 repo에서만 자격 저장:
```bash
git config credential.helper store
```

3. 한 번 `git push origin module_update` 할 때 아이디/비밀번호(또는 토큰)를 입력하면  
    홈 디렉토리의 `~/.git-credentials` 파일에 암호화 없이 평문으로 저장되고,  
    **그 다음부터는 이 repo에서는 다시 안 물어봅니다.**
    

전역으로 쓰고 싶으면:
```bash
git config --global credential.helper store
```


> 보안상 조금 더 안전하게 가고 싶으면 `store` 대신  
> `cache --timeout=3600` 처럼 메모리 캐시 방식도 있습니다.