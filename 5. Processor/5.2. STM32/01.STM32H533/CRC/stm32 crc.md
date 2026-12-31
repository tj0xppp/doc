# STM32 CRC

> 이 문서는 첨부된 Word 문서의 내용을 Markdown 형식으로 변환한 것입니다.

## CRC driver 초기화

- Modbus에서는 CRC-16을 사용하기 때문에 Parameter Settings > Basic Parameters > CRC Length 설정을 16-bit로 한다.

- Modbus에서는 LSB-First 방식 사용한다. 따라서 Parameter Settings > Advanced Parameters > Input Data Inversion Mode 설정을 Byte로해 입력데이터를 Byte단위로 반전되게 해야한다.

- Modbus에서 정의한 Polynomial 값은 0xA001로 Parameter Settings > Basic Parameters > CRC Generating Polynomial에는 LSB-First를 고려한 다항식을 입력해야 한다. 0xA001을 LSB-First 방식으로 해석하면 0x8005()

- CRC 결과는 MSB-First 방식으로 해석해야 하기 때문에 Parameter Settings > Advanced Parameters > Output Data Inversion Mode를 Enable시켜 LSB-First 방식으로 계산된 CRC 값을 MSB-First 방식으로 CRC DR 레지스터에 담도록 한다.

## CRC Register

### CRC_CR

CRC 하드웨어를 제어하는 레지스터로 입력, 출력 값의 Reverse 제어, Polynomial 값의 크기를 선택 할 수 있고 CRC 하드웨어를 Reset을 할 수 있다.(RM0481 19.4.3.)

### CRC_INIT

CRC 연산의 초기 값을 설정하는 레지스터(RM0481 19.4.4.)

### CRC_POL

CRC에서 사용할 Polynomial 값을 보관하는 레지스터로 일반적으로 초기화 과정에서 설정한다.(RM0481 19.4.5.)

### CRC_DR

CRC 연산에 사용되는 값과 CRC 결과를 보관하는 레지스터다.

### CRC_IDR

데이터 보관용으로 제공되는 32bit 저장공간으로 CRC 연산에 영향을 주지 않는다.

## CRC 하드웨어 동작

CRC_INIT에는 CRC computation에 입력되는 초기값을 Write한다. 일반적으로 0xffffffff

CRC_DR 레지스터를 Write(input) 하면 CRC computation으로 값이 입력된다. CRC_CR의 REV_IN[1:0] 설정에 따라 입력된 값이 반전되어 사용되거나 반전 없이 사용된다. CRC_DR은 CRC_CR의 설정에 영향을 받지 않는다.

CRC computation에서는 CRC_POL, CRC_DR으로 이진 다항식 나눗셈을 수행하고 결과를 CRC_DR에 저장(output)한다. 이때 CRC_CR의 REV_OUT 설정에 따라 CRC_DR 레지스터에 저장하는 값의 반전이 결정된다.

CRC_IDR 레지스터는 CRC 하드웨어 동작에 영향을 주지 않으며, 데이터를 임시 보관하는 용도로 사용될 수 있다.

## CRC 하드웨어의 상태 보존·복원 기반의 재진입 구현

### 기능 구현 배경

CRC 하드웨어는 시스템 전역에서 공용으로 사용되는 리소스로, 특정 계층에 종속되지 않도록 구현되어야 한다. 여러 계층 또는 Task 에서 CRC 하드웨어를 동시에 접근할 수 있는 환경에서는, 현재 CRC 연산이 수행 중일 때 더 높은 우선순위의 task에 의해 CRC 하드웨어가 선점될 수 있다. CRC 하드웨어가 선점되면 내부 누적 상태가 초기화 되거나 덮어써져, 기존 연산의 진행 상태가 손실된다. 따라서, CRC 하드웨어를 선점한 task는 사용 전에 현재 CRC 상태를 보존(Backup)하고, 사용이 끝난 뒤에는 원래의 CRC 상태를 복원(Recovery)하여, 중단된 CRC 연산이 정상적으로 이어질 수 있도록 해야 한다.

Task1에서 CRC 하드웨어 사용 중 Task2에서 CRC 하드웨어에 접근하는 상황이 발생하면 현재 CRC 하드웨어 상태를 보존(A)한 다음 CRC 하드웨어를 초기화 하고 사용해야한다. 사용이 끝난 뒤(B)에는 원래의 CRC 상태를 복원한다.

### 기능 구현

저장소: http://10.10.20.32/embedded/STM32/components.git의 crc > crc_hw.c/.h

### 구조체 및 외부 공개 함수 정의

