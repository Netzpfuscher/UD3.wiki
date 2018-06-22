Default baudrate on UART: 2 Mbit

Tools needed to get it running:
* PSOC Creator > 4.2
* Miniprog or Kitprog
* Putty or Teslaterm
* USB or UART (5V) connection to UD3

The firmware interprets text commands and MIDI-Messages on the UART.<br><br>
Frame for watchdog reset: 0xF0 0xF0 0xF0