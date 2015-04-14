# ECU

## Why should I "Update service Component and BSWM Descriptions"?

1. load the Bsw service require port info, and we need to re-connect them to Bsw
2. probably load the events defined in SWC, and we need to map events to OS tasks.

## What does mean "Calculate handle IDs"?


## RTE name mapping

There is macro definition as an alias of the RTE interfaces, such as:

    #define Rte_Call_PortDet_ReportError Rte_Call_SwcCyclicCounter_PortDet_ReportError

## Exercise Questions

> in page 48: how to add user?

> how to add network channel?

## What is the AUTOSAR standard interface?

## RTE event

> Where does it come?

* ..

> How does a data received event (DRE) drive the data receiver?

* How does the receiver get the data?

> The S/R can work without DRE by explicitly RTE API call.

the receiver will get the current value when calling the API.

> DET Error Hook, user callback function

* OS_TASK_Rte_TimeTask
  + CanSM_MainFunction
  + CanSM_MainFunctionInternal
    - Det_ReportError -> macro DET_NOTIFICATIONS (generated)
      * My_DetCallback (configured)

## OSEK

> OSEK-VDK (Vehicle Distributed eXecutive)

OSEK (Offene Systeme und deren Schnittstellen für die Elektronik in Kraftfahrzeugen; English: "Open Systems and their Interfaces for the Electronics in Motor Vehicles") is a standards body that has produced specifications for an embedded operating system, a communications stack, and a network management protocol for automotive embedded systems.

OSEK was founded in 1993 by a German automotive company consortium (BMW, Robert Bosch GmbH, DaimlerChrysler, Opel, Siemens, and Volkswagen Group) and the University of Karlsruhe. In 1994, the French cars manufacturers Renault and PSA Peugeot Citroën, which had a similar project called VDX (Vehicle Distributed eXecutive), joined the consortium. Therefore, the official name is OSEK/VDX

> ORTI

OSEK Runtime Interface

> ISO 15765

ISO 15765-2, or ISO-TP, is an international standard for sending data packets over a CAN-Bus. The protocol allows for the transport of messages that exceed the **eight bytes** maximum payload of CAN frames. ISO-TP segments longer messages into multiple frames, adding metadata that allows the interpretation of individual frames and reassembly into a complete message packet by the recipient. It can carry up to **4095 bytes** of payload per message packet.

The most common application for ISO-TP is the transfer of diagnostic messages with OBD-2 equipped vehicles using KWP2000 and UDS, but is used broadly in other application-specific CAN implementations.

> ISO UDS & KWP Diagnostics (incl. OBD)

1. ISO UDS: 14229-1 (2013)
    * EFI (Electronic Fuel Injection)
    * Automatic Gear Box
    * ABS (Auti-lock Braking System)
2. CAN-TP: 15765-3
3. WKP2000: for OBD, ISO 14230

Unified Diagnostic Services (UDS) specifies data link independent requirements of automotive diagnostic services in road vehicles.[1] UDS is codified in ISO 14229-1:2013 and allows diagnostics to control functions on an in-vehicle Electronic Control Unit (ECU). Typical functions ECUs control are electronic fuel injection(EFI), automatic gear box, anti-lock braking system, etc. all connected to a serial data link embedded in a road vehicle. The diagnostic communication over controller area network (DoCAN) is specified in ISO 15765-3[2] and ISO 14229-3.

Keyword Protocol 2000, abbreviated KWP2000, is a communications protocol used for on-board vehicle diagnostics systems (OBD). This protocol covers the application layer in the OSI model of computer networking. The protocol is standardized by International Organization for Standardization as ISO 14230. KWP2000 also covers the session layer in the OSI model, in terms of starting, maintaining and terminating a communications session.

## Tools

### Debugger - Lauterbach / Trace32

* Trace32 - ICE: In circuit emulator
* Trace32 - ICD: In circuit debugger
* Trace32 - FIRE: Fully Integrated RISC emulator
