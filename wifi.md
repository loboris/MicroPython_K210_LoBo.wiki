# network module

<br>

## Class `wifi`

**wifi** wifi module enables assessing the network resources using the ESP8266/ESP8285.<br>
Some K210 boards (like MAIX-M1, DanDock) already have ESP8266 attached to K210 UART.<br>
For other boards, any ESP8266/ESP8285 board or module can be simply attached, only Tx, Rx and GND are needed.<br>
[ESP-01M](https://www.electrodragon.com/product/esp-01m-wifi-module-esp8285-1mb-vertical-design/) is recommended, as it is small and easy to connect.<br>

> **wifi** uses the advanced ESP8266 **AT-firmware** and the used ESP8266 module must be flashed with the approprite firmware before the first use.<br>
Instructions and the firmware files are available [here](https://github.com/loboris/MicroPython_K210_LoBo/tree/master/firmware/wifi).<br>
The flashing has to be done only once. If the formware update is available it can be done using the OTA update directly from MicroPython.

To use this class it must first be imported.<br>
```python
from network import wifi
```
or
```python
import network
wifi = network.wifi
```
<br>

> **`wifi.debug(True|False)`** method is provided to enable or disable low level wifi module communication logging.<br>If enabled, detailed information about communication between K210 and ESP8266 will be printed.

***

## Methods
<br>

### wifi.debug(True|False)

Enable or disable low level wifi module communication logging.


### wifi.start(tx, rx, baudrate=115200, ssid, password, wait=False)

Starts the wifi interface and connects to the given acces point.<br>
`ry` and `tx` must be set to the K210 gpios to which the ESP8266 module is connected.<br>
`ssid` and `password` must be set according to your acces point credentials.<br>
Optional `wait` argument can be set to `True` to wait for wifi initialization to finish. If `False`, the method will return imediatelly.<br>
If the ESP8266 baudrate is different than selected, it will be automatically detected and selected instead.<br>


```python
import _thread, network, time, machine, socket, gc, os

wifi = network.wifi

wifi.debug(True)
wifi.start(tx=7, rx=6, ssid="LoBoInternet", password="1234xyz", baudrate=921600, wait=True)
```
```console
M (371344346) [WIFI]: Initialize WiFi UART
M (371348631) [WIFI]: UART #0: initialize uart hardware
M (371378501) [WIFI]: UART #0: initialized, tx=7, rx=6, bdr=921641
M (371403520) [WIFI]: WiFi TASK STARTED
M (371506598) [ATCMD]: Check and set device baudrate
W (372147053) [ATCMD]: Trying at 115200 bd
W (372836550) [ATCMD]: Trying at 230400 bd
W (373526040) [ATCMD]: Trying at 460800 bd
W (373591099) [ATCMD]: Device baudrate is 460800 bd
M (373595712) [WIFI]: WiFi device initialization start
M (374111514) [ATCMD]: AT COMMAND: [AT\r\n] Expecting: [\r\nOK\r\n]
M (374119519) [ATCMD]: AT RESPONSE: match condition 1 at position 4 (2 ms, 0 byte(s), buf_start=0)
M (374137527) [ATCMD]: AT COMMAND: [ATE0\r\n] Expecting: [\r\nOK\r\n]
M (374145534) [ATCMD]: AT RESPONSE: match condition 1 at position 6 (2 ms, 0 byte(s), buf_start=0)
M (374163540) [ATCMD]: AT COMMAND: [AT+TCPCLOSE?\r\n] Expecting: [\r\nOK\r\n]
M (374172548) [ATCMD]: AT RESPONSE: match condition 1 at position 16 (2 ms, 0 byte(s), buf_start=0)
M (374190555) [ATCMD]: AT COMMAND: [AT+CWMODE?\r\n] Expecting: [+CWMODE:1]
M (374198561) [ATCMD]: AT RESPONSE: match condition 1 at position 0 (1 ms, 0 byte(s), buf_start=0)
M (374216568) [ATCMD]: AT COMMAND: [AT+CWJAP?\r\n] Expecting: [+CWJAP:]
M (374224573) [ATCMD]: AT RESPONSE: match condition 1 at position 0 (1 ms, 0 byte(s), buf_start=0)
M (374242579) [ATCMD]: AT COMMAND: [AT+CIPMUX=1\r\n] Expecting: [\r\nOK\r\n]
M (374251585) [ATCMD]: AT RESPONSE: match condition 1 at position 0 (2 ms, 0 byte(s), buf_start=0)
M (374269594) [ATCMD]: AT COMMAND: [AT+CIPDINFO=0\r\n] Expecting: [\r\nOK\r\n]
M (374278599) [ATCMD]: AT RESPONSE: match condition 1 at position 0 (2 ms, 0 byte(s), buf_start=0)
M (374296609) [ATCMD]: AT COMMAND: [AT+CIPRECVMODE?\r\n] Expecting: [\r\nOK\r\n]
M (374307618) [ATCMD]: AT RESPONSE: match condition 1 at position 16 (3 ms, 0 byte(s), buf_start=0)
M (374325625) [ATCMD]: AT COMMAND: [AT+CIPRECVMODE=0\r\n] Expecting: [\r\nOK\r\n]
M (374334632) [ATCMD]: AT RESPONSE: match condition 1 at position 0 (1 ms, 0 byte(s), buf_start=0)
M (374352638) [ATCMD]: AT COMMAND: [AT+SYSCPUFREQ=160\r\n] Expecting: [\r\nOK\r\n]
M (374361644) [ATCMD]: AT RESPONSE: match condition 1 at position 0 (1 ms, 0 byte(s), buf_start=0)
M (374379655) [ATCMD]: AT COMMAND: [AT+CIPSNTPCFG?\r\n] Expecting: [+CIPSNTPCFG:1], [+CIPSNTPCFG:0]
M (374390661) [ATCMD]: AT RESPONSE: match condition 2 at position 0 (2 ms, 0 byte(s), buf_start=0)
M (374408670) [ATCMD]: AT COMMAND: [AT+CIPSNTPCFG=1,0,"pool.ntp.org"\r\n] Expecting: [\r\nOK\r\n], [\r\nERROR\r\n]
M (374422674) [ATCMD]: AT RESPONSE: match condition 1 at position 0 (3 ms, 0 byte(s), buf_start=0)
M (374440684) [ATCMD]: AT COMMAND: [AT+CIPSNTPCFG?\r\n] Expecting: [+CIPSNTPCFG:1], [+CIPSNTPCFG:0]
M (374451689) [ATCMD]: AT RESPONSE: match condition 1 at position 0 (2 ms, 0 byte(s), buf_start=0)
M (374559766) [WIFI]: WiFi initialized and ready.
True
```

### wifi.stop()

Stop and deinitialize the wifi interface. Free all resources used.


### wifi.status()

Returns 2-items tuple containing the current wifi interface status `(num_stat, txt_stat)`<br>

(89, 'Idle')<br>
(98, 'Not started')<br>

### wifi.ntptime([set])

Get the current time from NTP server.
If the optional argument `set` is `True`, system RTC time is updated.<br>
Returns the **unix time** (number of seconds that have elapsed since 00:00:00 Thursday, 1 January 1970).<br>

### wifi.baudrate([bdr])

Set or get the current ESP8266 baudrate.<br>
With no arguments returns ESP8266 baudrate.<br>
If `bdr` is provided, sets ESP8266 baudrate. The changed baudrate takes effect immediately and is stored in ESP8266 flash and will be as default.<br>
Accepted baudrates are: `[115200, 230400, 460800, 921600, 1000000, 2000000]`.<br>


### wifi.sslbuffer([size])

Set or get current ESP8266 SSL buffer size.<br>
With no arguments returns current ESP8266 SSL buffer size.<br>
If `size` is provided, sets ESP8266 SSL buffer size.
Allowed range is 2048 ~ 16384<br>
Default value: 4096<br>
SSL buffer size affects the SSL operations. Sometimes it may be necessary to increase the buffer size above default.

### wifi.mode([mode])

Set or get current ESP8266 SSL mode.<br>
0 - CA is disabled, so ESP8266 can verify SSL server<br>
2 - CA is enabled, so ESP8266 can verify SSL server<br>
With no arguments returns current ESP8266 SSL mode.<br>


### wifi.ifconfig()

Get current wifi interface configuration.<br>
Returns 5-items tuple: **`(IP, gateway, mask, dns1, dns2)`**<br>
```python
>>> wifi.ifconfig()
('192.168.0.25', '192.168.0.1', '255.255.255.0', '83.139.103.3', '83.139.121.8')
>>> 
```

### wifi.reset())

Reset ESP8266.<br>
After the reset the wifi interface is started and initialized.

### wifi.atcmd(cmd, timeout=500, response=('OK', 'ERROR'), delay=5, incresp=True)

Execute any AT Command.<br>
This method provides flexible and feature rich way of executing AT Commands and parsing the result.<br>
Single or multiple AT commands can be executed and single or multiple responses can be processed.<br>
<br>
**Single AT command processing**<br>

| Argument | Description |
| :---: | :--- |
| `cmd` | **string** starting with `AT` |
| `response` | **string** containing expected command response<br>or<br>**tuple** of strings containing the condition on which the waiting for the response will be terminated as successful |
| `timeout` | timeout in ms for waiting for the response.<br>Default 500 |
| `incresp` | If set to `False` the terminating condition will not be included in the result.<br>Default: `True` |
| `delay` | not used |

<br>

**Multiple AT command processing**<br>

| Argument | Description |
| :---: | :--- |
| `cmd` | **tuple** containing the AT commands to be executed.<br>Each tuple item must itself be a tuple:<br>**`(command_data, is_data, timeout, response, repeat, incresp)`**<br>`command_data` - at command or data to be send<br>`is_command` set to `True` if `command_data` is data to be send, not the command |
| `response` | not used, `response` from command tuple is used |
| `timeout` | not used, `timeout` from command tuple is used |
| `incresp` | not_used, `incresp` from command tuple is used |
| `delay` | delay between commands in ms |

