`생성자(Constructor)`는 객체가 생성될 떄 호출되는 특별한 멤버함수다. 생성자는 객체의 초기화를 담당하며, 클래스으 ㅣ멤버 변수들을 초기화하거나 객체가 생성될 떄 필요한 설정 작업을 수행한다. 생성자는 클래스와 같은 이름을 가지며, 반환타입이 없다. 

## 생성자의 주요 특징
1. **클래스 이름과 동일**
   - 생성자는 클래스 이름과 동일한 이름을 가져야 한다.
   - 반환 타입이 없으며, void 조차 명시하지 않는다.
	```cpp
	class MyClass {
	public : 
		MyClass() {
			std::cout << "Default constructor claaed" << std::endl;
		}
	}
	```

2. **자동호출**
   - 객체가 생성될 떄 자동으로 호출된다.
   - 사용자가 직접 호출하지 않는다.

3. **오버로딩([[1. 함수 오버로딩(Function Overloading)]])**
   - 생성자는 매개변수에 따라 여러 개를 정의할 수 있고, 이를 생성자 오버로딩이라고 한다. 
   - 매개변수의 개수나 타입이 다르면 여러 생성자를 가질 수 있다.


## 생성자의 종류
1. **디폴드 생성자(Default Constructor)**
   - 매개변수가 없는 생성자를 뜻한다.
   - 클래스에 생성자가 하나도 정의되지 않으면 컴파일러가 자동으로 디폴트 생성자를 제공한다.
   - 사용자가 생성자를 명시적으로 정의하면 디폴트 생성자는 자동으로 생성되지 않는다.
   ```cpp
   class MyClass {
	public:
	    MyClass() {
	        cout << "Default constructor called" << endl;
	    }
	};
	
	MyClass obj; // 디폴트 생성자 호출
	```

2. **매개변수를 받는 생성자(Parameterized Constructor)**
   - 객체를 생성할 때 초기값을 전달받아 초기화하는 생성자다.
   - 클래스의 멤버 변수를 초기화하는데 자주 사용된다.
   ```cpp
	class MyClass {
	int value;
	public:
	    MyClass(int val) : value(val) { 
	        cout << "Parameterized constructor called" << endl;
	    }
	};
	
	MyClass obj(10); // 매개변수를 받는 생성자 호출
	```

