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
* **tune_p**<br>Starts the autotuning of the primary. WARNING: not for use with high bus voltage!!!!
* **tune_s**<br>Starts the autotuning of the secondary. WARNING: not for use with high bus voltage!!!! The primary capacitor needs to be shortened. 
* **alarms [get/roll/reset]**<br>get prints the last 50 alarms<br>reset clears the alarm list<br>roll prints new alarms directly to the console (q for quit)