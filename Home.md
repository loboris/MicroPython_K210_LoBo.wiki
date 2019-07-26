# MicroPython for Kendryte K210


> This MicroPython port is now in a stable phase, but some bugs and issues can be expected, please report<br>
> All standard MicroPython functionality and modules are implemented, as well as advanced thread support, file system support and display module.<br>
> *Modules providing support for still unsupported K210 peripherals will be implemented soon*
> 

***

> For discussion about this MicroPython port please wisit the [dedicated Forum](https://loboris.eu/forum/forumdisplay.php?fid=17)


***

This implementation is based on [**MaixPy**](https://github.com/sipeed/MaixPy)<br>
Based on *kendryte-freertos-sdk* (modified to include some needed features not yet implemented) it brings many new features:

* MicroPython core based on latest release build from [main Micropython repository](https://github.com/micropython/micropython), unchanged except for the thread support and other changes needed to work with 64-bit RISC-V.
* Running **two** independent Micropython instances on two K210 cores is supported.<br>Data exchange between instances is supported.
* Refactored **_thread** module with many new features, based on my [MicroPython for ESP32](https://github.com/loboris/MicroPython_ESP32_psRAM_LoBo/wiki/thread) _thread module
* Full support for **LittleFS** on internal Flash.<br>SPIFFS is also supported (with directories support) and can be selected when building.
* Full support for Fat32 file system on external SD Card
* Full filesystem timestamp support for LittleFS, SPIFFS and Fat32
* **ymodem** module for file transfer to/from K210 board using ymodem protocol is provided
* **uhashlib** and **ucryptolib** using K210 hardware AES are implemented
* **Display** module ported from my [MicroPython for ESP32]
(https://github.com/loboris/MicroPython_ESP32_psRAM_LoBo/wiki/display) display module
* Full **network** support for **WiFi** (based on ESP8266/ESP8285) and **GSM** modules.
* **usqlite3** module, data base on internal flash or SD Card, in-memory database supported
* **pye**, full screen file editor (as python frozen module) is provided
* **MPyTerm**, serial terminal emulator specially designed for MicroPython is provided.<br>
Included are commands to syncronize MicroPython time from PC, change the REPL baudrate, transfer files to/from MicroPython filesystem (including transfering whole directories).<br>Fast block file transfer is used, protected with CRC.
* **Eclipse** project files included.<br>To include it into Eclipse goto:<br> `File->Import->General->Existing Projects into Workspace`<br>`Select root directory` [select *MicroPython_K210_LoBo* directory]<br>`Finish`.<br>Rebuild index<br>Execute `Index->Freshen All Files`.
* Many modules from my [MicroPython for ESP32](https://github.com/loboris/MicroPython_ESP32_psRAM_LoBo/wiki) port are already ported, porting some others is planned.
* _More to come soon ..._

<br>

***

This MicroPython port was tested on **Sipeed's MAIX** boards.<br>
Here are some links to the distributors:

[Seed](https://www.seeedstudio.com/sipeed)<br>
[AnalogLamb](https://www.analoglamb.com/product/sipeed-maix-bit-for-risc-v-aiiot-with-lcdcamera-development-board/)<br>
[Banggood](https://www.banggood.com/search/sipeed.html?sbc=1) (prices to high)<br><br>
It should also work on [Kendryte KD233](https://www.analoglamb.com/product/dual-core-risc-v-64bit-k210-ai-board-kendryte-kd233/), probably with some modifications, but it was not tested.

---
