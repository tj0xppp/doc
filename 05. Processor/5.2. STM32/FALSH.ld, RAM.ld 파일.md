#### FLASH.ld
- 프로그램이 `Flash memory`에서 실행될 때의 `Memory map`을 정의한 파일이다.
- 코드(`.text`)와 초기화된 데이터(`.data`)는 Flash memory에 배치된다.
- 초기화 되지 않은 데이터(`.bss`)는 RAM에 배치된다.
- boot시점에 `.data` 섹션은 Flash 에서 RAM으로 복사되고, `.bss` Section은 RAM에서 초기화 된다.

#### RAM.ld
- 프로그램이 `RAM`에서 직접 실행될 때의 `Memory map`을 정의한 파일이다.
- Flash를 사용하지 않거나 디버깅중에 프로그램을 RAM에 로드하고 실행할 때 사용된다.
- `.text`, `.data`, `.bss` 모두 RAM에 배치된다.

#### 파일이 두 개로 나눠진 이유?
##### 1. 운영 모드에 따른 차이
- 일반 운영 : `Flash`에서 프로그램이 실행되는 경우
- 디버깅 또는 테스트 : 프로그램이 `RAM`에서 실행되는 경우 `RAM.ld`파일이 사용된다.

