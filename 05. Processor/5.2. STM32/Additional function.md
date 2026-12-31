- 해당 Pin이 제공하는 특정 추가 기능이나 동작을 의미한다. GPIO핀이 Alternate Function 이외에 수행할 수 있는 부가적인 기능으로 주변-장치와 관련이 없거나 MCU 내부적으로 사용되는 경우가 많다.
- **일반적으로 특정 GPIO의 동작이나 전기적 특성 변경에 사용**
- Alternate Functions 처럼 주변 장치와 직접 연결되지는 않지만 핀의 전기적 동작 또는 설정을 제어할 때 유용


###### 주요 차이점

| 특성    | Alternate Functions           | Additional Functions                        |
|-------|-------------------------------|---------------------------------------------|
| 목적    | GPIO 핀을 주변 장치와 연결하기 위한 기능     | 핀의 부가적인 역할이나 전기적 특성을 제어하는 기능                |
| 설정 대상 | UART, SPI, I2C, TIM 등 주변 장치 핀 | HSE Clock, RTC 입력, 디버그 핀 등                  |
| 설정 방식 | GPIO Alternate Function 설정    | RCC, SYSCFG 또는 특정 Additional Function 관련 설정 |
| 사용 방식 | GPIOx_AFRL/H 레지스터를 통해 직접 설정   | 보통 MCU의 내부 설정과 관련된 레지스터를 수정                 |
| 주된 역할 | 주변 장치 연결                      | 특수 목적 또는 MCU 기능 제어                          |
