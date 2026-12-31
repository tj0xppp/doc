- 문자열을 입력 stream([[../2.2.1.문법/C++에서 표준 입출력(cout, cin)|C++에서 표준 입출력(cout, cin)]], `std::cin`)처리할 수 있게 해주는 Class다. `<sstream>`에 포함되어 있다.
- 문자열을 데이터 소스로 사용해 입력 stream처럼 문자열을 처리할 수 있다.
- `std::cin`과 비슷한 방식으로 데이터를 읽을 수 있고, 공백(Space)이나 사용자가 지정한 구분자를 기준으로 문자열을 Parsing할 수 있다.
- 기본 구분자는 공백(space)이다.

##### istringstream 예제 코드
```cpp
#include <iostream>
#include <sstream>

int main()
{
    std::string data = "123 456 789";
    std::istringstream iss(data);

    int a, b, c;

    iss >> a >> b >> c;
    std::cout << "a : " << a << " b : " << b << " c : " << c << std::endl;
    printf("%d\n", a);
    
    return 0;
}
```

- `std::string`으로 문자열 생성
```cpp
std::string data = "123 456 789";
```

- `std::istringstream` 클래스의 객체 iss를 생성하고 문자열을 stream으로 초기화
```cpp
std::istringstream iss(data);
```

- iss에서 데이터를 읽어와 저장
- `std::cin`과 동일한 방법으로 데이터를 읽어온다.
```cpp
int a, b, c;
iss >> a >> b >> c;
```

- 실행 결과
```cpp
>>a : 123 b : 456 c : 789
```
##### 구분자 변경하기(std::getline)
[[../2.2.1.문법/C++에서 표준 입출력(cout, cin)|C++에서 표준 입출력(cout, cin)]]에서 설명하고 있는 `std::getline`과 조합해 구분자를 변경할 수 있다.
```cpp
#include <iostream>
#include <sstream>

int main()
{
	std::string data = "123,456,789";
	std::istringstream iss(data);
	std::string num_str;

	while(std::getline(iss, num_str, ',')) {
		std::cout << num_str << std::endl;
	}

	return 1;
}
```
- `','`를 구분자로 지정해 iss에 저장된 문자열을 분리해 `num_str`에 저장
- `iss`에 저장된 문자열의 끝에 도달할 때 까지 반복

- 실행 결과
```cpp
123
456
789
```

