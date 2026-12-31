### 1. FreeRTOS와 thread 매칭 또는 유사한 기능 비교

|          **기능**          |                           **FreeRTOS**                           |                           **thread**                            |
| :----------------------: | :--------------------------------------------------------------: | :-------------------------------------------------------------: |
|  **[[#1. 태스크/스레드 생성]]**  |                `xTaskCreate`, `xTaskCreateStatic`                |                         `thread_create`                         |
|  **[[#2. 태스크/스레드 삭제]]**  |                          `vTaskDelete`                           |                                                                 |
| **[[#3. 태스크/스레드 우선순위]]** |             `vTaskPrioritySet`, `uxTaskPriorityGet`              |                 `thread_set_priority_and_yield`                 |
|  **[[#4. 뮤텍스(Mutex)]]**  |   `xSemaphoreCreateMutex`, `xSemaphoreTake`, `xSemaphoreGive`    | `thread_mutex_init`, `thread_mutex_lock`, `thread_mutex_unlock` |
|    **[[#5. 재귀 뮤텍스]]**    |                 `xSemaphoreCreateRecursiveMutex`                 |                                                                 |
|   **[[#6. 이진 세마포어]]**    |            `xSemaphoreCreateBinary`, `xSemaphoreTake`            |        `thread_semaphore_init`, `thread_semaphore_down`         |
|   **[[#7. 카운팅 세마포어]]**   |  `xSemaphoreCreateCounting`, `xSemaphoreTake`, `xSemaphoreGive`  |                                                                 |
|    **[[#8. 조건 변수]]**     |                                                                  |             `thread_cond_init`, `thread_cond_wait`              |
|   **[[#9. 큐(Queue)]]**   |          `xQueueCreate`, `xQueueSend`, `xQueueReceive`           |                                                                 |
|   **[[#10. 이벤트 그룹]]**    | `xEventGroupCreate`, `xEventGroupWaitBits`, `xEventGroupSetBits` |                                                                 |
|     **[[#11. 타이머]]**     |                  `xTimerCreate`, `xTimerStart`                   |                                                                 |
|   **[[#12. 태스크 대기]]**    |                 `vTaskDelay`, `vTaskDelayUntil`                  |                      `thread_sleep_usec`,                       |
|  **[[#13. 태스크 간 알림]]**   |                 `xTaskNotify`, `xTaskNotifyGive`                 |                                                                 |

---

### 2. 기능 설명

#### **1. 태스크/스레드 생성**

- **FreeRTOS**
    - `xTaskCreate`: 동적 메모리를 사용하여 태스크를 생성
    - `xTaskCreateStatic`: 정적 메모리를 사용하여 태스크를 생성, 메모리 관리를 수동으로 처리
- **thread:**
	- `thread_create`: 정적 메모리를 사용해 thread를 생성

#### **2. 태스크/스레드 삭제**
 실행 중인 태스크를 삭제하고, 시스템 리소스를 해제
 
- **FreeRTOS**: `vTaskDelete`
#### **3. 태스크/스레드 우선순위**

- **FreeRTOS**:
    - `vTaskPrioritySet`: 태스크의 우선순위를 설정
    - `uxTaskPriorityGet`: 현재 태스크의 우선순위를 조회
- **thread:**
	- `thread_set_priority_and_yield`: Thread의 우선순위를 설정하고, cpu 사용권한을 양보
#### **4. 뮤텍스(Mutex)**
 상호 배제를 위해 사용되는 뮤텍스를 생성 다른 태스크가 리소스를 점유하지 않는다면 뮤텍스를 잠금
 
- **FreeRTOS**: `xSemaphoreCreateMutex`, `xSemaphoreTake`, `xSemaphoreGive`
- **thread:** `thread_mutex_init`, `thread_mutex_lock`, `thread_mutex_unlock`

#### **5. 재귀 뮤텍스**
 동일한 태스크가 동일 뮤텍스를 여러 번 획득할 수 있도록 지원하는 재귀 뮤텍스를 생성
- **FreeRTOS**:`xSemaphoreCreateRecursiveMutex`

#### **6. 이진 세마포어**
 특정 자원의 접근을 제어, 한번에 하나의 태스크(thread)만 임계 구역에 접근 가능
 
- **FreeRTOS**:
    - `xSemaphoreCreateBinary`: 이진 세마포어를 생성
    - `xSemaphoreTake`: 세마포어를 획득(Take)하고, Give까지 대기 시간을 지정
- **thread:**
	- `thread_semaphore_init`: 세마포어 생성
	- `thread_semaphore_usec`: 세마포어를 획득하고 대기 시간을 지정

#### **7. 카운팅 세마포어**
특정 리소스를 관리하기 위해 허용된 리소스의 개수를 나타낸 카운터로 동작, 허용된 개수 범위에서 접근을 허용한다.

- **FreeRTOS:** 
	- `xSemaphoreCreateCounting`, `xSemaphoreTake`, `xSemaphoreGive`
#### **8. 조건 변수**
 특정 작업의 완료를 대기하고, 완료 신호를 전달

- **thread:**
	- `thread_cond_init`, `thread_cond_wait`, `thread_cond_signal`
#### **9. 큐(Queue)**
 태스크 간 상호 데이터 전달
 
- **FreeRTOS**:
    - `xQueueCreate`: 큐를 생성합니다.
    - `xQueueSend`, `xQueueReceive`: 큐에 데이터를 전송하거나 수신

#### **10. 이벤트 그룹**
 여러 태스크가 공유하는 이벤트를 관리하기 위한 동기화 메커니즘
 
- **FreeRTOS**: `xEventGroupCreate`, `xEventGroupWaitBits`, `xEventGroupSetBits`

#### **11. 타이머**

- **FreeRTOS**:
    - `xTimerCreate`: 소프트웨어 타이머를 생성합니다.
    - `xTimerStart`: 타이머를 시작합니다.

#### **12. 태스크 대기**
 지정된 시간동안 태스크(thread)를 대시 상태로 전환
 
- **FreeRTOS**: `vTaskDelay`, `vTaskDelayUntil`
- **thread:** `thread_sleep_usec`, `thread_sleep_msec`, `thread_sleep_sec`, `thread_sleep_tick`

#### **13. 태스크 간 알림**
 태스크 간 간단한 이벤트를 전달하는 고효율 동기화 메커니즘
 
- **FreeRTOS**: `xTaskNotify`, `xTaskNotifyGive`

#### **14. 스케줄러 제어**
 태스크를 일시중단하거나 재개한다.
 
- **FreeRTOS**: `vTaskSuspend`, `vTaskResume`
 
#### **15. 저전력 모드 (Tickless Idle)**
Tickless Idle 모드를 활성화하여 유휴 상태에서 전력 소비를 줄인다.

- **FreeRTOS**: `configUSE_TICKLESS_IDLE`



---

### 3. 비교 분석 결과

외부 인터페이스 기준으로 thread에서 지원하는 기능 거의 대부분을 FreeRTOS에서도 지원하기 때문에 기존 시스템과 동일하게 구현 가능할 것으로 예상됨. 
##### **scheduling**
###### FreeRTOS
- 우선순위 선점형, 라운드로빈, Tickless 등 다양한 스케쥴링 방식 지원
- *스케쥴링이 tick이 msec 단위로 동작하기 때문에 실시간성, 반응성 검토 필요*
- 이벤트(semaphore, Queue)에 의한 context switching은 즉시 실행
- **usec 단위의 Delay(Sleep) 불가능**
###### thread
- 우선순위 선점형
- `itask` 기반 스케쥴링으로 타 MCU 포팅 시 일부 수정 필요
- **usec 단위의 Delay(sleep) 가능**
##### **Task To Task, ISR To Task(Task to ISR) 데이터 송수신**

###### FreeRTOS
 - Queue, Stream Buffers 등 데이터 송수신 기능 지원
###### thread
 - 필요 시 구현 필요

---
