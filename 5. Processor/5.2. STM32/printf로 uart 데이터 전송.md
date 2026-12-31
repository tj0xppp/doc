syscalls.c에 선언된 `_write`함수 재정의
```cpp
__attribute__((weak)) int _write(int file, char *ptr, int len)
{
  (void)file;
  int DataIdx;

  for (DataIdx = 0; DataIdx < len; DataIdx++)
  {
    __io_putchar(*ptr++);
  }
  return len;
}
```

위 함수에 uart 전송 기능을 포함해 재정의 한다.
```cpp
UART_HandlerTypeDef uart1;

int _write(int file, char *data, int len)
{
    HAL_UART_Transmit_DMA(&uart, (uint8_t*)data, len);
    return len;
}
```

위와 같이 재정의하면 `printf`를 통해 uart데이터를 전송 가능하다.