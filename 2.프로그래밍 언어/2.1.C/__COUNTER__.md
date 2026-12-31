- 컴파일러에서 제공하는 매크로 확장 시 증가하는 정수 상수
- 각 호출마다 0부터 시작해서 1 씩 증가
- 매크로가 확장되는 위치 기준으로 전역적으로 증가 
- 사용 목적 : 고유 ID 생성, 배열 인덱스, 정렬 우선순위, 섹션 분류 등 


---

## 🔍 매크로 원문

```c
#define DEFINE_SETUP(name) \
    const int SETUP_ID_ ## name = __COUNTER__;

#define SETUP_ID_NUM __COUNTER__

#define DECLARE_SETUP(name) \
    extern const int SETUP_ID_ ## name;
```

---

## ✅ 1. `DEFINE_SETUP(name)`

```c
#define DEFINE_SETUP(name) \
    const int SETUP_ID_ ## name = __COUNTER__;
```

### 📌 기능

- 매크로를 호출할 때마다 `SETUP_ID_이름`이라는 **전역 상수 정수**를 정의합니다.
    
- 이 정수의 값은 `__COUNTER__`에 의해 **고유하게 증가**됩니다.
    

### 📌 예시

```c
DEFINE_SETUP(foo);
DEFINE_SETUP(bar);
```

위 코드는 컴파일 시 다음과 같이 확장됩니다:

```c
const int SETUP_ID_foo = 0;
const int SETUP_ID_bar = 1;
```

> `__COUNTER__`는 매크로가 확장될 때마다 전역적으로 증가하는 컴파일러 제공 상수입니다.

---

## ✅ 2. `SETUP_ID_NUM`

```c
#define SETUP_ID_NUM __COUNTER__
```

### 📌 기능

- 지금까지 `__COUNTER__`가 호출된 횟수를 알려줍니다.
    
- 즉, `DEFINE_SETUP()` 매크로가 몇 번 쓰였는지 카운트할 수 있습니다.
    

### 📌 예시

```c
DEFINE_SETUP(foo); // __COUNTER__ == 0
DEFINE_SETUP(bar); // __COUNTER__ == 1
int total_setup = SETUP_ID_NUM;  // __COUNTER__ == 2 → total_setup == 2
```

---

## ✅ 3. `DECLARE_SETUP(name)`

```c
#define DECLARE_SETUP(name) \
    extern const int SETUP_ID_ ## name;
```

### 📌 기능

- 다른 소스 파일에서 정의된 `SETUP_ID_foo` 등을 참조할 수 있도록 외부 선언을 해주는 매크로입니다.
    

### 📌 예시

```c
// 다른 파일에서
DECLARE_SETUP(foo);

// 확장 후
extern const int SETUP_ID_foo;
```

> 즉, `DEFINE_SETUP(foo)`가 A.c에 있을 때,  
> B.c에서 `DECLARE_SETUP(foo)`를 사용하면 전역 ID를 공유할 수 있습니다.

---

## 🔚 정리

|매크로|설명|
|---|---|
|`DEFINE_SETUP(name)`|고유 ID를 갖는 전역 상수를 정의함 (`SETUP_ID_name`)|
|`SETUP_ID_NUM`|현재까지 몇 개의 setup이 정의되었는지 알 수 있음|
|`DECLARE_SETUP(name)`|외부에서 정의된 setup ID를 참조할 수 있게 함|

---

이 매크로 세트는 **고정된 순서대로 실행해야 하는 setup 블록**이나 **등록된 핸들러**에 고유한 번호를 부여하고, 전체 개수를 관리하려는 용도로 자주 사용됩니다.

필요하시다면 이 ID들을 기반으로 배열을 자동 생성하거나, 섹션 기반 실행 구조 (`.init_array`)로 확장하는 예제도 제공해드릴 수 있습니다.