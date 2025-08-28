# **AMANEQ**

## Presentation
[Tests at JPARC with MIKUMARI](https://docs.google.com/presentation/d/1J4Vy4CV_4S9wCLmB5wkGHCSfq85zgrc4/edit?usp=share_link&ouid=112300618020447268314&rtpof=true&sd=true)

## Board features

**Board size**
* VME 6U size (size only. There is no VME bus.)
* Can be inserted into a VME sable without a backplane or power supply

**FPGA**
* Kintex-7, XC7K-160T-2FFG676 (speed grade -2)

**DDR3-SDRAM**
* Operating at maximum DDR3-1333, bus width 16 bits
* Capacity 2Gb

**Data communication**
* Connect a GTX transceiver that can communicate up to 10Gbps to two SFP+ modules.
* Can communicate with SiTCP and SiTCP-XG. SiTCP can be implemented in two and can communicate with two links.

**Main input port**
* 64ch differential input, support LVDS/ECL, compatible with HUL

**Mezzanine slot**
* Equipped with two slots compatible with HUL. HUL assets such as HR-TDC can be used.
* If you really want to add an IO, there is a small mezzanine slot at the top that can connect 1 differential pair and a single AAA.

**Master clock reception**
* MIKUMARI link protocol

**Power supply**
* DC 35V (can be lower than that)

**NIM I/O**
* Input x2, Output x2

## FPGA (detailed)

*Skeleton [[Github repository](https://github.com/spadi-alliance/AMANEQ-Skeleton)]

*Streaming high-resolution TDC
   - 23 ps accuracy TDC for continuous reading
   - Str-HRTDC Base [[Github repository](https://github.com/AMANEQ-official/StrHrTdcBase)]
   - Mezzanine Str-HRTDC [[Github repository](https://github.com/AMANEQ-official/MznStrHrTdc)]

*Mikumari ClockRoot [[Github repository](https://github.com/AMANEQ-official/MikuClockPrim)]

*Mikumari ClockHub [[Github repository](https://github.com/AMANEQ-official/MikuClockHub)]

## Software Installation
*[Software Installation](Software-installation)