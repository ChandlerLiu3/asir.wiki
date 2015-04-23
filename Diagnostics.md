# OBD (On-board diagnostics)

* Since early 1980s
* diagnostic information has varied widely, exceeded the original purpose (might be emission testing, 排放检测)

## Standard Interfaces 

* ALDL (Assembly Line Diagnostic Link), PCM (powertrain control modules) 
    * GM ECM (Engine control module) in 1980
    * 8K bit/s, in 1986, GM XDE-5024B
    * SAE (Society of Automotive Engineers) standardized diagnostic connector and test signals (DTCs), in 1988
* OBD-I (mainly for the emission control system) 
    * The California Air Resources Board (CARB) requires, al new vehicles have some basic OBD capacbility, in 1991. The requirements are generally referred to "OBD-I". 史称OBD-I
    * LA: Los Angeles 排放污染非常严重
* OBD-1.5 GM in 1994, 1995
    * CARB issues the OBD-II
* OBD-II, in 1996
    * OBD-II is made mandatory in U.S.
    * OBD-II connector in car: ![OBD-II connector on car](http://upload.wikimedia.org/wikipedia/commons/8/85/OBD_002.jpg).
    * OBD-II connector diagram: ![OBD-II connector diagram](http://upload.wikimedia.org/wikipedia/commons/c/c7/OBD_connector_shape.svg).
* E-OBD is made by EU (European Union) in 2001
* E-OBD is mandatory by European Union in 2003
* ISO-15765-4 is required to all cars sold in U.S. in 2008;
    * GB18352, 2008.7.1, in China for light vehicles
* HD-OBD (Heavy Duty) is mandatory for the non-passenger car in US, in 2010

## OBD-II signal protocols

OBD-II can only run on these 5 protocols:

* SAE J1850 WPM (pulse-width modulation)
* SAE J1850 VPW (variable pulse width, 10.4/41.6 kbps)
* ISO 9141-2
* ISO 14230 KWP200 (keyword protocol 2000)
* ISO 15765 CAN (250 kbps - 500k bps)
    * pin 6: CAN High
    * pin 14: CAN Low

ISO 27145, SAE J1939-73

## Protocol in different levels

* Physical layer:
    * SAE1969, J1939
* Data Link: 
    * k线，CAN and KWP2000

# UDS

Basically, it is an application level protocol, ISO 14229-1.

UDS runs on the top of ISO 15765-2, CAN-TP, or on some other TP like FlexRay TP, Ethernet TCP/IP, LIN TP, K-Line TP.

MVCI (modular vehicle communication interface), A node works between the ECUs and the diagnostic device.

Each OEM has its own UDS and Fault memory specification.

# ISO 15765-2 CAN-TP

UDS can work on CAN-TP, and this base is used more frequently.


