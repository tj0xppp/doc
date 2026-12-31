`소멸자(Destructor)`는 C++ 클래스의 객체가 생명 주기를 마치고 메모리에서 해제될 때 호출되는 특별한 멤버함수다. 소멸자의 주 역할은 객체가 소멸되지 전에 필요한 정리작업(예를들면 동적할당된 메모리 해제, 파일닫기, 리소스 해제 등)을 수행하는 것이다.

## 기본 특징
1. **이름과 문법**
   - 소멸자의 이름은 [[생성자(Constructor)]]와 마찬가지로 클래스의 이름과 같으며, 앞에 틸드(~) 기호를 붙인다.
   - 소멸자는 리턴타입도 없고 매개변수를 가질 수 없다.
```cpp
class MyClass {
public :
	~MyClass() {
		// 정리작업
		// 메모리 해제
		// 객체소멸 
		// delete 등 
	}
};
```
2. **자동 호출**
   - 객체가 스코프를 벗어나가나 `delete` 키워드로 삭제될때 소멸자가 자동으로 호출된다.
```cpp
int main()
{
	MyClass obj; //생성자가 호출되면서 객체가 생성된 
	// .... 
} // 스코프 종료시 obj 의 소멸자가 호출되면서 객체 소멸
```
3. **기본 소멸자**
   - 사용자가 소멸자를 정의하지 않으면 컴파일러가 기본 소멸자를 자동으로 생성한다. 이 기본 소멸자는 객체의 멤버에 대해 아무 작업도 하지 않으며, 단순히 객체를 소멸시키기만 한다. 
   - 기본 소멸자는 일반적으로 [[비트 단위 복사(bitswise copy)]]로 객체의 멤버들을 정리한다.


## 다양한 소멸자
소멸자는 단순한 메모리 해체 이상의 다양한 역할을 한다.

1. **복사 소멸자와 이동 소멸자**
   - 소멸자는 항상 비정적(non-static)이고 매개변수를 받을 수 없으므로 `복사 소멸자`, `이동소멸자`는 존재하지 않는다. 대신 [[이동생성자(Move constructor)]]와 [[이동 할당 연산자]]와 같은 개념이 있다. 이동 생성자는 [[임시 객체(Temporary Object)X]](또는 `std::move`를 통해 명시적으로 이동된 객체)로 부터 자원을 이동하여 소멸자가 불필요한 중복 정리를 하지 않도록 한다. 

2. **소멸자의 가상성(Virtual Destructor)**
   - 클래스가 상속받을 목적으로 설계되었을 때, 특히 다형성을 이용할 경우에는 소멸자를 `virtual`([[가상함수(virtual)]])로 선언해야 한다. 
   - 가상 소멸자가 필요한 이유는 Base 클래스 포인터를 통해 Derived 클래스 객체를 삭제할 때, Derived 클래스의 소멸자가 먼저 호출되지 않으면 자원 누수가 발생할 수 있기 때문이다. [[상속(Inheritance)]] 
```cpp
class Base {
public :
	virtual ~Base() {
		// Base 클래스를 정리하는 소멸자 
	}
};

class Derived : public Base { // Base를 상속 받은 Class
public :
	~Derived() {
		// Derived 클래스의 정리 작업
	}
};

Base* ptr = new Derived(); // Base 클래스의 포인터로 Derived 클래스 객체 할당 
delete ptr; // 가상 소멸자가 없으면, Base 소멸자만 호출 됨.
```

3. **예외와 소멸자**
   - 소멸자가 호출될 때 예외가 발생하면, 프로그램은 예외를 처리하는 동안 다른 예외가 발생하는 상황(이중 예외)을 마주할 수 있다. 이로 인해 `std::terminate()`가 호출되어 프로그램이 비정상 종료된다. 따라서 소멸자는 예외를 던지지 않는것이 좋다. 만약 예외가 발생 할 수 있는 코드를 포함해야 한다면, 예외를 잡아 처리하거나 무시하는것이 일반적인 관행이다. 
