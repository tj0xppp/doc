```C
#define ITM_PORT      0

void itm_init(void) {
    // Debug Exception and Monitor Control Register 설정
    CoreDebug->DEMCR |= CoreDebug_DEMCR_TRCENA_Msk;

    ITM->LAR  = 0xC5ACCE55;

    ITM->TCR  = ITM_TCR_ITMENA_Msk      // ITM enable
              | ITM_TCR_SYNCENA_Msk     // Synchronization packets enable
              | ITM_TCR_TSENA_Msk       // Timestamp enable
              | ITM_TCR_SWOENA_Msk;     // SWO output enable

    ITM->TER  = 1;
}

int _write(int file, char *ptr, int len)
{
    if ( ((CoreDebug->DHCSR & CoreDebug_DHCSR_C_DEBUGEN_Msk) == 0) ||
         ((ITM->TCR & ITM_TCR_ITMENA_Msk) == 0) ||
         ((ITM->TER & (1UL << ITM_PORT)) == 0) )
    {
        return len; // 디버거 없거나 ITM 꺼져 있으면 그냥 버림
    }

    for (int i = 0; i < len; i++)   {
        while (ITM->PORT[ITM_PORT].u32 == 0);
        ITM->PORT[ITM_PORT].u8 = (uint8_t)ptr[i];
    }
    return len;
}
```

- 코드 추가 하고 `itm_init()` 함수를 `main`에서 호출 

![[../../ZZ. 이미지/{3FA6A01A-38FE-44DD-B840-FDD1D0A2EC1F}.png]]
- 디버거 옵션에서 SWV Enable 체크박스를 활성화 시키고 Core clock 값을 입력
- **디버거 연결 후 Run 하지말고 아래 설정 적용 후 Run 해야함**

![[../../ZZ. 이미지/{4A3C57B7-8A53-4242-A020-3A25E134ED3F}.png]]
- 메뉴 -> `Window` -> `Show View` -> `SWV ITM Data Console`
- `Start Trace` (빨간 점) 옆에 공구모양(트레이스 설정) 아이콘 클릭
![[../../ZZ. 이미지/{5E27EEDE-49E6-436F-B271-0DEBF6575E87}.png]]
- ITM 활성 포트를 0으로 설정, 타임스템프 활성화
- `Start Trace` (빨간점 아이콘) 클릭 후 디버깅 시작 

##### STM32CubeProgrammer에서 SWV 사용하기
![[../../ZZ. 이미지/{C10376FB-7BF4-4A7E-B07A-A889365E9F1F}.png]]
- 좌측 `ST-Link configuration` 메뉴에서 `Mode`를 `Hot plug`로 설정하고 상단에 `Connect`눌러서 연결
- 좌측 `SWV` 아이콘 클릭

![[../../ZZ. 이미지/{8B924128-186C-4113-B0FE-AC718E788F3D}.png]]
- `System clock (MHz)` 입력하고 `Stimulus port` 를 0번으로 설정한다음 `Start`버튼을 누르면 Reset 후 펌웨어가 동작하면서 log가 출력되는걸 확인할 수 있다.