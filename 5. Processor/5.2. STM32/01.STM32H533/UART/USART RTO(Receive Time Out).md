데이터 수신이 시작되면 RTO가 동작한다. 데이터 수신이 시작되지 않으면 타이머도 동작하지 않는다.

USART 에서 자체적으로 데이터 수신에 대한 Timeout 처리를 하는 기능이다. USARTx_CR2 레지스터의 `bit23 RTOEN : Receiver timeout enable` 에서 설정 가능하다.

```cpp
LL_USART_EnableRxTimeout(USART2);
LL_USART_SetRxTimeout(USART2, 12);
```

`LL_USART_SetRxTimeout`의 두 번째 매개 변수에 전달된 12는 bit수를 의미한다. 12bit의 지속 시간 동안 새로운 시작 비트가 감지되지 않으면 RTOF flag가 설정되고 인터럽트가 활성화된 경우 인터럽트가 발생한다.

UART에서는 제공하지 않고 `USART`에서만 제공된다.

---
STM32H533의 **USART_RTOR (Receiver Timeout Register)**는 **UART Receive Timeout 기능**을 구성하는 데 사용됩니다. 이 레지스터는 수신 타임아웃 이벤트가 언제 발생할지를 결정하며, UART에서 데이터를 수신하는 동안 일정 시간 동안 추가 데이터가 들어오지 않으면 타임아웃을 트리거합니다.

---

## **USART_RTOR 레지스터 구조**

`USART_RTOR` 레지스터는 **Receive Timeout 기능**과 관련된 두 가지 주요 필드를 포함합니다.

| 비트 | 이름           | 설명                                                                                      |
|------|----------------|-------------------------------------------------------------------------------------------|
| 23:0 | **RTO\[23:0\]** | Receive Timeout 기간을 설정합니다.                                                        |
| 31:24| **BLEN\[7:0\]**| 블록 길이를 설정합니다. (블록 기반 프로토콜에서 사용하며, Receive Timeout과는 독립적입니다.) |

---

### 1. **RTO (Receive Timeout Duration)**

- **위치**: 비트 0~23
- **설명**: 마지막 데이터가 수신된 후 타임아웃이 발생하기까지의 기간(클럭 주기 기준)을 설정합니다.
- **값 계산**:
  - 타임아웃 기간 = `(RTO[23:0] + 1) * UART 클럭 주기`
  - UART 클럭 주기는 UART 입력 클럭(Fck_uart)의 분주 값에 따라 결정됩니다.

#### 예:
- UART 클럭 주파수(Fck_uart) = 16 MHz
- 원하는 타임아웃 = 1 ms
  - UART 클럭 주기 = 1 / 16 MHz = 62.5 ns
  - `RTO` 값 = (1 ms / 62.5 ns) - 1 = 15999
- 설정 코드:
  ```c
  USARTx->RTOR = 15999; // 1 ms 타임아웃
  ```

---

### 2. **BLEN (Block Length)**

- **위치**: 비트 24~31
- **설명**: 블록 기반 프로토콜(예: ISO7816 프로토콜)에서 블록 길이를 설정합니다.
  - 특정 블록 길이 수신 후 타임아웃을 유발하거나 전송을 종료합니다.
- 이 필드는 일반적인 Receive Timeout 기능과는 독립적이며, 특정 통신 프로토콜에서 주로 사용됩니다.

#### 설정 코드:
```c
USARTx->RTOR |= (0x20 << 24); // 블록 길이를 32로 설정
```

---

## **USART_RTOR 레지스터 설정 방법**

1. **Receive Timeout 값 설정**
   - 원하는 타임아웃 값을 `RTO` 필드에 설정합니다.

2. **Receive Timeout 활성화**
   - **USART_CR2.RTOEN** 비트를 설정하여 Receive Timeout 기능을 활성화합니다:
     ```c
     USARTx->CR2 |= USART_CR2_RTOEN;
     ```

3. **Receive Timeout 인터럽트 활성화 (선택 사항)**
   - **USART_CR1.RTOIE** 비트를 설정하여 타임아웃 발생 시 인터럽트를 트리거하도록 설정:
     ```c
     USARTx->CR1 |= USART_CR1_RTOIE;
     ```

---

## **USART_RTOR 레지스터 활용 예제**

### Receive Timeout 활성화 예제
```c
void UART_ReceiveTimeout_Init(UART_HandleTypeDef *huart) {
    // Receive Timeout 값 설정 (예: 1 ms 타임아웃)
    huart->Instance->RTOR = 15999;

    // Receive Timeout 활성화
    huart->Instance->CR2 |= USART_CR2_RTOEN;

    // Receive Timeout 인터럽트 활성화 (필요 시)
    huart->Instance->CR1 |= USART_CR1_RTOIE;
}
```

---

### Receive Timeout 인터럽트 핸들링
Receive Timeout 이벤트가 발생하면, **USART_ISR.RTOF** 플래그가 설정됩니다. 이 플래그는 이후 클리어해야 합니다.

```c
void USARTx_IRQHandler(void) {
    // Receive Timeout 발생 확인
    if (USARTx->ISR & USART_ISR_RTOF) {
        // 타임아웃 처리
        printf("Receive Timeout occurred!\n");

        // RTOF 플래그 클리어
        USARTx->ICR |= USART_ICR_RTOCF;
    }
}
```

---

## **USART_RTOR 레지스터 관련 주요 사항**

1. **UART 클럭 주파수 주의**:
   - 타임아웃 값은 UART 클럭 주기에 따라 결정되므로, 정확한 Fck_uart 값을 확인해야 합니다.

2. **FIFO와 함께 사용**:
   - FIFO 모드가 활성화된 경우, 타임아웃은 FIFO 상태를 기준으로 동작합니다.

3. **DMA와 함께 사용**:
   - DMA 모드에서 Receive Timeout 기능은 DMA 전송 완료를 감지하거나 수신 데이터 처리를 최적화하는 데 유용합니다.

---