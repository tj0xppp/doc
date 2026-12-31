## `noexcept`란?

`noexcept`는 C++11에서 도입된 **함수가 예외를 던지지 않음을 나타내는** 키워드입니다.  
컴파일러가 이를 기반으로 최적화를 수행하고, 예외 안정성을 보장하는 데 도움을 줍니다.

---

## 1. **기본적인 사용법**

### (1) `noexcept` 선언된 함수

```cpp
void foo() noexcept {
    // 이 함수는 예외를 던지지 않음
}

void bar() {
    foo(); // 정상 호출 (예외 없음)
}
```

→ `foo()` 함수는 예외를 절대 던지지 않겠다고 선언하였음.

### (2) `noexcept`가 없는 함수

```cpp
void mightThrow() {
    throw std::runtime_error("Error!"); // 예외 발생 가능
}
```

→ `mightThrow()` 함수는 예외를 던질 수 있음.

---

## 2. **`noexcept`와 예외 처리**

### (1) `noexcept` 함수에서 예외를 던지면?

`noexcept`로 선언된 함수가 예외를 던지면, **프로그램이 즉시 `std::terminate()`를 호출**하여 종료됩니다.

```cpp
void foo() noexcept {
    throw std::runtime_error("Error!"); // ❌ 런타임 에러 발생
}

int main() {
    foo(); // 프로그램 강제 종료됨
}
```

**📌 예외를 던지는 `noexcept` 함수의 동작**

- `try-catch`로 잡을 수 없음.
- `std::terminate()`가 호출되면서 프로그램이 강제 종료됨.

---

## 3. **`noexcept`의 주요 사용처**

### (1) **소멸자(Destructor)에 `noexcept` 적용**

소멸자는 예외를 던지지 않는 것이 일반적이므로, C++11부터 소멸자는 따로 적지 않아도 자동으로 `noexcept`로 취급됨.

```cpp
class Test {
public:
    ~Test() noexcept {
        // 안전한 정리 작업 수행
    }
};
```

**✅ 소멸자가 `noexcept`이면**

- **최적화가 가능**해짐
- 스택을 되감는 도중(다른 예외를 처리하는 중)에 소멸자가 또 예외를 던져 `std::terminate()`가 호출되는 상황을 막을 수 있음

만약 소멸자가 예외를 던질 가능성이 있으면 **명시적으로 `noexcept(false)`로 선언해야 함.**

```cpp
class Test {
public:
    ~Test() noexcept(false) { // 예외 던질 가능성 있음
        throw std::runtime_error("Error in destructor!");
    }
};
```

---

### (2) **`std::move()`와 `noexcept`**

- STL 컨테이너는 **예외가 발생하지 않는 이동 연산자**(`noexcept` 적용 여부)를 기준으로 동작함.
- 이동 연산이 `noexcept`이면 **더 빠른 이동이 가능**.

```cpp
class MyClass {
public:
    MyClass(MyClass&&) noexcept = default; // 이동 생성자에 noexcept 적용
};
```

**📌 `noexcept`가 없을 경우**

- `std::vector<MyClass>`와 같은 STL 컨테이너가 복사를 사용할 수도 있음.
- 성능이 저하될 가능성이 있음.

---

### (3) **`noexcept` 조건부 적용**

`noexcept`는 조건을 붙여 사용할 수도 있음.

```cpp
template <typename T>
void swap(T& a, T& b) noexcept(noexcept(a.swap(b))) {
    a.swap(b);
}
```

- `noexcept(a.swap(b))`는 `a.swap(b)`가 `noexcept`인지 확인하여,
    - 예외를 던지지 않으면 `noexcept`
    - 예외를 던질 가능성이 있으면 `noexcept(false)`

즉, 예외를 던지지 않는 경우에만 `noexcept`를 적용하는 **스마트한 코드**를 작성할 수 있음.

---

## 4. **`noexcept`와 성능 최적화**

컴파일러는 `noexcept`를 기반으로 여러 가지 **최적화(optimization)**를 수행할 수 있음.

- **예외 검사 코드 제거** → 실행 속도 향상
- 예외 처리용 테이블이 줄어 코드 크기 감소
- **STL 컨테이너에서 더 빠른 이동(move) 가능**

즉, 성능 최적화를 위해서는 **가능한 한 `noexcept`를 적극적으로 활용하는 것이 좋음.**

---

## 5. **`noexcept`와 `throw()` 차이점**

C++98에서는 `throw()`를 사용하여 예외가 발생하지 않음을 선언했지만,  
C++11 이후부터는 `noexcept`가 이를 대체함.

```cpp
void oldFunction() throw();  // C++98 스타일
void newFunction() noexcept; // C++11 이후 스타일
```

📌 **차이점**

- `throw()`는 **예외를 던지면 `std::unexpected()`가 호출됨.**
- `noexcept`는 **예외를 던지면 `std::terminate()`가 호출됨.**
- `throw()`는 C++11에서 사용 중단(deprecated)되었고, C++17에서는 `noexcept`와 같은 뜻으로 바뀌었으며, C++20에서 삭제됨.

> MCU 펌웨어처럼 `-fno-exceptions` 옵션으로 예외를 끄고 빌드하면 `throw`를 쓸 수 없으므로 모든 함수가 사실상 예외를 던지지 않는다. 이 경우에도 이동 생성자에 `noexcept`를 붙여 두면 `std::vector` 같은 컨테이너가 복사 대신 이동을 선택한다.

---

## 6. **정리**

✅ `noexcept`는 **함수가 예외를 던지지 않음을 명시**하는 키워드  
✅ 예외 발생 시 **`std::terminate()` 호출** (예외를 잡을 수 없음)  
✅ **소멸자, 이동 연산자, STL 컨테이너에서 필수적**  
✅ **컴파일러 최적화를 유도**하여 성능 개선  
✅ `throw()` 대신 `noexcept` 사용 (C++11 이후)

**🚀 결론: 가능하면 `noexcept`를 적극적으로 활용하여 코드 안정성과 성능을 높이자!**