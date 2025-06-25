Depending on the version of VMUSB firmware used, there may be a few errors that affect operation of FRIB/NSCLDAQ.  These
are:

*  The busy gets asserted after the delay programmed into the trigger delay field of the DAQ Configuration register rather than prompt with the trigger.
*  The end of event will not be pulsed if the readout stack's last element does not store to the event.
*  When the VMUSB is idle (not in autonomous mode), the BUSY may not be asserted if seleted for NIMO1.

Beginning with 12.2 and to be backported to 12.1, 12.0 and 11.3, the following workarounds were formulated and conditionally compiled:

### VMUSB_PROMPT_BUSY_WORKAROUND conditional compilation

If this preprocessor symbol is defined, then -delay is implemented by inserting DLY elements into the stack rather than using the trigger delay.  The -delay value in microseconds is automatically converted to the minimum number of DLY elements in 200ns units to provide a delay that is at least the requested -delay -- e.g. a -delay of 1 will result in a DLY element with value 5.  A delay of 100us will result in a DLY with value 255 followed by a second DLY with value 245 giving the correct total delay and so on.

configure.ac has been modified for versions that support this workaround to apply it by default.  The workaround can be turned off a configuration time by adding the option --disable-vmusb-prompt-busy to the configuration.

### VMUSB_END_OF_EVENT_WORKAROUND conditional compilation.

If this preprocessor symbol is set,  the event stack transparently gets a 0xffff marker appended to it.  This forces the end of event to be pulsed.
COutputThread transparently removes this extra marker word from the event.  configure.ac enables this workaround by default but it can be disabled via
--disable-vmusb-end-event

### VMUSB_IDLE_BUSY_WORKAROUND conditional compilation.

If this preprocessor symbol is defined and O1 has been programmed to:

*  BUSY - it is programmed to be the inverted end of event when the run ends. That is asserted always when the VMUSB is not in autonomous mode
*  inverted BUSY - it is programmed to be the end of event when the run ends.  That is never asserted when the VMUSB is not in autonomous mode.

This is done in CStack::onEndRun by interrogating the device source register and modifying it accordingly if needed.  configure.ac enables this by default but it can be disabled by specifying --disable-vmusb-idle-busy



