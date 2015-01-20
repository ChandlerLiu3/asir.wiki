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

> LTC6804-1, 2 ports, (A and B) daisy-chain communication; LTC6804-2, 1 port (A)

> States

* IDLE
* READY
* ACTIVE

