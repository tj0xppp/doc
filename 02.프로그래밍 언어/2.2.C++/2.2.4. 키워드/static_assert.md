`static_assert`는 C++11에서 도입된 컴파일 타임에 조건을 검사하는 키워드입니다. 주로 프로그램의 논리적 오류를 컴파일 시간에 확인하고, 조건이 만족되지 않으면 컴파일 오류를 발생시키는 데 사용됩니다.

### 기본적인 사용법

`static_assert`는 두 개의 매개변수를 갖습니다: 조건식과 실패 메시지입니다.

```cpp
static_assert(condition, message);
```

- `condition`: 컴파일 시간에 평가되는 조건식입니다. 이 조건식은 반드시 상수 표현식이어야 합니다.
- `message`: 조건이 만족되지 않을 때 출력할 컴파일 오류 메시지입니다. 이는 문자열 리터럴이어야 합니다. C++17부터는 메시지를 생략하고 `static_assert(condition);`으로 쓸 수 있습니다.

C에서는 C11부터 `_Static_assert(condition, message)`로 같은 기능을 쓸 수 있고, `<assert.h>`를 포함하면 `static_assert`라는 이름으로도 쓸 수 있습니다. 구조체 크기나 레지스터 맵 오프셋을 컴파일 시간에 확인하는 데 유용합니다.

```c
_Static_assert(sizeof(uint32_t) == 4, "uint32_t must be 4 bytes");
```

### 예제

```cpp
#include <iostream>
#include <type_traits>

template <typename T>
void process_data(T data) {
    static_assert(std::is_integral<T>::value, "T must be an integral type");
    
    // 정수형 데이터 처리 로직
    std::cout << "Processing data: " << data << std::endl;
}

int main() {
    process_data(10);  // T는 int로 대체됨, static_assert는 성공
    
    // process_data("Hello");  // 컴파일 오류: T가 정수형이 아니므로 static_assert 실패
    
    return 0;
}
```

위 예제에서 `static_assert`는 `process_data` 함수 템플릿 내에서 `T`가 정수형인지를 검사합니다. `std::is_integral<T>::value`는 `T`가 정수형이면 `true`를 반환하며, 이를 통해 컴파일 시간에 타입을 검사합니다. 만약 `T`가 정수형이 아니라면, 컴파일러는 오류 메시지 `"T must be an integral type"`를 출력하고 컴파일을 중단시킵니다.

### 주의사항

1. **상수 표현식**: `static_assert`의 조건은 컴파일 시간에 평가되는 상수 표현식이어야 합니다. 따라서 변수나 함수 호출과 같은 런타임 시에 결정되는 것은 사용할 수 없습니다.
   
2. **메시지**: 실패 시 출력할 메시지는 반드시 문자열 리터럴이어야 하며, 컴파일 시점에서 알려진 정보여야 합니다.

3. **유연성**: `static_assert`는 템플릿 메타 프로그래밍이나 제네릭 프로그래밍에서 강력한 도구로 사용될 수 있습니다. 타입이나 상수의 조건을 검사하거나 인터페이스를 강제할 때 유용합니다.

### 사용 사례

- **타입 검사**: 특정 함수나 템플릿이 특정 타입에 대해서만 정의되도록 보장할 수 있습니다.
- **상수 조건 검사**: 상수의 범위나 조건을 컴파일 시간에 검증하여 프로그램의 안전성을 높이고, 불필요한 런타임 검사를 줄일 수 있습니다.
- **인터페이스 검사**: 클래스나 함수가 필수 멤버 함수를 포함하고 있는지 검사하여 코드의 일관성을 유지할 수 있습니다.

`static_assert`는 프로그램의 안정성을 높이고, 디버깅 시간을 줄이며, 더욱 견고한 코드를 작성하는 데 도움을 줄 수 있는 강력한 도구입니다.