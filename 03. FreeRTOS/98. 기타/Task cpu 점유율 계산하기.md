FreeRTOSConfig.h에서 옵션 활성화
```c
/*
 * 런타임 통계 정보 생성 여부.
 * 태스크 실행 시간과 같은 성능 정보를 수집하고 디버깅 및 최적화에 활용할 수 있습니다. */

#define configGENERATE_RUN_TIME_STATS           1
```

```c
/*
 * 태스크 상태 추적 기능 사용 여부.
 * 태스크 상태(Ready, Blocked, Running 등)를 추적하여 디버깅하거나, 성능 분석 도구에서 활용할 수 있도록 합니다. */

#define configUSE_TRACE_FACILITY                1
```

```c
/*
 * 통계 데이터 포맷팅 함수 사용 여부.
 * 통계 데이터를 사람이 읽을 수 있는 형태로 변환할 때 사용됩니다. */

#define configUSE_STATS_FORMATTING_FUNCTIONS    1
```


DWT([[../../05. Processor/5.1 Cortex/Cortex-M DWT|Cortex-M DWT]]) 타이머 초기화
```C
#define portCONFIGURE_TIMER_FOR_RUN_TIME_STATS()  CoreDebug->DEMCR |= CoreDebug_DEMCR_TRCENA_Msk; \
                                                DWT->CYCCNT = 0; \
                                                DWT->CTRL |= DWT_CTRL_CYCCNTENA_Msk;
//#define portGET_RUN_TIME_COUNTER_VALUE()      DWT->CYCCNT
#define portGET_RUN_TIME_COUNTER_VALUE()        (DWT->CYCCNT / (configCPU_CLOCK_HZ / configTICK_RATE_HZ))
```


CPU Clock 250Mhz 기준으로 약 17.2초마다 DWT overflow가 발생하기 때문에 연산에 오류가 발생한다.