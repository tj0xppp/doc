#### 프로젝트 설정 
##### `Properties` -> `C/C++ Build` -> `Settings` -> `MCU/MPU Post build outputs`
 - `Convert to binary file (-O binary)` 옵션 활성화
 - `Convert to intel Hex file (-O ihex)` 옵션 활성화

##### `Properties` -> `C/C++ Build` -> `Settings` -> `MCU/MPU GCC Compiler`
 - `General` 에서 `Language standard` 설정
 - `Optimization` 에서 `Optimization level`을 `Optimiza (-O1)`로 설정


#### 메모리 설정
-  _FLASH.ld 파일에 아래 코드 추가
```C
user_static_alloc_size = 0x8000;
user_dynamic_alloc_size = 0x8000;
```
 - user_heap_stack 을 아래 코드로 변경 
 ```C
.memory_pool :
{
	. = ALIGN(4);
	PROVIDE ( end = . );
	PROVIDE ( _end = . );
	PROVIDE ( _static_alloc_start_address_ = .);
	. = . + user_static_alloc_size;
	PROVIDE ( _static_alloc_end_address_ = .);
	PROVIDE ( _dynamic_alloc_start_address_ = .);
	. = . + user_dynamic_alloc_size;
	PROVIDE ( _dynamic_alloc_end_address_ = .);
	. = . + _Min_Stack_Size;
	. = ALIGN(4);
} >RAM
```


#### 기본 소스코드 추가
 - `itask`, `wtask`, `thread`, `memory_pool`, `include`, `tim` 이동

