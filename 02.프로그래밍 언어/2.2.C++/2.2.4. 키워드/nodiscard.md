- C++17에 도입된 컴파일러 어트리뷰트
- 변환값을 무시하면 컴파일러가 경고를 출력하도록 하는 기능을 제공

```C++
#include <iostream>

[[nodiscard]] int compute() {
	return 42;
}

int main() {
	compute() // 반환값을 사용하지 않음, 즉 반환값을 무시함.
}
```

- `compute()` 함수가 값을 반환하고 있지만 사용하지 않기 때문에 아래와 같은 경고 발생
```bash
warning: ignoring return value of ‘int compute()’, declared with attribute ‘nodiscard’
```
