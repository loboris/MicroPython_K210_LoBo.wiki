
### ...Editing in progress...

# **machine** Module

## Class **SPI**

---

This class includes full support for using K210 **SPI** peripheral in **master** and **slave** mode<br>
**WS2812** (neopixel) support is also include in this module as it uses the SPI peripheral.<br>

---

<br>

## Create the SPI instance object

### `spi = machine.spi(spihost, baudrate, polarity, phase, firstbit, sck, mosi, miso, cs, duplex, bits)`

| Argument | Description |
| - | - |
| `id` | SPI ID; Default: `machine.SPI.SPI1`; following id's can be used:<br>`machine.SPI.SPI0` hardware SPI  #0<br>`machine.SPI.SPI1` hardware SPI #1<br>`machine.SPI.SPI_SLAVE` hardware SPI **slave**<br>`machine.SPI.WS2812_0` hardware SPI #0 in WS2812 mode<br>`machine.SPI.WS2812_1` hardware SPI #1 in WS2812 mode |
| `baudrate` | SPI clock speed in Hz; Default: 1000000 |
| `mode` | defines the SPI operating **mode** (0-3); Default: 0 |
| `polarity` | SPI polarity; `0` or `1`; Default: 0<br> only used if `mode` is not set |
| `phase` | SPI phase; `0` or `1`; Default: 0<br>polarity & phase defines the SPI operating **mode** (0-3):<br>`mode = (polarity<<1) + phase`<br> only used if `mode` is not set |
| `firstbit` | Send MSB or LSB bit first; default: MSB<br>use constants `machine.spi.MSB` or `machine.spi.LSB` |
| `sck` | SPI SCK pin; Any valid and used K210 pin |
| `moosi` | SPI MISI pin; Any valid and used K210 pin |
| `miso` | SPI MISO pin; Any valid and used K210 pin |
| `cs` | Optional; SPI CS pin; Any valid and used K210 pin<br>If set, CS activation and deactivation is handled by the driver, if not set, SPI select and deselect must be handled by user |
| `duplex` | Select wether SPI operates in **fullduplex** or **halfduplex** mode<br>In **fullduplex** mode SPI writes and reads data at the same time<br>In **halfduplex** mode SPI writes data first, then reads data<br>Default: `True` |
| `bits` | Number of bits; Default: 8; range: 4 - 32 |

Only `sck`, `mosi` and `miso` are required, all the other arguments are optional and will be set to the default values if not given.<br>
All arguments, except for `id` are **KW** arguments and must be entered as `arg=value`.<br>

<br>

### `spi.deinit()`

Deinitialize the SPI object, free all used resources.

<br>

### `spi.read(len [,val])`

Read `len` bytes from SPI device.<br>
Returns the string of read bytes.<br>
If the optional `val` argument is given, outputs `val` byte on mosi during read (if duplex mode is used).

<br>

### `spi.readinto(buf [,val])`

Read bytes from SPI device into buffer object `buf`. Length of `buf` bytes are read.<br>
If the optional `val` argument is given, outputs `val` byte on mosi during read (if duplex mode is used).

<br>

### `spi.readfrom_mem(address, length [,addrlen])`

Writes `address` to the spi device and reads `length` bytes.<br>
The number of the `address` bytes to write is determined from the `address` value (1 byte for 0-255, 2 bytes for 256-65535, ...).<br>
The number of `address` bytes to be written can also be set by the optional argument `addrlen` (1-4).<br>
Returns the string of read bytes.<br>

<br>

### `spi.write(buf)`

Write bytes from buffer object `buf` to the SPI device.<br>
Returns `True` on success, `False` ion error<br>

<br>

### `spi.write_readinto(wr_buf, rd_buf)`

Write bytes from buffer object `wr_buf` to the SPI device and reads from SPI device into buffer object `rd_buf`.<br>
The lenghts of `wr_buf` and `rd_buf` can be different.<br>
In **fullduplex** mode write and read are simultaneous. In **halfduplex** mode the data are first written to the device, then read from it.<br>
Returns `True` on success, `False` ion error<br>

<br>


## Slave mode

soon...

## WS2812 mode

soon...

