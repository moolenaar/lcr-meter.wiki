Link to the schematic(PDF): [click here](https://github.com/moolenaar/lcr-meter/blob/develop/doc/LCR_xmega32A4.pdf). Please note that the gschem file contains the most up to date schematic. This PDF might be outdated, but is quite usefull to get an overall view of the electronics of the LCR-Meter.

The LCR-Meter is built around Atmel Atxmega 32A4 micro controller. This micro-controller has a 12 bit 1MSPS DAC that is used to generate the sinusoidal waveform. It als has a 12 bit 2 MSPS ADC that is used to measure the output of the DAC (reference) the measurement signal, a signal to measure the response of the MUX and to measure the battery.

For display a 128 x 32 pixel LCD is used. The typenumber is LCD-AG-C128032R and I bought it  on Ebay for about 4 euros (exclusive package and posting). The LCD is connected to the CPU using  SPI. This is a one direction communication; the CPU can write into the memory of the LCD but cannot read it.
