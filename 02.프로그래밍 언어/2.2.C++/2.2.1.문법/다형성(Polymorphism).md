**다형성(Polymorphism)** 객체지향 프로그래밍에서 중요한 개념 하나로 *"다양한 형태를 가질 수 있는 능력"* 을 의미한다. 다형성을 통해 동일한 인터페스를 사용해 다양한 객체를 처리할 수 있고 이는 코드의 유연성과 재사용성을 크게 향상 시킨다.

### 다형성의 주요 유형

## 컴파일 타임의 다형성(Complie-time Polymorphism)
1. 오버로딩 (Overloading)
   - 같은 이름을 가진 함수가 서로 다른 매개변수를 가지는 경우다. 함수의 매개변수 목록(타입, 개수 등)에 따라 호출되는 함수가 결정된다. 
   - [[1. 함수 오버로딩(Function Overloading)]]
2. 템플릿(Templates)
   - 함수나 클래스를 작성할 때 데이터 타입에 의존하지 않도록 일반화 할 수 있다. C++에서 템플릿을 사용하면 다양한 데이터 타입에 대해 작동하는 하나의 함수 또는 클래스를 만들 수 있다.
   - [[템플릿(Templates)]]

## 런타임 다형성(Runtime Polymorphism)
1. 오버라이딩(Overriding, [[상속(Inheritance)]])
   - 파생 클래스(자식 클래스) 에서 기본 클래스(부모 클래스)의 메서드를 재정의하는 것이다. 기본 클래스의 포인터나 참조를 통해 파생 클래스의 메서드를 호출할 수 있다.
2. 가상함수(Virtual Functions, [[가상함수(virtual)]])
   - 기본 클래스에서 메서드는 가상 함수로 선언하고, 이를 파생 클래스에서 재정의함으로써 런타임에 객체의 실제 타입에 따라 적절한 메서드가 호출되도록 한다. 

## 다형성의 구현 예시
```cpp
class Animal {
public:
    virtual void sound() {
        cout << "Some generic animal sound" << endl;
    }
};

class Dog : public Animal {
public:
    void sound() override {
        cout << "Bark" << endl;
    }
};

class Cat : public Animal {
public:
    void sound() override {
        cout << "Meow" << endl;
    }
};

int main() {
    Animal* animal1 = new Dog();
    Animal* animal2 = new Cat();

    animal1->sound();  // Bark
    animal2->sound();  // Meow

    delete animal1;
    delete animal2;

    return 0;
}
```

- `Animal` 클래스의 `sound` 메서드는 가상함수다.
- `Dog`와 `Cat` 클래스는 `Animal` 클래스를 상속받고 `sound` 메서드를 각각 오버라이딩 한다.
- `animal1`과 `animal2`는 `Animal`타입이의 포인터지만 런타임에 실제로 가리키는 객체에 따라 `Dog` 또는 `Cat` 클래스의 `sound` 메서드가 호출된다. 


## 다형성의 장점
 - 유연성 : 코드를 작성할 때 다양한 객체를 동일한 방식으로 처리할 수 있다.
 - 재사용성 : 기본 클래스에서 정의된 인터페이스를 유지하면서 파생 클래스에서 원하는 대로 기능을 확장할 수 있다.
 - 유지보수성 : 새로 추가된 파생 클래스가 기존 코드에 최소한의 수정으로 통합될 수 있다.

## 결론
다형성은 객체지향 프로그래밍에서 코드의 유연성과 확장성을 높여주는 강력한 도구다. 컴파일 타임에 사형성은 함수 오버로딩과 템플릿을 통해 구현되며, 런타임 다형성은 주로 가상함수와 오버라이딩을 통해 구현된다. 이를 통해 동일한 인터페이스로 다양한 객체를 다룰 수 있고, 변화하는 요구사항에 쉽게 대응할 수 있는 코드를 작성할 수 있다.