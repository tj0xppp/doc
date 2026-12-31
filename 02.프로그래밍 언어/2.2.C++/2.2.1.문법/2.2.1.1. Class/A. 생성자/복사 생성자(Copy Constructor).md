#### 1. 복사 생성자(Copy constructor)
   
복사 생성자는 객체를 새로 선언할 때 이미 존재하는 다른 객체로 초기화하기 위해 호출되는 특별한 생성자다. 이를 통해 기존 객체의 값을 새로운 객체에 복사 할 수 있다.

```cpp linenums=true
//예제 코드 
#include <iostream>

class MyClass {
private:
	int value;
public:
	// 생성자
	MyClass() : value(0) {
		std::cout << "constructor" << std::endl;
	}
	// 복사 생성자
	MyClass(const MyClass& other) {
		std::cout << "copy constructor" << std::endl;
		value = other.value;
	}

	void value_set(int v)
	{
		value = v;
	}
	
	void value_show(void) const
	{
		std::cout << "MyClass value : " << value << std::endl;
	}
};

int main() 
{
	MyClass obj1;
	obj1.value_set(10);

	MyClass obj2 = obj1; // obj1을 이용한 obj2의 초기화 (복사 생성자 호출)
	MyClass obj3(obj1);

	obj1.value_show();
	obj2.value_show();
	obj3.value_show();

	return 0;
}
```

- 실행결과 
```cpp
construct
copy constructor
copy constructor
obj1.value: 10
obj2.value: 10
obj3.value: 10
```
위 실행 결과를 보면 생성자가 한번 호출되고 복사 생성자가 두 번 호출된 것을 확인 할 수 있다. 

```cpp
MyClass obj1;
obj1.value_set(10);
```
MyClass 의 객체 obj1을 선언하고 멤버 변수 value를 42로 초기화 시켰다. 아래 코드에서 복사 생성자가 호출 된 것을 확인 할 수 있다.

```cpp
MyClass obj2 = obj1;
MyClass obj3(obj1);
```
MyClass 객체 obj2와 obj3를 선언하고 obj1으로 초기화하는 코드다. obj2 선언과 동시에 대입 연산자로 obj1을 대입하는 코드와 obj3 선언과 같이 함수 호출 형태로 obj1을 전달하는 코드 모두 똑같은 동작을 한다. 전자의 경우 **암시적 변환**이 발생해 obj3 객체 생성 과정과 동일한 동작을 하게 된다. 이와 같은 묵시적 변환은 코드의 결과를 예측하기 어려워 질 수 있다. 묵시적 변환을 허용하지 않기 위해는 [[명시적 변환 (explicit conversion)]] 키워드를 사용해 코드를 더 명확하게 해줄 수 있다.

복사 생성자의 매개변수는 반드시 참조자로 선언되어야 하고 가급적이면 `const` 사용해서 복사 대상의 값을 변경하지 못하도록 하는 것이 좋다.

```cpp
MyClass(const MyClass& other) { ... }
```

생성자([[생성자(Constructor)]])와 마찬가지로 복사 생성자를 정의하지 않으면 멤버 대 멤버를 그대로 복사하는 **디폴트 복사 생성자**([[디폴트 복사 생성자(Default copy constructor)]])가 자동으로 생성된다.


#### 2. 복사 생성자의 호출 시점

복사 생성자가 호출되는 시점은 크게 세 가지로 구분 할 수 있다.

**case 1** 기존에 생성된 객체를 이용해서 새로운 객체를 초기화 시키는 경우
**case 2** call-by-value 방식의 함수 호출과정에서 객체를 인자로 전달하는 경우
**case 3** 객체를 반환하되, 참조형으로 반환하지 않는경우

------------------------------------------------------------------------------------------
**case 1**

앞서 설명한 `obj1`객체로 `obj2`와 `obj3`를 초기화 시키는 경우다.

```cpp
MyClass obj2 = obj1;
MyClass obj3(obj1);
```

------------------------------------------------------------------------------------------
**case 2**

아래 코드에서 `func` 함수의 매개변수 `n`은 함수가 호출되면서 할당과 동시에 초기화가 이뤄진다. `n = num`과 같은 셈이다.
```cpp
void func(int n)
{
	//...
}

int main(void)
{
	int num = 99;
	func(num);
}
```

`func`함수가 호출되면서 매개변수 `n`이 할당과 동시에 초기화되는 과정은 변수가 선언과 동시에 메모리를 할당하고 초기화 되는 과정과 동일하다. 
```cpp
int num2 = 10;
int num1 = num2;
```

