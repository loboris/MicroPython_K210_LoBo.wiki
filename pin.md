# **machine** Module

## Editing in progress ...


## Class **Pin**

This class includes support for using K210 **gpios**<br>
`GPIOHS` are used for Pin functions<br>
* Configurable as input or output
* Each IO is an independent interrupt source
* Edge-triggered or level-triggered interrupt support
* Each IO can be assigned to one of the 48 pins on the FPIOA
* Configurable pull-up and pull-down resistors, or high impedance in input mode

<br>

## Create the Pin instance object

### `pin = machine.Pin(gpio [,args])`

| Argument | Description |
| :---: | :--- |
| `gpio` | gpio number, if invalid or used gpio number is entered, an exception will be raised |
| `mode` | _optional_; pin operating mode<br>use one of the constants: `IN`, `OUT`<br>default: `IN` |
| `pull` | _optional_; activate internal pull resistor if pin is configured as input<br>use one of the constants: `PULL_UP`, `PULL_DOWN`, `PULL_FLOAT`<br>default: `PULL_FLOAT` |
| `value` | _optional_; set the initial value for an output pin; default: do not set |
| `handler` | _optional_; Pin irq callback function<br>If set, the pin **interrupt** will be enabled and the given function will be called on interrupt<br>default: no irq enabled |
| `trigger` | _optional_; the pin interrupt mode<br>use on of the constants: `IRQ_DISABLE`, `IRQ_RISING`, `IRQ_FALLING`, `IRQ_ANYEDGE`<br>default: `IRQ_DISABLE`<br>_Note:_ Level interrupts are currently not enabled.|
| `debounce` | _optional_; debounce time on pin interrupt in micro seconds, `0` for debounce disable<br>valid range: 100 - 500000 &micro;s<br>default: `0` |

Only `gpio` argument is required, all the other are optional and will be set to the default values if not given.<br>
Arguments `value`, `handler`, `trigger`, `debounce` must be given as **kw** arguments (`arg=value`)

<br>

## Methods

<br>

### `pin.init([args])`

Change the pin configuration and options after the pin instance object was created.

For arguments description see _Create the Pin instance object_ above.

<br>

### `pin.deinit()`

Deinitialize the Pin object, free all resources..

<br>

### `pin.value([val])`

Get or set the pin value.<br>
If no argument is given, returns the current pin value (level), `0` or `1`<br>
It the `val` argument is given, set the pin level. `val` can be `0`, `1`, `False` or `True`

**Note**: If the pin is set to output mode (`OUT`), the returned value will always be `0`<br>

<br>

### `pin.irqvalue()`

Returns the pin level at the time when the last interrupt occured.<br>
Can be used inside the interrupt handling function.

<br>

### `pin.irqenable(True|False)`

Enable or disable pin interrupt.

<br>

### `pin.stat([reset])`

Returns the pin interrupt counters tuple:<br>
**`(pin, gpio_id, num_interrupts, num_callbacks, num_missed_cb)`**<br>
It the _optional_ agumetn `reset` is `True`, resets all interrupt counters.

