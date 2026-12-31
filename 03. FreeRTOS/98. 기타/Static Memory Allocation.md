FreeRTOS에서의 **정적 메모리 할당**(Static Memory Allocation)은 Task, 큐, 세마포어, 타이머 등과 같은 FreeRTOS 객체를 생성할 때 동적으로 메모리를 할당하는 대신, 컴파일 타임에 미리 메모리를 할당하는 방법입니다. 이는 여러 가지 이점이 있습니다.

##### 정적 메모리 할당의 특징
1. **메모리 안정성**:
   - 정적 메모리 할당은 컴파일 타임에 메모리를 할당하기 때문에 런타임에 메모리 할당 실패로 인한 문제가 발생하지 않습니다. 이는 특히 메모리 사용량이 예측 가능한 임베디드 시스템에서 매우 중요합니다.
2. **예측 가능성**:
   - 시스템의 메모리 사용량이 고정되므로, 메모리 관리에 대한 예측 가능성이 높아집니다. 이는 실시간 성능에 긍정적인 영향을 미칩니다.
3. **소프트웨어의 간결성**:
   - 동적 메모리 할당에 따른 복잡성이 줄어들고, 메모리 관리 코드가 필요 없으므로 코드의 간결성이 향상됩니다.
4. **메모리 파편화 방지**:
   - 동적 할당을 사용하지 않기 때문에 메모리 파편화 문제를 피할 수 있습니다. 모든 메모리 블록이 고정된 크기와 위치에 할당되므로, 메모리 조각화가 발생하지 않습니다.

`configSUPPORT_STATIC_ALLOCATION`옵션을 `set`해야 사용 가능하다.


###### 정적 할당 활성화 시 사용 가능한 함수
- xTaskCreateStatic
- xEventGroupCreateStatic
- xEventGroupGetStaticBuffer
- xQueueGenericCreateStatic
- xQueueGenericGetStaticBuffers
- xQueueCreateMutexStatic
	if configUSE_MUTEXES is 1
- xQueueCreateCountingSemaphoreStatic
	if configUSE_COUNTING_SEMAPHORES is 1
- xStreamBufferGenericCreateStatic
- xStreamBufferGetStaticBuffers
- xTimerCreateStatic
	if configUSE_TIMERS is 1
- xTimerGetStaticBuffer
	if configUSE_TIMERS is 1


##### Static internal Kernel memory
`configSUPPORT_STATIC_ALLOCATION` 옵션이 활성화되면 FreeRTOS의 Idle 작업과 Timer는 사용자 함수에서 제공하는 정적 메모리를 사용합니다. 이 경우, 사용자는 정적 메모리 영역을 생성하고 이를 각 작업 및 타이머에 할당해 주어야 한다.

- **`vApplicationGetIdleTaskMemory`**: 이 함수는 Idle 작업을 위해 사용할 정적 메모리 블록을 반환하는 사용자 정의 함수입니다. 사용자는 Idle 작업의 TCB(Task Control Block)와 스택을 저장할 정적 메모리 공간을 정의해야 한다.
    
- **`vApplicationGetTimerTaskMemory`**: 이 함수는 타이머 객체를 생성하기 위해 사용할 정적 메모리 블록을 반환하는 사용자 정의 함수입니다. 사용자는 타이머의 메모리 블록을 정적으로 할당하여 FreeRTOS의 타이머 기능을 사용할 수 있도록 해야 한다.

정적 메모리 할당을 통해 메모리의 예측 가능성을 높이고 런타임 중 동적 메모리 할당으로 인한 오류를 피할 수 있다.
###### vApplicationGetTimerTaskMemory
###### vApplicationGetIdleTaskMemory