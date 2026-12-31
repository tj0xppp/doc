- 함수의 반환값을 사용하지 않으면 경고를 컴파일타임에 경고를 발생 시키는 Attribute
- C++17에서 도입

```c++
[[nodiscard]] int getValue() {
    return 42;
}

void example() {
    getValue(); // ⚠️ 경고 발생: 반환값이 사용되지 않음
}
```