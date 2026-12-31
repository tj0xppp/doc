`_Alignof`는 C11 표준에서 도입된 연산자로(C++11과 C23에서는 `alignof`), 특정 타입의 정렬 요구사항을 반환합니다. 즉, 해당 타입의 객체가 메모리에서 정렬되어야 하는 바이트 수를 알려줍니다. 이는 데이터 구조체를 최적화하거나 특정 정렬 조건을 확인할 때 유용합니다.

### 사용법

`_Alignof` 연산자의 기본 문법은 다음과 같습니다:

```c
_Alignof(type)
```

여기서 `type`은 정렬 요구사항을 확인하고자 하는 데이터 타입입니다.

### 예제

아래 예제는 `_Alignof` 연산자를 사용하여 다양한 데이터 타입의 정렬 요구사항을 출력합니다.

```c
#include <stdio.h>
#include <stdalign.h>

int main() {
    printf("Alignment of char: %zu\n", _Alignof(char));
    printf("Alignment of int: %zu\n", _Alignof(int));
    printf("Alignment of double: %zu\n", _Alignof(double));
    printf("Alignment of long long: %zu\n", _Alignof(long long));
    printf("Alignment of int[10]: %zu\n", _Alignof(int[10]));
    printf("Alignment of struct {char c; int x;}: %zu\n", _Alignof(struct {char c; int x;}));
    return 0;
}
```

### 출력 예시

출력은 시스템과 컴파일러에 따라 다를 수 있지만, 일반적인 경우는 다음과 같습니다:

```
Alignment of char: 1
Alignment of int: 4
Alignment of double: 8
Alignment of long long: 8
Alignment of int[10]: 4
Alignment of struct {char c; int x;}: 4
```

### 주요 용도

1. **데이터 구조 최적화**: 구조체나 배열을 설계할 때, 각 멤버의 정렬 요구사항을 고려하여 패딩을 최소화하고 메모리 사용을 최적화할 수 있습니다.

2. **메모리 할당**: 동적 메모리 할당 시, 특정 정렬 요구사항을 충족하기 위해 `_Alignof`를 사용할 수 있습니다.

3. **플랫폼 호환성 검사**: 다양한 플랫폼에서 동일한 정렬 요구사항을 가지고 있는지 확인할 때 유용합니다.

### 정렬 요구사항 예제

아래 예제는 `_Alignof`를 사용하여 구조체 멤버의 정렬 요구사항을 확인하고, 동적 메모리 할당 시 정렬을 보장하는 방법을 보여줍니다.

```c
#include <stdio.h>
#include <stdlib.h>
#include <stdalign.h>

struct MyStruct {
    char c;
    int x;
};

int main() {
    // 정렬 요구사항 확인
    printf("Alignment of MyStruct: %zu\n", _Alignof(struct MyStruct));

    // 정렬된 메모리 할당
    void* ptr = aligned_alloc(_Alignof(struct MyStruct), sizeof(struct MyStruct));
    if (ptr == NULL) {
        perror("aligned_alloc");
        return 1;
    }

    struct MyStruct* myStructPtr = (struct MyStruct*)ptr;
    myStructPtr->c = 'A';
    myStructPtr->x = 123;

    printf("Address of myStructPtr: %p\n", (void*)myStructPtr);
    printf("myStructPtr->c: %c\n", myStructPtr->c);
    printf("myStructPtr->x: %d\n", myStructPtr->x);

    free(ptr);
    return 0;
}
```

### 요약

- **`_Alignof` 연산자**는 특정 타입의 정렬 요구사항을 반환합니다.
- **사용 예**: 데이터 구조 최적화, 동적 메모리 할당 시 정렬 보장, 플랫폼 호환성 검사.
- **실전 활용**: 구조체 설계, 메모리 할당 등 다양한 상황에서 유용하게 사용됩니다.