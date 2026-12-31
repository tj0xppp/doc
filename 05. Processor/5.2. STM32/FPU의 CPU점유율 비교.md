### 1. FPU(Floating Point Unit) 의 3가지 상태(disable/softfp/enable) 
- Project Properties -> C/C++ Build -> Settings -> Tool Settings -> MCU/MPU Settings
- CMSIS DSP 라이브러리도 동일한 설정으로 변경하고 컴파일한 `.a`파일을 사용해야 한다.
- 설정이 일치하지 않을 경우 컴파일 에러 발생
- [[#FPv5]] 규격의 [[#SP]]만 지원하고 D 레지스터는 16개([[#D16]]) 제공되는 FPU 

|         | unit        | ABI                                           |
| ------- | ----------- | --------------------------------------------- |
| Disable | None        | Software implementation (-mfloat-abi=soft)    |
| Softfp  | FPv5-SP-D16 | Mix HW/SW implementation (-mfloat-abi=softfp) |
| Enable  | FPv5-SP-D16 | Hardware implementation (-mfloat-abi=hard)    |

### 2. CPU 점유율
- 현재 CMS_3P 기준

|         | CPU usage   |
| ------- | ----------- |
| Disable | 22.9%~23.4% |
| Softfp  | 23.4%~23.9% |
| Enable  | 26.4%~26.6% |
- 정확한 테스트를 위해서는 계측에서 사용하는 `q31_t/q15_t` 타입을 `float`으로 변경 후 확인 필요함.
#### FPU Enable에서 CPU 점유율이 올라가는 이유
- 현재 코드는 대부분 fixed-point(Q15/Q31)라 FPU로 얻는 연산 이득은 거의 없는데, FPU 활성화로 인해 인터럽트/태스크 전환 시 FP 컨텍스트 스태킹·복원(또는 관련 검사) 오버헤드가 추가되어 CPU 사용량이 증가한다.

#### FPU Disable 에서 CPU 점유율이 줄어드는 이유
- fixed-point 연산 성능은 그대로 인데 FPU 관련 FP 컨텍스트 저장·복원 오버헤드가 사라져 예외/컨텍스트 스위칭 비용이 줄어 CPU 점유율이 감소한다.


### 3. Mix HW/SW(softfp)
- 연산은 FPU(HW)로 하되, 호출 규약(함수 인자/리턴 전달)은 소프트웨어(정수 레지스터/스택) 방식으로 한다.
- 
#### HW(FPU)가 하는 일 
- 컴파일러가 FPU 명령을 쓸 수 있으면(예: `-mfpu=fpv5-sp-d16`)  
    `float` 연산을 **VFP/FP 명령어**로 생성한다.
    - 예: `vadd.f32`, `vmul.f32`, `vmla.f32`, `vcvt...` 같은 것들
- 즉 *_실제 산술 연산(+, -, _, /, 변환 등)__ 은 하드웨어 FPU가 처리한다.
- 단, 코드가 실행되려면 **런타임에서 FPU 사용이 허용(CPACR 설정 등)** 되어 있어야 한다. (안 되어 있으면 UsageFault 등)
- 
#### SW(softfp ABI)가 하는 일
- softfp에서 “SW”는 **부동소수점 연산을 소프트웨어로 한다는 의미가 아니라**, 아래를 의미한다.

##### (A) 함수 호출 시 인자/리턴 전달 방식
- `softfp`는 **float 인자/리턴을 FPU 레지스터(S0~)로 주고받지 않는다.**
- 대신 **일반 정수 레지스터(R0~R3)와 스택**으로 전달한다.
- 그래서 **softfp로 빌드된 라이브러리(또는 다른 오브젝트)** 와도 링크/호출이 ABI 충돌 없이 됩니다.
    
##### (B) “FPU가 못 하는 것”은 라이브러리(소프트웨어) 도움
- 예를 들어, `double`(DP)이거나, 특정 함수가 FPU를 못 쓰게 빌드되었거나, 연산이 라이브러리 호출로 구현되는 경우(특히 나눗셈/특수함수 등 최적화 설정에 따라) 이런 경우에는 **컴파일러가 libgcc/newlib 같은 라이브러리 루틴(소프트웨어 구현)** 을 호출할 수 있다.
- “softfp라서 무조건 SW로 계산한다”는 뜻은 아니다.


### 4. 용어 설명
#### FPv5-SP-D16
##### FPv5
- ARM의 **Floating-Point 아키텍처 버전 5**를 따른다는 뜻이다. (ARMv8-M 계열에서 쓰는 FPU 규격 이름으로 자주 보인다.)
##### SP
- Single Precision
- 32bit 부동 소수점(float)만 하드웨어로 처리한다, 64bit 부동 소수점은(64bit, Double Precision)은 FPU가 아니라 보통 소프트웨어로 처리된다.
##### D16
- FPU가 사용하는 부동 소수점 레지스터 개수
- 총 16개의 D 레지스터(D0~D15)가 있다는 뜻이고 float관점에서는 보통 32개의 S레지스터(S0~S31)로 표현되기도 한다.(D 레지스터 1개 = S 레지스터 2개 매핑)

