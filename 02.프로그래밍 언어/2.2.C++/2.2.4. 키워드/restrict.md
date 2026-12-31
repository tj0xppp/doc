`restrict`는 C99 표준에서 도입된 키워드로, 컴파일러에게 포인터가 가리키는 객체에 다른 포인터가 접근하지 않음을 보장하는 힌트를 제공합니다. 이 약속 덕분에 컴파일러는 "다른 포인터를 통해 값이 바뀌었을지 모른다"는 가정을 버리고, 값을 다시 읽지 않거나 루프를 벡터화하는 최적화를 할 수 있습니다. `restrict`는 C 전용 키워드이며 C++ 표준에는 없습니다. GCC와 Clang은 C++에서 `__restrict__`를 확장으로 제공합니다.

### `restrict`의 사용 예시

`restrict` 키워드는 포인터 선언에서 포인터가 가리키는 메모리 영역에 대해 다른 포인터가 접근하지 않음을 보장합니다.

```c
void foo(int* restrict a, int* restrict b, int n) {
    for (int i = 0; i < n; ++i) {
        a[i] += b[i];
    }
}
```

위 예시에서 `a`와 `b` 포인터는 각각 `restrict` 한정자로 선언되어 있습니다. 이는 함수 호출 시 `a` 포인터가 가리키는 메모리 영역에 다른 포인터가 접근하지 않음을 보장합니다. 따라서 컴파일러는 `a[i]`와 `b[i]`가 서로 다른 메모리 위치를 가리킬 것이라는 사실을 알고 있으며, 이에 따라 더 효율적인 코드를 생성할 수 있습니다.

### `restrict`의 제한사항

1. **다른 포인터와의 접근**: `restrict` 한정자가 지정된 포인터가 가리키는 메모리 영역에는 다른 포인터가 접근하지 않아야 합니다. 이 규칙을 어기면 정의되지 않은 동작(undefined behavior)을 초래할 수 있습니다.
   
2. **컴파일러는 검사하지 않는다**: `restrict`는 프로그래머가 컴파일러에게 하는 약속이다. 겹치는 메모리를 넘겨도 컴파일 오류나 경고가 나오지 않고, 최적화된 코드가 틀린 결과를 낼 뿐이다.

### `restrict`의 이점

- **최적화**: 컴파일러가 포인터가 가리키는 객체에 대해 보다 정교하게 최적화를 수행할 수 있습니다. 특히 루프와 같은 반복문에서 `restrict`를 사용하면 성능 향상을 기대할 수 있습니다.
  
- **메모리 접근 패턴 분석**: `restrict`를 사용하면 컴파일러가 포인터의 메모리 접근 패턴을 분석하여 더 효율적인 코드를 생성할 수 있습니다.

### 예시: `restrict`의 효과

다음은 `restrict`를 사용하지 않았을 때와 사용했을 때의 성능 비교 예시입니다.

```c
#include <stdio.h>
#include <time.h>

#define SIZE 100000

void add_arrays(int* a, int* b, int n) {
    for (int i = 0; i < n; ++i) {
        a[i] += b[i];
    }
}

void add_arrays_restrict(int* restrict a, int* restrict b, int n) {
    for (int i = 0; i < n; ++i) {
        a[i] += b[i];
    }
}

int main() {
    static int a[SIZE], b[SIZE];   // static이므로 0으로 초기화된다
    clock_t start, end;

    // Without restrict
    start = clock();
    add_arrays(a, b, SIZE);
    end = clock();
    printf("Without restrict: %.2f seconds\n", (double)(end - start) / CLOCKS_PER_SEC);

    // With restrict
    start = clock();
    add_arrays_restrict(a, b, SIZE);
    end = clock();
    printf("With restrict: %.2f seconds\n", (double)(end - start) / CLOCKS_PER_SEC);

    return 0;
}
```

이 예제는 `add_arrays` 함수와 `add_arrays_restrict` 함수를 호출하여 배열을 더하는 시간을 측정합니다. `add_arrays` 함수는 `restrict`를 사용하지 않고, `add_arrays_restrict` 함수는 `restrict`를 사용합니다. 차이는 최적화 옵션(`-O2` 이상)을 켰을 때만 나타나고, 이 정도 크기의 배열은 실행 시간이 너무 짧아 `clock()`으로는 차이가 보이지 않을 수 있습니다. 확실히 보려면 생성된 어셈블리를 비교하는 편이 낫습니다.

### 요약

- **`restrict`**는 C99 표준에서 도입된 포인터 한정자로, 포인터가 가리키는 메모리 영역에 다른 포인터가 접근하지 않음을 보장합니다.
- **최적화**: 컴파일러가 포인터의 메모리 접근 패턴을 분석하여 더 효율적인 코드를 생성할 수 있도록 합니다.
- **사용 시 주의사항**: `restrict`를 사용할 때는 다른 포인터가 해당 메모리 영역에 접근하지 않아야 하며, 이를 어기면 정의되지 않은 동작을 초래할 수 있습니다.


## 자주 헷갈리는 점: restrict 포인터는 다른 영역을 가리킬 수 없는가?

그렇지 않다. `restrict`는 포인터가 **어디를 가리킬 수 있는지**를 제한하지 않는다. 제한하는 것은 **같은 메모리에 접근하는 경로**다.

- `restrict` 포인터 `p`를 통해 어떤 객체를 수정했다면, 그 포인터가 살아 있는 범위(보통 함수 본문) 안에서는 그 객체를 `p`(또는 `p`에서 계산해 만든 포인터)로만 읽고 써야 한다.
- 이 약속을 지키는 한 `p++`처럼 포인터를 옮기거나 `p[i]`로 다른 요소에 접근하는 것은 자유다.
- 두 `restrict` 포인터가 서로 다른 메모리를 가리키는 것은 정상적인 사용이다.

```c
void bar(int* restrict p1, int* restrict p2) {
    *p1 = 10;
    *p2 = 20;   // 정상: p1과 p2가 서로 다른 객체를 가리키면 아무 문제 없다
}

int main() {
    int x = 5, y = 8;
    bar(&x, &y);    // 정상
    // bar(&x, &x); // 정의되지 않은 동작: 같은 객체를 두 restrict 포인터로 수정한다.
                    // 컴파일러는 이 호출을 막아 주지 않는다.
    return 0;
}
```

표준 라이브러리에서는 `memcpy(void* restrict dest, const void* restrict src, size_t n)`이 대표적인 예다. 두 영역이 겹치면 안 된다는 조건이 `restrict`로 표현되어 있고, 겹칠 수 있을 때는 `restrict`가 없는 `memmove`를 써야 한다.
