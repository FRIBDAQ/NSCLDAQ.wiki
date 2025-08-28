# **Software Installation**

## SiTCP/SiTCP-XG MPC tools

### Why needing MPC SiTCP/SiTCP-XG

If you use two or more AMANEQs in the same network, you must have different MAC addresses. When you flash the firmware in the AMANEQ, the default single MAC address is written, therefore if you try to use multiple AMANEQ in the same network you may incur in network problems (for more details see [here](https://milestone-of-se.nesuke.com/nw-basic/ethernet/mac-dup/).
For standalone use with only one AMANEQ, there is no issue with the default MAC address. To flash the firmware, use the MPC write tool: it allows to write mpc /mpcx files with different MAC addresses to all AMANEQ. In SiTCP, mpc files are used, and mpcx files are used for SiTCP-XG. mpc / mpcx files are purchased from Bee Beans Technology or GND for a fee in the form of a SiTCP / SiTCP-XG license (please see [here](https://www.bbtech.co.jp/sitcplicense/)).
If you want to change the IP address of AMANEQ (to be precise, the IP address of SiTCP / SiTCP-XG used in AMANEQ) from the default, use SiTCP Utility. The default IP of AMANEQ is as follows.

| Firmware  | Communication Core | Default IP address |
| ------------- | ------------- | |
| Content Cell  | Content Cell  | |
| Content Cell  | Content Cell  | |

| Firmware | Communication core	| Default IP address |
LR-TDC | | 
MIKUMARI Primary | |
MIKUMARI Hub | |
skeleton | SiTCP |	192.168.10.16 |
HR-TDC	| SiTCP-XG |	192.168.10.10 |


### Installing MPC tools

There is a Windows version of the MPC writing tool for SiTCP / SiTCP-XG. Please refer to the Bee Beans Technology manual for installation instructions. However, even if it is installed, basically you just need to decompress the zip file. However, at the time of execution, security checks may be taken, such as whether it can really be executed. If you do not need to write the SiTCP-XG license file (mpcx file), you can use the SiTCP Utility (multi-platform beta version). This is compatible with Windows, MAC OS X, and Linux.