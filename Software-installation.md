# **Software Installation**

## SiTCP/SiTCP-XG MPC tools

### Why needing MPC SiTCP/SiTCP-XG

If you use two or more AMANEQs in the same network, you must have different MAC addresses. When you flash the firmware in the AMANEQ, the default single MAC address is written, therefore if you try to use multiple AMANEQ in the same network you may incur in network problems (for more details see [here](https://milestone-of-se.nesuke.com/nw-basic/ethernet/mac-dup/).
For standalone use with only one AMANEQ, there is no issue with the default MAC address. To flash the firmware, use the MPC write tool: it allows to write mpc /mpcx files with different MAC addresses to all AMANEQ. In SiTCP, mpc files are used, and mpcx files are used for SiTCP-XG. mpc / mpcx files are purchased from Bee Beans Technology or GND for a fee in the form of a SiTCP / SiTCP-XG license (please see [here](https://www.bbtech.co.jp/sitcplicense/)).
If you want to change the IP address of AMANEQ (to be precise, the IP address of SiTCP / SiTCP-XG used in AMANEQ) from the default, use SiTCP Utility. The default IP of AMANEQ is as follows.

| Firmware  | Communication Core | Default IP Address |
| ------------- | ------------- | ------------- |
| MIKUMARI Primary  | SiTCP  | 192.168.10.16 |
| MIKUMARI Hub Skeleton  | SiTCP  | 192.168.10.16 |
| HR-TDC | SiTCP-XG | 192.168.10.10 |

The SiTCP utility is not only the IP address of SiTCP (1 Gbps) used by AMANEQ LR-TDC, but also SiTCP-XG (10 G) used by AMANEQ HR-TDC. The IP address of bps) can also be changed. However, before changing the IP address, you need to write the mpc (for SiTCP) / mpcx (for SiTCP-XG) file with the MPC writing tool. ( If you don't mind the default MAC address, such as operating it alone, you should be able to change only the IP address without changing it from the default MAC address.)

### Installing MPC tools

There is a Windows version of the MPC writing tool for SiTCP / SiTCP-XG. Please refer to the Bee Beans Technology manual for installation instructions. However, even if it is installed, basically you just need to decompress the zip file. However, at the time of execution, security checks may be taken, such as whether it can really be executed. If you do not need to write the SiTCP-XG license file (mpcx file), you can use the SiTCP Utility (multi-platform beta version). This is compatible with Windows, MAC OS X, and Linux.

## HUL Common Library

[HUL Common Library](https://github.com/spadi-alliance/hul-common-lib) is Hadron Universal Logic (H UL) It is a library made based on the code developed to set and control the register of the board. Many programs that use SiTCP / SiTCP-XG's RBCP (Remote Bus Control Protocol, using UDP) are included in this library, and the AMANEQ body is currently You can also check the firmware version of and the status of MIKUMARI Link. In addition, AMANEQ Software uses the HUL Common Library (links to the library in Linux), and before installing AMANEQ Software You need to install this HUL Common Library.

### Required packages

To install hul-common-lib, you can use the git, cmake, make, and g++ commands. Therefore, you do not need a special package, and you can install the following standard development packages.
  - Git-core
  - gcc-c++
  - cmake

### Installation

Please refer to the installation page of the official GitHub documentation. You can follow it from the installation for Users link on the official top page (README.md).

## AMANEQ Software

[AMANEQ Software](https://github.com/spadi-alliance/amaneq-soft) is a software package for AMANEQ LR-TDC, MIKUMARI Primary, MIKUMARI Hub and AMANEQ HR-TDC. AMANEQ Software uses HUL Common Library (links to the library in Linux), and before installing AMANEQ Software, You need to install HUL Common Library.
