# **Software Installation**

## SiTCP/SiTCP-XG MPC tools

### Why needing MPC SiTCP/SiTCP-XG

If you use two or more AMANEQs in the same network, you must have different MAC addresses. When you flash the firmware in the AMANEQ, the default single MAC address is written, therefore if you try to use multiple AMANEQ in the same network you may incur in network problems (for more details see [here](https://milestone-of-se.nesuke.com/nw-basic/ethernet/mac-dup/).
For standalone use with only one AMANEQ, there is no issue with the default MAC address. To flash the firmware, use the MPC write tool: it allows to write mpc /mpcx files with different MAC addresses to all AMANEQ. In SiTCP, mpc files are used, and mpcx files are used for SiTCP-XG. mpc / mpcx files are purchased from Bee Beans Technology or GND for a fee in the form of a SiTCP / SiTCP-XG license (please see [here](https://www.bbtech.co.jp/sitcplicense/)).

### Installing MPC tools

There are Windows and Mac OS X versions of the MPC file writing tool for SiTCP, but as of September 2024, the only Windows version of the writing software for SiTCP-XG exists. The installation method is described in the manual, so you can refer to it. However, even if it is an installation, you can basically do exe just by unpacking the zip file (in the case of MAC OS X, you can mount the dmg file).