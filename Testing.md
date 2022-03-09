1. When first powering up the UD3 it is a good idea to use a current limiting power supply to limit the current to approx 100mA at 24V DC to the DCIN connector.  The UD3 pulls 28mA at 24V at idle.  None of the components should get warm.

1. Connect your computer to the UD3 via the USB connector.  There is no need to apply 24V to DCIN at this time - the UD3 will run fine on 5V from the USB connection.  You will need to run a terminal emulator on your computer like Putty or Teslaterm on your computer.  For Putty, click the "Serial" connection type and enter the correct COM port for the connected UD3.  You can find this on Windows by looking in the "Ports (COM & LPT)" category in Device Manager.  The baud rate is irrelevant with a USB connection so go ahead and click "Open".<br>
<img src="images/putty.png" width="50%">

   When you connect successfully you will be presented with the UD3 CLI screen:
   <img src="images/cli.png" width="50%">

    At this point you should be able to use the CLI.  For example, enter the `get` command to obtain a list of the current parameters.

1. When connecting to the UD3 through a normal VT100 terminal (not Teslaterm) you will need to disable the watchdog timer.  A normal VT100 terminal like Putty doesn't know to send the keep-alive messages and the UD3 watchdog timer will cause a fault state.  To disable the watchdog:

   1. `set watchdog 0` (to disable watchdog)
   2. `kill reset` (to clear all faults)<br/><br/>

Check that UVLO is working by applying 24V to DCIN using an adjustable DC power supply and slowly turning down the voltage.  When the input voltage reaches approximately 22V the red FLT light on the UD3 should turn on.  Typing `alarms get` should show "DRIVER: Undervoltage".  Increasing the input voltage back above 22V should turn off the red FLT light.

1. If you power the board via the USB or Serial connection and don't apply 24V to VCIN then UVLO will trigger and put the system into a fault state.  This will prevent the GDT's from functioning but you can still use the CLI.

1. It is a good idea to check the gate drive signals before connecting the UD3 to a bridge.  You can scope the logic levels of the GDT's via the GATE-DRV connector just below the MPU.  These are 0-5V TTL signals.  GD1A and GD1B should be the inverse of each other.  GD2A and GD2B should also be the inverse of each other.  In width of the pulses is proportional to the pulse width and any modulation in effect.
![gdt waveform](images/gdtWaveform.png)

* To enable the gate drive outputs for scoping:

  1. Make sure the fault light is off.  You can use `alarms get` to see what is causing the fault.  Common causes are watchdog and undervoltage (is 24V applied to DCIN?).  Once the problem has been corrected, clear the fault state with `kill reset`.
  2. `set pw 30` (for 30us ontime) 
  3. `tr start`  (start transient (DRSSTC) mode)<br/><br/>

* If no feedback is detected on the CT connector the UD3 will use an internal oscillator running at `start_freq`, which can be adjusted via the `set` command.  For testing, the CT input can be connected to a signal generator.  Care must be taken here to ensure the CT inputs are floating (not connected to ground).  Some signal generators have this as a feature, or you can plug the signal generator power cord into an isolation transformer.  Yet another method is to pass the signal generator output through a 1:1 transformer (like a GDT) before connecting to CT.  A POS584NL gate drive transformer works here.  This particular transformer will saturate (and the output will be distorted and attenuated) if the frequency is too low, but it worked fine at around 63Khz.
![CT signals](images/CTsignals.png)
CT signals (ZCDA and ZCDB) using a signal generator sine wave at 73kHz.

* A speaker can be connected to TP6 (Expansion 1 connector, pin 8) to test the MIDI output.  Be sure to use an amplified speaker - it is possible to burn out the PSoC when doing this without an amplifier.


TODO: Include Jens stuff below...

After flashing connect to the USB-Port and connect to the virtual serial port with a VT100 terminal like putty.

Step 1:
-------
Configure your serial connection. The default baudrate is 460800. It is sufficient.

If you want to connect to Teslaterm or UD3-Node you need to enable MIN:  
`set min_enable 1`

You need to have a feedback transformer which results in round about 1,5A at absolute peak current.
Setup your feedback current transformer (CT1) example: 1:1000  
`set ct1_ratio 1000`

Setup your DC-Bus current transformer:  
`set ct2_ratio 1000`

Enter the maximum current for transient mode (DRSSTC):  
`set max_tr_current 600` 

Enter the minimum current for transient mode only used for MIDI modulation (DRSSTC):  
`set min_tr_current 100`

Enter the maximum current for qcw mode (QCW):  
`set max_tr_current 300`

Enter the maximum pulsewidth and repetition rate (us/Hz):  
`set max_tr_pw 400`  
`set max_tr_prf 800`  

Enter the lead time (ns) around 500ns for small bricks and around 1000 for big bricks:  
`set lead_time 1000` (Test)


Make a autotune, connect everyting and give your coil a little bit bus voltage (around 40V-60V):  
`set tune_start 30` (kHz for sweep start frequency)  
`set tune_stop 100` (kHz for sweep stop frequency)  
`bus on`  
`tune prim`  

The coil sweeps through the given range and finds the resonant frequency. This frequency needs to
be set in the start oscillator:
`set start_freq 54.4` (in kHz)

Save everyting in the EEPROM:  
`eeprom save`

If you have enabled MIN, you need to restart your coil [reset]. You can test everything with the 
transient mode:  
`set watchdog 0` (to disable watchdog)  
`kill reset` (to clear all faults)  
`tr start`  
`set pw 30` (for 30us ontime)  
`set pwd 2000` (for 2000us period)  
`tr stop` (to disable transient mode)  