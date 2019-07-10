## ...editing in progress...

# **machine** Module

## Class **UART**

> An Universal Asynchronous Receiver/Transmitter (UART) is a component known to handle the timing requirements for a variety of widely-adapted protocols (RS232, RS485, RS422, …).<br> An UART provides a widely adopted and cheap method to realize full-duplex data exchange among different devices.<br>
3 K210 hardware UARTS are provided for use from MicroPython.<br>HSUART is used for serial REPL and, at the moment, is not available in this class.

_Note:_ When passing the buffer object to any method, if the argumnt contains characters > **\x7f**, the argument must be entered as **bytearray** (e.g., `b'Has chars > 0x7F\xff\xfe\xa5'`)

<br><br>

## Create uart instance

## uart = machine.UART(uart_num, tx=pin, rx=pin [,args])

Creates the UART instance.<br>
`uart_num` is mandatory, the K210 UART, `0`, `1` or `2`<br>
`tx`, `rx` pins used for TX & RX<br>
Other arguments are optional and have the same meaning as in `uart.init()` method.

<br><br>

## Methods
<br><br>


## uart.init([args])

All arguments are optional and must be entered as **kw** arguments (arg=`value`)

| Argument | Description |
| - | - |
| baudrate | The baudrate to be used for this uart; default: `115200`<br>_The_ **actual** _baud rate may be slightly different than the set one due to K210 clock divider limitations._<br>The **actual** baudrate is shown when printing the uart status. |
| bits | Number of bits transfered, 5 - 8; default: `8` |
| parity | Parity generation:<br>`None` no parity, `0` Odd, `1` Even; default: `no parity` |
| stop | Number of stop bits:<br>`1` one stop bit, `2` two stop bits, `3` 1.5 stop bits; default: `1` |
| tx | TX pin; no defaults |
| rx | RX pin; no defaults |
| cts | CTS pin; default: `not used` |
| rts | RTS pin; default: `not used` |
| timeout | Timeout for uart read operations in milliseconds; default: `0` |
| buffer_size | Size of the receive buffer in bytes. Range: 512 - 8192; default `512`<br>Used only when creating the UART instance, ignored in `init()` |
| lineend | line end string for `readln()` method, 2 character max; default: `'\r\n'`<br>Usually set to `'\r\n'`, `'\n\r'`, `'\r'` or `'\n'`, but other values can be used for special purposes.<br>If the `lineend` contains characters > \x7f, the argument must be entered as bytearray (e.g., `b'\xff\xfe'`) |
| inverted | Set the inverted pins<br>Tx, Rx, CTS and RTC can be inverted<br>use constants `INV_RX`, `INV_TX`, `INV_CTS`, `INV_RTS`<br>Several constants can be combined with **or** operator. |

## uart.write(buf [, len [, off]])

Write bytes from buffer object `ḃuf` to UART<br>
If no other arguments are given, writes buffer length bytes.<br>
If `len` argument is given, writes `ŀen` bytes.<br>
If `off` argument is given, starts writting from `off` position in `buf`.

## uart.any()

Returns number of bytes available in the receive buffer.

## uart.read([len])

If no argument is given, reads all available bytes from the receive buffer.<br>
If `len` argument is given, reads `len` bytes from the receive buffer.<br>
If not enough bytes are available in the input buffer and uart timeout is set to a value greater than `0`, waits until `len` bytes are received or `timeout` ms expires.<br>
Returns bytearray of the read bytes.

## uart.readinto(buf [,len])

If reads buffer `buf` length bytes from the receive buffer into `buf`.<br>
If `len` argument is given, reads maximum of `len` bytes from the receive buffer.<br>
If not enough bytes are available in the input buffer and uart timeout is set to a value greater than `0`, waits until buffer length or `len` bytes are received or `timeout` ms expires.<br>
Returns bytearray of the read bytes.

## uart.readline([max_len])

Reads all bytes from the receive buffer up to the line end character **`\n`**.<br>
If the line end character is not found in the input buffer and uart timeout is set to a value greater than `0`, waits until line end character is received or `timeout` ms expires.<br>
If the timeout expires before **`\n`** is received, returns all available bytes from the receive buffer<br>
If the line end character is not found in the input buffer and uart timeout is `0`, returns all available bytes from the receive buffer<br>
Returns bytearray of the read bytes.<br>
Line end character **`\n`** is incleded in the returned bytearray.

