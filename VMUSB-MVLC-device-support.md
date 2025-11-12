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

#### The C785.cpp annotated

In this section _parts_ of the C785.cpp implementation file will be annotated.  Again, comments like //(1) will be used to point at notes below the code fragments.  Not all of the file is annotated, only parts illustrative of specific differences between the VMUSBReadout  and the mvlcgenerate environments.

##### Including headers:

```c++
#ifndef MVLC_GENERATOR  //(1)
#include <config.h>
#endif
#include <C785.h>

#include <CReadoutModule.h>
#include <CVMUSB.h>      //(2)
#include <CVMUSBReadoutList.h>

#ifdef MVLC_GENERATOR   //(3)
#include <XXUSBConfigurableObject.h>
#endif
```
1. config.h is not needed or wanted by the mvlcgenerate environment.  It's probably harmless to include it but better to be minimal.
2. Note how #include <> is used rather than #include "" to ensure the correct headers for the compilation environment are included.
3. The MVLCgenerate needs the XXUSBConfigurableObject.h header.

#### Creating the configuration

The C785 handles several different sub-types of module, in the VMUSBReadout, it can read the device registers to determine the actual device type and very initialization depending on the actual module.  The mvlcgenerate program is not connected to the actual hardware so the device support requires help from the configuration file itself.  The MVLCGenerate environmetn defines a new enumerated parameter ```-type``` to take care of this:

```c++
// at global scope:
#ifdef MVLC_GENERATOR
static const char* typeEnum[] = {"adc", "qdc", "tdc"}; //(1)
#endif
...
// In C785::onAttach:

void
#ifdef MVLC_GENERATOR
C785::onAttach(XXUSB::CConfigurableObject& configuration)
#else
C785::onAttach(CReadoutModule& configuration)
#endif
{
...
 
#ifdef MVLC_GENERATOR
  m_pConfiguration->addEnumParameter("-type", typeEnum, "adc");  //(2)
#endif
...
}
```
First note how the signature of onAttach depends on the compilation environment.

1. This conditional definition provides the valid values for the -type option; "adc", "qdc" or "tdc"
2. If being compiled for mvlcgenerate, the addtional option -type is defined to be an enumerated type with the default value of "adc".

#### Initialization:
We factored out module type determination into a separate utility method called ```getModuleType``` it looks like this:

```c++
int
C785::getModuleType(CVMUSB& controller, uint32_t base)
{
#ifdef MVLC_GENERATOR
  std::string type = m_pConfiguration->cget("-type");       // Constrained by enum.
  if (type == "adc") return 785;
  if (type == "tdc") return 775;
  if (type == "qdc") return 792;
  return 0;                              // should not reach here... but this will error.
#else
  uint16_t basel, basem, baseh;

  uint8_t initamod;
  if (base & 0xff000000) {
    initamod = initamod32;
  }  else {
    initamod = initamod24;
  }
  controller.vmeRead16(base + BoardIDLSB, initamod, &basel);
  basel &= 0xff;                        // only the bottom byte matters.

  controller.vmeRead16(base + BoardIDMSB, initamod, &basem);
  basem &= 0xff;

  controller.vmeRead16(base + BoardIDHSB, initamod, &baseh);
  baseh &= 0xff;

  return (basel | (basem << 8) | (baseh << 16));
#endif
}
```

The key thing to note is that if compiled for the mvlcgenerate program the -type option is interrogated, otherwise, the type is determined by reading the module device registers.

#### Canonicals and cloing:
Canonicals that are forbidden with mvlcgenerate (copy construction and cloning) are not implemented:

```c++
...

#ifndef MVLC_GENERATOR               // THese canonicals don't get implemented for MVLC
C785::C785(const C785& rhs) :
  m_pConfiguration(0)
{
  if (rhs.m_pConfiguration) {
    m_pConfiguration = new CReadoutModule(*(rhs.m_pConfiguration));
  }
}
C785&
C785::operator=(const C785& rhs) {
  return *this;                 // Else infinite recursion loop.
}
#endif
...
#ifndef MVLC_GENERATOR
/*!
   Create a dynamically allocated copy of *this.
*/
CReadoutHardware*
C785::clone() const
{
  return new C785(*this);
}
#endif
...
```
#### The device command (mvlcgenerate)

The device commnand for the VMUSBReadout is created when the device command is hooked into the interpreter.   For the mvlcgenerate a base class DeviceCommand supplies all of the command parsing and, with the exception of actually creating a new device support object, all of the command handling as this does not vary from device type to device type.  For the mvlcgenerate, device support is stored in CReadoutModule class which contains a driver instance and a configuration object.  The device command implementation therefore looks like this

