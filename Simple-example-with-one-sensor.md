# INA226_SingleSensor Example
This example demonstrates the most simple usage of the AutoFox_INA226 class.
In the circuit diagram below a INA226 sensor module is used to simply measure the power consumption of the Trinket Pro 3.3V.

We begin by configuring the AutoFox_INA226 object, specifying the I2C address of the INA226 sensor and the value of the shunt resistor.  The default of address of the module I bought is 0x40.  This can be overridden by bridging some solder pads on the rear of the module (but that's another discussion).

`status theErrorCode = ina226.Init(INA226_IC2_ADDRESS, SHUNT_RESISTOR_OHMS);`

With the default configuration, the module continuously samples two voltages:
1. The voltage across the VIN+ and VIN- pins (there's an external shunt resistor across these two pins), we call this the shunt voltage.
2. The voltage between VBUS and GND.

Most of the time, you'll possibly want to connect the power supply to the VIN+ pin, the VIN- to the VBUS pin and your load between the GND of the power supply and the VIN- pin.

You can now read the voltage, current and power:

`    double theVoltage_V = ina226.GetBusVoltage_uV() / 1000000.0;`

`    double theCurrent_mA = ina226.GetCurrent_uA() / 1000.0;`

`    double thePower_mA = ina226.GetPower_uW() / 1000.0;`

In the example, I convert the measurements to 'doubles' to simply display.
The library itself avoids the use of doubles except during configuration where we can generally afford the time penalty.

![](https://github.com/Autofoxsys/AutoFox_INA226/blob/master/examples/INA226_SingleSensor/SimpleCircuitSingleSensor.png)


