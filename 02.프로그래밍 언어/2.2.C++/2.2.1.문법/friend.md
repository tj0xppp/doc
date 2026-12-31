`friend` 키워드는 C++에서 클래스 또는 함수가 다른 클래스의 비공개(private) 및 보호(protected) 멤버에 접근할 수 있도록 허용하는 특수한 키워드다.
이를 통해 클래스의 캡슐화를 유지하면서도 특정 클래스나 함수가 클래스 내부의 비공개 멤버에 접근할 수 있도록 예외를 제공한다.

### `friend` 키워드의 사용

1. **Friend 함수**: 클래스 외부에 정의된 함수가 클래스의 비공개 멤버에 접근할 수 있도록 허용한다.
2. **Friend 클래스**: 하나의 클래스가 다른 클래스의 모든 비공개 및 보호 멤버에 접근할 수 있도록 허용한다.

### 예제 1: Friend 함수

```cpp
#include <iostream>

class MyClass {
private:
    int secret;

public:
    MyClass(int s) : secret(s) {}

    // friend 함수 선언, class에 선언되어 있지 않고 외부에 선언된 함수에 해당 class 객체의 private 및 protected에 접근을 허용
    friend void showSecret(const MyClass &obj);
};

// friend 함수 정의, 함수 안에서 MyClass 객체의 private 및 protected에 접근 가능하다.
void showSecret(const MyClass &obj) {
    std::cout << "The secret is: " << obj.secret << std::endl;
}

int main() {
    MyClass obj(42);
    showSecret(obj);  // 비공개 멤버에 접근 가능
    return 0;
}
```

이 예제에서 `showSecret` 함수는 `MyClass` 클래스의 비공개 멤버인 `secret`에 접근할 수 있습니다.

### 예제 2: Friend 클래스

```cpp
#include <iostream>

class MyClass {
private:
    int secret;

public:
    MyClass(int s) : secret(s) {}

    // Friend 클래스 선언
    friend class FriendClass;
};

class FriendClass {
public:
    void showSecret(const MyClass &obj) { 
        std::cout << "The secret is: " << obj.secret << std::endl; // 해당 Class는 MyClass안에서 friend class로 선언되어 있기 때문에 
        // MyClass의 private 및 protected에 접근 가능
    }
};

int main() {
    MyClass obj(42);
    FriendClass friendObj;
    friendObj.showSecret(obj);  // 비공개 멤버에 접근 가능
    return 0;
}
```

이 예제에서 `FriendClass` 클래스는 `MyClass` 클래스의 비공개 멤버인 `secret`에 접근할 수 있습니다.

### 주의 사항

1. **캡슐화의 침해**: `friend` 키워드를 사용하면 캡슐화가 약화될 수 있습니다. 따라서 꼭 필요한 경우에만 사용해야 합니다.
2. **모듈 간 의존성 증가**: `friend` 키워드를 많이 사용하면 클래스 간의 의존성이 증가할 수 있습니다. 이는 코드의 유지 보수성을 떨어뜨릴 수 있습니다.
3. **다른 대안 고려**: `friend` 키워드를 사용하기 전에, public getter/setter 함수나 접근자 함수를 사용하는 등의 다른 설계 방안을 고려해 보세요.

### 요약

- `friend` 키워드는 특정 함수나 클래스가 다른 클래스의 비공개 및 보호 멤버에 접근할 수 있도록 허용합니다.
- **Friend 함수**는 클래스 외부 함수가 클래스의 비공개 멤버에 접근할 수 있도록 합니다.
- **Friend 클래스**는 한 클래스가 다른 클래스의 모든 비공개 및 보호 멤버에 접근할 수 있도록 합니다.
- `friend` 키워드를 사용하면 캡슐화가 약화될 수 있으므로 신중하게 사용해야 합니다.

네, `friend` 키워드를 사용하면 다른 클래스나 함수가 해당 클래스의 `private` 멤버 함수에 접근할 수 있습니다. `friend`로 선언된 함수나 클래스는 해당 클래스의 모든 멤버(즉, `private` 및 `protected` 멤버 포함)에 접근할 수 있는 특별한 권한을 갖습니다.

아래는 `friend` 키워드를 사용하여 `private` 멤버 함수에 접근하는 예제입니다.

### 예제: Friend 함수가 private 멤버 함수에 접근

