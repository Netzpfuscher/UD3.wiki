* **autotune_s**<br>Number of samples for averaging  per frequency step in auto tune mode.
* **batt_lockout_v**<br> ToDo
* **ct1_burden**<br>Burden resistance of the feedback current transformer [ohms x 10]
* **ct1_ratio**<br>Ratio of the feedback current transformer
* **ct2_burden**<br>Burden resistance of the DC current transformer [ohms x 10]
* **ct2_ratio**<br>Ratio of the DC current transformer
* **ct3_burden**<br>Burden resistance of the secondary current transformer [ohms x 10]
* **ct3_ratio**<br>Ratio of the secondary current transformer
* **ip_addr**<br>Not used
* **lead_time**<br>Switching lead time in [ns]
* **max_qcw_current**<br>Current trippoint for QCW operation [A]
* **max_qcw_duty**<br>Maximum duty cycle in QCW operation [1=0.1% 10=1%]
* **max_qcw_pw**<br>Maximum pulse length in QCW operation [µs x 10]
* **max_tr_current**<br>Current trippoint for transient operation [A]
* **max_tr_duty**<br>Maximum duty cycle in transient operation (not used for MIDI) [1=0.1% 10=1%]
* **max_tr_prf**<br>Maximum transient mode frequency (not yet used for MIDI) [Hz]
* **max_tr_pw**<br>Maximum pulse length in transient mode [µs]
* **min_tr_current**<br>Minimal current in transient and MIDI mode. [A]
* **offtime**<br>Minimal offtime between two MIDI pulses. [µs]
* **ps_scheme**<br>
* **pw**<br>Pulse length in transient and MIDI mode. [µs]
* **pwd**<br>Delay between pulses in transient mode [µs]
* **qcw_ramp**<br>Ramp length for QCW mode [n x 93µs]
* **qcw_repeat**<br>QCW pulse repeat time [ms] <100=single shot
* **slr_fswitch**<br>SLR switch frequency [Hz*100] !!Not implemented yet!!
* **slr_vbus**<br>Setpoint for SLR [V] !!Not implemented yet!!
* **start_cycles**<br>Number of start cycles with the internal oscillator
* **start_freq**<br>Start oscillator frequency [Hz*100]
* **temp1_max**<br>Trip point for overtemperature 
* **temp1_setpoint**<br>Setpoint for fan control
* **temp2_max**<br>Trip point for overtemperature 
* **tune_delay**<br>Delay between the auto tuning pulses [ms]
* **tune_end**<br>Upper frequency limit for auto tuning [Hz*100]
* **tune_pw**<br>Auto tune pulse length [us]
* **tune_start**<br>Lower frequency limit for auto tuning [Hz*100]
* **ud_name**<br>Name of the coil [for information only]
* **watchdog**<br>Enables watchdog [1= enabled 0=disabled]