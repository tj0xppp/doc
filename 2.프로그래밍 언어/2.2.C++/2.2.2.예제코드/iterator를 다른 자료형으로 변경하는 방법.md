```cpp
#include <iostream>
#include <vector>

int main() {
    std::vector<int> vec = {10, 20, 30, 40, 50};
    
    // 벡터의 반복자 선언
    std::vector<int>::iterator it = vec.begin();
    
    // 반복자가 가리키는 값을 int로 변환
    int value = *it;
    
    std::cout << "Iterator points to value: " << value << std::endl;

    return 0;
}
```