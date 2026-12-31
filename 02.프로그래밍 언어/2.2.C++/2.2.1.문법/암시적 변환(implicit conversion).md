암시적 변환은 컴파일러가 자동으로 한 타입을 다른 타입으로 변환하여 사용하는 것을 의미한다. 이는 보통 타입 변환 연산자나 단일 인자 생성자 등을 사용하여 이뤄진다. 암시적 변환은 묵시적 변환과 같은 말이다.

암시적 변환(Implicit Conversion)은 C++에서 타입 변환이 자동으로 이루어지는 경우를 말합니다. 이는 컴파일러가 자동으로 한 타입을 다른 타입으로 변환하여 코드를 실행할 수 있게 하는 기능입니다. 예를 들어, 정수를 실수로 변환하거나, 사용자 정의 타입을 변환하는 경우 등이 있습니다.

### 암시적 변환 예제

#### 예제 1: 기본 타입 간의 암시적 변환
정수형(int)과 실수형(double) 간의 암시적 변환은 매우 일반적인 예입니다.

```cpp
#include <iostream>

void printDouble(double value) {
    std::cout << "Value: " << value << std::endl;
}

int main() {
    int intValue = 42;
    printDouble(intValue); // int -> double로 암시적 변환
    return 0;
}
```

위 코드에서 `printDouble` 함수는 `double` 타입의 인자를 받습니다. `intValue`는 `int` 타입이지만, `printDouble` 함수에 전달될 때 자동으로 `double` 타입으로 변환됩니다.

#### 예제 2: 사용자 정의 타입 간의 암시적 변환

사용자 정의 타입 간의 암시적 변환은 타입 변환 생성자(conversion constructor)를 이용하여 구현할 수 있습니다.

```cpp
#include <iostream>

class MyClass {
private:
    int value;
public:
    // int 타입을 MyClass 타입으로 변환하는 생성자
    MyClass(int v) : value(v) {
        std::cout << "MyClass(int) constructor called with value " << value << std::endl;
    }

    void printValue() const {
        std::cout << "Value: " << value << std::endl;
    }
};

void printMyClass(const MyClass& obj) {
    obj.printValue();
}

int main() {
    int intValue = 100;
    printMyClass(intValue); // int -> MyClass로 암시적 변환
    return 0;
}
```

이 코드에서 `MyClass`는 `int` 타입을 받아들이는 생성자를 정의하고 있습니다. `printMyClass` 함수는 `MyClass` 타입의 인자를 받습니다. `intValue`는 `int` 타입이지만, `printMyClass` 함수에 전달될 때 자동으로 `MyClass` 타입으로 변환됩니다. 이는 `MyClass`의 변환 생성자에 의해 이루어집니다.

### 암시적 변환을 막기 위해 `explicit`([[명시적 변환 (explicit conversion)]]) 키워드 사용

암시적 변환을 막고 싶을 때는 `explicit` 키워드를 사용하여 변환 생성자를 명시적으로 지정할 수 있습니다.

```cpp
#include <iostream>

class MyClass {
private:
    int value;
public:
    // explicit 키워드로 암시적 변환을 막음
    explicit MyClass(int v) : value(v) {
        std::cout << "MyClass(int) constructor called with value " << value << std::endl;
    }

    void printValue() const {
        std::cout << "Value: " << value << std::endl;
    }
};

void printMyClass(const MyClass& obj) {
    obj.printValue();
}

int main() {
    int intValue = 100;
    // printMyClass(intValue); // 오류: 명시적 변환 필요
    printMyClass(MyClass(intValue)); // 명시적 변환
    return 0;
}
```

위 코드에서 `MyClass`의 변환 생성자에 `explicit` 키워드를 추가했습니다. 이로 인해 암시적 변환이 허용되지 않으며, 명시적으로 `MyClass(intValue)` 형태로 변환을 해야 합니다.