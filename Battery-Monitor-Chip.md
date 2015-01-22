## Good options in 2014 - 2015

* Linear LTC6804
* Freescale MC33907/8

## LTC6804-1/2

> 2 sections of operations

* core circuit
* isoSPI circuit

Both sections have an independent set of operating states, and shutdown timeout.

### core circuit

> States

* sleep
    + reference and ADC: powered down
    + watchdog timed out
    + support current to be minimum
    + isoSPI port: IDLE state
* standby
    + wake up from sleep, then get into standby
    + reference and ADC: off
    + timer (watchdog / SW dischange) is running
* refup
    + REFON bit needs to 1 (by WRCFG command), so that the chip can get into this state
    + reference: powered up
    + ADC: off
    + go to measure when received ADC command, it is faster to start ADC than from the STANDBY state.
    + REFON bit = 0 or watchdog timer expires, go back to standby
* measure
   + performing ADC conversions
   + when the REFON = 1, the core returns back to REFUP state after conversion is done
   + otherwise, return to STANDBY
   + only the ADC conversion command or diagnostic command will place the Core to MEASURE state

### isoSPI circuit

* LTC6804-1, 2 ports, (A and B) daisy-chain communication;
* LTC6804-2, 1 port (A)

> States

* IDLE
  + isoSPI ports: all power down
  + WakeUp to READY state
  + t<sub>READY</sub> < t<sub>WAKE</sub>
  + when core is in STANDBY state, isoSPI circuit goes to READY state in t<sub>READY</sub> 
* READY
  + after t<sub>IDLE</sub> = 5.5ms without activity, the chip goes back to IDLE
  + state turns to ACTIVE when data is transmitting or receiving.
* ACTIVE
  + transmitting or receiving data
  + cost the most power
  + supply current increase with clock frequency, because the isoSPI pulse density increases.

### ADCs

  2 ADCs per LTC6804, they can work at the same time, simultaneously.

> ADC modes

6 modes from 27Hz (filtered), 7k Hz (normal) to 27k Hz (Fast).

> Measuring Cell Voltages (ADCV)

* select number of channels
* choose ADC mode
* C0 - C12, 13 pins measures 12 pairs of input: C1 - C0, C2 - C1, ...
* under / over voltage: configuration register group, set a flag for overflow in the status register group B.

> Auxiliary (GPIO) Measurements (ADAX)

* measure GPIO input, GPIO1-5,
* OK to choose an ADC mode
* also measures the 2nd reference

> Measure Cell voltage and GPIOs (ADCVAX)

* measure the 12 cell
* measure the GPIO1 and GPIO2

> ADSTAT Command (Measuring Internal Device Parameters) for system diagnostics

* ITMP: internal die temperature
* SOC: sum of all cells, in the status register group A.
* VA: analog power supply
* VD: digital power supply

> ADC clear commands

* CLRCELL: clear cell voltage register group A, B, C and D, reset to 0xFF;
* CLRAUX: clear auxiliary register group A and B, set to 0xFF;
* CLRSTAT: clear status register group A and B, except the REVCODE

> Open-Wire Check

### 

