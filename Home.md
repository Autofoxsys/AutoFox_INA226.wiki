# Example simple circuit set-up.
In this very simple case we measure the voltage across the load (between VIN- and ground), which is simply the voltage supplied to the Trinket Pro board itself.  I'm using a simple step-down (buck) voltage converter to supply the Trinket with 3.3V (you don't need this to test the example code).

Note that this is a high side measurement (i.e. taken from Vcc as it enters the load).
The voltage that the simple example code reads is between the VBS pin and the ground pin.
The current(and power) is between VIN- and the ground.
You can amuse yourself by taking the VBS lead and attaching it to any other point of voltage that shares the same ground (like the 7V supply voltage in this example). 

![](https://github.com/Autofoxsys/AutoFox_INA226/blob/master/examples/INA226_SingleSensor/SimpleCircuitSingleSensor.png)