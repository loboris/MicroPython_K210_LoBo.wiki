# **machine** Module

## Class **Timer**

***

This class includes support for using K210 **hardware timer** peripheral<br>

> K210 system has three TIMER modules, each with 4 channels, with the following characteristics:
> * 32-bit counter width
> * Configurable as up or down counter
> * Independent clocks
> * Configurable polarity for each interrupt
> * Configurable individual or combined interrupt output flags
> * Each timer has a read/write consistent register
> * Timer reload output, switches whenever the timer counter is reloaded
> * Output PWM mode , 0 % -100% duty cycle

***

<br>

## Features

Several timer operational modes are available:

| Mode | Description |
| :---: | :--- |
| ONE_SHOT | When timer is started, it runs for defined time and stops.<br> If given, the callback function is executed when the defined time elapses. |
| PERIODIC | Timer runs repeatedly until explicitly stopped.<br>When defined time elapses the callback function is executed, if given |
| CHRONO | Used for measuring the elapsed time with **&#181;s** precision.<br>Can be started, paused, resumed and stopped |

* Up to 12 **hardware timers** can be used.<br>
* In CHRONO mode timers uses **1 MHz** clock as timer base frequency to achieve **1 &#181;s** resolution.
* In other modes timers uses hw timer clock as timer base frequency, resulution of **1 &#181;s** is available.
* Each timer keeps track of number of timer events and number of executed callbacks
<br>

> **PWM** and **Timer** clases uses the same K210 timers.<br>
> If some channel is used for **Timer** it cannot be used for **PWM** and vice versa.

_**Warning:**_<br>
> Due to MicroPython callback latency, some callbacks **may not be executed** if the timer period is very short.<br>
> The number of events and executed callbacks can be checked using `tm.events()` method.

<br><br>


## Create the Timer instance object

### tm = machine.Timer(timer_no)

`timer_no` argument is the timer number to be used for the timer.<br>
Range: 0 ~ 11<br>
<br>

## Methods

## tm.init(period, mode, callback, pin)

| Argument | Description |
| :---: | :--- |
| `period` | Timer period in **&#181;s**, only used for PERIODIC and ONE_SHOT timers<br>Default: 1000000 &#181;s<br> |
| `mode` | Timer mode of operation.<br>Use constants:<br>`machine.Timer.ONE_SHOT`<br>`machine.Timer.PERIODIC`<br>`machine.Timer.CHRONO`<br>Default: PERIODIC |
| `callback` | The Python **callback function** to be executed on timer event<br>Default: `None` |
| `pin` | GPIO pin to be used as debug output.<br>If used, the gpio level will toggle on each timer event.<br>Default: -1 (not used) |

All arguments must be given as **kw** arguments (`arg=value`)<br>
> **The timer of the type `CHRONO` is not started after `timer.init()`**.<br>


## tm.deinit()

Stop and deinitialize the timer, free all used resources.<br>


## tm.value()

Returns the current timer counter value in **&#181;s**<br>
Most useful for **CHRONO** mode timers, as it returns the actual elapsed time.<br>


## tm.pause()

Pause the timer.<br>


## tm.stop()

Stop the timer. Alias for `tm.pause()` <br>
**Only use for timer in CHRONO mode.**<br>


## tm.resume()

Resume the previously paused timer.<br>


## tm.start()

Resume the previously paused/stopped timer.<br>
Same function as `tm.resume()`, but **resets** all timer counters.<br>


## tm.reshoot()

Start the ONE_SHOT timer again.<br>
**Only use for timer in ONE_SHOT mode.**<br>


## tm.timernum()

Returns the hw timer number this timer uses.<br>


## tm.events()

Returns the number of timer events and number of executed callbacks.<br>
The tuple is returned: (num_events, num_cb).<br>
If no callbacks were missed, `num_events = num_cb`.<br>


## tm.isrunning()

Returns `True` if the timmer is currently running, `False` if not.<br>


## tm.period([period])

Get or set the timer period.<br>
Executed without argument, returns the current timer's period.<br>
Executed with `period` argument, changes the timer's period to the new value.<br>


## tm.callback([cb_func])

Disable or change the timer's callback function.<br>
Executed without argument or with `cb_func=None`, **disables** timer's callback.<br>
Executed with `cb_func` argument, changes the timer's calback function to the new one.<br>
**Only use for timers in ONE_SHOT or PERIODIC modes.**<br>

***

## Examples

