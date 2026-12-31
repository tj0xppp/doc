`map`은 기본적으로 `key` 를 기준으로 정렬된다. `value`를 기준으로 정렬하기 위해서는 `map`의 내용을 `vector`로 옮긴 다음에 `vector`를 값 기준으로 정렬해 사용해야 한다. 

```cpp
#include <iostream>
#include <map>
#include <vector>
#include <algorithm>

// 첫 번째 요소(값)를 기준으로 정렬하는 함수 객체
bool value_comparator(const std::pair<int, int>& a, const std::pair<int, int>& b) {
    return a.second < b.second;
}

int main() {
    // 예제 맵: 키-값 쌍
    std::map<int, int> my_map = {
        {1, 40},
        {2, 10},
        {3, 30},
        {4, 20}
    };
    
    // 맵 내용을 벡터로 복사
    std::vector<std::pair<int, int>> vec(my_map.begin(), my_map.end());
    
    // 값을 기준으로 벡터 정렬
    std::sort(vec.begin(), vec.end(), value_comparator);
    
    // 정렬된 결과 출력
    for (const auto& elem : vec) {
        std::cout << "Key: " << elem.first << ", Value: " << elem.second << '\n';
    }

    return 0;
}
```


10번째 줄에 있는 함수에서 pair의 자료형 타입을 변경하면 다양한 형태의 자료형을 사용 할 수 있다. 
```cpp
bool value_comparator(const std::pair<int, string>& a, const std::pair<int, string>& b) {
    return a.second < b.second;
}
```

위와 같이 수정하면 `key`는 `int`형 `value`는 `string` 형이 된다. 