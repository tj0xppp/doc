```cpp
    const auto longest = std::max_element(strings.begin(), strings.end(),
                                    [](const std::string& a, const std::string& b) {
                                        return a.size() < b.size();
                                    });

  

    std::cout << longest->size() << std::endl;
```