3. **복사 생성자(Copy Constructor, [[복사 생성자(Copy Constructor)]], [[디폴트 복사 생성자(Default copy constructor)]])**
   - 같은 클래스의 다른 객체로부터 객체를 생성할 때 사용된다.
   - 기본 복사 생성자는 멤버별 복사(shallow copy)를 수행하고 필요한 경우 이를 오버라이드([[오버라이딩(Overriding)]]하여 깊은 복사(Deep copy, [[얕은 복사와 깊은 복사]])를 구현할 수 있다.
   ```cpp
   class MyClass {
	   int value;
   public :
		MyClass(int val) : value(val) {}

		// 복사 생성자, Copy Constructor
		MyClass(const MyClass& obj)  {
			value = obj.value;
			std::cout << "Copy constructor called" << std::endl;
		}
   };
   MyClass obj1(10);
   MyClass obj2 = obj1; // 복사생성자 호출, obj1을 복사해 obj2 객체 생성   
	```

4. **이동 생성자(C++11 이상, [[이동생성자(Move constructor)]])**
   - C++11에서 도입된 개념으로 임시 객체나 rvalue 참조를 이용해 리소스를 효율적으로 이동하는데 사용된다.
   - 이동 생성자는 기존 객체의 자원을 새로운 객체로 *이동*하고 기존 객체는 유효하지 않은 상태로 남도록 한다. 
   ```cpp
   class MyClass {
	   int* data;
   public :
		MyClass(int val) {
			data = new int(val);
		}

		// 이동 생성자, move constructor
		MyClass(MyClass&& obj)  noexcept {
			data = obj.data;
			obj.data = nullptr;
			std::cout << "Move constructor called" << std::endl;
		}
		
		~MyClass() {
			delete data;
		}
   };
   MyClass obj1(10);
   MyClass obj2 = std::move(obj1); // 이동생성자 호출
	```


5. **초기화 리스트(Initializer List)**
   - 생성자 본문이 실행되기 전에 멤버 변수들을 초기화하는 방법이다.
   - 초기화 리스트를 사용하면 멤버 변수가 생성될 떄 한 번에 초기화되므로 성능 면에서 이점이 있다.
   - 초기화 리스트는 특히 상수 멤버, 참조 타입 멤버, 그리고 기분 클래스의 생성자 호출 시 유용하다.
   ```cpp
   class MyClass {
	   int value;
	   const int constValue;
   public :
		MyClass(int val, const int cval) : value(val), constValue(cval) {
			std::cout << "Constructor with initializer list called" << std::endl;
		}
   };
   ```

## 생성자의 다양한 사례
1. **`explicit` 키워드**
   - 생성자 앞에 `explicit` 키워드를 사용하면 암시적 변환을 방지할 수 있다.
   - 특히, 매개변수를 하나만 받는 생성자에서 유용하다.
   ```cpp
   class MyClass {
	   int value;
   public :
		explicitMyClass(int val) {}
   };
   
   MyClass obj1 = 10; // 컴파일 에러 발생, explicit 키워드가 없다면 컴파일 가능 
   MyClass obj2(10);
   ```

2. **상속([[상속(Inheritance)]])과 생성자**
   - 유도 클래스의 생성자는 항상 기초 클래스의 생성자를 호출한다. 
   - 기본적으로 기초 클래스의 디폴트 생성자가 호출되지만, 유도 클래스에서 초기화 리스트를 통해 명시적으로 호출할 수도 있다.
   ```cpp
   class Base {
   public :
	   Base(int val) {
		   std::cout << "Base constructor called" << std::endl;
	   }
   }
   class Derived : public Base{
   public :
		Derived(int val) : Base(val) {
			std::cout << "Derived constructor called" << std::endl;
		}
   };
   
   Derived d(10); // Base 생성자와 Derived 생성자를 모두 호출
   ```

3. **소멸자([[소멸자(Deconstructor)]])와의 관계**
   - 생성자는 객체의 초기화를 담당하며 이에 대응하는 `소멸자(destructor)`는 객체가 소멸될 때 호출되어 자원을 정리한다.
   - 생성자가 자원을 할당했다면, 소멸자가 이를 해제하는 역할을 수행해야 한다. 

## 생성자 관련 주의사항
1. **할당과 초기화의 차이**
   - 초기화 리스트와 본문에서의 할당은 다르다. 초기화 리스트는 변수 생성 시 바로 값을 설정하지만, 본문에서의 할당은 이미 생성된 후 값을 변경하는 것이므로 성능 차이가 발생할 수 있다.
     
   ```cpp
	class MyClass {
	    int value;
	public:
	    // 초기화 리스트 사용
	    MyClass(int val) : value(val) { 
	        cout << "Initialized using initializer list" << endl;
	    }
	
	    // 생성자 본문에서의 할당
	    MyClass(double val) {
	        value = static_cast<int>(val);
	        cout << "Initialized using assignment in constructor body" << endl;
	    }
	};
	
	int main() {
	    MyClass obj1(10);   // 초기화 리스트를 사용하여 초기화
	    MyClass obj2(20.5); // 생성자 본문에서의 할당
	
	    return 0;
	}
   ```
   - `MyClass(int val)`에서는 초기화 리스트를 사용하여 `value`가 생성될 때 바로 초기화된다.
   - `MyClass(double val)`에서는 `value`가 먼저 생성된 후, 생성자 본문에서 값을 할당한다. 이는 불필요한 초기화와 대입이 발생할 수 있어 성능상 불리할 수 있다.
     
2. **복사 생성자의 디폴트 동작**
   - 클래스에서 복사 생성자를 명시하지 않으면 컴파일러가 자동으로 기본 복사 생성자를 제공한다. 이 기본 복사 생성자는 멤버 변수를 비트 단위로 복사하는 얕은 복사([[얕은 복사와 깊은 복사]])를 수행하므로, 포인터 멤버나 동적 할당이 있는 경우 깊은 복사 생성자를 직접 정의 해야 한다. 
    ```cpp
	class MyClass {
	    int* data;
	public:
	    // 사용자 정의 생성자
	    MyClass(int val) : data(new int(val)) {}
	
	    // 사용자 정의 복사 생성자 (깊은 복사)
	    MyClass(const MyClass& other) : data(new int(*other.data)) {
	        cout << "Deep copy performed" << endl;
	    }
	
	    // 디폴트 복사 생성자의 문제: 얕은 복사로 인해 동일한 메모리를 두 개의 객체가 가리킴
	    ~MyClass() {
	        delete data; // 얕은 복사로 인해 double free 문제가 발생할 수 있음
	    }
	};
	
	int main() {
	    MyClass obj1(10);
	    MyClass obj2 = obj1; // 깊은 복사 생성자 호출
	
	    return 0;
	}
	```
       
   - 기본 복사 생성자는 멤버변수 `data`를 얕게 복사하여, 두 객체가 동일한 메모리 주소를 가리키게 한다.
   - 이는 두 객체 중 하나가 소멸될때 메모리를 해제하면, 나머지 객체가 소멸될때 중복 `해제(double free)` 오류가 발생할 수 있다.
   - 이를 방지하기 위해 복사 생성자를 직접 정의하여 `깊은 복사(deep copy)`를 수행해야 한다.

3. **Rule of Three/Five**
- 복사 생성자, 대입 연산자, 소멸자를 사용하면 `Rule of Three`에 따라 다른 둘도 함께 정의해야 한다. C++11이후에는 이동생성자와 이동 대입 연산자까지 포함한 'Rule of Five'가 적용된다.
- C++에서 `복사 생성자`, `대입 연산자`. `소멸자`를 모두 정의하지 않으면 예상치 못한 문제가 발생할 수 있다. `Rule of Three`와 `Rule of Five`는 이들 함수들을 함께 정의해야 한다는 규칙이다.
  ```cpp
  class MyClass {
    int* data;
	public:
	    // 사용자 정의 생성자
	    MyClass(int val) : data(new int(val)) {}
	
	    // 사용자 정의 복사 생성자
	    MyClass(const MyClass& other) : data(new int(*other.data)) {}
	
	    // 사용자 정의 대입 연산자
	    MyClass& operator=(const MyClass& other) {
	        if (this != &other) {
	            delete data;
	            data = new int(*other.data);
	        }
	        return *this;
	    }
	
	    // 사용자 정의 소멸자
	    ~MyClass() {
	        delete data;
	    }
	
	    // (C++11) 이동 생성자
	    MyClass(MyClass&& other) noexcept : data(other.data) {
	        other.data = nullptr;
	    }
	
	    // (C++11) 이동 대입 연산자
	    MyClass& operator=(MyClass&& other) noexcept {
	        if (this != &other) {
	            delete data;
	            data = other.data;
	            other.data = nullptr;
	        }
	        return *this;
	    }
	};

	int main() {
	    MyClass obj1(10);
	    MyClass obj2 = obj1; // 복사 생성자 호출
	    MyClass obj3(20);
	    obj3 = obj1;         // 대입 연산자 호출
	
	    MyClass obj4 = std::move(obj1); // 이동 생성자 호출
	
	    return 0;
	}
	```

- 이들 중 하나라도 정의되지 않으면 복사, 대입, 소멸시 문제가 발생 할 수 있다. `Rule of Three` 및 `Rule of Five`를 따라 관련된 모든 함수를 함꼐 정의하는것이 안전하다.