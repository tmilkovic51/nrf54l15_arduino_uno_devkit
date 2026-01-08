# nRF54L15 development board in Arduino Uno form factor
nRF54L15 development board in Arduino Uno form factor, with onboard CMSIS-DAP debugger and nRF21540 RF frontend.

The development board integrates:
* Power supply through USB-C connector or DC barrel jack (input voltage range: 5.5 V - 36 V)
* USB-C connector providing debugger interface and virtual COM port through CMSIS-DAP debugger
* Debugger MCU: STM32F103C8 with CMSIS-DAP firmware
* Target MCU: nRF54L15
* RF frontend module: nRF21540
* Dual antenna interfaces (PCB antenna and u.FL connector), selectable by GPIO
* Lithium battery connector
* nPM1100 PMIC and battery charger
* 4x SK6805 individually addressable RGB LEDs
* Pin headers compatible with Arduino Uno form factor

## PCB front:
![nRF54L15 Arduino Uno devboard front](doc/img/pcb_front.png)

## PCB back:
![nRF54L15 Arduino Uno devboard back](doc/img/pcb_back.png)

## KiCAD version
This project is compatible with KiCAD version v9.
Symbols and footprints for Nordic parts are provided by [Nordic Semiconductor KiCad Library](https://github.com/hlord2000/nordic-lib-kicad).
