# MessageSender.h

1. [MessageSender (1)](#messagesender-1)
1. [send (2)](#send-2)
1. [gsend (2+)](#gsend-2)
1. [send (3)](#send-3)
1. [send (4)](#send-4)
1. [send (6)](#send-6)
1. [replace (4)](#replace-4)
1. [replace (7)](#replace-7)
1. [cancel (1)](#cancel-1)
1. [setDefaultEnqueueTimeout (1)](#setdefaultenqueuetimeout-1)
1. [setDefaultRetryTimeout (1)](#setdefaultretrytimeout-1)

# API Interface Presentation

### MessageSender (1)
***
**Return type:** none

**Parameters:** 
* const MessageSender &src

**Description:**
The class is used to send messages. Obtained by calling getSender() on a Mocket.

**Note:**
Message may also be sent using the Mocket class directly. This class makes it a little more convenient by having default or configurable values for some of the parameters to a socket - used by a client to establish a connection to a server and then communicate with the server.

###  send (2)
***
**Return type:** int 0 Success, <0 Error code.

**Parameters:** 
* const void *pBuf Pointer to message buffer.
* uint32 ui32BufSize Message buffer size.

**Description:**
Send (enqueue for transmission) data to the remote endpoint. The pBuf must point to the data to be sent and ui32BufSize must specify the number of bytes to send. A tag value of 0 and a priority of 0 are used for the data, along with the default values for the enqueue and retry timeouts. Returns 0 if successful or a negative value in case of error.

###  gsend (2+)
***
**Return type:** int 0 Success, <0 Error code.

**Parameters:** 
* const void *pBuf1	Pointer to message buffer.
* uint32 ui32BufSize1	Message buffer size.
* ...	


**Description:**
Gather write version of send. Caller can pass in any number of buffer and buffer size pairs.

**Note:**
The last argument, after all buffer and buffer size pairs, must be NULL.

###  send (4)
***
**Return type:** int 0 Success, <0 Error code.

**Parameters:** 
* const void *pBuf	Pointer to message buffer.
* uint32 ui32BufSize	Message buffer size.
* uint16 ui16Tag	Message tag.
* uint8 ui8Priority	Message priority.

**Description:**
Send (enqueue for transmission) data to the remote endpoint. The data is tagged with the specified tag value and sent using the specified priority,
pBuf must point to the data to be sent and ui32BufSize must specify the number of bytes to send. The default values for the enqueue and retry timeouts are used. Returns 0 if successful or a negative value in case of error.

###  send (3)
***
**Return type:** int 0 Success, <0 Error code.

**Parameters:** 
* const void *pBuf Pointer to message buffer.
* uint32 ui32BufSize Message buffer size.
* Params *pParams Pointer to parameters.

**Description:**
Send (enqueue for transmission) data to the remote endpoint. The tag, priority, enqueue timeout, and retry timeout values are specified via the params object. The pBuf must point to the data to be sent and ui32BufSize must specify the number of bytes to send. Returns 0 if successful or a negative value in case of error.

**Note:**
The last argument, after all buffer and buffer size pairs, must be NULL.

###  send (6)
***
**Return type:** int 0 Success, <0 Error code.

**Parameters:** 
* const void *pBuf	Pointer to message buffer.
* uint32 ui32BufSize	Message buffer size.
* uint16 ui16Tag	Message Tag.
* uint8 ui8Priority	Message Priority.
* uint32 ui32EnqueueTimeout	Message enqueue timeout.
* uint32 ui32RetryTimeout	Message retry timeout.


**Description:**
Send (enqueue for transmission) data to the remote endpoint. The data is tagged with the specified tag value and sent using the specified priority, using the specified enqueue and retry timeout values. The pBuf must point to the data to be sent and ui32BufSize must specifiy the number of bytes to send. Returns 0 if successful or a negative value in case of error.

### replace (4)
***
**Return type:** int 0 Success, <0 Error code.

**Parameters:** 
* const void *pBuf	Pointer to message buffer.
* uint32 ui32BufSize	Message buffer size.
* uint16 ui16OldTag	Old Tag to look for.
* uint16 ui16NewTag	New Tag.

**Description:**
First cancels any previously enqueued messages that have been tagged with the specified OldTag value and then transmits the new message using the specified parameters. Returns 0 if successful or a negative value in case of error.

**Note:**
There may be no old messages to cancel - in which case this call behaves just like a send(). See documentation for cancel() and send() for more details.

### replace (7)
***
**Return type:** int 0 Success, <0 Error code.

**Parameters:** 
* const void *pBuf Pointer to message buffer.
* uint32 ui32BufSize Message buffer size.
* uint16 ui16OldTag Old Tag to look for.
* uint16 ui16NewTag New Tag.
* uint8 ui8Priority New priority.
* uint32 ui32EnqueueTimeout New enqueuer timeout.
* uint32 ui32RetryTimeout New retry timeout.

**Description:**
First cancels any previously enqueued messages that have been tagged with the specified OldTag value and then transmits the new message using the specified parameters. Returns 0 if successful or a negative value in case of error.

**Note:**
There may be no old messages to cancel - in which case this call behaves just like a send(). See documentation for cancel() and send() for more details. 

### cancel (1)
***
**Return type:** int 0 Success, <0 Error code.

**Parameters:** 
* uint16 ui16TagId

**Description:**
Cancels (deletes) previously enqueued messages that have been tagged with the specified tag.

**Note:**
The messages may be pending transmission (which applies to all flows) or may have already been transmitted but not yet acknowledged (which only applies to reliable flows).

### setDefaultEnqueueTimeout (1)
***
**Return type:** none

**Parameters:** 
* uint32 ui32EnqueueTimeout New default enqueuer timeout.

**Description:**
Set the default timeout for enqueuing data into the outgoing buffer If the outgoing buffer is full, a call to send will block until the timeout expires.

### setDefaultRetryTimeout (1)
***
**Return type:** none

**Parameters:** 
* uint32 ui32RetryTimeout New default retry timeout.

**Description:**
Set the default timeout for retransmission of reliable packets that have not been acknowledged. If a timeout value of 0 is specified the timeout is disabled.

**Note:**
Setting a timeout would imply that packets may not be reliable!


