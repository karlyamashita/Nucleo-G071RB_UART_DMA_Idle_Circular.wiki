Welcome to the Nucleo-G071RB_UARTDMA_Idle_Circular wiki!

# Objective
This project demonstrates how to enable UART for DMA in circular mode with idle detection.

### DMA data buffer
When we enable the DMA to start receiving data, we pass the address of the data buffer to store the data bytes to as well as the data buffer size. As the UART starts receiving data, the DMA will read the data bytes and start placing the bytes into a buffer in a circular sequence. 
<br><br>For demonstration purpose, we will use a data buffer size of 16. There are 3 types of interrupts that can occur which the HAL driver will call **HAL_UARTEx_RxEventCallback**.
```
void HAL_UARTEx_RxEventCallback(UART_HandleTypeDef *huart, uint16_t Size)
{

}
```
1. **HT** or half transfer which is half of the buffer size. HAL will pass the value of 4 to to **Size** variable. Technically **Size** is a pointer to the buffer. It is not zero base so starts at 1.
2. **TC** or transfer complete which is the last byte in the buffer. HAL will pass the value of 8 to to **Size** variable.
3. **IDLE** which indicates that there is data in the buffer but **Size** will be less than half the size of the DMA buffer. In this case it could be a value of 1-3 or 5-7. 