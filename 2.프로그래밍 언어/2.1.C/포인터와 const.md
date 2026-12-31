- 포인터 변수를 `상수화(const)`할때는 `const` 키워드의 위치에 따라 상수화할 대상이 달라진다.

##### const (자료형)\*
```cpp
#include <stdio.h>

int main(void)
{
	int a = 10;
	const int *aptr = &a;

	 a = 20;
	 *aptr = 20; // Complie error

	return 1;
}
```

```cpp
*aptr = 20;
```
- 변수 `a`를 가리키는 포인터 변수 `aptr`이 const로 지정되어 있기 때문에 위 코드는 컴파일 에러가 발생한다.
- 여기서 `const int*`는 포인터 변수 `aptr`이 가리키는 값을 변경할 수 없다는 의미


##### (자료형) \*const
```cpp
#include <stdio.h>

int main(void)
{
	int a = 10;
	int b = 20;
	int *const aptr = &a;

	a = 1;
	aptr = &b; // Complie error

	return 1;
}
```

```cpp
int *const aptr;
```
- `상수 포인터` 선언을 의미, 상수 포인터란 포인터 자체가 변경될 수 없음을 의미한다.

```cpp
aptr = &b;
```
- 상수 포인터가 가리키는 주소는 변경할 수 없다.
- 단, 상수 포인터 가리키는 주소의 값(변수 `a`의 값)은 변경할 수 있다.


| 포인터 변수와 `const`위치    |                                 |
| -------------------- | ------------------------------- |
| const int \*ptr = &a | \*ptr 상수화 = 포인터 변수가 가리키는 값을 상수화 |
| int \*const ptr = &a | ptr 상수화 = 포인터 변수 자체를 상수화        |


