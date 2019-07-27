
# **machine** Module

## Class **SPI**

## **SLAVE** mode

<br>

Slave mode allows other SPI **masters** to acces the K210 slave buffer memory.

Slave buffer can be configured as memory area of 512B ~ 1MB, with optional **read only** area at the end of the buffer.<br>
Master can **read from** or **write to** slave buffer (except to the read only area.<br>

_**Maximal supported SPI clock (from master) is 24 MHz**_

***

### Master <-> Slave connection

If **master** device supports **3-line** SPI mode, master and slave can be connected by only 3 lines:<br>
`MOSI`, `SCK` and `CS`.<br>
If **master** device does not support **3-line** mode, K210 slave must be configured for **4-line** communication (`MISO` used) and master and slave must be connected by 4-lines:<br>
`MOSI`, `MISO`, `SCK` and `CS`.<br>

***

Master <-> Slave communication is performed using the simple communication protocol:<br>

* Master sends to the slave a command block requesting specific operation
* Master **reads** or **sends** data from/to slave depending on the requested operation

### Command block

Before reading or writting any data, master must send to slave the **8-bytes command block** describing the specific operation.<br>
The structure of the command block is as follows:<br>

| Position | Length | Desctiption |
| ---: | ---: | :--- |
| 0 | 1 | Command code |
| 1 | 3 | 24-bit slave buffer **address** |
| 4 | 3 | 24-bit data **size** or special meaning, depending on command |
| 7 | 1 | CSUM byte, generated as `xor` operation over 1st 7 bytes |

Here is a typical Python code used to generate the command block:
```python
def setcmd(cmd, addr, size):
    spi_cmd = bytearray(8)
    spi_cmd[7] = 0
    spi_cmd[0] = cmd;
    spi_cmd[1] = addr & 0xff
    spi_cmd[2] = (addr >> 8) & 0xff
    spi_cmd[3] = (addr >> 16) & 0xff
    spi_cmd[4] = size & 0xff
    spi_cmd[5] = (size >> 8) & 0xff
    spi_cmd[6] = (size >> 16) & 0xff
    for i in range(7):
        spi_cmd[7] ^= spi_cmd[i]
    return spi_cmd
```

The following commands are accepted by K210 SPI slave:

| Command code | Command | Description |
| :---: | :--- | :--- |
| 1 | `SLAVE_CMD_TEST` | Test command, slave responds by sending requeste number of bytes of requested value<br>**address** field must be set to the requested byte balue (0~255)<br>**size** field must be set to the requested number of bytes |
| 2 | `SLAVE_CMD_INFO` | Request K210 SPI slave info<br>Slave send the 18-byte info block containing the slave driver version, size of the slave buffer and size of the read only area<br>See _slave example_ for more information |
| 3 | `SLAVE_CMD_STATUS` | Request the status of the previously executed command<br>Slave responds by sending 26-bytes status block<br>See _slave example_ for more information |
| 4 | `SLAVE_CMD_WRITE` | Master writes data block to slave buffer.<br>**address** field must be set to the slave buffer address<br>**size** field must be set to the data block size |
| 5 | `SLAVE_CMD_WRITE_CSUM` | Master writes data block to slave buffer.<br>**address** field must be set to the slave buffer address<br>**size** field must be set to the data block size<br>2-bytes CRC16 csum must be appended to the data block  by the master |
| 6 | `SLAVE_CMD_READ` | Master reads data block from slave buffer.<br>**address** field must be set to the slave buffer address<br>**size** field must be set to the data block size |
| 7 | `SLAVE_CMD_READ_CSUM` | Master reads data block from slave buffer.<br>**address** field must be set to the slave buffer address<br>**size** field must be set to the data block size<br>2-bytes CRC16 csum is appended to the data block by the slave |

***

## Slave methods

### spislave.setdata(buffer, addr)

Set slave buffer at address `addr` to the content of the buffer object `buffer`<br>
Writting to the read only area of the slave buffer is allowed.<br>

### spislave.fillbuffer(val)

Fill the whole slave buffer with the byte `val`

### spislave.getdata(addr, len)

Get `len` bytes from slave buffer at address `addr`<br>
Returns bytearray containing the slave buffer data<br>

### spislave.callback(function)

Set the callback function to be executed on slave events.<br>
If `function=None`, disables the callback if previously enabled.<br>
Callback function receives as argument 4-item tuple:<br>
`(cmd_code, error_code, address, size)`<br>
Possible Error codes:<br>
0 - Ok<br>
1 - Wrong command<br>
2 - Cmd CSUM error<br>
3 - Data CRC error<br>
4 - Wrong address<br>
5 - Wrong length<br>
6 - Timeout<br>
7 - Error<br>
8 - Fatal Error, SLAVE reset<br>
9 - Unknown<br>

<br>

```python
import machine
# This will create 8K slave buffer
s=machine.SPI(machine.SPI.SPI_SLAVE, mosi=15, miso=16, sck=10, cs=9, slave_buffer=8192)

# We can also use slave buffer allocated on MicroPython heap
# This, for example, creates 512K bytearray which is used as slave buffer
#sbuffer = bytearray(512*1024)
#s=machine.SPI(machine.SPI.SPI_SLAVE, mosi=15, miso=16, sck=10, cs=9, slave_buffer=sbuffer)


buff = b'12345678abcdefghijklmnoprstuvzABCDEFGHIJKLMNOPRSTUVZ'
s.fillbuffer(ord('@'))
s.setdata(buff, 0)
s.getdata(buff, 0)

# Example callback function
def spicb(res):
    cmd = res[0]
    err = res[1]
    if err == 0:
        stat = "OK"
    elif err == 1:
        stat = "Wrong command"
    elif err == 2:
        stat = "Csum error"
    elif err == 3:
        stat = "Data csum error"
    elif err == 4:
        stat = "Wrong address"
    elif err == 5:
        stat = "Wrong length"
    elif err == 6:
        stat = "Timeout"
    else:
        stat = "Error"

    if cmd == 1:
        command = "Test"
    elif cmd == 2:
        command = "Info"
    elif cmd == 3:
        command = "Status"
    elif cmd == 4:
        command = "Write"
    elif cmd == 5:
        command = "Write (crc)"
    elif cmd == 6:
        command = "Read"
    elif cmd == 7:
        command = "Read (crc)"
    else:
        command = "None"

    #print(res)
    print("SPI command: {}, status: {}".format(command, stat))
    if cmd > 4 and err == 0:
        print("    Address={}, length={}".format(res[2], res[3]))

s.callback(spicb)

```
