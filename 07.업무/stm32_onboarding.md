# MCU Development 입문

  

## 학습 방향

- 기본

  - 어떻게 활용할 것인가

  - 사용자 입장의 코드

  - SW 알고리즘 측면

- 응용

  - 내부는 어떻게 만들어졌는가

  - 개발자 입장의 코드

  - HW 제어 측면

  

## 환경 설정

- 타겟보드 : A2550 CMS-3P

- MCU : STM32H523

- 개발환경 : STM32Cube IDE

  

## MCU 환경에서 신경써야 할 것들

- 우선순위 배치

  - 긴급하고 짧은 일

  - 일상적이면서 지속되는 일

  - Interrupt level 제약조건 확인

- 다른 level에서 동시접근하는 코드의 보호처리

  

- 메모리 사용량

  

- CPU 사용량

  

## 과제 1. 디버거 접속 / 디버깅로그 출력

- task01/a2550_cms3p/application 프로젝트 import 하기

  

- 빌드 / cms3p 보드에 디버거 접속 / FW 올리기

  

- 기본 동작 확인

  

- 반복적으로 실행이 되는 위치에 디버깅로그 추가

  - printf 사용 → IDE 측 환경설정 방법 확인 필요

  - led를 깜빡이는 지점 / 계측코드 실행지점

  

- 디버깅로그 확인

  - 출력 가능한 메시지 최대량 확인

    - 메시지 양을 늘여가면서 테스트

  - 매우 빈번히 실행되는 위치에 대한 디버깅은 어떻게 하는 게 좋을까?

  

## 과제 2. itask 활용

- task01 프로젝트에 이어서 진행

  

- itask 초기화 및 실행예제 작성

  

- itask 함수 내에서 다시 scheduling 하기

  

- Interrupt level 개념 이해

  

- 서로 다른 interrupt level에서 동작하는 itask 병렬 운영

  

- 낮은 level의 itask가 실행 중인 상태에서 높은 level의 itask가 실행되면 어떻게 되는가?

  

- itask 실행 제약조건 확인

  

## 과제 3. GPIO 활용

- task03/a2550_cms3p/application

  

- GPIO component의 input / output 기능 확인

  

- key 입력 수신

  - itask 활용하여 주기적 입력 확인 (10ms 주기)

  

- LED 제어

  - key 입력을 led 제어로 반영

  

- key 입력 chattering 필터 구현

  - 변경된 값이 일정시간 (회수) 이상 유지될 경우 해당 값을 인정함

  

  

## 과제 4. wtask 활용

- task03에 이어서 진행

  

- wtask 초기화 및 실행예제 작성

  

- wtask 함수 내에서 다시 scheduling 하기

  

- thread 우선순위 level 개념 이해

  

- 서로 다른 level에서 동작하는 wtask 병렬 운영

  

- 낮은 level의 wtask가 실행 중인 상태에서 높은 level의 wtask가 실행되면 어떻게 되는가?

  

- 높은 level의 wtask가 sleep에 들어갈 경우, 낮은 level의 wtask는 어떻게 되는가?

  

- wtask 실행 제약조건 확인 및 위반 테스트

  

- wtask와 itask가 다른 점은 무엇인가?

  

- key 입력 및 led 제어를 wtask 기반으로 작성

  - led 출력신호를 scope로 확인

  - itask 버전과 출력양상이 어떻게 다른지 확인

  - 다음 입력 기다리는 방식 두 가지 테스트

    - wtask 내에서 scheduling으로 다음 입력을 기다리기

    - thread_sleep을 사용하여 다음 입력 기다리기

    - 두 버전의 차이점은 무엇인가?

  

## 과제 5. 설정항목 추가 및 통신맵 추가

- task03에 이어서 진행

  

- key_polarity_setup 추가

  - int16_t polarity 항목 보유

  - flash에 저장/복구되도록 함

  

- key_polarity_setup 적용

  - key 입력 및 led 출력코드에서 사용

  - polarity가 0일 경우, 기존과 동일

  - polarity가 1일 경우 key 입력의 반전값을 led로 출력

  

- register map에 key_polarity_setup get/set 주소 추가

  

- A2500의 dsp_test를 통해, 추가된 setup의 get/set 테스트

  

## 과제 6. lcd 화면 페이지 구현

- task03에 이어서 진행

  

- key 입력회수 카운터 추가

  

- 계측페이지에 화면 추가

  - key 입력회수를 출력하는 페이지 추가

  - Fundamental 전류 / 무효전력 화면 추가

  

- 설정페이지 화면 추가

  - key polarity setup 설정변경 기능

  

## 과제 7. 인터럽트 레벨 간 데이터 보호

- priority_control.h 활용

  

- 보호구간 지정 및 임시해제 활용

  

## 과제 8. 인터럽트/Thread 간 데이터 보호

- priority_control.h 활용

  

- Thread는 16레벨 interrupt라 가정

  

- Thread가 protect 상태에서 잠드는 일이 없도록 설계

  

## 과제 9. Thread 간 데이터 보호

- Mutex 활용

  

- priority_control 활용

  

- 낮은 우선순위의 thread가 자원을 오래 점유하지 않도록 할 것

  

## Memory pool 활용

- Dynamic / Static alloc

  

- Dynamic 활용 방식

  - 일시적으로 큰 버퍼 필요 시 할당/사용/해제

  

- 사용 제약조건

  

## CRC 연산기능 활용

  
  

## Host access protocol 구현

- Write and Read 재구현

  

- Quick scan 재구현

  

## Print log를 활용한 디버깅 기법

  
  

## LCD segment 제어기능 구현

  
  

## I2C를 이용한 LCD driver 제어 구현

  
  

## Cycle/Frame 계측 연산을 float 연산으로 변경

- Cycle 연산 중간단계 및 결과값을 float32/64로 진행

  

- 기존 연산코드는 그대로 두고, float 연산으로 구현된 함수 추가

  

- cycle 연산 결과물에 float 결과값을 추가

  

- 기존 연산코드의 결과값와 비교

  

- Frame 연산 시, Cycle 연산 float 결과물 활용

  

## Calibration 항목 추가

  

## I2C 계층 구현

  

## RS485 계층 구현

  

## UART 계층 구현