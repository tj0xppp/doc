Thread Local Storage(TLS)가 FreeRTOS와 같은 RTOS 환경에서 하는 역할을 정리한다. TLS는 주로 멀티스레드 환경에서 재진입 불가능한(non-reentrant) 함수의 데이터 충돌을 방지하는 데 사용됩니다.

### 1. Thread Local Storage (TLS)의 개념
   - **Thread Local Storage**는 각 Task마다 개별적인 메모리 공간을 할당하여 **특정 데이터를 저장**할 수 있게 해줍니다. 이 데이터는 각 Task의 **Task Control Block(TCB)**에 저장되므로, 각 Task는 다른 Task와 독립적으로 데이터를 관리할 수 있습니다.
   
### 2. 왜 TLS가 필요한가?
   - 멀티스레드 환경에서 **재진입 불가능한(non-reentrant) 함수**는 여러 Task가 동시에 호출할 경우 안전하지 않을 수 있습니다.  
   - 예를 들어, `errno`와 같은 글로벌 변수가 있는 경우, 두 개 이상의 Task가 이 변수를 동시에 수정하려고 하면, 데이터 충돌이나 예상치 못한 결과가 발생할 수 있습니다.

### 3. 재진입 불가능한 함수와 재진입 가능 함수
   - **재진입 가능 함수(reentrant function)**는 여러 스레드에서 동시에 호출해도 안전한 함수입니다. 일반적으로 **내부적으로 상태를 유지하지 않거나, Task별로 독립적인 데이터를 사용**하도록 설계된 함수입니다.
   - 반면에, **재진입 불가능한 함수(non-reentrant function)**는 동시에 호출 시 상태 충돌이나 예기치 않은 부작용이 발생할 수 있는 함수입니다. 이런 함수들은 멀티스레드 환경에서 직접 사용할 경우 주의가 필요합니다.

### 4. TLS의 활용 예: `errno` 글로벌 변수
   - C 표준 라이브러리와 POSIX 시스템에서 사용되는 `errno` 글로벌 변수가 대표적인 TLS 사용 사례입니다. `errno`는 표준 라이브러리 함수(예: `strtof`, `strtol` 등)가 실행 결과에 따른 오류 정보를 저장하는데 사용됩니다.
   - 여러 Task가 같은 `errno` 변수를 사용할 경우 데이터 충돌이 발생할 수 있습니다. 그래서 **TLS에 Task별로 개별 `errno` 변수를 저장**하여 각 Task가 독립적으로 오류 정보를 관리할 수 있게 합니다.

### 5. TLS와 크리티컬 섹션 사용의 차이
   - **크리티컬 섹션**을 사용하면 각 Task가 글로벌 변수를 수정할 때 다른 Task의 접근을 막을 수 있지만, 과도하게 사용할 경우 RTOS의 성능 저하를 초래할 수 있습니다.
   - **TLS**를 사용하면 크리티컬 섹션 없이도 Task 간의 독립성을 유지할 수 있습니다.
### 6. FreeRTOS에서 TLS를 쓰는 방법
   - **Task별 포인터 배열**: `configNUM_THREAD_LOCAL_STORAGE_POINTERS`를 1 이상으로 설정하면 각 Task의 TCB에 그 개수만큼 `void*` 슬롯이 생긴다. `vTaskSetThreadLocalStoragePointer()`로 저장하고 `pvTaskGetThreadLocalStoragePointer()`로 읽는다.
   - **C 라이브러리의 Task별 데이터**: newlib의 `errno` 같은 라이브러리 내부 상태는 [[configUSE_NEWLIB_REENTRANT]] 옵션으로 Task마다 분리한다.