```c++
C785Command::C785Command(CTCLInterpreter& interp, TCLConfigParser& parser) :
  DeviceCommand(interp, "adc", parser) {}   //(1)

C785Command::~C785Command() {}

CReadoutModule*
C785Command::createDevice(std::string name) { //(2)
  auto dev = new C785;                     //(3)
  auto result = new CReadoutModule;        //(4)
  result->SetDriver(dev);                  //(5)

  return result;
}
```
1. The constructor often does not need to do anything except call the base class constructor.  The parameters for the constructor are:
    *  The Tcl interpreter encapsulated in a CTCLInterpreter object,
    *  The parser object.  We will see more of this when we look at container support.
The base class also requires the verb that will execute the command ("adc" in this case).
2. The device creation ```adc create name ...``` needs to know how to create the device itself.  It does this by calling the command's createDevice virtual method (this method is pure virtual in th base class.  The name of the module to be created is passed in but usually not needed.  The method is expected to create a CReadoutModule with an instance of the device support class installed as the driver.
3.  Creates the new device support instance that will be associated with the device name.
4. Creates a new CReadoutModule, which we will return after:
5. setting the CReadoutModule's device driver.   Note that this will also cause the driver instance's OnAttach method to be called, allowing it set up its configuration options.


### How to hook the device into the two programs.

This section describes how to hook device support into the two framworks.

#### Hooking device support into the VMUSBReadout.

