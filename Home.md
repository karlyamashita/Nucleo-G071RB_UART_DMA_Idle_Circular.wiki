Welcome to the Nucleo-G071RB_UARTDMA_Idle_Circular wiki!

# Objective
This project demonstrates how to enable UART for DMA in circular mode with idle detection.

### DMA data buffer
When we enable the DMA to start receiving data, we pass the address of the data buffer to store the data bytes to as well as the data buffer size. For demonstration purpose, we create a data buffer with the size of **16**.
```
#define DMA_BUFFER_SIZE 16
uint8_t dma_data[DMA_BUFFER_SIZE] = {0};

HAL_UARTEx_ReceiveToIdle_DMA(&huart2, dma_data, DMA_BUFFER_SIZE);
```
As the UART starts receiving data, the DMA will read the data bytes and start placing the bytes into a buffer in a circular sequence and may cause an interrupt. 
<br><br> There are 3 types of interrupts that can occur which the HAL driver will call **HAL_UARTEx_RxEventCallback**.
```
void HAL_UARTEx_RxEventCallback(UART_HandleTypeDef *huart, uint16_t Size)
{

}
```
1. **HT** or half transfer which is half of the buffer size. HAL will pass the value of 4 to the **Size** variable. 
    * Technically **Size** is a pointer to the buffer. It is not zero base, so starts at 1.
2. **TC** or transfer complete which is the last byte in the buffer. HAL will pass the value of 8 to the **Size** variable.
3. **IDLE** which indicates that there is data in the buffer but **Size** will not be 4 or 8. In this case it could be a value of 1-3 or 5-7. 

***

When we enter the callback, we will check to be sure which UART cause the interrupt. Based on the Size value, we will calculate how many bytes are in the buffer that have not been copied yet. We use **UART_DMA_GetSize** to get the **size**. We start to copy the DMA data to a large circular buffer which will be processed later in polling routine. 
* The objective is to copy 8 bytes from the buffer while the other 8 bytes (if more data bytes are being received) are saved to the other half of the buffer by the DMA. We want to minimize the time being spent in the interrupt/callback by not processing the data in the callback, but in a polling routine.
```
void HAL_UARTEx_RxEventCallback(UART_HandleTypeDef *huart, uint16_t Size)
{
	int i = 0;
	uint32_t size = 0;

	if(huart == uart2_msg.huart)
	{
		size = UART_DMA_GetSize(&uart2_msg, Size);

		for(i = 0; i < size; i++)
		{
			uart2_msg.rx.circularBuffer[uart2_msg.rx.circularPtr.index_IN] = uart2_msg.rx.dma_data[uart2_msg.rx.dma_ptr.index_IN];
			RingBuff_Ptr_Input(&uart2_msg.rx.circularPtr, UART_DMA_DATA_SIZE);
			RingBuff_Ptr_Input(&uart2_msg.rx.dma_ptr, DMA_BUFFER_SIZE);
		}
	}
}
```
### Circular Buffer

### Queue Buffer