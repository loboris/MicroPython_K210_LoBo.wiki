# **machine** module

**machine** module contains various methods and classes related to K210 hardware.
<br><br>

## Methods

### machine.freq([new_freq])

Get or set the current K210 CPU clock in Hz<br>
Executed without an argument returns the current CPU clock in Hz.<br><br>
When setting the frequency, `new_freq` argument must be entered in MHz.<br>
Only frequencies 200, 300, 400, 450 and 500 MHz are supported.<br>
Returns tuple of current CPU frequency and current flash SPI speed in Hz.<br>

## machine.reset()

Reset the K210<br>

## machine.random(limit [,upper_limit])

Returns random number between `0` and `limit`<br>
If the optional `upper_limit` argument is given, returns random number between `limit` and `upper_limit`<br>

***

## machine.pinstat()

Reports currently used pins

```python
>>> machine.pinstat()
 Pin  GpioHS     Used by  Fpioa
-------------------------------
   4       -    ISP_UART     18
   5       -    ISP_UART     19
  26       -     SD Card     71
  27       -     SD Card     83
  28       -     SD Card     70
  29       2     SD Card     26
  36       -     Display     15
  37       1     Display     25
  38       0     Display     24
  39       -     Display     17
-------------------------------                                                                                                             
>>> 
```

## machine.repl_baudrate([baudrate])

Set or get the baudrate used by the REPL UART.<br>
Most of the standard baudrates from 115200 to 2000000 bd can be used.<br>
**After the command is executed, you must change the baudrate of your terminal emulator too.**<br>

```python
>>> machine.repl_baudrate()                                                                                                                 
115208                                                                                                                                      
>>>                                                                                                                                         
>>> machine.repl_baudrate(1000000)                                                                                                          
�  <--- Change baud rate of the terminal emulator                                                                                                                                         
>>> machine.repl_baudrate()                                                                                                                 
1000000                                                                                                                                     
>>> 
```
The baudrate can be set in `boot.py`.<br>


## machine.loglevel(loglevel)

Set the system log level.<br>
Some system level log messages can be printed during firmware run, depending on the log level set.
For `loglevel` use one of the constants: `LOG_NONE`, `LOG_ERROR`, `LOG_WARN`, `LOG_INFO`, `LOG_DEBUG`, `LOG_VERBOSE`. The dafault log level after boot is `LOG_WARN`.

```python
>>> machine.loglevel(machine.LOG_DEBUG)                                                                                                     
>>>                                                                                                                                         
>>> os.listdir('flash')                                                                                                                     
D (1299436963) [VFS_SPIFFS]: LOCAL_PATH [/]->[], currdir=[]                                                                                 
D (1299437524) [VFS_SPIFFS]: LISTDIR []                                                                                                     
['boot.py', 'tg.bmp', 'test.jpg', 'uuu.jpg', 'tg2.bmp', 'test1.jpg', 'eee.jpg', 'qqqq.bin', 'qqqq1.bin']                                    
>>> machine.loglevel(machine.LOG_ERROR)                                                                                                     
>>> os.listdir('flash')                                                                                                                     
['boot.py', 'tg.bmp', 'test.jpg', 'uuu.jpg', 'tg2.bmp', 'test1.jpg', 'eee.jpg', 'qqqq.bin', 'qqqq1.bin']                                    
>>> 
```