## uart.readln([timeout])

Similar to `uart.readline()` but waits for **`lineend`** string defined on creating the uart instance or set in `uart.init()`<br>
If the `timeout` argument is not given, the global uart's timeout walue is used.<br>
If the `timeout` argument is given, waits for `timeout` ms.<br>
Returns a **`string`** of received characters.<br>
Line end characters are included in the returned string.<br>
If the **`lineend`** string is not found, returns **`None`**.<br>
This method is **faster** than `uart.readline()`.

## uart.flush()

Flush (empty) the uart's receive buffer.

## uart.callback(type, func, pattern, data_len)

The **callback** function can be defined for various UART events.<br>
The callback on received **number of bytes**, on specific **pattern** received and on UART **error** can be defined.
For `type` argument use one of defined constants:<br>
`CBTYPE_DATA`, `CBTYPE_PATTERN`, `CBTYPE_ERROR`<br>
`func` argument is the Python function to be executed on UART event.<br>
Set it to `None` to disable previously enabled event.

* The callback on received **number of bytes** is executed when the specified number of bytes (`data_len`) are received.<br>
The callback function receives 3-items tuple argument: `(uart_num, 1, received_string)`<br>
The returned data are removed from the receive buffer.
* The callback on **pattern** is executed when the specified sequence of bytes (`pattern`) is received.<br>
`pattern` can be any string of up to 16 bytes.<br>If the `pattern` contains characters **> \x7f**, the argument must be entered as bytearray (e.g., `b'\xff\xfe\x03\x41'`)<br>
The callback function receives 3-items tuple argument: `(uart_num, 2, received_string)`<br>
The returned data, including the pattern, are removed from the receive buffer.<br>
The `received_string` does **not** include the pattern.
* The callback on uart **error** is executed when some error occurs in uart transfer.<br>
The callback function receives 3-items tuple argument: `(uart_num, 3, error_code)`<br>
Possible values for `error_code`:<br>
`1` BREAK condition on RX detected<br>
`2` UART buffer full<br>
`3` UART FIFO overflow<br>
`4` Frame error<br>
`5` Parity error<br>

<br>

```python
>>> import machine
>>> uart = machine.UART(1, tx=22, rx=21, timeout=5000,  buffer_size=1024)
>>> uart
UART(1, baudrate=115942, bits=8, parity=None, stop=1, tx=22, rx=21, rts=-1, cts=-1, inverted: []
        timeout=5000, buf_size=1024, lineend=b'\r\n')
     Event task minimum free stack: 620
>>> uart.any()
8
>>> uart.read(4)
b'1234'
>>> uart.read(5)
b''  # timeout on reading 5 bytes
>>> uart.any()
4
>>> uart.read(4)
b'5678'
>>> uart.any()
0
>>> 
>>> def uart_cb(res):
...     print("[UART CB]", res)
... 
>>> 
>>> uart.callback(uart.CBTYPE_DATA, uart_cb, data_len=12)
>>> uart
UART(1, baudrate=115942, bits=8, parity=None, stop=1, tx=22, rx=21, rts=-1, cts=-1, inverted: []
        timeout=5000, buf_size=1024, lineend=b'\r\n')
     data CB: True, on len: 12
     Event task minimum free stack: 620
>>> 
>>> [UART CB] (1, 1, '123456789012')

>>> 
>>> uart.callback(uart.CBTYPE_DATA, None)
>>> uart.callback(uart.CBTYPE_PATTERN, uart_cb, pattern="_K210_")
>>> uart
UART(1, baudrate=115942, bits=8, parity=None, stop=1, tx=22, rx=21, rts=-1, cts=-1, inverted: []
        timeout=5000, buf_size=1024, lineend=b'\r\n')
     pattern CB: True, pattern: [_K210_]
     Event task minimum free stack: 620
>>> 
>>> [UART CB] (1, 2, 'Hi, this is the defined pattern:')
>>> 
# Use inverted Tx & Rx
>>> uart.init(inverted=uart.INV_TX | uart.INV_RX)
>>> uart
UART(1, baudrate=115942, bits=8, parity=None, stop=1, tx=22, rx=21, rts=-1, cts=-1, inverted: [RX, TX]
        timeout=5000, buf_size=1024, lineend=b'\r\n')
     Event task minimum free stack: 620
```