```cpp
class MyClass {
public :
	~MyClass() noexcept { // 예외가 발생하지 않음을 보장 
		try {
			// 예외가 발생 할 수 있는 코드 
		} catch (...) {
			// 예외 처리
		}
	}
};
```
4. **[[RAII(Resource Acquisition Is Initialization)]]**
   - C++의 중요한 메모리 관리 기법으로, 리소스(메모리, 파일 핸들, 소켓 등)를 객체의 생성과 동시에 획득하고, 객체가 소멸될 때 자동으로 리소스를 해제하는 것을 의미한다.
   - 소멸자는 RAII의 핵심으로, 객체의 생명 주기 동안 할당된 자원을 안전하게 해제하는 역할을 한다. 
```cpp
class File {
public :
	File(const std::string& filename){
		file = fopen(filename.c_str(), "r");
	}
	
	~File() {
		if (file) { //파일이 열려 있으면
			fclose(flie); //해당 파일 종료
		}
	}
private :
	FILE* file;
};

void func() 
{
	File myFile("example.txt");
	// 파일 관련 작업
} // 스코프 종료 시 파일 자동 닫힘
```
5. **소멸자의 호출 순서**
   - 소멸자는 객체의 생성 순서와 반대로 호출된다. 즉, 가장 마지막에 생성된 객체가 가장 먼저 소멸된다. 이는 특히 상속 구조에서 매우 중요하다.
   - Derived 클래스의 소멸자가 먼저 호출되고, 그 후에 Base 클래스의 소멸자가 호출된다. 이렇게 하면 Derived 클래스가 Base 클래스가 사용하는 자원을 안전하게 해제할 수 있다.
```cpp
class Base {
public :
	~Base() { std::cout << "Base 소멸자 호출\n"; }
};

class Derived : public Base {
public :
	~Derived() { std::cout << "Derived 소멸자 호출\n"; }
}
```




# 심화 과정

소멸자에 대한 기본 개념부터, 초보자가 이해할 수 있으면서도 고급 개발자가 되기 위해 반드시 알아야 할 심화된 내용을 모두 포괄해 설명하겠습니다. **기본부터 심화까지** 순차적으로 이해할 수 있도록 구성하며, 이를 통해 초보자부터 숙련된 개발자까지 모두가 소멸자에 대해 탄탄한 이해를 가질 수 있도록 하겠습니다.

### 1. 소멸자(Destructor)의 기본 개념

**소멸자**는 클래스의 객체가 메모리에서 해제될 때 자동으로 호출되는 함수입니다. 객체의 **생명 주기가 끝나면** 호출되며, 주로 다음과 같은 작업을 처리합니다:
- 동적으로 할당된 메모리 해제
- 파일, 네트워크 소켓, 데이터베이스 연결 등 외부 리소스 정리

#### 소멸자의 기본 문법
소멸자의 이름은 클래스 이름 앞에 `~` 기호가 붙습니다. 소멸자는 매개변수를 가질 수 없고, 리턴 타입도 없습니다.

```cpp
class MyClass {
public:
    ~MyClass() {
        // 정리 작업
    }
};
```

이 기본 소멸자는 객체가 스코프를 벗어나거나, `delete`로 객체가 삭제될 때 자동으로 호출됩니다.

### 2. 소멸자의 역할
소멸자는 객체가 사라지기 전에 리소스를 정리하는 데 필수적입니다. 이를 제대로 이해하기 위해서는 **생성자**와 **소멸자**가 객체의 생명 주기에서 어떤 역할을 하는지 파악해야 합니다.

#### 예시: 동적 메모리 할당과 해제

동적으로 메모리를 할당받은 객체의 경우, 소멸자가 없다면 메모리 누수가 발생할 수 있습니다.

```cpp
class MyClass {
private:
    int* data;
public:
    MyClass() {
        data = new int[100];  // 동적 메모리 할당
    }
    
    ~MyClass() {
        delete[] data;  // 메모리 해제
    }
};
```

