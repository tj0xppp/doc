`extern "C"`

`extern "C"`는 C++ 코드에서 **C 언어로 작성된 함수나 변수를 사용할 때** 필요한 키워드입니다. 이를 통해 C++ 컴파일러가 C 언어와의 **호환성**을 보장할 수 있도록 한다.

---

### **왜 `extern "C"`가 필요한가?**

#### 1. **C와 C++의 이름 매킹(Name Mangling) 차이**

- C++에서는 **함수 오버로딩**을 지원하기 위해 함수 이름에 매개변수 타입 정보를 추가하는 **이름 매킹(Name Mangling)**을 사용한다.
    - 예: `void func(int)`은 `func_int`처럼 변경된다.
- 반면 C는 이름 매킹을 사용하지 않고, 함수 이름 그대로 symbol 테이블에 기록됩니다.
    - 예: `void func()`은 `func`로 저장됩니다.
- C로 작성된 라이브러리를 C++에서 직접 호출하면 이름이 다르게 매핑되므로 **링커 오류**가 발생합니다.

`extern "C"`를 사용하면 C++ 코드가 해당 함수를 C 방식으로 컴파일하고 링크하도록 지시합니다.

---

### **`extern "C"`의 사용법**

#### 1. **C 코드에서 작성된 함수 호출**

C로 작성된 라이브러리를 C++ 코드에서 사용할 때 `extern "C"`를 사용합니다.

**C 헤더 파일 (`c_header.h`)**

```c
#ifndef C_HEADER_H
#define C_HEADER_H

void c_function();

#endif
```

**C++ 코드에서 사용 (`main.cpp`)**

```cpp
extern "C" {
    #include "c_header.h"
}

int main() {
    c_function();
    return 0;
}
```

---

#### 2. **C++ 함수를 C 인터페이스로 제공**

C++에서 작성된 함수를 C 코드가 호출해야 하는 경우에도 `extern "C"`를 사용해 C 스타일 인터페이스를 제공합니다.

**C++ 코드 (`library.cpp`)**

```cpp
extern "C" void cpp_function() {
    // C 스타일로 제공되는 함수
}
```

**C 코드 (`main.c`)**

```c
#include <stdio.h>

extern void cpp_function();

int main() {
    cpp_function();
    return 0;
}
```

---

### **헤더 파일에 사용**

#### 1. **C 헤더 파일을 포함할 때**

헤더 파일을 C++에서 사용하기 위해 `extern "C"`를 선언할 수 있습니다. 이를 통해 동일한 헤더 파일을 C와 C++에서 모두 사용할 수 있습니다.

**헤더 파일 (`c_header.h`)**

```c
#ifdef __cplusplus
extern "C" {
#endif

void c_function();

#ifdef __cplusplus
}
#endif
```

**C++ 코드 (`main.cpp`)**

```cpp
#include "c_header.h"

int main() {
    c_function();
    return 0;
}
```

#### 2. **C++ 헤더 파일을 C에서 사용**

C++ 헤더 파일을 C 코드에서 사용할 때는 `extern "C"`로 감싸야 합니다.

**C++ 헤더 파일 (`cpp_header.hpp`)**

```cpp
#ifndef CPP_HEADER_HPP
#define CPP_HEADER_HPP

#ifdef __cplusplus
extern "C" {
#endif

void cpp_function();

#ifdef __cplusplus
}
#endif

#endif
```

---

### **`extern "C"`와 함수 선언/정의**

1. **함수 선언**:
    
    - `extern "C"`를 사용하면 선언된 함수가 C 방식으로 컴파일됩니다.
    
    ```cpp
    extern "C" void func(); // C 방식으로 처리
    ```
    
2. **함수 정의**:
    
    - 선언뿐만 아니라 정의에도 적용됩니다.
    
    ```cpp
    extern "C" void func() {
        // C 방식으로 처리
    }
    ```
    
3. **여러 함수 그룹 처리**:
    
    - 여러 함수를 한 번에 처리하려면 블록으로 선언할 수 있습니다.
    
    ```cpp
    extern "C" {
        void func1();
        void func2();
    }
    ```
    

---

### **언제 `extern "C"`를 사용해야 할까?**

#### 1. **C 코드와의 상호 운용**

- 기존 C 라이브러리(예: `math.h`, `stdint.h`)를 C++ 코드에서 사용할 때.
- C로 작성된 STM32 HAL 드라이버 및 CMSIS 라이브러리를 C++ 코드에서 사용할 때.

#### 2. **C++ 코드의 C 인터페이스 제공**

- C++에서 작성된 함수를 C 코드(또는 다른 C 기반 툴)에서 호출해야 할 때.

#### 3. **호환성 있는 API 설계**

- 프로젝트에서 동일한 헤더 파일을 C와 C++에서 모두 사용할 수 있도록 할 때.

---

### **주의사항**

1. **C++ 전용 기능은 사용 불가**
    
    - `extern "C"`로 정의된 함수는 C++의 함수 오버로딩, 디폴트 매개변수 등 C++ 고유 기능을 사용할 수 없습니다.
    
    ```cpp
    extern "C" void func(int a = 0); // 오류: 디폴트 매개변수 사용 불가
    ```
    
2. **C++ 클래스는 사용 불가**
    
    - C는 클래스 개념이 없기 때문에, `extern "C"` 함수 내에서는 C++ 클래스를 사용할 수 없습니다.
3. **C와 C++ 간 구조체 차이**
    
    - 구조체가 C++에서 정의되었더라도 C와의 호환성을 위해 패딩 및 멤버 정렬에 주의해야 합니다.

---

### **정리**

`extern "C"`는 C++ 코드에서 C 함수와 변수의 이름 매칭 문제를 해결하고, 두 언어 간의 상호 운용성을 제공하는 중요한 키워드입니다. 이를 통해 C와 C++를 혼합하여 사용하는 프로젝트에서 원활한 빌드 및 디버깅 환경을 보장할 수 있습니다.