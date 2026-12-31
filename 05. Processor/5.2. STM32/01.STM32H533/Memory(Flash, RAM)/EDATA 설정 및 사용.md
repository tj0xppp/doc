#### 옵션바이트 설정
![[../../../../ZZ. 이미지/Pasted image 20250618115841.png]]
- FLASH_OPTKEYR 레지스터에 Key 값을 쓰면 unlock 상태가 됨
- 모든 Option Byte 설정을 마치고 `NVIC_SystemReset()` 함수로 reset을 해줘야 적용됨.
- option byte는 별도의 저장공간에 저장되기 때문에 반드시 reset이 필요함.
#### EDATA 섹터 설정
![[../../../../ZZ. 이미지/{8F5AF15E-CF03-40E1-B878-43E59B0FABAB}.png]]

- bank1에 EDATA영역을 지정하려면 `FLASH_EDATA1R_PRG`를 사용하고, bank2를 EDATA영역으로 지정하려면 `FLASH_EDATA2R_PRG`를 사용해야 한다. 
- EDATA를 사용할 때는 반드시 sector 0 번부터 순서대로 사용해야 한다. 
- EDATA sector 0은 Flash의 마지막 Sector다.(마지막 Sector가 31이라고 가정)
- 마지막 Sector를 사용하려면 `EDATA1_EN`을 `SET` 시키고, `EDATA1_STRT`에 0을 써준다.
- EDATA의 논리적 주소는 아래표와 같다.

| 섹터 번호    | 시작 주소         | 끝 주소          |
| -------- | ------------- | ------------- |
| Sector 7 | `0x0900_0000` | `0x0900_17FF` |
| Sector 6 | `0x0900_1800` | `0x0900_2FFF` |
| Sector 5 | `0x0900_3000` | `0x0900_47FF` |
| Sector 4 | `0x0900_4800` | `0x0900_5FFF` |
| Sector 3 | `0x0900_6000` | `0x0900_77FF` |
| Sector 2 | `0x0900_7800` | `0x0900_8FFF` |
| Sector 1 | `0x0900_9000` | `0x0900_A7FF` |
| Sector 0 | `0x0900_A800` | `0x0900_BFFF` |