이 예시에서 `MyClass` 객체가 소멸될 때, 소멸자가 호출되어 `delete[]`로 메모리를 해제합니다. 소멸자를 정의하지 않으면, 동적 메모리가 해제되지 않아 **메모리 누수(memory leak)**가 발생합니다.

### 3. 복사 생성자, 소멸자와 자원 관리

C++에서 중요한 개념 중 하나는 **Rule of Three**입니다. **복사 생성자**, **복사 할당 연산자**, **소멸자**는 함께 관리되어야 합니다. 객체가 동적 메모리나 리소스를 소유할 때, 이 세 가지를 제대로 정의하지 않으면 자원의 중복 해제나 메모리 누수 문제가 발생할 수 있습니다.

```cpp
class MyClass {
private:
    int* data;
public:
    MyClass(int size) {
        data = new int[size];
    }

    // 복사 생성자
    MyClass(const MyClass& other) {
        data = new int[100];
        std::copy(other.data, other.data + 100, data);
    }

    // 소멸자
    ~MyClass() {
        delete[] data;
    }

    // 복사 할당 연산자
    MyClass& operator=(const MyClass& other) {
        if (this != &other) {
            delete[] data;
            data = new int[100];
            std::copy(other.data, other.data + 100, data);
        }
        return *this;
    }
};
```

이 예시에서는 **소멸자**, **복사 생성자**, **복사 할당 연산자**를 모두 정의하여 자원을 안전하게 관리합니다. 이를 통해 **깊은 복사(deep copy)**가 이루어지고, 자원이 중복 해제되는 것을 방지합니다.

### 4. 심화: 가상 소멸자 (Virtual Destructor)

상속 관계에서 소멸자가 중요한 이유는 다형성(polymorphism) 때문입니다. 기본 클래스 포인터가 파생 클래스 객체를 가리킬 때, 기본 클래스에 가상 소멸자가 없으면 파생 클래스의 소멸자가 호출되지 않아 자원이 올바르게 해제되지 않습니다.

```cpp
class Base {
public:
    virtual ~Base() {
        std::cout << "Base 소멸자 호출\n";
    }
};

class Derived : public Base {
public:
    ~Derived() {
        std::cout << "Derived 소멸자 호출\n";
    }
};

int main() {
    Base* ptr = new Derived();
    delete ptr;  // Base 소멸자가 가상 소멸자여야 Derived 소멸자도 호출됨
}
```

위 코드에서 `Base` 소멸자가 가상 소멸자일 경우, `delete ptr;`에서 `Derived` 소멸자와 `Base` 소멸자가 차례로 호출됩니다. 만약 `Base`의 소멸자가 가상 함수가 아니면 `Derived` 소멸자는 호출되지 않아 리소스 해제가 제대로 이루어지지 않습니다.

### 5. RAII (Resource Acquisition Is Initialization)

소멸자와 관련된 C++의 핵심 개념 중 하나는 **RAII**입니다. **RAII**는 객체가 생성되면서 리소스를 획득하고, 객체가 소멸되면서 자동으로 리소스를 해제하는 기법입니다. 이를 통해 **예외 안전성(exception safety)**을 확보할 수 있습니다.

```cpp
class File {
private:
    FILE* file;
public:
    File(const char* filename) {
        file = fopen(filename, "r");
    }

    ~File() {
        if (file) {
            fclose(file);
        }
    }
};
```

위 예제에서 `File` 객체가 소멸될 때 자동으로 파일이 닫힙니다. 예외가 발생하더라도 소멸자가 호출되어 자원이 안전하게 해제됩니다.

### 6. 소멸자와 예외

소멸자 내부에서 예외가 발생하는 경우, 매우 주의해야 합니다. 만약 소멸자에서 예외가 던져지면, 프로그램은 예외 처리 중 또 다른 예외가 발생하여 **std::terminate()**가 호출될 수 있습니다. 이를 방지하려면 소멸자는 **예외를 던지지 않는 것(noexcept)**이 좋습니다.

