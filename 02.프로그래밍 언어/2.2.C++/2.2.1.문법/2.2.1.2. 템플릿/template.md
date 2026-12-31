C++ 템플릿은 컴파일 타임에 코드의 유연성과 재사용성을 높이기 위해 사용되는 강력한 기능입니다. 템플릿은 함수와 클래스 정의에서 자료형을 일반화하여, 다양한 자료형에 대해 동일한 코드를 사용할 수 있게 합니다. C++ 템플릿은 주로 함수 템플릿과 클래스 템플릿으로 나뉩니다.

### 함수 템플릿

함수 템플릿은 일반적인 자료형에 대해 동일한 함수 로직을 작성할 수 있게 합니다. 예를 들어, 두 값을 비교하는 `max` 함수를 생각해봅시다:

```cpp
template <typename T>
T max(T a, T b) {
    return (a > b) ? a : b;
}
```

여기서 `typename T`는 템플릿 매개변수를 정의합니다. 이 함수 템플릿은 `int`, `double`, `char` 등 다양한 자료형에 대해 사용할 수 있습니다.

```cpp
int main() {
    std::cout << max(3, 7) << std::endl; // int
    std::cout << max(3.0, 7.0) << std::endl; // double
    std::cout << max('a', 'z') << std::endl; // char
    return 0;
}
```

### 클래스 템플릿

클래스 템플릿은 클래스 정의에서 자료형을 일반화할 수 있게 합니다. 예를 들어, 스택 자료구조를 템플릿으로 작성해봅시다:

```cpp
template <typename T>
class Stack {
private:
    std::vector<T> elements;
public:
    void push(const T& element) {
        elements.push_back(element);
    }
    void pop() {
        if (!elements.empty()) {
            elements.pop_back();
        }
    }
    T top() const {
        if (!elements.empty()) {
            return elements.back();
        }
        throw std::out_of_range("Stack<>::top(): empty stack");
    }
    bool empty() const {
        return elements.empty();
    }
};
```

이 클래스 템플릿은 `int`, `double` 등 다양한 자료형의 스택을 만들 수 있습니다.

```cpp
int main() {
    Stack<int> intStack;
    intStack.push(1);
    intStack.push(2);
    std::cout << intStack.top() << std::endl; // 2
    intStack.pop();
    std::cout << intStack.top() << std::endl; // 1

    Stack<double> doubleStack;
    doubleStack.push(1.1);
    doubleStack.push(2.2);
    std::cout << doubleStack.top() << std::endl; // 2.2
    doubleStack.pop();
    std::cout << doubleStack.top() << std::endl; // 1.1

    return 0;
}
```

### 템플릿 특수화

템플릿 특수화는 특정 자료형에 대해 템플릿의 특별한 버전을 제공하는 방법입니다. 예를 들어, `bool` 자료형에 대해 `max` 함수를 특수화해봅시다:

```cpp
template <>
bool max(bool a, bool b) {
    return a || b; // 논리 연산의 경우, 둘 중 하나라도 true이면 true를 반환
}
```

템플릿 특수화는 특정 자료형에 대해 최적화된 코드나 특별한 동작을 구현할 때 유용합니다.

### 부분 특수화

클래스 템플릿은 부분 특수화를 지원합니다. 이는 템플릿 매개변수의 일부만을 특수화하는 방법입니다. 예를 들어, 포인터 타입을 위한 스택을 부분 특수화해봅시다:

```cpp
template <typename T>
class Stack<T*> {
private:
    std::vector<T*> elements;
public:
    void push(T* element) {
        elements.push_back(element);
    }
    void pop() {
        if (!elements.empty()) {
            elements.pop_back();
        }
    }
    T* top() const {
        if (!elements.empty()) {
            return elements.back();
        }
        throw std::out_of_range("Stack<>::top(): empty stack");
    }
    bool empty() const {
        return elements.empty();
    }
};
```

### 템플릿의 장점

1. **코드 재사용성**: 동일한 코드를 다양한 자료형에 대해 사용할 수 있습니다.
2. **타입 안전성**: 템플릿을 사용하면 컴파일 타임에 타입 검사가 이루어져, 타입 안전성이 높아집니다.
3. **유연성**: 템플릿을 사용하면 다양한 자료형과 구조에 대해 유연하게 대처할 수 있습니다.

### 템플릿의 단점

1. **컴파일 시간 증가**: 템플릿을 사용하면 컴파일러가 많은 양의 코드를 생성하게 되어 컴파일 시간이 증가할 수 있습니다.
2. **디버깅의 어려움**: 템플릿 코드는 복잡하고 오류 메시지가 길어져 디버깅이 어려울 수 있습니다.
3. **코드 크기 증가**: 여러 자료형에 대해 인스턴스화되면서 코드 크기가 증가할 수 있습니다.

### 결론

C++ 템플릿은 강력한 기능을 제공하지만, 사용 시 주의가 필요합니다. 템플릿을 적절히 사용하면 코드의 재사용성과 유연성을 크게 향상시킬 수 있습니다.