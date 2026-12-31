`const`는 변수가 초기화된 후 변경될 수 없음을 나타내는 키워드다. 런타임에 결정되는 값에도 사용할 수 있다.

### 기본 사용
```cpp
const int x = 10; // x는 10으로 초기화되고, 이후 변경 불가
```

### const 멤버 함수
객체를 `const`로 선언하면 해당 객체의 멤버 함수 중 `const`로 선언된 함수만 호출이 가능하다.

```cpp
class Foo {
public:
    int getValue() const { return value; }   // const 객체에서 호출 가능
    void setValue(int v) { value = v; }       // const 객체에서 호출 불가
private:
    int value;
};

const Foo foo;
foo.getValue();   // OK
// foo.setValue(5); // 컴파일 에러
```

### const vs constexpr 비교

| 특성        | `const`             | `constexpr`               |
| --------- | ------------------- | ------------------------- |
| 변동성       | 초기화 후 변경 불가         | 컴파일 타임에 상수 평가 가능          |
| 사용 용도     | 런타임 상수              | 컴파일 타임 상수 및 표현식           |
| 적용 가능성    | 변수, 포인터 등           | 변수, 함수, 클래스 등             |

- `const`는 변수의 불변성을 보장
- `constexpr`는 컴파일 타임에 평가될 수 있는 상수를 정의

자세한 `constexpr` 설명은 [[constexpr]] 참조.