```cpp
class MyClass {
public:
    ~MyClass() noexcept {
        try {
            // 예외가 발생할 수 있는 코드
        } catch (...) {
            // 예외 처리
        }
    }
};
```

### 7. 스마트 포인터와 소멸자

현대 C++에서는 **스마트 포인터**를 통해 소멸자 없이도 자동으로 자원을 관리할 수 있습니다. `std::unique_ptr`이나 `std::shared_ptr` 같은 스마트 포인터는 소멸자를 자동으로 호출하여 동적 메모리를 안전하게 해제합니다.

```cpp
#include <memory>

int main() {
    std::unique_ptr<int> ptr = std::make_unique<int>(10);
    // 포인터가 스코프를 벗어나면 자동으로 메모리 해제
}
```

스마트 포인터를 사용하면 직접 메모리 관리를 할 필요가 없어지고, 메모리 누수를 방지할 수 있습니다.

### 8. 소멸자 호출 순서

상속 계층에서 소멸자는 **파생 클래스**부터 **기본 클래스** 순으로 호출됩니다. 이는 객체가 생성될 때 **기본 클래스부터 파생 클래스** 순으로 생성되기 때문입니다.

```cpp
class Base {
public:
    ~Base() {
        std::cout << "Base 소멸자\n";
    }
};

class Derived : public Base {
public:
    ~Derived() {
        std::cout << "Derived 소멸자\n";
    }
};

int main() {
    Derived d;
}
// 출력:
// Derived 소멸자
// Base 소멸자
```

### 9. 고급 개념: 이동 시멘틱과 소멸자

C++11에서 도입된 **이동 시멘틱(move semantics)**은 소멸자와 관련된 중요한 개념입니다. 이동 생성자와 이동 할당 연산자를 정의하면, 객체를 복사하는 대신 자원의 소유권을 이동할 수 있습니다. 이를 통해 불필요한 복사를 줄이고, 효율성을 높일 수 있습니다.

```cpp
class MyClass {
private:
    int* data;
public:
    MyClass(int size) {
        data = new int[size];
    }

    // 이동 생성자
    MyClass(MyClass&& other) noexcept {
        data = other.data;
        other.data = nullptr;  // 원본 객체의 자원 소유권을 넘겨줌
    }

    ~MyClass() {
        delete[] data;
    }
};
```

### 결론

C++의 소멸자는 객체의 생명 주기 동안 중요한 역할을 합니다. 초보자라면 소멸자의 기본 문법과 역할부터 시작해야 하며, 고급 개발자가 되기 위해서는 **RAII**, **가상 소멸자**, **이동 시멘틱**, 그리고 **예외 안전성** 같은 고급 개념을 완전히 이해해야 합니다. 

소멸자는 단순히 메모리를 해제하는 도구 이상의 역할을 하며, 자원 관리를 자동화하여 메모리 누수와 리소스 유출을 방지할 수 있습니다. 또한 **Rule of Three**(혹은 C++11 이후의 **Rule of Five**)와 같은 규칙을 이해하면, 복사 및 이동 시 자원의 안전한 관리를 통해 소멸자를 더욱 효과적으로 활용할 수 있습니다.

고급 개발자로 성장하기 위해서는 소멸자와 관련된 다양한 상황에 대한 심층적인 이해가 필요합니다. 이는 실제 프로젝트에서 복잡한 객체와 자원을 안전하게 관리하는 데 큰 도움이 됩니다. 특히, **스마트 포인터**와 같은 현대적인 C++ 도구를 적극적으로 활용하면 소멸자 없이도 안전하고 효율적인 메모리 관리를 구현할 수 있습니다.

요약하자면, 소멸자는 C++의 중요한 자원 관리 메커니즘 중 하나이며, 이를 잘 활용하는 것은 고급 C++ 개발자로 성장하기 위한 필수적인 과정입니다. **메모리 관리, 예외 안전성, 상속 계층에서의 자원 관리** 등 소멸자의 모든 측면을 잘 이해하고 나면, 더 강력하고 안전한 프로그램을 작성할 수 있을 것입니다.