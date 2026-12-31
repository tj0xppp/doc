
- Cortex-M33 메뉴얼의 Systick 레지스터
![[../../ZZ. 이미지/{76DFEBA3-7C3C-4B9E-BD2A-0D9240D430BC}.png]]


- STM32에 정의된 드라이버 코드 
![[../../ZZ. 이미지/Pasted image 20250616093553.png]]
![[../../ZZ. 이미지/Pasted image 20250616093707.png]]

Systick 관련 레지스터를 SysTick으로 정의함.

| Cortex-M   | STM32          |
| ---------- | -------------- |
| SYST_CSR   | Systick->CTRL  |
| SYST_RVR   | Systick->LOAD  |
| SYST_CVR   | Systick->VAL   |
| SYST_CALIB | Systick->CALIB |

***==TrustZone에서 Systick 사용시 주의사항==***
Cortex-M33과 같이 TrustZone을 제공해 Secure/Non-Secure영역이 나눠진 경우 Systick의 주소는 다르게 정의된다. 

|         | Secure     | Non-Secure |
| ------- | ---------- | ---------- |
| Address | 0xE000E000 | 0xE002E000 |
TrustZone을 활성화해 Secure영역과 Non-Secure영역이 나눠진 경우 Non-Secure영역에서 Systick에 접근하려면 반드시 **0xE002E000**번지로 접근해야하고, TrustZone이 비활성화된 경우 **0xE000E000**을 통해 접근해야한다. 