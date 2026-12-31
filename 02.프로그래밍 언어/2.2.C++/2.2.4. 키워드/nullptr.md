`nullptr`는 C++11에서 도입된 키워드로, 포인터가 어떤 객체도 가리키지 않는다는 것을 명확하게 표현하기 위해 사용됩니다. `nullptr`는 이전의 `NULL` 매크로나 0 대신 사용되며, 타입 안정성을 제공합니다.
C에서는 C23부터 지원한다. 그 이전 C 표준에는 없는 키워드다.

### `nullptr`의 장점

1. **타입 안전성**: `nullptr`의 타입은 `std::nullptr_t`이며 모든 포인터 타입으로 변환되지만 정수로는 변환되지 않아, 정수 타입과 혼동되지 않습니다. 이는 함수 오버로딩이나 템플릿 인스턴스화 시에 유리합니다.
2. **명확성**: 코드의 의도를 명확하게 나타냅니다. `NULL`이나 0보다 `nullptr`를 사용하면 코드가 더 읽기 쉬워집니다.

### 예제

#### 기본 사용법

```cpp
#include <iostream>

void foo(int* p) {
    if (p == nullptr) {
        std::cout << "Pointer is null" << std::endl;
    } else {
        std::cout << "Pointer is not null" << std::endl;
    }
}

int main() {
    int* p1 = nullptr;
    foo(p1);  // 출력: Pointer is null

    int value = 5;
    int* p2 = &value;
    foo(p2);  // 출력: Pointer is not null

    return 0;
}
```

### 함수 오버로딩 예제

`nullptr`를 사용하면 함수 오버로딩에서 더 명확하게 동작합니다.

```cpp
#include <iostream>

void foo(int) {
    std::cout << "foo(int)" << std::endl;
}

void foo(int*) {
    std::cout << "foo(int*)" << std::endl;
}

int main() {
    foo(0);        // 출력: foo(int)
    foo(nullptr);  // 출력: foo(int*)

    return 0;
}
```

### `nullptr`와 `NULL` 비교

`NULL`은 전통적으로 C와 C++에서 사용되던 null 포인터 상수입니다. 그러나 `NULL`은 보통 0으로 정의되어 있어 정수 타입과 혼동될 수 있습니다.

```cpp
#include <iostream>

void bar(int) {
    std::cout << "bar(int)" << std::endl;
}

void bar(int*) {
    std::cout << "bar(int*)" << std::endl;
}

int main() {
    bar(0);   // 출력: bar(int)
    // bar(NULL);  // 컴파일러에 따라 다름: 일부는 오류, 일부는 bar(int) 호출
    bar(nullptr);  // 출력: bar(int*)

    return 0;
}
```

### 템플릿과의 사용

`nullptr`는 템플릿 인스턴스화에서도 유용합니다.

```cpp
#include <iostream>

template<typename T>
void f(T) {
    std::cout << "Template function called" << std::endl;
}

int main() {
    f(nullptr);  // T는 std::nullptr_t로 deduced

    return 0;
}
```

### 요약

- **`nullptr`**: C++11에서 도입된 null 포인터 상수로, 포인터가 어떤 객체도 가리키지 않음을 명확하게 표현합니다.
- **타입 안전성**: `nullptr`는 포인터로만 변환되므로, 정수 타입과 혼동되지 않습니다.
- **명확성**: 코드의 의도를 더 명확하게 나타냅니다.
- **함수 오버로딩 및 템플릿**: `nullptr`를 사용하면 함수 오버로딩과 템플릿 인스턴스화 시에 더 명확하고 안전하게 동작합니다.

`nullptr`는 `NULL`이나 0보다 더 나은 대안으로, 현대 C++ 코드에서 null 포인터를 표현할 때 권장됩니다.