## DWT(Data Watchpoint and Trace)
- DWT는 ARM Cortex-M 프로세서에 내장된 디버깅 및 트레이싱 하드웨어 모듈
- DWT는 데이터 접근 감시(Watchpoint), 프로그램 실행 시간 측정, 성능 모니터링 등의 기능을 제공
- DWT는 Cortex-M3 이상에서 사용 가능

## 주요 기능
### watchpoint
- 특정 데이터 메모리 영역에 대한 읽기, 쓰기, 접근을 감지
- 설정된 주소에 접근하면 Debug Exception, BreakPoint를 발생
- 디버깅 중 데이터 접근 오류를 탐지하거나 특정 메모리 영역에 대한 접근을 감시할 때 유용

### PC 샘플링(Program Counter Sampling)
- PC 값을 주기적으로 sampling해 코드 실행 흐름을 추적
- 실행 중인 코드의 핫스팟을 분석할 수 있다.

### Cycle Counter
- CYCCNT(Cycle Count Register)를 통해 CPU 클럭 사이클 수를 측정
- 성능 최적화 시 함수 또는 코드 블록의 실행 시간을 측정하는데 사용

### 데이터 트레이스
- 특정 메모리 위치에 대한 Read/Write 데이터를 기록하거나 실시간 트레이스를 수행
- SWO를 통해 출력([[../5.2. STM32/SWO 사용방법|SWO 사용방법]])

### 이벤트 발생
- DWT 이벤트를 설정하면 특정 조건이 발생했을 때 ITM으로 이벤트를 전송할 수 있다.
