# **Software Installation**

## **MPC writing tool for SiTCP / SiTCP-XG**

If you use two or more AMANEQs in the same network, you must have different MAC addresses. When you flash the firmware in the AMANEQ, the default single MAC address is written, therefore if you try to use multiple AMANEQ in the same network you may incur in network problems (for more details see [here](https://milestone-of-se.nesuke.com/nw-basic/ethernet/mac-dup/).
For standalone use with only one AMANEQ, there is no issue with the default MAC address. To flash the firmware, use the MPC write tool: it allows to write mpc /mpcx files with different MAC addresses to all AMANEQ. In SiTCP, mpc files are used, and mpcx files are used for SiTCP-XG. mpc / mpcx files are purchased from Bee Beans Technology or GND for a fee in the form of a SiTCP / SiTCP-XG license (please see [here](https://www.bbtech.co.jp/sitcplicense/)).