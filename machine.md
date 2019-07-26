# **machine** module

**machine** module contains various methods and classes related to K210 hardware.
<br><br>

## Methods

### machine.freq([cpu_freq [,pll0_freq]])

Get or set the current K210 CPU clock in MHz<br>
Executed without an argument returns the current CPU clock and PLL0 frequency in Hz.<br><br>
When setting the frequency, `cpu_freq` argument must be entered in MHz.<br>
Only frequencies 100, 200 and 400 MHz are alloved.<br>
Optional argument `pll0_freq` can be given to set the PLL0 frequency. Alloved values are 800 and 1000 (MHz).<br>
Acctual CPU frequency depends on PLL0 frequency (default: 1000MHz).<br>
When the PLL frequency is set to 1000MHz, the actual CPU frequency will be 125% of the requested frequency (123.5MHz, 247MHz, 494MHz).

Returns tuple of current CPU frequency and current PLL0 frequency in Hz.<br>

## machine.reset()

Reset the K210<br>

## machine.reset_reason()

Returns the K210 reset reason as 2-item tuple `(code, description)`<br>
0 - Unknown<br>
1 - Soft reset<br>
2 - WDT0 reset<br>
3 - WDT1 (NLR) reset<br>
4 - External pin reset<br>
5 - Unknown<br>
6 - Unknown<br>
7 - Unknown<br>


## machine.random(limit [,upper_limit])

Returns random number between `0` and `limit`<br>
If the optional `upper_limit` argument is given, returns random number between `limit` and `upper_limit`<br>

***

## machine.pinstat()

Reports currently used pins

```console
>>> machine.pinstat()
 Pin  GpioHS     Used by      as  Fpioa
---------------------------------------
   4       -    ISP_UART      Rx     18
   5       -    ISP_UART      Tx     19
  12       2         Pin  output     26
  36       -     Display      cs     15
  37       1     Display     rst     25
  38       0     Display     dcx     24
  39       -     Display     clk     17
---------------------------------------
>>> 
```

## machine.repl_baudrate([baudrate])

Set or get the baudrate used by the REPL UART.<br>
Most of the standard baudrates from 115200 to 4000000 bd can be used.<br>
**After the command is executed, you must change the baudrate of your terminal emulator too.**<br>

```console
>>> machine.repl_baudrate()                                                                                                                 
115208                                                                                                                                      
>>>                                                                                                                                         
>>> machine.repl_baudrate(1000000)                                                                                                          
###  <--- Change baud rate of the terminal emulator                                                                                                                                         
>>> machine.repl_baudrate()                                                                                                                 
1000000                                                                                                                                     
>>> 
```
The baudrate can be set in `boot.py`.<br>
> If using **MPyTerm** as terminal emulator, both REPL baudrate and terminal baudrate can be set at once using MPyTerm's command mode command `set_baudrate`


## machine.loglevel(loglevel)

Set the system log level.<br>
Some system level log messages can be printed during firmware run, depending on the log level set.
For `loglevel` use one of the constants: `LOG_NONE`, `LOG_ERROR`, `LOG_WARN`, `LOG_INFO`, `LOG_DEBUG`, `LOG_VERBOSE`. The dafault log level after boot is `LOG_WARN`.


## machine.fsdebug(True|False)

Enable or disable logs from file system related functions.


```console
>>> machine.loglevel(machine.LOG_DEBUG)
>>> machine.fsdebug(True)
>>> import os
>>> os.listdir('/flash')
D (2087743442) [LITTLEFS]: LOCAL_PATH [/]->[], currdir=[]
D (2087748136) [LITTLEFS]: LISTDIR []
D (2087751875) [LITTLEFS]: [READ] bkl=0, off=0, sz=512, adr=0x400000
D (2087758332) [LITTLEFS]: [READ] bkl=1, off=0, sz=512, adr=0x400200
D (2087764797) [LITTLEFS]: Read dir: [.], 0
D (2087768969) [LITTLEFS]: Read dir: [..], 0
D (2087773321) [LITTLEFS]: Read dir: [boot.py], 82
D (2087778247) [LITTLEFS]: Read dir: [examples], 0
D (2087783103) [LITTLEFS]: Read dir: [fonts], 0
D (2087787702) [LITTLEFS]: Read dir: [lib], 0
D (2087792127) [LITTLEFS]: Read dir: [www], 0
['boot.py', 'examples', 'fonts', 'lib', 'www']
>>> 
```