```cpp
#include <iostream>

class BankAccount {
private:
    double balance;

    // private 멤버 함수
    double calculateInterest() const {
        double interestRate = 0.05;  // 5% 이자율
        return balance * interestRate;
    }

public:
    BankAccount(double initialBalance) : balance(initialBalance) {}

    // Friend 함수 선언
    friend void addAnnualInterest(BankAccount &account);
};

// Friend 함수 정의
void addAnnualInterest(BankAccount &account) {
    double interest = account.calculateInterest();  // private 멤버 함수에 접근
    account.balance += interest;
}

int main() {
    BankAccount account(1000.0);  // 초기 잔액 $1000
    addAnnualInterest(account);   // Friend 함수를 통해 이자 추가
    std::cout << "Balance after interest: $" << account.balance << std::endl;  // private 멤버에 직접 접근
    return 0;
}
```

### 코드 설명

1. **클래스 정의**: `BankAccount` 클래스는 `private` 멤버 변수 `balance`와 `private` 멤버 함수 `calculateInterest`를 포함합니다.
   
2. **Friend 함수 선언**: `addAnnualInterest` 함수는 `BankAccount` 클래스의 `friend`로 선언되어 있습니다. 이로 인해 `addAnnualInterest` 함수는 `BankAccount` 클래스의 `private` 멤버 함수 및 변수에 접근할 수 있습니다.

3. **Friend 함수 정의**: `addAnnualInterest` 함수는 `BankAccount` 객체를 매개변수로 받아, `calculateInterest` 함수를 호출하여 이자를 계산하고 이를 잔액에 더합니다.

4. **main 함수**:
    - `BankAccount` 객체를 생성하고 초기 잔액을 $1000으로 설정합니다.
    - `addAnnualInterest` 함수를 호출하여 이자를 추가합니다. 이 과정에서 `calculateInterest` 함수와 `balance` 멤버 변수에 접근합니다.
    - 최종 잔액을 출력합니다.

이 예제에서 `addAnnualInterest` 함수는 `BankAccount` 클래스의 `friend`로 선언되어 있기 때문에, `private` 멤버 함수 `calculateInterest`와 `private` 멤버 변수 `balance`에 접근할 수 있습니다.

### 예제: Friend 클래스가 private 멤버 함수에 접근

```cpp
#include <iostream>

class BankAccount {
private:
    double balance;

    // private 멤버 함수
    double calculateInterest() const {
        double interestRate = 0.05;  // 5% 이자율
        return balance * interestRate;
    }

public:
    BankAccount(double initialBalance) : balance(initialBalance) {}

    // Friend 클래스 선언
    friend class AccountManager;
};

class AccountManager {
public:
    void addAnnualInterest(BankAccount &account) {
        double interest = account.calculateInterest();  // private 멤버 함수에 접근
        account.balance += interest;
    }

    void showBalance(const BankAccount &account) {
        std::cout << "Balance: $" << account.balance << std::endl;  // private 멤버 변수에 접근
    }
};

int main() {
    BankAccount account(1000.0);  // 초기 잔액 $1000
    AccountManager manager;
    manager.addAnnualInterest(account);  // Friend 클래스 메서드를 통해 이자 추가
    manager.showBalance(account);        // Friend 클래스 메서드를 통해 잔액 출력
    return 0;
}
```

### 코드 설명

1. **Friend 클래스 선언**: `AccountManager` 클래스는 `BankAccount` 클래스의 `friend`로 선언되어 있습니다. 이로 인해 `AccountManager` 클래스의 모든 멤버 함수는 `BankAccount` 클래스의 `private` 멤버 함수 및 변수에 접근할 수 있습니다.

2. **Friend 클래스 메서드 정의**:
    - `addAnnualInterest` 메서드는 `BankAccount` 객체의 `private` 멤버 함수 `calculateInterest`를 호출하여 이자를 계산하고 이를 잔액에 더합니다.
    - `showBalance` 메서드는 `BankAccount` 객체의 `private` 멤버 변수 `balance`를 출력합니다.

3. **main 함수**:
    - `BankAccount` 객체를 생성하고 초기 잔액을 $1000으로 설정합니다.
    - `AccountManager` 객체를 생성하여 `addAnnualInterest` 메서드를 호출하고, `showBalance` 메서드를 통해 잔액을 출력합니다.

이 예제에서 `AccountManager` 클래스는 `BankAccount` 클래스의 `friend`로 선언되어 있기 때문에, `private` 멤버 함수와 변수에 접근할 수 있습니다.

### 요약

- `friend` 키워드를 사용하면 다른 클래스나 함수가 해당 클래스의 `private` 및 `protected` 멤버에 접근할 수 있습니다.
- `friend` 함수와 `friend` 클래스 모두 `private` 멤버 함수 및 변수에 접근할 수 있습니다.
- `friend` 키워드를 사용하는 것은 클래스 간의 높은 결합도를 초래할 수 있으므로 신중하게 사용해야 합니다.