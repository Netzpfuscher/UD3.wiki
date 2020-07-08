* **bootloader**<br>Restart to bootloader
* **bus [on/off]**<br>Connects the bus to mains
* **cls**<br>Clears screen
* **eeprom [save/load]**<br>Saves/Loads the parameters to/from EEPROM
* **get [parameter]**<br>If the parameter is given the function prints the value of the parameter. If no Parameter is given the functions prints all parameters with values.
* **help**<br>Prints the help text
* **kill [set/reset/get]**<br>ret inhibits the operation<br>reset clears all faults<br>get prints the kill bit status
* **load_default**<br>Loads the default configuration out of flash
* **qcw [start/stop]**<br>Starts/Stops the QCW operation with repetition rate stored in qcw_repeat [ms]. Values <100 ms results in a single shot. 
* **reset**<br>Restarts the processor
* **set [parameter] [value]**<br>Sets a parameter to the given value
* **status**<br>Displays a status window in VT100 mode (q for quit)
* **tasks**<br>Displays the task list with statistics (if enabled)
* **tr [start/stop]**<br>Enables transient mode with the pulsewidth (parameter: pw) and delay between the pulses (parameter: pwd)
* **tterm**<br>Enables the teslaterm mode (No user command)
* **tune prim**<br>Starts the autotuning of the primary. WARNING: not for use with high bus voltage!!!!
* **alarms [get/roll/reset]**<br>get prints the last 50 alarms<br>reset clears the alarm list<br>roll prints new alarms directly to the console (q for quit)
* **fuse_reset**<br>Resets the i2t integrator
* **signals**<br>Displays IO debugging information (q for quit)
* **synthmon**<br>Displays the active notes/channels of the synthesizer (q for quit)
* **calib**<br>Starts the driver voltage calibration wizard
* **con [info/numcon/min]**<br>Displays various connection informations