This involves editing the file main/usb/vmusb/daqconfig/CConfiguration.cpp. In the early days of VMUSBReadout, I was too stupid to realize that device commands were really pretty generic and each new device had its own command class (e.g. CADCCommand.cpp).   Eventually I wised up and the class CUserCommand was written (much like the mvlcgenerate's DeviceCommand class).  This section from the constructor implementation of CConfiguration.cpp shows how several device commands getting registered in the interpreter and configuration object:

```c++
...
  m_Commands.push_back(new CUserCommand(*m_pInterp, *this, "tdc1x90", new CV1x90));
  m_Commands.push_back(new CUserCommand(*m_pInterp, *this, "v977", new CV977));
  m_Commands.push_back(new CUserCommand(*m_pInterp, *this, "mase", new CMASE));
...
```
As you can see, the constructor of CUserCommand takes a reference to the interpreter object, a reference to the configuration itself the command verb and an instance of the device driver class.

#### Hooking device support into the mvlcgenerate program.

The configuration and interpreter for mvlcgenerate are encapsulated in a base class called TCLConfigParser.  This holds the stack and modules as well.  Specifically, in order to support  variations in command sets, it does not register the commands.  It provides the  method initialize() which must be called after construction. This method, in turn calls the virtual method addExtensions which is supposed to install device support commands.
This two phase initalization is done because constructor calls to virtual methods don't dispatch virtually but to the methods visible in the class being constructed.

The actual concrete configuration parser is ```MVLCConfigParser``` its implementation is in ```main/mvlc/MVLCConfigParser.cpp```

To hook in a new device

1.  Add an include for its device support header
2.  In MVLCCOnfigParser::addExtensions()  add a call to addExtension passing in a new instance to a device command for example:

```c++
void
MVLCConfigParser::addExtensions() {
    CTCLInterpreter& interp(*getInterpreter());
... 
    addExtension(new C785Command(interp, *this));
...
}
```

### A Container device: CCAENChain.{h,cpp}

Container devices are devices that contain other devices.  The CAENChain, for example, contains several C785 objects and reads them out using a chained block transfer.   The only additional mechanics we need to look at for these devices is how to locate the devices contained by the container so they can be validated;
*  The devices must have been defined 
*  The devices must usually be of a specific type or set of types.

We're not going to bother with the header and only look at how the device (not module) configuration is queried to validate modules. 
In VMUSBReadout, the configuration is held in ```Globals::pConfig```, for mvlcgenerate, there is no global configuration pointer, instead,
the parser object contains the device configuration.

Let's first start by looking at the definition of the -modules option and its validator, then the validator itself and we'll make a detour into the device command as we'll see:

```c++
#ifdef MVLC_GENERATOR
  m_pConfiguration->addParameter("-modules", CCAENChain::moduleChecker,
      m_pParser, "");
#else
  m_pConfiguration->addParameter("-modules", CCAENChain::moduleChecker,
                                 NULL, "");
#endif
```
The key point is that adding a parameter to a configuration with the raw addParameter method allows one to specify a validator for the option.  This, in fact is how e.g. addIntegerParameter operates.  In this case the validator is one of our static methods, moduleChecker.  Validators can be given a parameter, in this case, m_pParser, a pointer to the mvlc parser object is used  for the mvlcgenerator case.  We'll see later how that got to be member data for CCAENChain.  

Now let's look at the validator (moduleChecker). The entire function body is if-defed.  First let's look at the VMUSB branch of this:

```c++
bool
CCAENChain::moduleChecker(string name, string value, void* arg) //(1)
{
#ifdef MVLC_GENERATOR
 ...

#else
  int     argc;                 // Returns from Tcl_SplitList
  const char**  argv;

  // Validate the list and get the elements in argv:

  int status = Tcl_SplitList(NULL, value.c_str(), &argc, &argv); //(2)
  if (status != TCL_OK) {
    return false;               // not a valid tcl list
  }

  // Check that we have enough elements to make a chain:

  if (argc < 2) {               // Note that zero length lists can be legal!
    Tcl_Free((char*)argv);
    return false;
  }
  // Now iterate through the list elements and that each is a known C785.
  // dynamic_cast is used to ensure the C785-edness of CReadoutModule
  // pointers as it uses RTTI to ensure the cast is truly compatible.

  CConfiguration* pConfiguration = Globals::pConfig;    //(3)


  for (int i = 0; i < argc; i++) {
    string moduleName        = argv[i];
    CReadoutModule* pModule = pConfiguration->findAdc(moduleName);
    if (!pModule || !dynamic_cast<C785*>(pModule->getHardwarePointer())) { // Not found, or not a C785. (4)
      Tcl_Free((char*) argv);
      return false;
    }
  }
  // Control only gets here if all validations passed

  Tcl_Free((char*)argv);
#endif
  return true;
}
```
1. The validator is expected to return ```true``` if the parameter is valid and ```false``` if not.  The parmaeters are, in order, the name of the option being validated, the value proposed for its new value (in this case a list of module names) and finally an arbitrary parameter which, recall, is null for the VMUSBReadout case and a pointer to the TCLCOnfigParser for mvlcgenerate.
2.  Tcl_SplitList is a Tcl library function that creates an argc argv pair for a Tcl list.  On success it returns TCL_OK, it can fail if the list is not well formatted.  argc is set to the number of list elements and argv is a dynamically allocated array of pointers to the list element strings (module names in our case).
3.  Recall that the configuration, that is the set of modules and their names, are stored in CConfiguration object pointed to by Globals::pConfig.
4.  In this loop, for each element of the module list, we attempt to find it in the configuration and, via a dynamic cast, determine if it is an C785 module.  Failure to find a module _or_ finding a module that is _not_ a C785* results in returning ```false``` indicating the validation failed.

Next, we'll look at the mvlcgenerator branch.

```c++
bool
CCAENChain::moduleChecker(string name, string value, void* arg)  //(1)
{
#ifdef MVLC_GENERATOR
  TCLConfigParser* parser = reinterpret_cast<TCLConfigParser*>(arg); //(2)
  CTCLObject moduleList;
  auto interp = parser->getInterpreter();
  moduleList.Bind(interp);

  std::vector<CTCLObject> modules;
  try {
    moduleList = value;
    modules = moduleList.getListElements();   //(3)
  }
  catch (...) {
    return false;                        // Not a valid list format
  }

  for (auto module : modules) {
    module.Bind(interp);
    std::string moduleName = std::string(module);
    auto pModule = parser->findDevice(moduleName);  // (4)

    // It's bad if the module can't be found _or_ if the driver isn't a C785 object:

    if (!pModule || !dynamic_cast<C785*>(pModule->getDriver())) {  //(5)
      return false;
    }
  }


#else
...
#endif
  return true;
}```

1. In the MVLCGenerate case, the arg is a pointer to the TCLConfigParser that that contains the device configuration.  This has methods that are analagous to the methods in the VMUSB CConfiguration class.
2. Since arg is passed as void* we need to reinterpret it as a pointer to TCLConfigParser to use it.
3. This section of code converts the value proposed for -modules to a vector of strings. If the conversion fails, ```false``` is returned since getListElements will throw an exception.
4. Module names are iterated over and if the configuration does not have a module, validation fails.  The configuration findDevice gives us a CReadoutModule which, if you'll recall, is an object that has a configuration and a driver instance.
5. Once more if the driver instance is not a C785*, validation fails.