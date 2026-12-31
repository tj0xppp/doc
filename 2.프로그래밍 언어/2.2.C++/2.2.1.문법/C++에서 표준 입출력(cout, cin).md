### cout
### cin
#### `cin`을 통해 문자열 입력 받기
```cpp
#include <iostream>

int main()
{
	std::string str;

	std::cout << "Enter a string" << std::endl;
	std::cin >> str; // 공백(space)전까지 문자를 입력받는다.
	std::cout << str; // 입력받은 문자를 출력

	return 1;
}
```

- **실행 결과**
```cpp
>>Enter a string
>>Hello world
>>Hello
>>
```

- `cin`을 통한 문자열 입력에서 `공백(space)`은 구분자로 인식되어 "Hello" 까지만 저장된다.
- 공백을 포함해 `Enter`를 입력하기 전까지 모든 문자를 입력 받기 위해서는 `std::getline`을 사용한다.

#### std::getline
입력 stream으로 부터 한 줄의 문자열을 읽어오는데 사용된다. 구분자가 입력될 때 까지 문자를 저장
```cpp
std::istream& getline(std::istream& is, std::string& str, char delim = '\n');
```
- `std::istream& is` : 입력 스트림, `std::cin`, `std::ifstream`, `std::istringstream`([[../2.2.3.STL(표준 템플릿 라이브러리)/istringstream|istringstream]]) 등
- `std::string& str` : 입력된 문자열을 저장할 변수(`std::string`)
- `char delim` : 구분자, 기본값은 `\n`을 사용한다.
- 데이터를 정상적으로 읽으면 `true` 데이터(파일) 끝에 도달하거나 데이터를 읽기에 실패하면 `false`를 `return`

```cpp
#include <iostream>

int main()
{
	std::string str;

	std::cout << "Enter a string" << std::endl;
	std::getline(std::cin, str);
	std::cout << str << std::endl;

	return 1;
}
```

- 실행 결과
```cpp
>>Enter a string
>>Hello world
>>Hello world
>>
```

- `std::cin` 입력 stream으로 구분자 `\n`를 입력 받을 때 까지 문자를 입력 받아서 출력 

