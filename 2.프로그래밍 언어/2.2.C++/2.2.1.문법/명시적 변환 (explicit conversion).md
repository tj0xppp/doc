explicit 키워드는 주로 생성자([[생성자(Constructor)]]), 복사 생성자([[복사 생성자(Copy Constructor)]]) 앞에 사용되며, 해당 생성자(복사 생성자)가 자동으로 호출되는 형변환을 방지하기 위해 사용된다.

1. 암시적 변환([[암시적 변환(implicit conversion)]]) 방지
   - 일반적으로 매개변수를 한 개 받는 생성자(일반적으로 복사 생성자의 매개변수는 참조자 하나)는 암시적 변환을 허용하기 때문에 explicit 키워드를 사용해 암시적으로 변환하지 못하도록 막는다.

생성자에 적용한 예
```cpp
class MyClass {
public:
    // implicit conversion 허용
    MyClass(int value) : m_value(value) {}
    
    // explicit 키워드를 사용하여 implicit conversion 방지
    explicit MyClass(double value) : m_value(static_cast<int>(value)) {}

private:
    int m_value;
};

int main() {
    MyClass obj1 = 10;          // OK: int를 받는 생성자 호출 (implicit conversion)
    MyClass obj2 = MyClass(3.5); // OK: double을 받는 생성자 명시적 호출 (explicit conversion)
    // MyClass obj3 = 3.5;       // 컴파일 에러: explicit 생성자는 암시적 호출 불가능
    return 0;
}
```

복사생성자에 적용한 예제
```cpp
#include <iostream>

class MyClass {
public:
    // 기본 생성자
    MyClass(int value) : m_value(value) {}

    // explicit 복사 생성자
    explicit MyClass(const MyClass& other) : m_value(other.m_value) {}

    void printValue() const {
        std::cout << "Value: " << m_value << std::endl;
    }

private:
    int m_value;
};

int main() {
    MyClass obj1(10);             // OK: 기본 생성자 호출
    MyClass obj2 = obj1;          // 컴파일 에러: 복사 생성자 암시적 호출 불가능
    MyClass obj3(obj1);           // OK: 명시적 복사 생성자 호출
    return 0;
}
```