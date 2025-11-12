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
*  The mvlcgenerate program provides ```CVMUSB``` and ```CVMUSBReadoutList``` classes (more about that later).  It provides header for a few of the base classes as well.  Therefore, you should use the ```#include <someheader.h>``` rather than the ```#include "someheader.h"```  form of #include to ensure the correct header is pulled in. Using the #include "someheader.h" form first searches the same directory the c++ file is in and the two environments have identically named headers with very different internals, so we want to be sure the correct include directory, specified by the -I directives on compilation are used.
*  When writing the device support code, keep in mind that for mvlcgenerate:
    - You can't read the device other than in the ```addReadoutList```.   
    - While  you can build lists of operations at initialization time and execute those lists in the ```CVMUSB``` object passed in:
        * The lists must not do any reads.
        * The return values from ```executeList are meaningless and should be ignored.
*  The manner in which the device support is hooked into the script processor differs  from that of VMUSBReadout.
*  The configuration is held differently from VMUSBReadout.

Perhaps the best way to illustrate this is to annotate at support for a simple device and for a _container_ device (by container device I mean device support that contains other devices e.g. ```madcchain```


### A simple device - C785.{h,cpp}

#### The C785.h annotated

Note many comments have been removed for brevity.

```c++
#ifndef __C785_H
#define __C785_H


#include <CReadoutHardware.h>   // (1)
#include <stdint.h>
#include <string>
#include <vector>
#ifdef MVLC_GENERATOR
#include "DeviceCommand.h"    //(2)
#endif


// Forward class definitions:

class CReadoutModule;
class CVMUSB;
class CVMUSBReadoutList;

#ifdef MVLC_GENERATOR
namespace XXUSB {
  class CConfigurableObject;   //(3)
}
#endif
class C785 : public CReadoutHardware
{
  // Exported data types
public:
  typedef enum _Position {
    leftmost,
    middle,
    rightmost
  } Position;
private:
#ifdef MVLC_GENERATOR     //(4)
  XXUSB::CConfigurableObject* m_pConfiguration;
#else
  CReadoutModule*    m_pConfiguration;
#endif
public:
  // Class canonicals:

  C785();
#ifdef MVLC_GENERATOR    //(5)
private:                      // MVLCGenerator does not implement these
#endif
  C785(const C785& rhs);      // canonicals but VMUSB does.
  C785& operator=(const C785& rhs);
public:

  virtual ~C785();

private:
  int operator==(const C785& rhs) const;
  int operator!=(const C785& rhs) const;

  // operations specific to a C785 object:

public:
  void addToChain(CVMUSB& controller,
                  uint32_t mcstAddress,
                  Position where);

  // overridable : operations on constructed objectgs:

public:
#ifdef MVLC_GENERATOR     //(6)
  virtual void onAttach(XXUSB::CConfigurableObject& configuration);
#else
  virtual void onAttach(CReadoutModule& configuration);
#endif
  virtual void Initialize(CVMUSB& controller);
  virtual void addReadoutList(CVMUSBReadoutList& list);
#ifndef MVLC_GENERATOR                
  virtual CReadoutHardware* clone() const;  //(7)
#endif

  // utilities:
private: 
  unsigned int  getIntegerParameter(std::string name);
  bool getBoolParameter(std::string name);
  void getThresholds(std::vector<uint16_t>& thresholds);
  int  getModuleType(CVMUSB& controller, uint32_t base);
};



#ifdef MVLC_GENERATOR               //(8)
// The command to add the 'adc' command to the generator's interpreter:

class C785Command : public DeviceCommand {
public:
  C785Command(CTCLInterpreter& interp, TCLConfigParser& parser);
  virtual ~C785Command();

protected:
  virtual CReadoutModule* createDevice(std::string name);
};
#endif
#endif
```
The notes below referr to the code at the comments of the form ```//(1)``` e.g.:
1. Note how the #include <> form is used rather than #include "" since this, and other headers differ between the two environments but have the same name to make porting simpler.
2. The MVLC Generator defines a ```DeviceCommand``` base class which is used to provide the command associated with the device (the ```adc```) command in this case.  When compiling for mvlcgenerate, we therefore need to include that file. Note that in this case it is safe to use the "" form as there is no such header for VMUSBReadout (however maybe it's better not to).
3. The configuration for mvlcgenerate is held directly in an ```XXUSB::CConfigurableObject``` while the VMUSB uses a ```CReadoutModule``` object.  This line makes a forward definition for the XXUSB::CConfigurableObject class when compiled for the mvlcgenerate.  Note that the VMUSB CReadoutModule class is derived from XXUSB::CConfigurableObject so actual manipulation of the configuration is identical between the two environments.
4. This conditional code ensures a pointer to the correct configuration object is contained by the device support class.
5. Copy construction and assignment are not supported for device support modules in mvlcgenerate, this declares those operations private so that the compiler will complain if those operations are inadvertently performed.
6. The signature of ```onAttach``` differs between VMUSBReadout and mvlcgenerate.  The former expects a reference to a CReadoutModule while the latter a reference to an XXUSB::CConfigurableObject.
7. The clone method is not required/supported for mvlcgenerate so it is only defined for the VMUSBReadout environment.
8. This shows how to declare a command object for the mvlcgenerate environment.  The implementation of that class will be shown when we look at
C785.cpp.

#### The C785.h annotated


#### How to hook the device into the two programs.
