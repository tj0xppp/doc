`#include <iostream>`을 추가하면:

1. **정적 전역 객체(`std::ios_base::Init`)가 포함됨**
2. **로케일(locale) 시스템이 자동으로 포함됨**
3. **예외 처리 코드(`std::exception`, `std::throw_bad_alloc()`)가 추가됨**
4. **C++ 동적 메모리 관련 코드가 포함됨 (`new`, `delete`, `malloc`)**
5. **전체 `libstdc++_nano.a`의 대부분이 링크됨 → `.hex` 파일 크기 급증 (400KB 이상)**

### 🚀 **STM32에서 C++을 사용할 때 주의할 점**

✅ `iostream`, `std::string` 사용 지양  
✅ `newlib-nano` 활성화 (`--specs=nano.specs`)  
✅ 예외 처리 및 RTTI 비활성화 (`-fno-exceptions -fno-rtti`)  
✅ `printf()` 또는 `sprintf()` 사용 권장