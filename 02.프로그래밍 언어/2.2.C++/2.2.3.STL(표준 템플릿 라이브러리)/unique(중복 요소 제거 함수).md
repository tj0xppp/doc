C++ 표준 라이브러리의 `std::unique` 함수는 주어진 범위에서 인접한 중복 요소를 제거하는 함수입니다. 이 함수는 `<algorithm>` 헤더 파일에 정의되어 있으며, 정렬된 컨테이너뿐만 아니라 임의의 순서로 정렬된 컨테이너에서도 사용할 수 있습니다. 

`std::unique` 함수는 두 가지 형태로 제공됩니다:
1. `std::unique(InputIt first, InputIt last)`
2. `std::unique(InputIt first, InputIt last, BinaryPredicate p)`

### 1. 기본 사용법

기본 형태의 `std::unique` 함수는 주어진 범위 `[first, last)`에서 인접한 중복 요소를 제거하고 새로운 범위의 끝을 반환합니다. 반환된 이터레이터는 중복된 요소가 제거된 이후의 범위의 끝을 가리킵니다.

```cpp
#include <iostream>
#include <vector>
#include <algorithm>

int main() {
    std::vector<int> vec = {1, 2, 2, 3, 4, 4, 5};

    // std::unique를 사용하여 인접한 중복 요소를 제거
    auto last = std::unique(vec.begin(), vec.end());

    // 새로운 범위로 벡터의 크기를 조정
    vec.erase(last, vec.end());

    // 결과 출력
    for (const auto& elem : vec) {
        std::cout << elem << " ";
    }

    return 0;
}
```

### 2. 사용자 정의 비교 함수 사용

두 번째 형태의 `std::unique` 함수는 사용자 정의 비교 함수(`BinaryPredicate`)를 받아서 요소를 비교합니다.

```cpp
#include <iostream>
#include <vector>
#include <algorithm>

bool myComparison(int a, int b) {
    return (a == b);
}

int main() {
    std::vector<int> vec = {1, 2, 2, 3, 4, 4, 5};

    // std::unique를 사용자 정의 비교 함수와 함께 사용
    auto last = std::unique(vec.begin(), vec.end(), myComparison);

    // 새로운 범위로 벡터의 크기를 조정
    vec.erase(last, vec.end());

    // 결과 출력
    for (const auto& elem : vec) {
        std::cout << elem << " ";
    }

    return 0;
}
```

### 주요 사항

- `std::unique`는 컨테이너의 크기를 실제로 변경하지 않습니다. 대신 중복된 요소를 범위의 끝으로 이동시키고, 새로운 범위의 끝을 반환합니다. 이를 통해 실제 크기를 조정하려면 `erase`를 사용해야 합니다.
- `std::unique`는 인접한 중복 요소만 제거합니다. 즉, 연속된 중복된 요소만 처리합니다. 정렬되지 않은 데이터에서 모든 중복을 제거하려면 먼저 정렬을 수행한 후 `std::unique`를 사용해야 합니다.

### 요약

`std::unique`는 C++에서 인접한 중복 요소를 제거하는 데 사용되는 유용한 함수입니다. 다음과 같은 과정을 통해 사용할 수 있습니다:
1. `std::unique`를 호출하여 인접한 중복 요소를 제거하고 새로운 끝 이터레이터를 얻습니다.
2. `erase`를 사용하여 벡터의 크기를 조정합니다.

이제 `std::unique` 함수의 사용법에 대해 잘 이해하셨기를 바랍니다. 이를 통해 중복된 요소를 효율적으로 처리할 수 있습니다.