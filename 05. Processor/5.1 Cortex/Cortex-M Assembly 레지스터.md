Cortex-M 아키텍처는 간단하고 효율적인 설계를 위해 레지스터 집합이 최적화되어 있습니다. Cortex-M에서 사용하는 레지스터는 **R0~R15**, **프로세서 상태 및 제어 레지스터**로 나뉘며, 각 레지스터는 고유한 역할과 기능을 가지고 있습니다. 아래는 각 레지스터의 기능과 사용법을 설명한 내용입니다.

---

### **일반 목적 레지스터 (R0~R12)**

- **R0 ~ R3**
    
    - 일반적으로 함수 호출 시 인수 전달과 반환 값 저장에 사용됩니다.
    - 컴파일러가 임시 데이터를 저장할 때도 활용합니다.
    - 매우 빠르게 접근 가능.
- **R4 ~ R11**
    
    - 중첩 함수 호출 시 데이터를 저장하기 위해 사용됩니다.
    - 함수 호출 간 유지되어야 하는 데이터를 저장하는 데 사용됩니다.
    - **"Callee-saved" 레지스터**라고 하며, 호출된 함수에서 값을 변경하면 복원해야 합니다.

---

### **특수 목적 레지스터**

- **R12 (Intra-Procedure Call Scratch Register)**
    
    - 함수 호출 간 임시 데이터 저장에 사용됩니다.
    - "Caller-saved" 레지스터로, 호출하는 함수가 값을 보존할 필요는 없습니다.
- **R13 (스택 포인터, SP)**
    
    - 현재 스택의 위치를 가리킵니다.
    - Cortex-M은 두 가지 스택 포인터를 지원:
        - **MSP (Main Stack Pointer)**: 예외 처리와 인터럽트에서 사용.
        - **PSP (Process Stack Pointer)**: 일반 사용자 코드에서 사용.
    - 제어 레지스터의 `CONTROL` 비트로 SP 모드를 선택할 수 있습니다.
- **R14 (링크 레지스터, LR)**
    
    - 함수 호출 후 반환 주소를 저장합니다.
    - `BL` 또는 `BLX` 명령어를 실행할 때 자동으로 반환 주소가 저장됩니다.
    - 예외 처리 시에는 복귀 방법을 담은 특수 값(`EXC_RETURN`, 0xFFFFFFxx 형태)이 저장됩니다. 어느 스택(MSP/PSP)으로 돌아갈지, FPU 레지스터가 스택에 저장되었는지가 여기에 들어 있습니다.
    - 함수 종료 시 `BX LR` 명령어를 사용해 반환할 수 있습니다.
- **R15 (프로그램 카운터, PC)**
    
    - 현재 실행 중인 명령어의 주소를 가리킵니다.
    - 분기 명령어(`B`, `BL`) 또는 인터럽트에서 PC를 변경하여 실행 흐름을 제어합니다.
    - Cortex-M은 Thumb 명령어만 실행하므로 명령어 주소는 2바이트 단위로 정렬됩니다. `BX`, `BLX`나 벡터 테이블로 분기할 때 쓰는 주소 값은 Thumb 상태를 뜻하는 bit 0이 1이어야 합니다.

---

### **프로세서 상태 및 제어 레지스터**

#### **xPSR (Program Status Register)**

xPSR은 **Application PSR (APSR)**, **Interrupt PSR (IPSR)**, **Execution PSR (EPSR)**의 세 가지로 나뉩니다.

1. **APSR (Application PSR)**
    
    - 연산 결과 상태를 나타내는 플래그를 저장합니다.
    - 주요 플래그:
        - **N (Negative)**: 연산 결과가 음수.
        - **Z (Zero)**: 연산 결과가 0.
        - **C (Carry)**: 캐리 또는 차용 발생.
        - **V (Overflow)**: 오버플로 발생.
2. **IPSR (Interrupt PSR)**
    
    - 현재 실행 중인 예외(인터럽트)의 번호를 저장.
3. **EPSR (Execution PSR)**
    
    - 실행 제어와 관련된 정보를 저장.
    - Thumb 상태 비트(T-bit) 포함. Cortex-M은 Thumb 명령어만 실행하므로 항상 `T=1`.

---

#### **CONTROL 레지스터**

제어 레지스터는 시스템의 특성을 설정하며, 주요 비트는 다음과 같습니다:

|비트|이름|설명|
|---|---|---|
|0|nPRIV|0: 특권(privileged) Thread 모드, 1: 비특권(unprivileged) Thread 모드|
|1|SPSEL|0: MSP(Main Stack Pointer), 1: PSP(Process Stack)|
|2|FPCA|1: 부동소수점 컨텍스트 활성화|

---

#### **PRIMASK, BASEPRI, FAULTMASK**

- **PRIMASK**
    
    - 인터럽트를 비활성화할 때 사용.
    - `1`로 설정하면 우선순위를 설정할 수 있는 모든 예외가 비활성화된다. NMI와 HardFault는 막지 못한다.
- **BASEPRI**
    
    - 우선순위 **숫자가 BASEPRI 값 이상인**(즉 같거나 덜 급한) 인터럽트를 비활성화. 0을 쓰면 마스킹이 해제된다.
    - FreeRTOS가 임계 구역에서 사용하는 방식이다. `configMAX_SYSCALL_INTERRUPT_PRIORITY`보다 급한 인터럽트는 임계 구역 안에서도 계속 동작한다.
    - ARMv6-M(Cortex-M0/M0+)과 ARMv8-M Baseline(Cortex-M23)에는 BASEPRI와 FAULTMASK가 없다.
- **FAULTMASK**
    
    - HardFault를 포함한 모든 예외를 비활성화 (NMI 제외).
    - 심각한 오류 상태에서 사용.

---

#### **MSP (Main Stack Pointer)와 PSP (Process Stack Pointer)**

- **MSP**는 리셋 후 기본 스택 포인터로 사용되며, 예외 처리에 사용.
- **PSP**는 사용자 응용 프로그램 코드에서 사용하도록 선택 가능.

---

### **스택 한계 레지스터 (ARMv8-M, Cortex-M33 등)**

- **MSPLIM, PSPLIM**: 각 스택 포인터가 내려갈 수 있는 하한 주소. SP가 이 값보다 작아지면 UsageFault(STKOF)가 발생해 스택 오버플로를 하드웨어로 잡아낸다.
- TrustZone을 사용하면 SP, CONTROL, PRIMASK 등이 Secure/Non-secure 상태별로 따로 존재한다.

---

### **부동소수점 레지스터 (FPU가 있는 Cortex-M4/M7/M33 등에서 사용)**

- **S0 ~ S31**: 단정밀도 부동소수점 데이터 저장. 두 개씩 묶어 D0 ~ D15로도 접근한다.
- **FPSCR (Floating-Point Status and Control Register)**: 부동소수점 연산의 상태와 제어를 담당.

---

Cortex-M 레지스터는 단순하지만, 효율적인 시스템 설계와 디버깅을 가능하게 합니다.