```c
typedef struct {
    uint32_t cr;
    uint32_t init;
    uint32_t dr;
} crc_backup_t;    /*현재 CRC 상태를 보존하는 구조체*/


void crc_calculation(crc_info_t* crc)
{
	crc_backup_t backup;
	crc_backup(&backup);        /*CRC 현재 상태 보존(Backup)*/
	crc_init();             /*CRC 하드웨어 초기화*/
	crc->result = crc_calc(crc);    /*CRC 연산*/
	crc_recovery(&backup);        /*보존한 상태로 CRC 하드웨어 복원(Recovery)*/
}
```

### CRC 하드웨어의 현재 상태 보존(Backup)

```c
static void crc_backup(crc_backup_t* backup)
{
    protect_start(CRC_PROTECT_LEVEL)    {
        backup->cr = CRC->CR;
        backup->init = LL_CRC_GetInitialData(CRC);
        const uint32_t revout_was = (backup->cr & CRC_CR_REV_OUT);
        if (revout_was) {
            CRC->CR = (backup->cr & ~CRC_CR_REV_OUT);
        }
        backup->dr = CRC->DR;
        if (revout_was) {
            CRC->CR = backup->cr;
        }
    } protect_end;
}
```

Backup 절차를 보호하기 위해 protect_start() 적용

CRC_CR 및 CRC_INIT 레지스터 값을 보존한 후, REV_OUT 비트를 비활성화하여 반전이 적용되지 않은 내부 원본 값을 읽을 수 있도록 하고, CRC_DR값을 보존한다.

### CRC 하드웨어 초기화

```c
static void crc_init(void)
{
    protect_start(CRC_PROTECT_LEVEL)    {
        LL_CRC_SetInitialData(CRC, (uint32_t)0xffff);
        LL_CRC_ResetCRCCalculationUnit(CRC);
    } protect_end;

}
```

초기화 절차를 보호하기 위해 protect_start() 적용

CRC 하드웨어의 초기 값을 0xffff로 설정하고, 현재까지 누적된 값을 모두 삭제하고 초기값을 적용하도록 Reset 한다.

### CRC 하드웨어 사용(CRC 연산) 구현

```c
static uint16_t crc_calc(crc_info_t* crc)
{
    const uint8_t* p = (const uint8_t*)crc->buffer;
    uint16_t n = crc->length;

    while (n >= 2) {
        uint16_t aligned_data = (uint16_t)( (uint16_t)p[0]<<8 | ((uint16_t)p[1]) );
        LL_CRC_FeedData16(CRC, aligned_data);
        p += 2; n -= 2;
    }
    if (n == 1) {
        __IO uint8_t* pDR8 = (__IO uint8_t*)(void*)&CRC->DR;
        *pDR8 = *p;
    }
    return LL_CRC_ReadData16(CRC);
}
```

매개변수 crc->buffer를 Modbus 프로토콜에 맞게 정렬 후 CRC_DR에 Write한다.

crc->length 가 홀수인 경우 고려해 나머지 1 Byte 도 CRC 하도록 한다.

### CRC 하드웨어를 원래 상태로 복원(Recovery)

```c
static void crc_recovery(crc_backup_t* backup)
{
    protect_start(CRC_PROTECT_LEVEL) {
        CRC->CR = (backup->cr & ~(uint32_t)CRC_CR_RESET);
        LL_CRC_SetInitialData(CRC, backup->dr);
        LL_CRC_ResetCRCCalculationUnit(CRC);
        LL_CRC_SetInitialData(CRC, backup->init);
    } protect_end;
}
```

CRC 하드웨어의 동작 특성상, CRC_INIT 레지스터에 보존한 값을 다시 기록하고 RESET을 수행하면 CRC_DR 레지스터가 보존 시점의 내부 상태로 복원되어, 기존 CRC 연산을 그대로 이어갈 수 있다.

CRC_INIT 레지스터를 이용해 CRC_DR의 상태를 복원한 후, CRC_INIT 레지스터 자체도 보존 시점의 값으로 다시 되돌려 초기 상태를 완전히 복구한다.

### crc_calculation() 사용 예시

```c
uint8_t data[8] = {0x01, 0x02, 0x03, 0x04, 0x05, 0x06, 0x07, 0x08}
uint16_t result;

crc_info_t info = {
    .buffer = data,
    .length = 8
};
crc_calculation(&info);
result = info.result;
```

### crc_hw.h

```c
#ifndef __CRC_H__
#define __CRC_H__

#define CRC_PROTECT_LEVEL    3 /*CRC backup, initialize, recovery 보호레벨*/

typedef struct {
    uint8_t* buffer;    /*CRC에 사용할 데이터를 가리키는 포인터*/
    uint16_t length;    /*buffer가 가리키는 데이터의 길이*/
    uint32_t result;    /*CRC 결과를 저장*/
} crc_info_t;

void crc_calculation(crc_info_t* info);
#endif
```
