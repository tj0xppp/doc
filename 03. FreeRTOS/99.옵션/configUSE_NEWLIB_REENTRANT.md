`configUSE_NEWLIB_REENTRANT` 옵션은 FreeRTOS에서 [[../../02.프로그래밍 언어/2.1.C/Newlib|Newlib]] 라이브러리를 사용할 때 각 태스크(Task)별로 독립적인 `reent` 구조체를 사용하도록 설정하는 옵션입니다. 이 설정이 필요한 이유는 C 라이브러리 함수가 다중 스레드 환경에서 안전하게 동작하도록 하기 위해서입니다. `configUSE_NEWLIB_REENTRANT`를 활성화하면 각 태스크가 고유한 C 라이브러리 재진입 데이터(`reent` 구조체)를 가지게 되어, 같은 라이브러리 함수가 여러 태스크에서 호출되어도 서로의 데이터에 영향을 주지 않습니다.

### Newlib의 재진입성 문제

Newlib은 기본적으로 단일 스레드에서 동작하도록 설계된 C 라이브러리입니다. 예를 들어, `printf`, `malloc` 같은 함수들은 내부적으로 상태를 유지하며 동작합니다. 이 상태는 `reent` 구조체에 저장됩니다. 기본 설정에서 Newlib은 전역적으로 하나의 `reent` 구조체를 사용하기 때문에, 여러 개의 태스크가 동시에 같은 라이브러리 함수를 호출할 경우 데이터 충돌이나 오류가 발생할 수 있습니다.

### `configUSE_NEWLIB_REENTRANT` 옵션의 역할

- **개별 `reent` 구조체 할당**: 이 옵션을 활성화하면, FreeRTOS는 각 태스크마다 별도의 `reent` 구조체를 할당합니다. 이렇게 하면 각 태스크가 자신만의 독립적인 C 라이브러리 상태를 가지므로, 다른 태스크와 충돌 없이 안전하게 C 라이브러리 함수를 호출할 수 있습니다.
- **재진입 가능성 보장**: 각 태스크가 독립적인 `reent` 구조체를 사용하게 되어, 라이브러리 함수들이 재진입 가능하도록 보장됩니다. 예를 들어, 두 태스크가 동시에 `printf`를 호출하더라도 서로 영향을 미치지 않게 됩니다.

### 예제와 내부 동작

```c
#include <stdio.h>
#include <FreeRTOS.h>
#include <task.h>

void TaskFunction(void *pvParameters) {
    while (1) {
        printf("Task %s is running\n", (char *)pvParameters);
        vTaskDelay(pdMS_TO_TICKS(1000));
    }
}

int main(void) {
    xTaskCreate(TaskFunction, "Task 1", configMINIMAL_STACK_SIZE, "1", 1, NULL);
    xTaskCreate(TaskFunction, "Task 2", configMINIMAL_STACK_SIZE, "2", 1, NULL);
    vTaskStartScheduler();
    for(;;);
}
```

위 코드에서 `Task 1`과 `Task 2`가 동시에 `printf`를 호출하면, `configUSE_NEWLIB_REENTRANT`가 활성화되지 않은 경우 출력이 섞이거나 예기치 않은 동작이 발생할 수 있습니다. 그러나 `configUSE_NEWLIB_REENTRANT`가 활성화되어 있다면 각 태스크는 독립된 `reent` 구조체를 사용하므로 라이브러리 내부 상태가 서로 덮어써지지 않습니다.

주의할 점:

- 이 옵션은 `errno`, `strtok`의 내부 위치, stdio 버퍼처럼 `reent` 구조체에 들어 있는 상태만 분리합니다. `malloc`/`free`의 힙 보호는 별개이며, newlib이 호출하는 `__malloc_lock()`/`__malloc_unlock()`을 구현해 주어야 여러 Task에서 안전합니다. 실수(`%f`) 출력처럼 `printf`가 내부에서 `malloc`을 쓰는 경우도 여기에 해당합니다.
- 두 Task의 출력이 같은 UART로 나간다면 문자열이 중간에 섞이는 것은 이 옵션으로 막을 수 없습니다. 출력 자체를 Mutex로 보호하거나 출력 전담 Task([[5. Gatekeeper Task]])를 두어야 합니다.
- `printf`를 쓰는 Task에는 `configMINIMAL_STACK_SIZE`가 부족한 경우가 많으므로 스택을 넉넉히 잡습니다.

### 성능 고려 사항

`configUSE_NEWLIB_REENTRANT` 설정은 태스크마다 개별 `reent` 구조체를 TCB 안에 가지므로 메모리 오버헤드가 발생합니다. 구조체 크기는 newlib 빌드 설정(일반 newlib인지 newlib-nano인지)에 따라 크게 다릅니다. 이 옵션이 필요하지 않은 경우에는 비활성화하여 메모리 사용량을 줄일 수 있습니다. 다만, 재진입성을 요구하는 경우 필수적인 설정입니다.