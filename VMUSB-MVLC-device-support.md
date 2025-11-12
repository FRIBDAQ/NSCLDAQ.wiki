# Background

The VMUSBReadout program directly reads a configuration script that is based on an extended Tcl interpreter.  The MVLC controller is read using a variation of the Mesytec minidaq, ```fribdaq-readout```, which requires a YAML configuration file.  The NSCLDAQ program ```mvlcgenerate``` provides a translator which, given a script very much like a VMUSBReadout configuration script, can generate the YAML file, the fribdaq-readout program can now, if requested, run mvlcgenerate in the currently set up DAQ environment prior to the start of each run to regenerate the YAML configuration transparently and seamlessly.  

There are, however fundamental differences between the environment in which the setup script is interpreted as well as some organizational differences between VMUSBReadout's internal configuration and the mvlcgenerate's internal configuration.  In spite of that, it is useful to use a common source file to provide device support for both the VMUSBReaedout and ```fribdaq-readout``` programs to minimize support headaches.  The purpose of this page is to describe how to do that.

## Configuration file concerns

While the goal is always 100% compatibility between the MVLC and VMUSB configuration scripts, this is not always possible.   For example, VMUSBReadout device support sometimes determines how to program a device based on reading device registers that describe the device.  mvlcgenerator cannot read device registers as it runs disconnected from the MVLC.  An example of that is support for the CAEN V785, V775, and V792 which are all supported via the ```adc``` command.  The VMUSBReadout program can read device registers to determine which device is being used and vary its programming depending on the device type.  This is not possible for mvlcgenerate.  Therefore, mvlcgenerate support provides an additional option ```-type``` to describe the actual
device type used (adc, tdc, or qdc).

One would like configuration scripts to be portable between the two controllers.   The mvlcgenerate program defines the environment variable 
```MVLC_TRANSLATOR``` when processing scripts to allow this.  For example, suppose we are configuring a qdc:

```tcl
if {[array names ::env MVLC_TRANSLATOR] ne ""} {   
   set mvlcgenerator 1
} else {                   ;# Set mvlcgenerator true if we're running in it.
   set mvlcgenerator 0
}

adc create qdc ....
if {$mvlcgenerator} {
   adc config qdc -type qdc
}

```

This script fragment shows how to use the -type configuration option, but only when running the script in mvlcgenerate.
If a configuration script is not producing correct data readout in the MVLC, carefully compare the reference manual pages for the device support between
the VMUSBReadout and mvlcgenerate to see if there are additional options that are needed.

## Building support for new devices

When building suport for new devices, the module should be placed in ```main/usb/vmusb/daqconfig``` the directory in which the VMUSBReadout modules live.
It should also be added to the Makefile.am in that directory and its header should not be deployed to @prefix@/include in general.  It should also be added to the IMPORTED_MODULES definition in ```main/mvlc/Makefikle.am``` note that only the C++ source file should be added not the header.

Before we get into the nitty grity, a few points to keep in mind:

*  When compiled for the mvlcgenerate program, the preprocessor definition ```MVLC_GENERATOR``` will be defined allowing you specify the appropriate conditional compilations.
*  The mvlcgenerate program provides ```CVMUSB``` and ```CVMUSBReadoutList``` classes (more about that later).  It provides header for a few of the base classes as well.  Therefore, you should use the ```#include "someheader.h"``` rather than the ```#include <someheader.h>```  form of #include to ensure the correct header is pulled in (VMUSBReadout installs some headers and the <> form can pull those in from a previous installation in case of a rebuild).
*  When writing the device support code, keep in mind that for mvlcgenerate:
    - You can't read the device other than in the ```addReadoutList```.   
    - While  you can build lists of operations at initialization time and execute those lists in the ```CVMUSB``` object passed in:
        * The lists must not do any reads.
        * The return values from ```executeList are meaningless and should be ignored.
*  The manner in which the device support is hooked into the script processor differs  from that of VMUSBReadout.


