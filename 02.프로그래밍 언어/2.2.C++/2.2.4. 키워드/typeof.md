`typeof`는 C 언어에서 변수나 표현식의 타입을 컴파일 시간에 얻어 다른 변수의 선언에 사용하는 기능입니다. GNU 확장 문법으로 시작했고 C23 표준에 정식으로 포함되었습니다. C23 이전 표준으로 빌드할 때는 `__typeof__`로 쓰면 됩니다.

### 기본적인 사용법

`typeof`는 다음과 같은 형태로 사용됩니다:

```c
typeof(expression) variable_name;
```

여기서 `expression`은 타입을 추론하고자 하는 변수나 표현식을 의미하며, `variable_name`은 추론된 타입을 가진 새로운 변수의 이름입니다.

### 예시

다음은 `typeof`의 사용 예시입니다:

```c
#include <stdio.h>

#define MAX(x, y) ({ \
    typeof(x) _x = (x); \
    typeof(y) _y = (y); \
    _x > _y ? _x : _y; \
})

int main() {
    int a = 5, b = 10;
    typeof(a) max_value = MAX(a, b);

    printf("Max value: %d\n", max_value);  // 출력: Max value: 10

    return 0;
}
```

위 예제에서 `MAX` 매크로는 `typeof`를 사용하여 `x`와 `y`의 타입을 추론하고, 그 타입을 가진 `_x`와 `_y` 변수를 정의합니다. 이후 `_x`와 `_y`를 비교하여 더 큰 값을 반환합니다.

### `typeof`의 주의사항

1. **표준 여부**: C23부터 표준이고, 그 이전에는 GNU 확장 기능입니다. C23을 지원하지 않는 컴파일러에서는 이식성이 떨어질 수 있습니다.
   
2. **실행 시간이 아닌 컴파일 시간**: `typeof`는 컴파일 시간에 타입을 결정하므로, 실행 시간에 변수의 타입을 동적으로 변경하는 것이 아닙니다.

3. **사용 예시**: 주로 매크로나 복잡한 템플릿 매크로를 작성할 때 유용하게 사용됩니다. 위 예시에서 `MAX` 매크로는 `typeof`를 사용하여 `x`와 `y`의 타입을 추론하고, 두 변수 중 더 큰 값을 반환하는 함수를 생성합니다.

### 대체 가능성

C++에서는 `decltype` 키워드를 사용하여 비슷한 기능을 수행할 수 있습니다. `decltype`는 변수나 표현식의 타입을 추론하는 데 사용되며, C++11부터 지원됩니다. 예를 들어:

```cpp
#include <iostream>

#define MAX(x, y) \
    decltype(x + y) max_value = (x > y) ? x : y; \
    std::cout << "Max value: " << max_value << std::endl;

int main() {
    int a = 5, b = 10;
    MAX(a, b);  // 출력: Max value: 10

    return 0;
}
```

이 예제에서 `decltype(x + y)`는 `x`와 `y`의 덧셈 연산 결과의 타입을 추론하여 `max_value` 변수를 선언합니다.

### 요약

`typeof`는 GNU C 확장에서 시작해 C23 표준이 된 기능으로, 변수나 표현식의 타입을 추론하여 다른 변수의 선언에 사용할 수 있습니다. 이는 매크로나 복잡한 템플릿 코드에서 특히 유용하게 사용될 수 있습니다. 그러나 이식성이 낮을 수 있고, C++에서는 `decltype`을 대안으로 고려할 수 있습니다.