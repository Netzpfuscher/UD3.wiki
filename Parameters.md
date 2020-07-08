* **autotune_s**<br>Number of samples for averaging  per frequency step in auto tune mode.
* **ct1_burden**<br>Burden resistance of the feedback current transformer [ohms]
* **ct1_ratio**<br>Ratio of the feedback current transformer
* **ct2_burden**<br>Burden resistance of the DC current transformer [ohms]
* **ct2_ratio**<br>Ratio of the DC current transformer
* **ct3_burden**<br>Burden resistance of the secondary current transformer [ohms]
* **ct3_ratio**<br>Ratio of the secondary current transformer
* **lead_time**<br>Switching lead time in [ns]
* **max_qcw_current**<br>Current trippoint for QCW operation [A]
* **max_qcw_duty**<br>Maximum duty cycle in QCW operation [%]
* **max_qcw_pw**<br>Maximum pulse length in QCW operation [ms]
* **max_tr_current**<br>Current trippoint for transient operation [A]
* **max_tr_duty**<br>Maximum duty cycle in transient operation [%]
* **max_tr_prf**<br>Maximum transient mode frequency (not yet used for MIDI) [Hz]
* **max_tr_pw**<br>Maximum pulse length in transient mode [µs]
* **min_tr_current**<br>Minimal current in transient and MIDI mode. [A]
* **offtime**<br>Minimal offtime between two MIDI pulses. [µs]
* **ps_scheme**<br>2 for charging with voltage measurement; 5 for fixed delay
* **pw**<br>Pulse length in transient and MIDI mode. [µs]
* **pwd**<br>Delay between pulses in transient mode [µs]
* **qcw_ramp**<br>Ramp length for QCW mode [n x 93µs]
* **qcw_repeat**<br>QCW pulse repeat time [ms] <100=single shot
* **start_cycles**<br>Number of start cycles with the internal oscillator
* **start_freq**<br>Start oscillator frequency [kHz]
* **temp1_max**<br>Trip point for overtemperature 
* **temp1_setpoint**<br>Setpoint for fan control
* **temp2_max**<br>Trip point for overtemperature 
* **tune_delay**<br>Delay between the auto tuning pulses [ms]
* **tune_end**<br>Upper frequency limit for auto tuning [kHz]
* **tune_pw**<br>Auto tune pulse length [us]
* **tune_start**<br>Lower frequency limit for auto tuning [kHz]
* **ud_name**<br>Name of the coil [for information only]
* **watchdog**<br>Enables watchdog [1= enabled 0=disabled]
* **baudrate**<br>Sets the serial Baudrate
* **ivo_uart**<br>[RX|TX] 0=not inverted 1=inverted; example invert RX: set ivo_uart 10
* **linecode**<br>0=UART; 1=Manchester encoding with 8x the Baudrate
* **spi_speed**<br>For setting the speed of the SPI-Port (not used)
* **r_bus**<br>Sets the resistor value for the bus voltage divider