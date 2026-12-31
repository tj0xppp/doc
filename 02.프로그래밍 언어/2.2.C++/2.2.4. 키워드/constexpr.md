`constexpr`는 C++11에서 도입된 키워드로, 컴파일 타임에 상수 값을 계산할 수 있도록 하는 것입니다. 이는 코드의 성능을 최적화하고 프로그램의 안전성을 높이는 데 도움이 됩니다. `constexpr`는 함수, 변수, 멤버 함수 등에 적용될 수 있습니다.

### 주요 특징

1. **컴파일 타임 평가**: `constexpr` 변수는 반드시 컴파일 타임에 값이 정해집니다. `constexpr` 함수는 컴파일 타임에 평가될 **수 있는** 함수로, 인자가 상수가 아니면 일반 함수처럼 런타임에 실행됩니다.
2. **제한 사항**: C++11에서는 `constexpr` 함수가 `return` 문 하나로만 이루어져야 했습니다. C++14부터는 지역 변수, `if`, 반복문을 쓸 수 있습니다. 어느 경우든 컴파일 타임에 평가하려면 함수 안의 모든 연산이 컴파일 타임에 계산 가능해야 합니다.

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

int readSensor();   // 실행해 봐야 값을 알 수 있는 함수

const int runtimeValue = readSensor();  // 런타임에 결정되는 상수 (const는 "변경 불가"만 보장)
constexpr int compileTimeValue = 20;  // 컴파일 타임에 결정되는 상수

int main() {
    const int a = runtimeValue;  // 가능: const는 런타임 값으로도 초기화할 수 있음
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
- `constexpr` 함수는 C++11에서는 `return` 문 하나만 가질 수 있었고, C++14부터 제한이 풀렸습니다.
- `const int x = 10;`처럼 상수로 초기화한 `const` 정수는 컴파일 타임 상수로도 쓸 수 있습니다. `const`가 런타임 상수가 되는 것은 런타임 값으로 초기화했을 때입니다.
- `constexpr`는 변수, 함수, 멤버 함수에 적용될 수 있습니다.
- `constexpr`를 사용하면 코드의 성능을 최적화하고 프로그램의 안전성을 높일 수 있습니다.