`num1` 이라는 이름의 메모리 공간을 할당과 동시에 `num2`에 저장된 10으로 초기화된다. `func`함수에서 매개변수 `n`을 `MyClass`로 대체하여 생각해보자.

```cpp
void func(MyClass obj)
{
	//...
}

int main(void)
{
	MyClass obj1;
	obj1.vlaue_set(20);

	func(obj1);

	return 1;
}
```

매개변수 `n`이 함수 호출되는 순간 할당과 동시에 초기화가 이루어지는 것과 같이 매개변수로 선언된 `obj` 도 `func`함수 호출과 동시에 객체가 생성되면서 전달 인자 `obj1`으로 초기화가 된다. `obj`객체가 생성되면서 동시에 `obj1`으로 초기화 되기 때문에 **case 1**과 같은 상황이 발생하게 된다. 아래 코드를 실행해보면 복사 생성자가 호출되는 것을 확인 할 수 있다.
```cpp
#include <iostream>

class MyClass {
private:
	int value;
public:
	// 생성자
	MyClass() : value(0) {
		std::cout << "constructor" << std::endl;
	}
	// 복사 생성자
	MyClass(const MyClass& other) {
		std::cout << "copy constructor" << std::endl;
		value = other.value;
	}

	void value_set(int v)
	{
		value = v;
	}
	
	void value_show(void) const
	{
		std::cout << "MyClass value : " << value << std::endl;
	}
};

void func(MyClass obj)
{
	obj.value_show();
}

int main() 
{
	MyClass obj1;
	obj1.value_set(20);

	func(obj1);
	obj1.value_show();
	return 0;
}
```

- 실행 결과
```cpp
constructor
copy constructor
MyClass value : 20
MyClass value : 20
```

------------------------------------------------------------------------------------------
**case 3**

마지막으로 객체를 참조형으로 반환하지 않고, 객체 그대로를 반환하는 경우다. 먼저 함수가 변수를 반환하는 경우를 생각해보자. 
```cpp
int func(int n)
{
	//...
	return n;
}

int main(void)
{
	int num = 99;
	std::cout << func(num) << std::endl;
}
```

`func`의 매개변수 `n`은 외부의 값을 전달 받아 함수에서 사용할 수 있도록 해주는 지역변수다. 지역변수는 함수의 종료와 함께 메모리에서 사라지는데 `func` 함수에서 `n`을 리턴하고 있다. 코드를 실행해보면 99를 출력하는 것을 확인할 수 있다. 메모리 상에서 사라진 값을 반환했는데 어떻게 매개변수 `n`의 값을 출력한 걸까? 함수가 어떤 값을 반환(return)하면 반환 값을 별도의 메모리 공간에 저장하고 함수가 호출된 지점을 벗어나면 메모리 상에서 사라진다. 따라서 return과 함께 이미 종료되어 메모리 상에서 사라진 `func`의 매개변수 `n` 값을 출력한 결과를 확인할 수 있다. 여기에 객체를 대입해서 생각해보자.

```cpp
#include <iostream>

class MyClass {
private:
	int value;
public:
	// 생성자
	MyClass() : value(0) {
		std::cout << "constructor" << std::endl;
	}
	// 복사 생성자
	MyClass(const MyClass& other) {
		std::cout << "copy constructor" << std::endl;
		value = other.value;
	}

	void value_set(int v)
	{
		value = v;
	}
	
	void value_show(void) const
	{
		std::cout << "MyClass value : " << value << std::endl;
	}

	int value_get(void) const
	{
		return value;
	}
};

MyClass func(MyClass obj)
{
	return obj;
}

int main() 
{
	MyClass obj1;
	obj1.value_set(20);

	std::cout << func(obj1).value_get() << std::endl;

	return 0;
}
```

`func` 함수를 호출하면서 매개변수 `MyClass`의 객체 `obj`에 인자로 동일한 Class의 객체 `obj1`을 전달했다. 이 과정까지는 **case 2**의 상황과 동일하다. 
`func` 함수는 매개변수인 `obj` 객체를 반환하면서 종료한다. 이때 반환된 `obj`는 메모리 상에 존재하기 때문에 `obj` 객체에 접근해 `int value_get(void)` 함수를 호출할 수 있게 된다.
여기서 반환된 `obj`객체는 참조형이 아니고 객체를 그대로 반환한다. 따라서 함수가 종료되고 객체를 반환하는 시점에 반환된 객체는 메모리를 할당하면서 복사 생성자가 호출된다. 코드를 실행해보면 실제로 복사 생성자가 두 번 호출되는 것을 확인 할 수 있다. 이때 잠시 메모리에 할당되는 객체를 [[임시 객체(Temporary Object)X]] 라고 한다.

