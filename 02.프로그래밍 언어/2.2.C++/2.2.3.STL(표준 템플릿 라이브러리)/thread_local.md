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

thread_local int thread_id = 0; // 각 스레드별로 독립적인 변수 생성

void thread_function() {
    // 스레드마다 thread_id 변수에 고유한 값을 설정
    thread_id = std::this_thread::get_id();
    
    std::cout << "Thread ID: " << thread_id << ", thread_local variable: " << thread_id << std::endl;
}

int main() {
    std::thread t1(thread_function);
    std::thread t2(thread_function);

    t1.join();
    t2.join();

    return 0;
}
```

위 예시에서 `thread_function` 함수는 각 스레드에서 실행될 때 `thread_id` 변수에 스레드의 ID를 저장합니다. `thread_id` 변수는 `thread_local`로 선언되었기 때문에 각 스레드에서 독립적인 값을 유지합니다.

### 사용 사례

- **스레드 고유 데이터**: 각 스레드마다 고유한 상태나 설정 값을 유지할 때 사용됩니다.
- **싱글톤 패턴**: 멀티스레드 환경에서 스레드별로 각기 다른 인스턴스를 유지하고 싶을 때 `thread_local`을 사용할 수 있습니다.
- **성능 향상**: 전역 변수를 사용할 때 발생할 수 있는 경쟁 조건을 피하고 스레드 간 독립적인 데이터 접근을 보장할 수 있습니다.

`thread_local`은 멀티스레드 환경에서 데이터의 독립성과 안전성을 보장하는 중요한 도구로, C++11부터 제공되어서 현대적인 C++ 프로그래밍에서 매우 유용하게 사용됩니다.