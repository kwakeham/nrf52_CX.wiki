Welcome to the nrf52_CX wiki!

The nrf52CX is a motor controller that is derived from the combination of a few key elements
* Nrf52832 in the form of a BL652 module for Pre-FCC cert
* DRV8801 Motor controller. It has a current sense resistor that drops the maximum power, but gives sense ability to control motor torque
* Two Hall sensor inputs for Sin / Cos phases of a magnetic sensor. It has an enable mosfet for more current supply than the micro can provide
* LIS2DH primarily for wake up as a cheaper alternative to reed switches, switches, buttons, or vibration sensors. On SPI for higher speed communication
* TPS62125 Regulator so that a Maximum of 17V can be used. It powers everything at 3.3v so that low cost dev kits can be used to program the board without needing level shifters.

The nrf52cx has a specific motor system in mind to be revealed at a later time. It is designed to recieve the wireless commands from other transcievers or cell phone to tell it to move.