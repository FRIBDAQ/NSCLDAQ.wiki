<a id="toTop"></a> 
Intended to complete the documentation written by Jeromy Tompkins and Jorge Pereira about merging the LENDA, S800, and GRETINA data acquisition systems.

Documents from previous experiment available on fishtank, ask e.g. Simon Giraud: 
- DAQ overview  
- Electronics schematics  
- Adjusting LENDA DDAS timing
- Report external clock 
- DAQ test
- LENDA offset callibration 
- Instruction run 60Co  

In the following, the focus is more on the codes used to run the different DAQ configurations:
- [LENDA standalone](#lenda-standalone)
- [S800 standalone](#s800-standalone)
- [LENDA S800](#lenda-s800)
- [LENDA S800 Gretina](#lenda-s800-gretina)
- [LENDA S800 Gretina Parasitic event builder](#lenda-s800-gretina-parasitic-event-builder)

*These notes were taken based on the e21014 experiment (June 2023)*

# Directory structure of the experimental account with DAQ codes:
<pre>
/mnt/events/eXXXXX (e21014 stagearea)
├── current/ & experiment/ & complete/
├── <a href="#settingsMerge">.settings.tcl</a>
├── lenda
│   ├── current/ & experiment/ & complete/ 
│   └── <a href="#settingsLenda">.settings.tcl</a>
├── rawccusb/ & rawvmusb/ & s800filter/
├── s800lenda
│   ├── current/ & experiment/ & complete/ 
│   └── <a href="#settingsS800Lenda">.settings.tcl</a>
└── parasiticS800LENDA/  

/user/eXXXXX(e21014)        
├── LENDA                 
│   ├── <a href="#rcLenda">ReadoutCallouts.tcl</a>
│   └── crate_1
│       └── .set file (e21014_ET.set for external clock, or LENDA_STANDALONE_6_5_23.set) and cfgPixie16.txt    
├── LENDA S800            
│   └── <a href="#rcS800Lenda">ReadoutCallouts.tcl</a>
├── GRETINA               
│   └── <a href="#rcMerge">ReadoutCallouts.tcl</a>
└── bin                     
    ├── <a href="#godaq">godaq.sh</a>
    ├── <a href="#startrdo">startrdo.sh</a>
    ├── <a href="#godaqLENDA">godaqLENDA.sh</a>
    ├── <a href="#startrdo_lenda">startrdo_lenda.sh</a>
    ├── <a href="#godaqS800LENDA">godaqS800LENDA.sh</a>
    ├── <a href="#startrdo_s800lenda">startrdo_s800lenda.sh</a>
    ├── <a href="#godaqparasite">godaqparasite.sh</a>
    ├── <a href="#startrdo_parasiteS800L">startrdo_parasiteS800L.sh</a>
    ├── <a href="#parasiteS800L">parasiteS800L.sh</a>
    ├── <a href="#recordparasite">recordparasite.sh</a>
    ├── <a href="#record_parasiteS800L">record_parasiteS800L.sh</a>
    ├── <a href="#recpar">recpar.py</a>
    ├── <a href="#recparasiteS800L">recparasiteS800L.sh</a>
    ├── <a href="#bustercmd">bustercmd.sh</a>
    ├── <a href="#dumpmerged">dummerged.sh</a>
    └── <a href="#evtdump">evtdump.sh</a>
</pre>

*Note* : The ReadoutShell looks for the ReadoutCallouts.tcl file in the following three locations. Any ReadoutCallouts.tcl script found is sourced in at the global level. The search order (and thereby execution order) is:

- ~ home directory.

- ~/stagearea/experiment/current where the metadata associated with the current run are stored.

- . the current working directory at the time ReadoutShell was first started.

<br>

<!----------------------------------------------------------------------->
# LENDA standalone  

```mermaid
  graph LR;
      subgraph 1["Readout Host (spdaq04)"]
      id1["Readout"] --> id2((lenda));
      end
      subgraph 2["Event Builder Host (daqcompute001)"]
      id3["EVB (ReadoutGUI)"] --> id4((lendab));
      end
      id2 -. tcp .-> id3
```
The DDAS system, which is being used to read out LENDA, consists of the standard DDAS Readout_extcl program (with external clock) and an event builder. The Readout_extcl program runs on a Readout Host computer and outputs its data to the ring buffer named “lenda”. An event builder runs on an Event Builder Host computer to correlate event data from that readout program. The event builder will output data into a ring buffer named “lendab” on the Event Builder Host computer.

## Steps to setup LENDA
1. Define the source for the ReadoutGUI (.settings.tcl file)  

The source is defined with ```set dataSources```. In the following example, the parameters ```"--ring=lenda" and "--sourceid=3"``` set the ring buffer name and the source id, these are provided to the event builder (ReadoutCallouts file).

<a id="settingsLenda"></a> 
<details>
  <summary>.settings.tcl</summary>

  ```tcl
  ​​​​​​​​​​​​​​​​​​set EventLogger /usr/opt/nscldaq/11.3-031/bin/eventlog
  set EventLoggerRing tcp://localhost/lendab
  set EventLogUseNsrcsFlag 1
  set EventLogAdditionalSources 0
  set EventLogUseGUIRunNumber 0
  set EventLogUseChecksumFlag 1
  set EventLogRunFilePrefix run
  set StageArea /user/e21014/stagearea/lenda
  set run 53
  set title {LaBr3 coincidence test S800+LENDA+GRETINA}
  set recording 0
  set timedRun 0
  set duration 3600
  set dataSources {{host spdaq04.nscl.msu.edu parameters {--ring=lenda --sourceid=3} path /usr/opt/daq/11.3-031/bin/DDASReadout_extcl provider SSHPipe sourceid 0 wdir /user/e21014/LENDA/crate_1}}
  ```
</details>

<br>

2. Create a ReadoutCallouts.tcl file  

This file configures the lenda event builder that will return a local (where the readout is started) built event, named lendab in this example.
It includes the package ```ReadoutGuiRemoteControl```, necessary to be able to enslave the ReadoutGUI when using a master GUI, the line ```RemoteControlClient::initialize``` is also necessary.

<a id="rcLenda"></a> 
<details>
  <summary>ReadoutCallouts.tcl</summary>

  ```tcl
  lappend auto_path [file join /user e21014 LENDA]
  package require evbcallouts
  package require ReadoutGuiRemoteControl
  RemoteControlClient::initialize

  EVBC::useEventBuilder

  proc OnStart {} {

      EVBC::initialize -gui true -restart true -glomdt 100 -glomid 1 -glombuild true -destring lendab

  }

  # last three args mean: do not expect body headers in data, oneshot mode enabled, timeout after 20 seconds
  EVBC::registerRingSource tcp://spdaq04.nscl.msu.edu/lenda {} 3 "lenda data source 3" 1 1 20 ;
  ```
</details>

<br>

3. Create bash scripts to setup the environement and start the Readout

For this example there are two bash scripts "godaqLENDA" and "startrdo_lenda", this firt one just ssh to the Event Builder computer and runs bustercmd with the second bash script, which sets the DAQ environement and starts ReadoutShell.

<a id="godaqLENDA"></a> 
<details>
  <summary>godaqLENDA.sh</summary>

  ```bash
  #!/bin/bash
  ssh -Y daqcompute001.frib.msu.edu $HOME/bin/bustercmd $HOME/bin/startrdo_lenda
  ```
</details>

<a id="startrdo_lenda"></a> 
<details>
  <summary>startrdo_lenda.sh</summary>

  ```bash
  #!/bin/bash
  . ~/.bashrc
  VERSION=11.3-031

  echo The timezone is $TZ
  echo Using NSCLDAQ $VERSION

  source /usr/opt/nscldaq/$VERSION/daqsetup.bash -f
  echo DAQBIN is $DAQBIN

  export INFINITY_CLOCK=YES
  echo Using infinity clock: $INFINITY_CLOCK

  #export FIFO_THRESHOLD=1
  #echo Using FIFO threshold: $FIFO_THRESHOLD

  cd ~/LENDA
  export EVENTS=/user/e21014/stagearea/lenda
  echo Event space is $EVENTS

  $DAQBIN/ReadoutShell
  ```
</details>

<br>

4. Make sure to have a good .set file for DDAS with external clock (not corrupted)  
(?)




[Go to top](#toTop)
<!----------------------------------------------------------------------->
# S800 standalone
```mermaid
  graph LR;
      subgraph 1["Readout + Event Builder + Filter Host (spdaq50)"]
      id1["CCUSB Readout"] --> id2((raw ccusb)) --> id3["EVB"] --> id4((s800built)) --> id5["S800 Filter"] --> id6((s800filter));
      id7["VMUSB Readout"] --> id8((raw vmusb)) --> id3["EVB"];
      end
```

<br>

Standard S800 DAQ, but note that in .settings.tcl ```{delay 1000 enddelay 0 provider Delay sourceid 1}``` the 1 sec delay is necessary (errors without delay).

[Go to top](#toTop)


<!----------------------------------------------------------------------->

# LENDA S800
```mermaid
  graph LR;
      subgraph 1["Readout Host LENDA (spdaq04)"]
      id1["Readout"] --> id2((lenda));
      end
      subgraph 2["Readouts + Event Builder + Filter Host S800 (spdaq50)"]
      id3["Readouts + Event Builder + Filter"] --> id4((s800filter));
      end
      subgraph 3["Event Builder Host LENDA+S800 (daqcompute001)"]
      id5["EVB (ReadoutGUI)"] --> id6((lenda_s800_built));
      end
      id2 -. tcp .-> id5
      id4 -. tcp .-> id5
```

<br>

The S800 and LENDA DAQs can be run together separate from GRETINA. To accomplish this, a master ReadoutGUI is used to enslave the standalone versions of the LENDA and S800 DAQs. Data is pulled from the lenda and s800filter ring buffers and sent to an event builder. Note that usually the data is picked up from LENDA to be sent to GRETINA after it passes through the LENDA event builder. In this scenario, the data is picked up before the LENDA event builder to make the output of the event builder on the Event Builder Host compatible with existing versions of SpecTcl that analyze merged LENDA and S800 data. In the end, the data is all the same, it is built one fewer time.


## Steps to setup LENDA + S800
1. Defines the source for the ReadoutGUI (.settings.tcl file)  

In stagearea (/mnt/events/e21014) a directory called s800lenda contains the .settings.tcl file. The lenda and s800 Readouts have to be started on their respective Readout Host computer (spdaq04 and spdaq50).
In `set dataSources` one tells to get the local ring buffers on the Readout Hosts where are started the ReadoutGUIs for lenda and s800.

<a id="settingsS800Lenda"></a> 
<details>
  <summary>.settings.tcl</summary>

  ```tcl
  set EventLogger /usr/opt/nscldaq/11.3-031/bin/eventlog
  set EventLoggerRing tcp://localhost/lenda_s800_built
  set EventLogUseNsrcsFlag 1
  set EventLogAdditionalSources 0
  set EventLogUseGUIRunNumber 0
  set EventLogUseChecksumFlag 1
  set EventLogRunFilePrefix run
  set StageArea /user/e21014/stagearea/s800lenda
  set run 7
  set title {S800 LENDA longevity run}
  set recording 0
  set timedRun 0
  set duration 18000
  set dataSources {{host spdaq04.nscl.msu.edu provider RemoteGUI sourceid 0 user e21014} {host spdaq50.nscl.msu.edu provider RemoteGUI sourceid 1 user s800}}
  ```
​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​</details>

<br>

2. Create a ReadoutCallouts.tcl file  

The ReadoutCallouts.tcl file is placed in a directfory called S800LENDA in the experiment account home (/user/e21014). It sets up the merged s800+lenda event builder that will return a local (daqcompute001.frib.msu.edu) built event named in this example lenda_s800_built.

<a id="rcS800Lenda"></a> 
<details>
  <summary>ReadoutCallouts.tcl</summary>

  ```tcl
  lappend auto_path [file join /user e21014 S800LENDA]
  lappend auto_path [file join /user e21014 LENDA]
  package require evbcallouts

  wm title . "S800 & LENDA ONLY"

  EVBC::useEventBuilder
  #EVBC::configParams window 100

  set ddasconfigpath [file join /user e21014 LENDA crate_1 cfgPixie16.txt]

  proc OnStart {} {

      EVBC::initialize -gui true -restart true -glomdt 100 -glombuild true -destring lenda_s800_built

  }

  proc OnBegin run {
  }

  proc OnEnd run {
  }

  EVBC::registerRingSource tcp://spdaq04.nscl.msu.edu/lenda {} {3} "lenda" 1 1 20 ; 
  EVBC::registerRingSource tcp://spdaq50.nscl.msu.edu/s800filter {} {2} "s800" 1 1 20 ; 
  # last three args mean: do not expect body headers in data, oneshot mode enabled, timeout after 20 seconds
  ```
</details>

<br>

3. Create bash scripts to setup the environement and start the Readout

See LENDA standalone.

<a id="godaqS800LENDA"></a> 
<details>
  <summary>godaqS800LENDA.sh</summary>

  ```bash
  #!/bin/bash
  ssh -Y daqcompute001.frib.msu.edu $HOME/bin/bustercmd $HOME/bin/startrdo_s800lenda
  ```
</details>

<a id="startrdo_s800lenda"></a> 
<details>
  <summary>startrdo_s800lenda.sh</summary>

  ```bash
  #!/bin/bash
  . ~/.bashrc
  VERSION=11.3-031

  echo The timezone is $TZ
  echo Using NSCLDAQ $VERSION

  source /usr/opt/nscldaq/$VERSION/daqsetup.bash -f
  echo DAQBIN is $DAQBIN

  cd ~/S800LENDA
  export EVENTS=/user/e21014/stagearea/s800lenda
  $DAQBIN/ReadoutShell
  ```
</details>

<br>

## Tests 

(similar to what is described in DAQtest_e16019+e15222-Sep2016) 
 
The setup used in these tests was installed in the S3 basement level and included a LENDA bar (LB) and a reference detector (LSci, Liquid scintillator) placed at about 50 cm from each other facing a 22Na source located approximately in the middle point. Both, LSci and LB PMTs were biased with two Canberra 300 2D dual-channel HV modules. Signal cables from the top and bottom PMTs of the LB were connected to channels 0 and 1 of a 250-MHz pixie-16 module installed in slot 0 of the LENDA DDAS rack (in S3 basement level). Signals from LSci were split and sent to LENDA and S800 electronics. The “LENDA” branch connected LSci to channel 15 of the DDAS pixie-16 module to provide the reference time signal for LENDA DDAS. The “S800 branch” connected LSci (in the S3 base level) to channel 0 of a LeCroy variable amplifier (typically used to process signals from the E1_top FP scintillator in S800 experiments) in the S800 rack on the top level of S3. Thus, LSci mimics the time-reference detectors (either E1 SCI or OBJ SCI) that we are planning to use in the experiments.
 
For most of the measurements done in the tests, the S800 ULM was run in “coincidence” or “singles and coincidence” modes. As mentioned above, the S800 trigger was provided by the LSci detector. The ULM coincidence was done between the S800 trigger and the “secondary” input of the ULM. This “secondary” input was an OR between GRETINA triggers and LENDA triggers. The later was taken from channel o7 of the DDAS breakout module, which outputs signals whenever there is a coincidence between signals from the top and bottom PMTs of the LENDA bar [i.e. whenever the delayed logic fast-trigger signals from pixie-16 channel 0 and channel 1 overlap]. Note that although GRETINA was “0R-ed” with LENDA, we didn’t use it in our tests.
 
The 100-MHz clock from GRETINA, downscaled to 12.5-MHz, was sent to the S800 (via ULM) and LENDA DDAS (via input i3 of breakout module). Both S800 and LENDA reset their external clocks whenever IMP_SYNCH and go bit signals from S800 are send to LENDA DDAS. This guarantees synchronization between the two DAQs.
 
Summary of the signals communicated via patch panels between S3 base level and the S800 electronics,

to S800 electronics :
- LSci (to mimic E1_up trigger signal)
 -LENDA trigger (secondary trigger)

to DDAS :
- Clock (external clock from gretina downscaled to 12.5MHz)
- IMP. Sync. (reset clock)
- Go bit (issued when s800 is initialized and ready to receive trigger)
- Live trigger (external trigger)  

*Notes*: 
- The LSci signal is also sent to ch15 of DDAS module to provide the reference time signal.
- Had issues when used waveform generator in dataU (patched to S3 vault) to reset external clock, worked when used s800 go bit signal. 

[Go to top](#toTop)
<!----------------------------------------------------------------------->

# LENDA S800 Gretina
```mermaid
  graph LR;
      subgraph 1["Event Builder Host LENDA (daqcompute001)"]
      id1["EVB"] --> id2((lendab));
      end
      subgraph 2["Readouts + Event Builder + Filter Host S800 (spdaq50)"]
      id3["Readouts + Event Builder + Filter"] --> id4((s800filter));
      end
      subgraph 3["Event Builder Host (spdaq32)"]
      id5["pushToGEB (ReadoutGUI)"];
      id6["pushToGEB (ReadoutGUI)"];
      id7["tapcat"] --> id8["glom"] --> id9((lenda_s800_gretina_built));
      end
      subgraph 4["Global Event Builder Host (spdaq32)"]
      id10["EVB"] --> id11((gretina)) --> id12["GEB"];
      end
      id2 -. tcp .-> id5
      id4 -. tcp .-> id6
      id5 --> id12
      id6 --> id12
      id12 --> id7
```
 When running the complete unified set up, the data from the S800 and LENDA are being shipped to GRETINA’s GEB. That is the purpose of the pushToGEB processes running on the Event Builder Host computer (spdaq32). This computer also runs a pipeline consisting of tapcat and glom to analyze in SpecTcl. The tapcat program reads samples of data from the GEB and glom builds events of correlated GEB packets. These programs run on spdaq32 because it has two network cards. One card is configured for the FRIB DAQ network and the other card is configured for GRETINA’s network. In doing so, it bridges allows data to move across the boundary of those two networks.

## Steps to setup LENDA + S800 + GRETINA
1. Define the sources for the ReadoutGUI (.settings.tcl file)  

The .settings.tcl file for the merged Readout is placed in stagearea (/mnt/events/e21014). The lenda and s800 Readouts have to be started on their respective Readout Host computer (spdaq04 and spdaq50).
In the .settings.tcl file `set dataSources` tells to look for the local ring buffers on the Readout Host computers, where are started the ReadoutGUIs for lenda and s800. 

<a id="settingsMerge"></a> 
<details>
  <summary>.settings.tcl</summary>

  ```tcl
  set EventLogger /usr/opt/daq/11.3-027/bin/eventlog
  set EventLoggerRing tcp://localhost/lenda_s800_built
  set EventLogUseNsrcsFlag 1
  set EventLogAdditionalSources 0
  set EventLogUseGUIRunNumber 0
  set EventLogUseChecksumFlag 1
  set EventLogRunFilePrefix run
  set StageArea /user/e21014/stagearea
  set run 55
  set title {LaBr3 coincidence test S800+LENDA+GRETINA - low thresholds + coinc trigger}
  set recording 0
  set timedRun 0
  set duration 0
  set dataSources {{host spdaq50.nscl.msu.edu provider RemoteGUI sourceid 0 user s800} {host daqcompute001.frib.msu.edu provider RemoteGUI sourceid 1 user e21014}}
  ```
</details>

<br>

2. Create a ReadoutCallouts.tcl file  

The ReadoutCallouts.tcl file is placed a directory called GRETINA in the experiment account home (/user/e21014). It is the ReadoutCallouts for GRETINA with additional lines to push LENDA events to the GEB. The onStart line is similar to the one used for S800+LENDA. 

<a id="rcMerge"></a> 
<details>
  <summary>ReadoutCallouts.tcl</summary>

  ```tcl
  set daqroot $::env(DAQROOT)
  lappend auto_path [file join $daqroot TclLibs]
  set GRTOP $::env(GRTOP)

  lappend auto_path [file join $GRTOP TclLibs]

  puts $auto_path

  wm title . "S800/LENDA/Gretina Run control"
  package require mergedCallouts
  package require multilogger
  package require gebpushmgr
  package require evbcallouts

  # Set the hosts for stuff:

  set s800host spdaq50
  set S800ToGretina::S800Host $s800host

  set disableImpSyncButton 1

  mergedCallouts::Initialize

  set gebport [exec [file join $::GebPushMgr::GRETBIN gebport]]
  set gebnode [exec [file join $::GebPushMgr::GRETBIN gebnode]]

  GebPush lenda -ctltype 6 -phystype 21 -source tcp://daqcompute001.frib.msu.edu/lendab -gebport $gebport -gebnode $gebnode -no-size16 true -tsmultiplier 8
  # Add GebPUshMgr callout bundle before the DataSourceMgr
  ::GebPushMgr::register

  # done GRETINA

  #
  # elog stuff
  # acitvate elog by un-comment
  # in proc OnBegin: OnBeginElog $runNumber
  # in proc OnEnd:   OnEndElog $runNumber
  # and at the end of the code: ElogInit

  #
  # for elog >>>
  global env
  source $env(ELOGCLIENTLIB)/clientlib.tcl

  proc getTime {} {
      global a b d j h m s y

      set a [clock format [clock seconds] -format %a]
      set b [clock format [clock seconds] -format %b]
      set d [clock format [clock seconds] -format %d]
      set j [clock format [clock seconds] -format %j]
      set h [clock format [clock seconds] -format %H]
      set m [clock format [clock seconds] -format %M]
      set s [clock format [clock seconds] -format %S]
      set y [clock format [clock seconds] -format %y]
  }
  # <<< end for elog


  proc OnBeginElog runNumber {
      # elog >>>
      global env
      global a b d j h m s y
      getTime
      file attributes $env(EXP) -permissions 0750
      set crtRunInfoFile [open "$env(EXP)/.crtRunInfo" w ]
      puts $crtRunInfoFile $runNumber
      close $crtRunInfoFile
      file attributes $env(EXP) -permissions 0550
      set runTitle  [ReadoutGUIPanel::getTitle]
      set ElogFile $env(ELOGDEST)/elog$env(EXPNUMBER).xml
      set entry {}
      lappend entry "<runtitle>$runTitle</runtitle>"
      lappend entry "<infosource>ReadoutCallouts.tcl</infosource>"
      set param "ServerGetNewEntry $ElogFile Runbegin $runNumber RunBegins {$entry}"
      set errorInfo [NewConnectionToServer $param]
      # <<< elog
  }
  proc OnBeginGretina {runNumber} {
      set ::multilogger::recordAlways 1
      ::ReadoutGUIPanel::recordOff

      ::mergedCallouts::OnBegin
      if {$::disableImpSyncButton} {
    .impsync configure -state disabled
      }
      ::StageareaValidation::correctFixableProblems;         # Some things can be fixed :-)
      set errorMessages [::StageareaValidation::listIdentifiableProblems]
      if {[llength $errorMessages]>0} {
        error $errorMessages
      }

  }

  #proc OnStart {} {
  #    EVBC::initialize -gui true -restart true -glomdt 100 -glombuild true -destring lenda_s800_built
  #}

  proc OnBegin runNumber {
      OnBeginElog $runNumber
      OnBeginGretina $runNumber
  }
  proc OnEndElog runNumber {
      # elog >>>
      global env
      global a b d j h m s y
      getTime
      set runTitle  [ReadoutGUIPanel::getTitle]
      set ElogFile $env(ELOGDEST)/elog$env(EXPNUMBER).xml
      set entry {}
      lappend entry "<infosource>ReadoutCallouts.tcl</infosource>"
      set param "ServerGetNewEntry $ElogFile Runend $runNumber RunEnds {$entry}"
      set errorInfo [NewConnectionToServer $param]
      # <<< elog
  }
  proc OnEndGretina runNumber {
      ::mergedCallouts::OnEnd
      if {$::disableImpSyncButton} {
    .impsync configure -state normal
      }
      set ::EventLog::needFinalization 1
      ::EventLog::_finalizeRun

  }
  proc OnEnd runNumber {
      OnEndElog $runNumber
      OnEndGretina $runNumber
  }

  proc ElogInit {} {
      # elog >>>
      global env
      set finalID [open $env(ELOGDEST)/elog$env(EXPNUMBER).xml {RDONLY}]
      set x [gets $finalID]
      while { $x != "<expdescription>"} {
    set x [gets $finalID]
      }
      set x [gets $finalID] 
      set experiment [lindex $x 1]
      close $finalID
      # <<< elog
  }

  ElogInit
  ```
</details>

<br>

3. Create bash scripts to setup the environement and start the Readout

<a id="godaq"></a> 
<details>
  <summary>godaq.sh</summary>

  ```bash
  #!/bin/bash
  ssh -Y $DAQBOX  $HOME/bin/bustercmd $HOME/bin/startrdo
  ```
</details>

<a id="startrdo"></a> 
<details>
  <summary>startrdo.sh</summary>

  ```bash
  #!/bin/bash
  . ~/.bashrc
  VERSION=11.3-027
  
  echo The timezone is $TZ
  echo Using NSCLDAQ $VERSION
  
  source /usr/opt/gretina/2.2-002/bin/gretinaSetup
  
  echo DAQBIN is $DAQBIN
  
  cd ~/GRETINA
  
  $DAQBIN/ReadoutShell
  ```
</details>

[Go to top](#toTop)
<!----------------------------------------------------------------------->

# LENDA S800 Gretina Parasitic event builder
```mermaid
  graph LR;
      subgraph 1["Event Builder Host LENDA (daqcompute001)"]
      id1["EVB"] --> id2((lendab));
      end
      subgraph 2["Readouts + Event Builder + Filter Host S800 (spdaq50)"]
      id3["Readouts + Event Builder + Filter"] --> id4((s800filter));
      end
      subgraph 3["Event Builder Host (spdaq32)"]
      id5["pushToGEB (ReadoutGUI)"];
      id6["pushToGEB (ReadoutGUI)"];
      id7["tapcat"] --> id8["glom"] --> id9((lenda_s800_gretina_built));
      end
      subgraph 4["Global Event Builder Host (spdaq32)"]
      id10["EVB"] --> id11((gretina)) --> id12["GEB"];
      end
      subgraph 5["Parasitic Event Builder Host (daqcompute001)"]
      id13["EVB"] --> id14((lenda_s800_built));
      end
      id2 -. tcp .-> id5
      id4 -. tcp .-> id6
      id5 --> id12
      id6 --> id12
      id12 --> id7
      id2 -. tcp .-> id13
      id4 -. tcp .-> id13
```
To be able to look at the data from LENDA and the S800 before GRETINA. The event builder is considered parasitic because it reads data from the main data flow for event building and sends it to a separate ring buffer for analysis. The data in that ring buffer has the standard format of built NSCLDAQ 11.0 data. 

## Steps to setup LENDA S800 Gretina Parasitic event builder

*Note*: Does not use ReadoutGUI interface.

1. Scripts to read S800 and LENDA ring buffers and create a build event

<a id="godaqparasite"></a> 
<details>
  <summary>godaqparasite.sh</summary>

  ```bash
  #!/bin/bash
  ssh -Y daqcompute001.frib.msu.edu $HOME/bin/bustercmd $HOME/bin/startrdo_parasiteS800L
  ```
</details>

<a id="startrdo_parasiteS800L"></a> 
<details>
  <summary>startrdo_parasiteS800L.sh</summary>

  ```bash
  #!/bin/bash
  . ~/.bashrc
  VERSION=11.3-031

  echo The timezone is $TZ
  echo Using NSCLDAQ $VERSION

  source /usr/opt/nscldaq/$VERSION/daqsetup.bash -f
  echo DAQBIN is $DAQBIN

  ~/bin/parasiteS800L
  ```
</details>

<a id="parasiteS800L"></a> 
<details>
  <summary>parasiteS800L.sh</summary>

  ```bash
  #!/bin/bash
  # Start Tclsh \
  exec /usr/bin/wish ${0} ${@}



  lappend auto_path [file join $::env(DAQROOT) TclLibs]

  package require Tk
  package require EventBuilder
  package require EVB::connectionList
  package require EVB::GUI
  package require evbcallouts
  package require ring
  package require ui

  wm title . "LENDA/S800 Parasitic EVB"

  proc launchRingSources {} {
    set daqbin $::env(DAQBIN)
    if {$daqbin eq {}} {
      puts "DAQBIN must be set!"
      exit	
          }
    set port [EVBC::getOrdererPort]

    set lenda "[file join $daqbin ringFragmentSource] --evbhost=localhost --evbport=$port --info=lenda --ring=tcp://spdaq04.nscl.msu.edu/lenda --ids=3 --timeout=20 --expectbodyheaders"
    set s800 "[file join $daqbin ringFragmentSource] --evbhost=localhost --evbport=$port --info=s800 --ring=tcp://spdaq50.nscl.msu.edu/s800filter --ids=2 --timeout=20 --expectbodyheaders"
    puts $lenda
    puts $s800
    
    exec {*}$lenda &
    exec {*}$s800 &

  }

  EVBC::initialize -glomdt 100 -gui on -destring lenda_s800_built -glombuild on
  EVBC::onBegin

  set output [Output::getInstance .output]
  grid .output -sticky nsew
  grid rowconfigure . {0} -weight 1
  grid columnconfigure . {0} -weight 1


  after [expr 2*3000]

  puts $::EVBC::pipefd "EVB::config set window 40"

  launchRingSources
```
</details>

<br>

2. Scripts to record data with the event logger.

<a id="recordparasite"></a> 
<details>
  <summary>recordparasite.sh</summary>

  ```bash
  #!/bin/bash
  ssh -Y daqcompute001.frib.msu.edu $HOME/bin/bustercmd $HOME/bin/record_parasiteS800L
  ```
</details>

<a id="record_parasiteS800L"></a> 
<details>
  <summary>record_parasiteS800L.sh</summary>

  ```bash
  #!/bin/bash
  . ~/.bashrc
  VERSION=11.3-031

  source /usr/opt/nscldaq/$VERSION/daqsetup.bash -f
  echo "Recording S800+LENDA parasitic evb"

  python3 ~/bin/recpar
  #~/bin/recparasiteS800L
  ```
</details>

<a id="recpar"></a> 
<details>
  <summary>recpar.py</summary>

  ```python
  #!/usr/bin/env python3


  from sys import stdout
  from subprocess import call
  from time import sleep


  while True :
          print('Recording run ... ',end='')
          stdout.flush()
          call('/user/e21014/bin/recparasiteS800L',shell=True)
          print('done')
          stdout.flush()
  ```
  </details>

<a id="recparasiteS800L"></a> 
<details>
  <summary>recparasiteS800L.sh</summary>

  ```bash
  #!/bin/bash 

  cd /user/e21014/stagearea/parasiticS800LENDA
  $DAQBIN/eventlog -s tcp://daqcompute001.frib.msu.edu/lenda_s800_built --oneshot --number-of-sources=3
  ```
</details>

[Go to top](#toTop)



# Other scripts

<a id="bustercmd"></a> 
<details>
  <summary>bustercmd.sh</summary>

  ```bash
  #!/bin/bash
  export SINGULARITY_SHELL=/bin/bash

  COMMON_BINDPOINTS="--bind /etc/timezone,/usr/opt/opt-buster:/usr/opt,/scratch,/mnt/misc/sw/indep,/mnt/misc/sw/x86_64/all,/usr/lib/x86_64-linux-gnu/modulecmd.tcl"

  case `hostname`
  in
      spdaq32 | spdaq07)
    PERNETWORK_BINDPOINTS="--bind /user/s800/s800daq/Configurations,/mnt/events/${USER},/global"
    ;;

      spdaq* | u*pc* | daqcompute*)
    PERNETWORK_BINDPOINTS="--bind /user/s800/s800daq/Configurations,/mnt/events/${USER}"
    ;;
      
      *)
    PERNETWORK_BINDPOINTS=""
    ;;
  esac

  # The system needs to know how to reconstruct the local container on
  # the other end of the SSH pipe when running the DAQ. We must:
  #     1. Define the environment variable SING_IMAGE to be the full
  #        singularity image path (singularity provides environment
  #        variables that name the image but not its full path).
  #     2. Store the critical bindings we're using, one per line in
  #        ~/.singularity_bindpoints.
  #

  export SING_IMAGE=/usr/opt/nscl-buster.img
  echo /usr/opt/opt-buster:/usr/opt > ~/.singularity_bindpoints
  echo /mnt/events/${USER} >> ~/.singularity_bindpoints

  # Execute arguments under the container:

  TZ=America/New_York singularity exec $COMMON_BINDPOINTS $PERNETWORK_BINDPOINTS $SING_IMAGE $@
  ```
</details>

<a id="dumpmerged"></a> 
<details>
  <summary>dumpmerged.sh</summary>

  ```bash
  #!/bin/bash

  # Parameterized by options passed to the dumper.
  # Usage: dumpmerged [OPTIONS]
  #  -h, --help              Print help and exit
  #  -V, --version           Print version and exit
  #  -m, --skip=INT          number of items to skip before dumping
  #  -c, --count=INT         Number of items to dump before exiting
  #  -E, --exclude=STRING    List of item types to exclude from the dump
  #                            (default=`')
  #  -w, --scaler-width=INT  Number of bits wide scaler counters are
  #                            (default=`32')
  #
  # Note: the data source and format are set to '-' and 'v10' respectively, so
  # only the above options should be used.
  # --ASC 5/31/23

  ssh -Y $DAQBOX $HOME/bin/bustercmd $HOME/bin/evtdump $@
  ```
</details>

<a id="evtdump"></a> 
<details>
  <summary>evtdump.sh</summary>

  ```bash
  #!/bin/bash

  # Use ringtostdout to fake a file data source using the input '-'. evtdump
  # does not support online data sources. --ASC 5/31/23

  . /usr/opt/daq/12.0-002/daqsetup.bash -f

  $DAQBIN/ringtostdout e21014 | /usr/opt/daq/12.0-002/unifiedformat/bin/evtdump -s - -f v10 $@
  ```
</details>

[Go to top](#toTop)
