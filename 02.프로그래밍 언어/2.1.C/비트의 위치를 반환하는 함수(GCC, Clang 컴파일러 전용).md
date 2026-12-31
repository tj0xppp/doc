```C
#include <stdio.h>

int main() {
    unsigned int a = 1 << 2; // Pin 번호 2를 bit 값으로 변환 (00000100)

    int pin = __builtin_ctz(a); // 2 반환
    printf("Pin number: %d\n", pin);

    return 0;
}

```
