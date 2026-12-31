SysTick을 FreeRTOS에서 사용해 TimeBase Source를 TIM6, 7 중 선택해야 하는 경우 interrupt 우선순위는 `configLIBRARY_MAX_SYSCALL_INTERRUPT_PRIORITY` 보다 높은 우선순위로 지정해야 한다. 
[[../Interrupt/인터럽트 우선순위 설정]] 참고