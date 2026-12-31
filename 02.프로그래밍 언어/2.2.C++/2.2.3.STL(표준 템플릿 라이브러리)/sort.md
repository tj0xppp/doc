C++ 표준 라이브러리의 `std::sort` 함수는 컨테이너나 배열을 정렬하는 데 사용됩니다. `std::sort`는 `<algorithm>` 헤더 파일에 포함되어 있습니다. 이 함수는 기본적으로 오름차순으로 정렬하며, 사용자 정의 비교 함수 또는 람다 표현식을 사용하여 내림차순이나 다른 사용자 정의 정렬 기준으로도 정렬할 수 있습니다.

### `std::sort`의 기본 사용법

```cpp
#include <iostream>
#include <vector>
#include <algorithm> // std::sort

int main() {
    std::vector<int> vec = {9, 3, 5, 1, 4, 7, 8, 6, 2, 0};

    // 기본 오름차순 정렬
    std::sort(vec.begin(), vec.end());

    // 결과 출력
    for (int num : vec) {
        std::cout << num << " ";
    }
    std::cout << std::endl;

    return 0;
}
```

이 코드는 `std::vector<int>`의 요소를 오름차순으로 정렬합니다.

### 내림차순 정렬

내림차순으로 정렬하려면, `std::greater<int>()`를 세 번째 인수로 전달합니다:

```cpp
#include <iostream>
#include <vector>
#include <algorithm> // std::sort
#include <functional> // std::greater

int main() {
    std::vector<int> vec = {9, 3, 5, 1, 4, 7, 8, 6, 2, 0};

    // 내림차순 정렬
    std::sort(vec.begin(), vec.end(), std::greater<int>());

    // 결과 출력
    for (int num : vec) {
        std::cout << num << " ";
    }
    std::cout << std::endl;

    return 0;
}
```

### 사용자 정의 비교 함수 사용

사용자 정의 비교 함수를 사용하여 정렬 기준을 지정할 수 있습니다. 예를 들어, 절댓값을 기준으로 정렬하려면 다음과 같이 할 수 있습니다:

```cpp
#include <iostream>
#include <vector>
#include <algorithm> // std::sort
#include <cmath> // std::abs

bool abs_compare(int a, int b) {
    return std::abs(a) < std::abs(b);
}

int main() {
    std::vector<int> vec = {-9, 3, -5, 1, -4, 7, 8, -6, 2, 0};

    // 절댓값 기준으로 정렬
    std::sort(vec.begin(), vec.end(), abs_compare);

    // 결과 출력
    for (int num : vec) {
        std::cout << num << " ";
    }
    std::cout << std::endl;

    return 0;
}
```

이 코드에서는 `abs_compare` 함수를 사용하여 절댓값 기준으로 정렬합니다.

### 람다 표현식 사용

람다 표현식을 사용하여 간단하게 사용자 정의 비교 함수를 만들 수 있습니다. 예를 들어, 내림차순으로 정렬하는 람다 표현식은 다음과 같습니다:

```cpp
#include <iostream>
#include <vector>
#include <algorithm> // std::sort

int main() {
    std::vector<int> vec = {9, 3, 5, 1, 4, 7, 8, 6, 2, 0};

    // 람다 표현식을 사용하여 내림차순 정렬
    std::sort(vec.begin(), vec.end(), [](int a, int b) {
        return a > b;
    });

    // 결과 출력
    for (int num : vec) {
        std::cout << num << " ";
    }
    std::cout << std::endl;

    return 0;
}
```

이 예제에서는 람다 표현식을 사용하여 내림차순 정렬을 구현합니다.

### 정렬 범위 지정

`std::sort`는 컨테이너의 일부만 정렬할 수도 있습니다. 다음은 벡터의 일부 범위만 정렬하는 예제입니다:

```cpp
#include <iostream>
#include <vector>
#include <algorithm> // std::sort

int main() {
    std::vector<int> vec = {9, 3, 5, 1, 4, 7, 8, 6, 2, 0};

    // 부분 범위 정렬 (인덱스 2부터 7까지 정렬)
    std::sort(vec.begin() + 2, vec.begin() + 8);

    // 결과 출력
    for (int num : vec) {
        std::cout << num << " ";
    }
    std::cout << std::endl;

    return 0;
}
```

이 코드는 벡터의 일부 범위(인덱스 2부터 7까지)를 오름차순으로 정렬합니다.

### 요약

`std::sort` 함수는 매우 강력하고 유연한 정렬 함수로, 다양한 컨테이너와 사용자 정의 기준에 따라 정렬할 수 있습니다. `<algorithm>` 헤더 파일을 포함시켜야 하며, 기본 오름차순 정렬부터 사용자 정의 비교 함수나 람다 표현식을 사용하는 복잡한 정렬까지 지원합니다.