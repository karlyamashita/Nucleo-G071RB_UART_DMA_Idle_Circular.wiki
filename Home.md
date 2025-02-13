Welcome to the Nucleo-G071RB_UARTDMA_Idle_Circular wiki!

# Objective
This project demonstrates how to enable UART for DMA in circular mode with idle detection.
* The DMA peripheral will copy all the UART data to the `DMA Buffer`.
* The `Circular Buffer` is a **larger** buffer which can hold multiple messages copied from the `DMA Buffer`.
* The `Queue Buffer` is messages extracted from the `Circular Buffer`. Each complete message will be placed in it's own queue.

![DMA_Buffer](https://github.com/user-attachments/assets/dfcf4940-dafb-41fa-b84c-fbb3ee43d4da)

Is having a queue buffer necessary? No it's not. You could just parse the circular buffer and find the LF to know you have a message and do your processing of the message then. <br>
But think of the alternative of having a stack of papers, of different subjects, all piled together. Instead, wouldn't it be nice to have the papers with different subjects filed separately from each other? By using a queue, we're just taking the bunch of UART messages (commands) in the circular buffer and sorting them into their own queue for easier processing. Also during debugging, you can see your messages separated and copied into it's own queue.

### Software
[STM32CubeIDE](https://www.st.com/en/development-tools/stm32cubeide.html)
### Hardware
NUCLEO-G071RB
### Setting up UART and DMA
We'll be using the VCP of the built in ST-Link. We'll use the default UART2 port in `Asynchronous` mode.
Be sure to enable DMA in `Circular` mode and data width as `Byte` for Rx

![uart_DMA_Circular](https://github.com/user-attachments/assets/305c4fcf-2031-4497-9c26-7ba09d3263f9)

Tx is `Normal` mode with data width as `Byte`

![uart_DMA_TX](https://github.com/user-attachments/assets/c03aa271-ccd7-4902-a06d-c5ec5a8de5e1)

Don't forget to enable NVIC

![uart_nvic](https://github.com/user-attachments/assets/f1a53353-8d9f-4aff-bd9f-e184bbb59415)

***

### DMA buffer
When we enable the DMA to start receiving data, we pass the address of the data buffer to store the data bytes to as well as the data buffer size. For demonstration purpose, we create a data buffer with the size of **16**. We only need to call `HAL_UARTEx_ReceiveToIdle_DMA` once when using `Circular Mode`. 
```
#define UART_DMA_BUFFER_SIZE 16 // the DMA buffer size.
uint8_t dma_data[UART_DMA_BUFFER_SIZE]; // The DMA writes to this buffer. This buffer is inside the RxDataBuffer_t data structure.

// this is called before the main while loop.
void UART_DMA_EnableRxInterruptIdle(UART_DMA_Struct_t *msg)
{
	msg->rx.hal_status = HAL_UARTEx_ReceiveToIdle_DMA(msg->huart, msg->rx.dma_data, UART_DMA_BUFFER_SIZE);
}
```
### HAL_UARTEx_RxEventCallback interrupt types
As the UART starts receiving data, the DMA peripheral will read the data bytes and start placing the bytes into a buffer in a circular sequence and will cause an interrupt. 

There are 3 types of interrupt events that can occur. The HAL driver will call **HAL_UARTEx_RxEventCallback** for these 3 events.
```c
void HAL_UARTEx_RxEventCallback(UART_HandleTypeDef *huart, uint16_t Size)
{

}
```
1. `HT` or half transfer which is half of the buffer size. HAL will pass the value of 8 to the `Size` variable. 
    * Technically `Size` is a pointer to the buffer. It is not zero base, so starts at 1.
2. `TC` or transfer complete which is the last byte in the buffer. HAL will pass the value of 16 to the `Size` variable.
3. `IDLE` which indicates that there is data in the buffer but `Size` will not be 8 or 16. In this case it could be a value of 1-7 or 9-15. 

***

When we enter the callback, we will check to be sure which UART cause the interrupt. Based on the `Size` value, we will calculate how many bytes are in the buffer that have not been copied yet. 

I keep track of the pointer so I don't need to know the event type (HT,TC or Idle) that was triggered. Instead I use `UART_DMA_GetSize` function to get the `size`. The `size` that is returned is the amount of new data that the DMA has just received and placed in the `DMA Buffer`.
```c
uint32_t UART_DMA_GetSize(UART_DMA_Struct_t *msg, uint32_t Size)
{
	uint32_t size = 0;
	uint32_t ptr = Size; // rename Size to ptr so it's easier to understand this code

	if(ptr < msg->rx.dma_ptrLast)
	{
		size = (DMA_BUFFER_SIZE - msg->rx.dma_ptrLast) + ptr;
	}
	else
	{
		size = ptr - msg->rx.dma_ptrLast;
	}

	msg->rx.dma_ptrLast = ptr; // update the pointer

	return size;
}
```
We start to copy the DMA data buffer contents to a large circular buffer which will be processed later in the polling routine. 
* The objective is to copy 8 bytes from the DMA buffer while the other 8 bytes (if more data bytes are being received) are saved to the **other half** of the buffer by the DMA peripheral. We want to minimize the time being spent in the interrupt/callback by not processing the data in the callback, but instead, process in a polling routine. This will avoid blocking other interrupts from firing.
```c
void HAL_UARTEx_RxEventCallback(UART_HandleTypeDef *huart, uint16_t Size)
{
	int i = 0;
	uint32_t size = 0;

	if(huart == uart2_msg.huart)
	{
		size = UART_DMA_GetSize(&uart2_msg, Size);

		for(i = 0; i < size; i++)
		{
			uart2_msg.rx.circularBuffer[uart2_msg.ringBuffer.circularPtr.index_IN] = uart2_msg.rx.dma_data[uart2_msg.ringBuffer.dmaPtr.index_IN];
			RingBuff_Ptr_Input(&uart2_msg.ringBuffer.circularPtr, UART_DMA_CIRCULAR_SIZE);
			RingBuff_Ptr_Input(&uart2_msg.ringBuffer.dmaPtr, UART_DMA_BUFFER_SIZE);
		}
	}
}
```
### Circular Buffer
In a polling routine, we will parse the Circular buffer by copying each new byte into a `msgQueue` buffer. When we get a Line Feed (LF or '\n' character), we add a null character at the next index and save the total number of bytes to the data structure. Then we increment the `rxQueuePtr` pointer.
```c
void UART_DMA_ParseCircularBuffer(UART_DMA_Struct_t *msg)
{
	while(msg->ringBuffer.circularPtr.cnt_Handle)
	{
		msg->rx.msgQueue[msg->ringBuffer.rxQueuePtr.index_IN].data[msg->ringBuffer.queueBytePtr] = msg->rx.circularBuffer[msg->ringBuffer.circularPtr.index_OUT];
		RingBuff_Ptr_Output(&msg->ringBuffer.circularPtr, UART_DMA_CIRCULAR_SIZE);
		if(msg->rx.msgQueue[msg->ringBuffer.rxQueuePtr.index_IN].data[msg->ringBuffer.queueBytePtr] == '\n') // Line Feed
		{
			msg->ringBuffer.queueBytePtr += 1;
			msg->rx.msgQueue[msg->ringBuffer.rxQueuePtr.index_IN].data[msg->ringBuffer.queueBytePtr] = '\0'; // add null
			msg->rx.msgQueue[msg->ringBuffer.rxQueuePtr.index_IN].size = msg->ringBuffer.queueBytePtr;
			msg->ringBuffer.queueBytePtr = 0; // reset
			RingBuff_Ptr_Input(&msg->ringBuffer.rxQueuePtr, msg->rx.queueSize); // increment queue
		}
		else
		{
			msg->ringBuffer.queueBytePtr++;
		}
	}
}
```

### The `msgQueue` Buffer
We check to see if the `msgQueue` has a new message to be parsed by calling `UART_DMA_MsgRdy` function. If there is a new message, we can do a string compare and act upon the message.
```c
void UART_Parse(UART_DMA_Struct_t*msg)
{
	int status = 0;
	char *ptr;
	char retStr[128] = "OK";
	char msg_copy[128] = {0};

	if(UART_DMA_MsgRdy(msg))
	{
		Nop();

		memcpy(&msg_copy, msg->rx.msgToParse->data, strlen((char*)msg->rx.msgToParse->data) - 2); // remove CR/LF

		ptr = (char*)msg->rx.msgToParse->data;

		// remove spaces and lower case
		RemoveSpaces(ptr);
		ToLower(ptr);

		if(strncmp((char*)ptr, "set", strlen("set")) == 0)
		{
			ptr += strlen("set");
			status = ParseSet(ptr);
		}
		else if(strncmp((char*)ptr, "get", strlen("get")) == 0)
		{
			ptr += strlen("get");
			status = ParseGet(ptr, retStr);
		}
		else
		{
			status = COMMAND_UNKNOWN;
		}

		// check return status
		if(status == NO_ACK)
		{
			return;
		}
		else if(status != 0) // other return status other than NO_ACK or NO_ERROR
		{
			PrintError(msg, msg_copy, status);
		}
		else // NO_ERROR
		{
			PrintReply(msg, msg_copy, retStr);
		}

		memset(&msg->rx.msgToParse->data, 0, UART_DMA_QUEUE_DATA_SIZE); // clear current buffer index
	}
}

/*
 * Description: Parse Get commands
 */
int ParseGet(char *msg, char *retStr)
{
	int status = NO_ERROR;

	if(strncmp(msg, "fwversion", strlen("fwversion"))== 0)
	{
		sprintf(retStr, "%s", fwversion);
	}
	else
	{
		status = COMMAND_UNKNOWN;
	}

	return status;
}

/*
 * Description: Parse Set commands
 */
int ParseSet(char *msg)
{
	int status = NO_ERROR;

	if(strncmp(msg, "ledtoggle:", strlen("ledtoggle:")) == 0)
	{
		msg += strlen("ledtoggle:");
		if(atoi(msg))
		{
			TimerCallbackTimerStart(&timerCallback, GPIO_LED_Green_Toggle, 500, TIMER_REPEAT);
		}
		else
		{
			TimerCallbackDisable(&timerCallback, GPIO_LED_Green_Toggle);
		}
	}
	else
	{
		status = COMMAND_UNKNOWN;
	}

	return status;
}

```
### Conclusion 
Parsing messages is beyond the objective of this project. This was to show how to extract the strings from the larger buffer and place into their own Queue buffer.
