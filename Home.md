Welcome to the Nucleo-G071RB_UARTDMA_Idle_Circular wiki!

# Objective
This project demonstrates how to enable UART for DMA in circular mode with idle detection.
* The DMA will copy all the UART data to the DMA buffer.
* The Circular buffer is a larger buffer which can hold multiple messages copied from the DMA buffer.
* The Queue Buffer is messages extracted from the Circular buffer. Each complete message will be placed in this queue.

### DMA buffer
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

When we enter the callback, we will check to be sure which UART cause the interrupt. Based on the **Size** value, we will calculate how many bytes are in the buffer that have not been copied yet. 

We use **UART_DMA_GetSize** to get the **size**. 
```
uint32_t UART_DMA_GetSize(UART_DMA_QueueStruct *msg, uint32_t Size)
{
	uint32_t size = 0;

	if(Size < msg->rx.dma_ptrLast)
	{
		size = (DMA_BUFFER_SIZE - msg->rx.dma_ptrLast) + Size;
	}
	else
	{
		size = Size - msg->rx.dma_ptrLast;
	}

	msg->rx.dma_ptrLast = Size; // update the pointer

	return size;
}
```
We start to copy the DMA data to a large circular buffer which will be processed later in polling routine. 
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
In a polling routine, we will parse the Circular buffer by copying each new byte into a **queue** buffer. When we get a Line Feed (LF or '\n' character), we add a null character at the next index and save the total number of bytes to the data structure. Then we increment the **queue** pointer.
```
void UART_DMA_ParseCircularBuffer(UART_DMA_QueueStruct *msg)
{
	while(msg->rx.circularPtr.cnt_Handle)
	{
		msg->rx.queue[msg->rx.ptr.index_IN].data[msg->rx.queueBytePtr] = msg->rx.circularBuffer[msg->rx.circularPtr.index_OUT];
		RingBuff_Ptr_Output(&msg->rx.circularPtr, UART_DMA_DATA_SIZE);
		if(msg->rx.queue[msg->rx.ptr.index_IN].data[msg->rx.queueBytePtr] == '\n') // Line Feed
		{
			msg->rx.queueBytePtr += 1;
			msg->rx.queue[msg->rx.ptr.index_IN].data[msg->rx.queueBytePtr] = '\0'; // add null
			msg->rx.queue[msg->rx.ptr.index_IN].size = msg->rx.queueBytePtr;
			msg->rx.queueBytePtr = 0; // reset
			RingBuff_Ptr_Input(&msg->rx.ptr, msg->rx.queueSize); // increment queue
		}
		else msg->rx.queueBytePtr++;
	}
}
```

### Queue Buffer
We check to see if the **queue** has a new message to be parsed by calling **UART_DMA_MsgRdy**. If there is a new message, we first make a copy of the message. We can do a string compare to strings that we are looking for and act upon those messages/commands. Because we have a copy of the message, we can return the message plus any arguments. That way the user will know what the arguments mean. 

```
void UART_Parse(UART_DMA_QueueStruct *msg)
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

		memset(&msg->rx.msgToParse->data, 0, UART_DMA_DATA_SIZE); // clear current buffer index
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
		sprintf(retStr, "%s", version);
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
Parsing messages is beyond the objective of this project so we'll leave it at that.
