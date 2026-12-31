C++에서 `struct`와 `class`는 기본적으로 동일한 기능을 지원하지만 몇 가지 중요한 차이점이 있다.

###### 기본 접근 제어자 
- `struct` : `struct` `접근 제어자`는 기본적으로 `public`이다. 즉 `struct`내에서 특별히 `접근 제어자`를 지정하지 않으면 모든 멤버 변수 및 함수에 대해 **외부에서 접근이 가능하다.**
- `class` : `class`의 `접근 제어자`는 기본적으로 `private`이다. 즉 `class`내에서 특별히 `접근 제어자`를 지정하지 않으면 모든 멤버 변수 및 함수에 대해 **외부에서 접근이 불가능 하다.** 
```cpp
struct MyStruct {
	int x; // public 
}

class MyClass {
	int x; // private
}
```

###### 상속에서 기본 접근 제어
- 상속할때 `struct`는 기본적으로 `public` 상속이 되고, `class`는 `private` 상속이 된다.
```cpp
struct Base {};
struct Derived : Base {}; // public 상속 

class BaseClass {};
class DerivedClass : BaseClass {}; // private 상속
```

###### `struct`와 `class`의 사용 용도
- `struct`는 일반적으로 **간단한 데이터 구조를 정의**하는데 자주 사용된다. 예를 들어 여러 변수를 묶어서 하나의 논리적인 데이터 구조를 만들 때 많이 사용된다. 
```cpp
#include <iostream>

using namespace std;

// 온도와 습도 데이터를 관리하는 구조체
struct EnvironmentData {
    float t;  // 온도 (섭씨)
    float h;     // 습도 (%)

    // 구조체 초기화 함수
    EnvironmentData(float temp = 0.0, float hum = 0.0) : t(temp), h(hum) {}

    // 데이터를 출력하는 함수
    void display() const {
        cout << "Temperature: " << t << "°C, Humidity: " << h << "%" <<endl;
    }
};

class EnviromentData {
private :
	float temp;
	float humi;
public :
	
};
```
- `class`는 **객체 지향 프로그래밍에서 사용**되며, 복잡한 데이터를 관리하고 행동(함수)를 정의하는데 주로 사용된다. 
```cpp
#include <iostream>

using namespace std;

class EnvironmentData {
private:
    float t;  // 온도 (섭씨)
    float h;     // 습도 (%)

public:
    // 기본 생성자 및 사용자 정의 생성자
    EnvironmentData(float temp = 0.0, float hum = 0.0) 
        : t(temp), h(hum) {}

    // 온도와 습도 값을 설정하는 setter 함수
    void setTemperature(float temp) {
        temperature = temp;
    }

    void setHumidity(float hum) {
        humidity = hum;
    }

    // 온도와 습도 값을 가져오는 getter 함수
    float getTemperature() const {
        return temperature;
    }

    float getHumidity() const {
        return humidity;
    }

    // 데이터를 출력하는 함수
    void display() const {
        cout << "Temperature: " << t << "°C, Humidity: " << h << "%" << endl;
    }
};
```
