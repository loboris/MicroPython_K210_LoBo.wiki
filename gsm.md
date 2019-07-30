
# network Module

## Class gsm

This module includes full support for using various GSM/GPRS modules connected via UART for Internet access as well as for sending/receiving SMS messages.

2G, 3G or 4G modules can be used, tested with Simcom and Telit modules, but any module should work.<br><br>

---

### Connecting the GSM module

| K210 pin | GSM module | Notes |
| :---: | :---: | :--- |
| TX | Rx | GSM module Rx pin (input) |
| RX | Tx | GSM module Tx pin (output) |
| GND | GND  | Power supply ground |
| ... | Vcc  | GSM module power supply, usualy 3.4~4.2 V (LiPo battery) |

*No flow control is used*. 

> **GSM modules usualy have IO interface pins working in 2.8 or 1.8 V range.<br>When connecting to K210 3.3V pin, level shifters must be used**

If the GSM module has 2.8V interface pins (like **SIM800**), the module **output** (Tx) can be connected directly to K210 **input** (Rx).

GSM module **input** (Rx) can be connected to the K210 **output** (Tx) via schottky diode in a way that diode cathode is facing K210 pin.<br
GSM module pin must have pull-up resistor to 2.8V (SIM800 has this resistor integrated).

**Some GSM modules have ON/OFF pin**. If used, it must be handled outside of this module.

---

All GSM operations are controlled by the FreeRTOS task.

After initialization, the GSM can be in two different states:

**online** - connected to the Internet, all network functions works the same way as with Internet connection via WiFi.

**offline** - disconnected from the Internet, SMS functions can be executed as well as any of the GSM **AT commands**

---

## Methods

---

### gsm.start( tx=pinnum, rx=pinnum, apn="provider_apn" [rts=-1, cts=-1, user="", password="", connect=False, wait=False, roaming=False] )

Start the GSM task, initialize GSM, optionaly start PPPoS and connect to the Internet.

All arguments are **KW** arguments.

*Pins have to be given as* **pin numbers**, *not the machine.Pin objects*

| Argument | Description |
| - | - |
| tx | UART Tx output on K210, connected to the GSM Rx input |
| rx | UART Rx input on K210, connected to the GSM Tx output |
| apn | Your Internet provider APN |
| rts | optional, default: not used |
| cts | optional, default: not used |
| user | optional, default="", user name if required by the provider |
| password | optional, default="", password if required by the provider |
| connect | optional, default=`False`, connect to the Internet after GSM initialization if set to True |
| wait | optional, default=`False`, wait for operation to finish if set to True. If False, return immediately, connection status can be checked with *gsm.status()* |
| roaming | optional, default=`False`, enable connection in roaming if set to `True` |


### gsm.stop([wait])

Disconnect from the Internet if connected, stop the GSM task and free the memory used.<br>
If the optional argument `wait` is `True`, waits until the gsm tack is stopped..


### gsm.status()

Return the current GSM status as tuple of numeric and string values.<br>
Possible return values:

* **(98, Not started)** GSM task not started or initializing
* **(0, Disconnected)** PPPoS started, disconnected from Internet
* **(1, Connected)** PPPoS started, connected to Internet, network functions can be used
* **(2, Connecting)** PPPoS started, connecting to Internet, network functions cannot yet be used
* **(89, Idle)** GSM initialized, PPPoS not started, SMS and AT commands can be used


### gsm.ifconfig()

Get gsm connection properties.<br>
Returns the current network configuration as 3-item tuple `(ip_address, net_mask, gateway_ip)`.


### gsm.connect([args])

If in **Idle** state, start PPPoS and connect to the Internet.

Optional arguments:

| Argument | Description |
| :---: | :--- |
| `connstr` | Use the specified connection string instead of the dafault one **`"ATDT*99***1#\r\n"`**<br>For exampe, `"AT+CGDATA=\"PPP\",1\r\n"` can be used, or other specific to the GSM module used.|
| `fullinit` | If `True`, perform a full GSM initialization before connect<br>Default; `False` |
| `wait` | If `True` wait for the connection to be established<br>Default: `False` |


### gsm.disconnect([wait])

If in **Connected** state, disconnect from Internet and stop PPPoS.<br>
If the optional argument `wait` is `True`, waits for disconnection.


### gsm.debug(True|False)

Enable or disable low level gsm module communication logging.


### gsm.sendSMS(gsm_num, msg)

Send SMS message **msg** to the gsm number **gsm_num**.<br>
The number has to be in the international format *<counry_code><number>*

Returns `True` if message successfully sent, `False` if not.


### gsm.checkSMS(sort=gsm.SORT_NONE, status=gsm.SMS_ALL)

Chech the number of received messages.

Returns **tuple** of message indexes or `None` if no messages are found.<br>
Returned indexes can be sorted by message time in ascending (`gsm.SORT_ASC`) or descending (`gsm.SORT_DESC`) order.

All, read or unread messages can be checked (`gsm.SMS_ALL`, `gsm.SMS_READ`, `gsm.SMS_UNREAD`).


### gsm.readSMS(idx [,delete=False])

Read and return the message at index **idx** or *None* if no message is found at that index.

If the optional argument **delete** is `True` delete the message after reading.

The message is returned as 7-item tuple:

| Position | Content | Note |
| - | - | - |
| 0 | idx | integer, message index |
| 1 | status | string: **"REC UNREAD"** or **"REC READ"** |
| 2 | from | string, sender's GSM number in international format |
| 3 | time | string, message time as string in GSM format |
| 4 | timeval | integer, message time as unix time |
| 5 | tz | integer, message time zone |
| 6 | msg | string, message text |


### gsm.deleteSMS(idx)

Delete the message at index **idx**. Returns `True` on success or `False` if no message is found at that index.


### gsm.sms_cb(function [,interval])

Register the **callback function** which will be executed on new message arrival.

Message check interval can be set by optional **interval** argiment to 5 ~ 86400 seconds. Default check interval is 60 seconds.

The argument returned to the callback function is tuple of **unread** message indexes sorted in descending order.

Use **gsm.sms_cb(None)** to **unregister** callback function and stop checking for new messages.

```python
def smscb(indexes):
    if indexes:
        msg = gsm.readSMS(indexes[0], True)
        if msg:
            print("New message from", msg[2])
            print(msg[6])

gsm.sms_cb(smscb, 30)
```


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
