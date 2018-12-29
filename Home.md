# Please consult the examples in the sidebar ->

## About the INA226

The INA226 is a great little chip for measuring **voltage** (at a point) and also **current** flowing through a circuit.  It also calculates the **power** (Watts) for you.
It can be easily integrated into your electronics project in the form of a small breakout module. [The spec from TI is here.](http://www.ti.com/lit/ds/symlink/ina226.pdf)

![](https://github.com/Autofoxsys/AutoFox_INA226/blob/master/docs/images/ina226.PNG)

***

The INA226 can measure voltages from 0 to 36V.  You may notice that many of the traces on the PCB are very narrow and ask yourself just how much current it can handle.  If you plan to measure current (and why wouldn't you) then you should connect your load at the bigger terminals IN+ and IN-, rather than the smaller terminals to the left in the picture above.  This way, any load current that does flow _through_ the module will do so via the 0.1 Ohm resistor (the big one marked R100) and this will be the determining factor in how much current it can handle (You could consider replacing this resistor by one of your own (with a higher power rating) if you really need to).

The INA226 has two modes of operation, single shot or continuous.  You can configure the voltage sampling duration and averaging if you need to.  I won't go into that here - the library supports doing that configuration but I'll let you consult the spec sheet for the INA226 to see how it works.

You may have noticed the ALE pin on the INA226.  This feature allows you to configure an alert for low voltage or high current for example.  You would connect this pin to a GPIO pin on your micro-controller (one that supports interrupts) and then, using the library API, you program what alert condition you would like and the trigger value.  You can configure the alert to continually trigger so long as the condition is true of fire just once until you reset it.  This can be handy to detect low battery without polling the voltage level continually.  Similarly, if you know that your circuit can only handle 3 Amps, you could trigger an alert at 3A to cut power, for example. 

## Connecting the INA226
![](https://github.com/Autofoxsys/AutoFox_INA226/blob/master/docs/images/INA226-overview.PNG)

To use the INA226 you will need a micro-controller that supports I2C.  You can power the INA226 with a 3.3V or 5.0V supply. Your should connect the ground of your load (e.g. circuit, lamp, motor, etc.) to the ground of the INA226 such that they share a common ground.  In the diagram above I've connected the VBS (VBUS) pin to the IN- (V-) pin to measure the voltage being delivered to the load (rather than the slightly higher voltage being produced by the source).

***
![](https://github.com/Autofoxsys/AutoFox_INA226/blob/master/docs/images/inserting_ina226.PNG)


I've provided two simple examples with the library.
Their Wiki pages are linked on the sidebar to the right.

These examples were tested on a Trinket Pro 3.3V.