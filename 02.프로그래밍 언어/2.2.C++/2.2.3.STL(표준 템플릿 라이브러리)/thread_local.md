`thread_local`은 C++11부터 도입된 저장 지정자(storage specifier)로, 스레드 별로 고유한 인스턴스를 생성하도록 지정하는 키워드입니다. 이는 멀티스레드 환경에서 각 스레드가 독립적으로 데이터를 유지할 수 있게 합니다.

### 기본적인 사용법

`thread_local`은 변수 선언 앞에 사용되며, 다음과 같이 사용됩니다:

```cpp
thread_local int thread_unique_var;
```

위 예제에서 `thread_unique_var`는 각 스레드마다 별도의 인스턴스를 가지게 됩니다. 따라서 다른 스레드에서 이 변수에 접근하더라도 각각의 스레드마다 별도의 값이 유지됩니다.

### 주요 특성

1. **스레드 별 저장**: `thread_local`로 지정된 변수는 각 스레드마다 독립적인 인스턴스를 갖습니다. 이는 동일한 코드에서 여러 스레드가 동작할 때, 각 스레드가 자신의 값에 접근하고 변경할 수 있음을 의미합니다.

2. **초기화**: `thread_local` 변수는 스레드가 처음 접근할 때 초기화됩니다. 이는 정적 저장 기간(static duration) 변수와 달리, 처음 접근 시에 초기화가 이루어집니다.

3. **스레드 로컬 저장**: `thread_local` 변수는 스레드의 지역 저장 영역(thread-local storage)에 저장됩니다. 이는 전역 변수와 달리 모든 스레드에서 공유되지 않으며, 스레드 간에 격리된 데이터를 유지할 수 있습니다.

### 예시

다음은 `thread_local` 변수를 사용하여 각 스레드에서 고유한 번호를 출력하는 예시입니다:

```cpp
#include <iostream>
#include <thread>

thread_local int counter = 0; // 각 스레드별로 독립적인 변수 생성

void thread_function(int loops) {
    for (int i = 0; i < loops; ++i) {
        ++counter;   // 자기 스레드의 counter만 증가한다
    }
    std::cout << "Thread " << std::this_thread::get_id() << " counter: " << counter << std::endl;
}

int main() {
    std::thread t1(thread_function, 3);   // counter: 3 출력
    std::thread t2(thread_function, 5);   // counter: 5 출력

    t1.join();
    t2.join();

    return 0;
}
```

위 예시에서 `counter`는 `thread_local`로 선언되었기 때문에 두 스레드가 같은 이름의 변수를 증가시켜도 서로 영향을 주지 않고, 각각 3과 5를 출력합니다. `thread_local`이 없으면 두 스레드가 하나의 변수를 동시에 수정하는 경쟁 조건이 됩니다.

> FreeRTOS 같은 RTOS에서는 `thread_local` 변수가 Task마다 자동으로 분리되지 않을 수 있다. 툴체인과 포트가 Task별 TLS를 지원하도록 설정되어 있어야 하므로 사용 전에 확인이 필요하다. [[Thread Local Storage(TLS)]] 참고.

### 사용 사례

- **스레드 고유 데이터**: 각 스레드마다 고유한 상태나 설정 값을 유지할 때 사용됩니다.
- **싱글톤 패턴**: 멀티스레드 환경에서 스레드별로 각기 다른 인스턴스를 유지하고 싶을 때 `thread_local`을 사용할 수 있습니다.
- **성능 향상**: 전역 변수를 사용할 때 발생할 수 있는 경쟁 조건을 피하고 스레드 간 독립적인 데이터 접근을 보장할 수 있습니다.

`thread_local`은 멀티스레드 환경에서 데이터의 독립성과 안전성을 보장하는 중요한 도구로, C++11부터 제공되어서 현대적인 C++ 프로그래밍에서 매우 유용하게 사용됩니다.