## Good options in 2014 - 2015

* Linear LTC6804
* Freescale MC33907/8

## LTC6804-1/2

> 2 sections of operations

* core circuit
* isoSPI circuit

Both sections have an independent set of operating states, and shutdown timeout.

### core circuit

> states

* sleep
    + reference and ADC are powered down
    + watchdog timed out
* standby
* refup
 + REFON bit needs to 1, so that the chip can get into this state
* measure


