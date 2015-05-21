The LCR-Meter uses a voltage divider to determine the impedance of the unknown component. Using the measurement frequency the capacitance or inductance value can be calculated.

![divider](https://github.com/moolenaar/lcr-meter/blob/develop/doc/divider.jpg)

The relationship between Rx and Rref (if the component being measured is a resistor) is depicted in the following image. The normalized factor 1 / (Rx + 1)  is visualized along the x-axis and the measurement value Vmeasurement  / Vgenerator is viualised along the y-axis.

![transfer](https://github.com/moolenaar/lcr-meter/blob/develop/doc/transfer.jpg)

For large Rx values the measurement voltage becomes small. So LCR-Meter uses only the first part up to Vmeasurement  / Vgenerator = 1.3 (x-axis).

The type of component (resistor, inductor or capacitor) can be determined in two ways. First by using the phase between the input signal and the measurement signal. This method did not produce accurate values in my setup. So I used a different approach. The type of component can also be determined by observing the measurement value using different measurement frequencies. If the measurement value deceases with higher frequencies the component is actually a capacitor. If the measurement value increases with higher frequencies the component is an inductor. If the measurement value does not change then the component is a resistor.

![block schema](https://github.com/moolenaar/lcr-meter/blob/develop/doc/block%20schema.jpg)

The LCR-Meter uses an analog multiplexer to change the measurement scale. A standard 74HC4051 is used. This multiplexer has, at 3.3V power supply, a resistance of about 80 ohms that varies considerably with temperature and different signal voltages. So a third ADC is used to measure the resistance of this multiplexer as a function of the voltage from the DAC. 

The signal form the ADC is filtered in a narrow band bandpass filter before it is fed to the calculation algorithm. A goertzel type of filter is used as it requires modest CPU power and delivers very steep filter characteristics. This filter removes the DC offset from the signal and suppresses unwanted signals like the 50 Hz or 60 Hz noise radiated from the power lines.

The DAC produces a sinusoidal waveform of 1V top-top with a frequency varying from 50 Hz up to 100KHz with 32 times over sampling. Resistors are measured using 200 Hz. At this frequency parasitic capacitances do not influence the measurement much and it far away enough from 50 Hz / 60 Hz power line noise signal.
Small capacitors can best be measured at 1 KHz. This frequency is reduced to 50 Hz for large electrolytic capacitors. 
Large inductors like power line transformers can be best be measured with a frequency of 50 Hz, but small inductors of a few uH or less require a measurement frequency of 100 KHz.   
