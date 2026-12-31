ARM Cortex-M 기반 마이크로컨트롤러에서 **0번부터 15번까지의 예외 번호**는 **시스템 예외(System Exceptions)** 로 예약되어 있다. 
STM32H533을 포함한 STM32 시리즈에서는 이 번호들이 다음과 같이 정의된다.

---

### **0번부터 15번까지의 예외 번호**

| **예외 번호** | **핸들러 이름**           | **설명**                         | **비고**                  |
| --------- | -------------------- | ------------------------------ | ----------------------- |
| **0**     | `Reset_Handler`      | Reset Exception (리셋 예외)        | 가장 높은 우선순위, 마스크 불가      |
| **1**     | `NMI_Handler`        | Non-Maskable Interrupt (NMI)   | 마스크 불가                  |
| **2**     | `HardFault_Handler`  | Hard Fault                     | 심각한 오류 (주로 CPU 예외 발생 시) |
| **3**     | `MemManage_Handler`  | Memory Management Fault        | 메모리 접근 오류 처리            |
| **4**     | `BusFault_Handler`   | Bus Fault                      | 버스 오류 (메모리, 주변장치 접근 오류) |
| **5**     | `UsageFault_Handler` | Usage Fault                    | 잘못된 명령 실행 등             |
| **6**     | -                    | Reserved                       | 예약됨                     |
| **7**     | -                    | Reserved                       | 예약됨                     |
| **8**     | -                    | Reserved                       | 예약됨                     |
| **9**     | -                    | Reserved                       | 예약됨                     |
| **10**    | -                    | Reserved                       | 예약됨                     |
| **11**    | `SVC_Handler`        | Supervisor Call (SVC)          | 소프트웨어 인터럽트 (OS 호출 등)    |
| **12**    | `DebugMon_Handler`   | Debug Monitor                  | 디버깅 관련                  |
| **13**    | -                    | Reserved                       | 예약됨                     |
| **14**    | `PendSV_Handler`     | Pendable Service Call (PendSV) | 컨텍스트 스위칭용 (RTOS에서 사용)   |
| **15**    | `SysTick_Handler`    | System Tick Timer              | 주기적인 시스템 타이머 인터럽트       |

---

### **예외 번호 요약**

- **0번 ~ 5번**: 주요 시스템 예외
    - Reset, NMI, HardFault, MemManage, BusFault, UsageFault 등이 포함됩니다.
    - 대부분의 MCU에서 반드시 정의되어야 하며, 마스크 불가(특히 0~2번).
- **6번 ~ 10번**: 예약됨
    - 미래의 확장을 위해 예약된 번호로, 현재 사용되지 않습니다.
- **11번 ~ 15번**: 운영 체제 및 디버깅 관련
    - SVC, Debug Monitor, PendSV, SysTick와 같은 예외 처리기가 포함됩니다.
    - 특히 RTOS(예: FreeRTOS)에서 자주 사용.

---
### **예외 처리 우선순위**
- NVIC는 예외 번호가 작을수록 **우선순위가 높습니다**.
- `Reset_Handler`(0번)는 가장 높은 우선순위를 가지며, 그 다음은 `NMI_Handler`(1번), `HardFault_Handler`(2번) 순입니다.

---
### **예외 번호의 메모리 매핑**

STM32 MCU에서 예외는 **벡터 테이블**로 매핑되며, 벡터 테이블의 주소는 `SCB->VTOR` 레지스터에 의해 결정됩니다. 기본적으로 플래시 메모리(`0x08000000`)의 시작 부분에 위치합니다.

---
### **예외 번호와 핸들러 간의 매핑 예시**

```assembly
/* STM32 Vector Table 예제 (startup_stm32h533xx.s) */
_estack          EQU 0x20080000     /* 초기 스택 포인터 */
Reset_Handler    EQU __Reset_Handler

DCD _estack                         /* 0번: 스택 포인터 */
DCD Reset_Handler                   /* 1번: Reset Handler */
DCD NMI_Handler                     /* 2번: NMI Handler */
DCD HardFault_Handler               /* 3번: HardFault Handler */
DCD MemManage_Handler               /* 4번: MemManage Handler */
DCD BusFault_Handler                /* 5번: BusFault Handler */
DCD UsageFault_Handler              /* 6번: UsageFault Handler */
DCD 0                               /* 7번: Reserved */
DCD 0                               /* 8번: Reserved */
DCD 0                               /* 9번: Reserved */
DCD 0                               /* 10번: Reserved */
DCD SVC_Handler                     /* 11번: SVC Handler */
DCD DebugMon_Handler                /* 12번: DebugMon Handler */
DCD 0                               /* 13번: Reserved */
DCD PendSV_Handler                  /* 14번: PendSV Handler */
DCD SysTick_Handler                 /* 15번: SysTick Handler */
```

---

### **결론**

- **0번 ~ 15번**은 Cortex-M 프로세서에서 예약된 시스템 예외 번호다.
- **Reset Handler (0번)** 은 가장 높은 우선순위를 가지며, MCU 리셋 시 실행된다.
- SVC, PendSV, SysTick 등은 RTOS나 디버깅 기능에서 자주 사용된다.