# Simple example with Alert
This examples builds on the previous example by adding the alert capability of the INA226.
In this example we program the alert pin of the INA226 module to trigger if the voltage drops below a specified value.  The alert pin is connected to the external interrupt pin (INT1) on the Trinket Pro.  The Alert pin is an open-drain output which goes LOW when the alert condition is triggered.

The following line prepares the input pin on the Arduino:

`  pinMode(ALERT_PIN, INPUT_PULLUP); //Alert pin is open drain, needs a pullup.`

and the next specifies the interrupt handler, _alert_ for when the pin goes LOW:

`  attachInterrupt(digitalPinToInterrupt(ALERT_PIN), alert, LOW);`

while this line configures the alert pin on the INA226:
`  ina226.ConfigureAlertPinTrigger(AutoFox_INA226::eAlertTrigger::BusVoltageUnderLimit, LOW_VOLTAGE_VALUE_ALERT);`

The interrupt handler is very simple, it just sets a global variable to indicate that it fired.  We'll check this variable in our main loop to see if we need to do anything.  It's not particularly realistic as an example as in the loop function we read the voltages anyway, so the interrupt wouldn't seem to fulfill any real purpose.  Ideally our program would be sleeping and then woken up by a low voltage alert for example.

Once we've detected that the alert was triggered we can query what triggered it and reset it as the same time:

` ina226.ResetAlertPin(theAlertCause)`

That's the essentials of what's going on, more explanation in the code itself.

Not shown in the image below is the FTDI programmer which provides power to the Trinket.

![](https://github.com/Autofoxsys/AutoFox_INA226/blob/master/examples/INA226_SingleSensorWithAlert/SimpleCircuitWithAlert.png?raw=true)
