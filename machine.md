# **machine** module

**machine** module contains various methods and classes related to K210 hardware.
<br><br>

## Methods

### machine.freq([new_freq])

Get or set the current K210 CPU clock in Hz<br>
Executed without an argument returns the current CPU clock in Hz.<br><br>
When setting the frequency, `new_freq` argument can be entered in Hz or MHz.<br>
Only frequencies from 200Hz to 800Mhz are supported.<br>
Frequencies above 400 MHz are considered as overclocking frequencies and may not work on some boards.<br>

## machine.reset()

Reset the K210<br>

## machine.random(limit [,upper_limit])

Returns random number between `0` and `limit`<br>
If the optional `upper_limit` argument is given, returns random number between `limit` and `upper_limit`<br>

***

> The following functions are only for Sipeed boards which have RGB led

## machine.initleds()

Initialize the RGB leds.

## machine.setled(led, value)

Set the led state.<br>
`led` can be `machine.LEDR`, `machine.LEDG` or `machine.LEDB`<br>
`value` can be `True` (led on) or `False` (led off)



