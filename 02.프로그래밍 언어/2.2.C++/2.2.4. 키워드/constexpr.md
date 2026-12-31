`constexpr`는 C++11에서 도입된 키워드로, 컴파일 타임에 상수 값을 계산할 수 있도록 하는 것입니다. 이는 코드의 성능을 최적화하고 프로그램의 안전성을 높이는 데 도움이 됩니다. `constexpr`는 함수, 변수, 멤버 함수 등에 적용될 수 있습니다.

### 주요 특징

1. **컴파일 타임 평가**: `constexpr`로 선언된 함수나 변수는 컴파일 타임에 평가됩니다. 이를 통해 런타임 오버헤드를 줄일 수 있습니다.
2. **제한 사항**: `constexpr` 함수는 단일 `return` 문을 가져야 하며, 함수 내부의 모든 문장은 컴파일 타임에 평가될 수 있어야 합니다.

### 예제

#### `constexpr` 변수

```cpp
constexpr int square(int x) {
    return x * x;
}

int main() {
    constexpr int value = 10;
    constexpr int result = square(value);

    // 상수 표현식이므로 컴파일 타임에 계산됩니다.
    static_assert(result == 100, "Calculation is incorrect");

    return 0;
}
```

#### `constexpr` 함수

```cpp
#include <iostream>

constexpr int factorial(int n) {
    return (n <= 1) ? 1 : (n * factorial(n - 1));
}

int main() {
    constexpr int result = factorial(5);
    std::cout << "Factorial of 5 is " << result << std::endl;

    return 0;
}
```

### `constexpr` 멤버 함수

클래스의 멤버 함수도 `constexpr`로 선언할 수 있습니다.

```cpp
#include <iostream>

class Point {
public:
    constexpr Point(double xVal = 0, double yVal = 0) : x(xVal), y(yVal) {}

    constexpr double getX() const { return x; }
    constexpr double getY() const { return y; }

private:
    double x, y;
};

int main() {
    constexpr Point p(3.0, 4.0);
    constexpr double x = p.getX();
    constexpr double y = p.getY();

    std::cout << "Point coordinates: (" << x << ", " << y << ")" << std::endl;

    return 0;
}
```

### `constexpr` vs `const`

- **`const`**: 변수의 값을 변경할 수 없게 합니다. 컴파일 타임에 상수인지 런타임에 상수인지 여부는 중요하지 않습니다.
- **`constexpr`**: 컴파일 타임에 상수 값을 계산할 수 있도록 보장합니다. `constexpr` 함수는 컴파일 타임에 평가될 수 있으므로 더 강력한 상수성을 제공합니다.

### 예제: `const`와 `constexpr` 비교

```cpp
#include <iostream>

const int runtimeValue = 10;  // 런타임에 결정되는 상수
constexpr int compileTimeValue = 20;  // 컴파일 타임에 결정되는 상수

int main() {
    const int a = runtimeValue;  // 가능: runtimeValue는 const로 선언됨
    // constexpr int b = runtimeValue;  // 오류: runtimeValue는 컴파일 타임 상수가 아님
    constexpr int c = compileTimeValue;  // 가능: compileTimeValue는 constexpr로 선언됨

    std::cout << "a: " << a << ", c: " << c << std::endl;
    return 0;
}
```

### 활용 예제

#### 컴파일 타임 계산을 통한 배열 크기 설정

```cpp
#include <array>
#include <iostream>

constexpr int fibonacci(int n) {
    return (n <= 1) ? n : (fibonacci(n - 1) + fibonacci(n - 2));
}

int main() {
    constexpr int fib = fibonacci(10);
    std::array<int, fib> fibArray;

    std::cout << "Size of fibArray: " << fibArray.size() << std::endl;
    return 0;
}
```

### 요약

- `constexpr`는 컴파일 타임에 상수 값을 계산할 수 있도록 하는 키워드입니다.
- `constexpr` 함수는 단일 `return` 문을 가져야 하며, 모든 문장은 컴파일 타임에 평가될 수 있어야 합니다.
- `constexpr`는 변수, 함수, 멤버 함수에 적용될 수 있습니다.
- `constexpr`를 사용하면 코드의 성능을 최적화하고 프로그램의 안전성을 높일 수 있습니다.