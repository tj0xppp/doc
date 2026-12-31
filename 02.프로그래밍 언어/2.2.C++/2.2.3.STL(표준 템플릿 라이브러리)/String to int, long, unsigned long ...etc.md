`stoll`은 "string to long long"의 약자입니다. 이 함수는 문자열을 `long long` 타입의 정수로 변환하는 데 사용됩니다. 

C++ 표준 라이브러리에는 이와 유사한 문자열 변환 함수들이 몇 가지 더 있습니다. 예를 들어, `stoi`는 "string to int"의 약자이고, `stol`은 "string to long"의 약자입니다. 이런 함수들은 문자열을 다양한 정수 타입으로 변환하는 역할을 합니다.

### 유사한 함수들
- `stoi`: 문자열을 `int`로 변환합니다.
- `stol`: 문자열을 `long`으로 변환합니다.
- `stoul`: 문자열을 `unsigned long`으로 변환합니다.
- `stoll`: 문자열을 `long long`으로 변환합니다.
- `stoull`: 문자열을 `unsigned long long`으로 변환합니다.
- `stof`: 문자열을 `float`로 변환합니다.
- `stod`: 문자열을 `double`로 변환합니다.
- `stold`: 문자열을 `long double`로 변환합니다.

각 함수는 특정 문자열을 해당하는 숫자 타입으로 변환하며, 변환 실패 시 예외를 던집니다. 숫자로 시작하지 않으면 `std::invalid_argument`, 타입의 범위를 넘으면 `std::out_of_range`입니다. 예외를 끄고 빌드하는 MCU 펌웨어에서는 `strtol` 계열이나 `std::from_chars`(C++17)를 쓰는 편이 안전합니다.

### `stoi` 함수의 시그니처

```cpp
int stoi(const std::string& str, size_t* pos = nullptr, int base = 10);
```

### 매개변수

- `str`: 변환할 문자열입니다.
- `pos` (선택 사항): 변환이 끝난 문자의 위치를 저장할 포인터입니다. 기본값은 `nullptr`입니다.
- `base` (선택 사항): 변환에 사용할 수 체계입니다. 기본값은 10진수(10)입니다. 2, 8, 10, 16 등의 값을 사용할 수 있습니다.

### 예제
다음은 `stoi`, `stol`, `stoll` 등의 사용 예제입니다:

```cpp
#include <iostream>
#include <string>

int main() {
    std::string str = "12345";

    try {
        int num_int = std::stoi(str);
        long num_long = std::stol(str);
        long long num_long_long = std::stoll(str);

        std::cout << "int: " << num_int << std::endl;
        std::cout << "long: " << num_long << std::endl;
        std::cout << "long long: " << num_long_long << std::endl;
    } catch (const std::invalid_argument& e) {
        std::cerr << "Invalid argument: " << e.what() << std::endl;
    } catch (const std::out_of_range& e) {
        std::cerr << "Out of range: " << e.what() << std::endl;
    }

    return 0;
}
```

이 코드에서는 문자열 `"12345"`를 `int`, `long`, `long long` 타입의 숫자로 변환하고, 변환된 결과를 출력합니다. 예외 처리를 통해 변환이 실패했을 때의 상황도 처리하고 있습니다.