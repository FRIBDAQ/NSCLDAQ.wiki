| Location/Area | Board rev | Firmware | Serial No. | Filename | Comments 
| --- | --- | --- | --- | --- | --- |
| S800 | 3a | 61510a09 | ... | vmeusb_062621_atm.bin | - Issue with 2sec-periodic readout, no end event signal |
|  | | |  |  | - One of S800 modules doesn't accept any new firmware then 3d000a00 |
| Rea3 Diag | 3a | 61510a09 | ... | vmeusb_062621_atm.bin | Issue with 2sec-periodic readout, no end event signal |
| HIRA Lab | 2a, 3 | 61510a09 | ... | vmeusb_062621_atm.bin | Issue with 2sec-periodic readout, no end event signal |
| Gamma Lab | 2, 3a | 3d000a00 | ... | ... | Issue with periodic readout affecting VME scalers |
| ARIS | 2a, 3a | 61510a09 | ... | vmeusb_062621_atm.bin | Issue with 2sec-periodic readout, no end event signal |
| DetLab | 2 | 3d000a00 | ... | ... | Issue with periodic readout affecting VME scalers |
| SDAQ | 3a | 61510a09 | ... | ... | Trigger rate doesn't go up above ~250Hz |
|  | 4 | ? | 0556 | ... | Trigger rate doesn't go up above ~250Hz |
| MoNA | 3a | 1:61510a09, 2:3d000a00 | 0447 | vmeusb_0A00_031913.bin | Old firmware for proper CAEN V792 busy |

### Stack delay change in the new firmware `61510a09` and the old firmware `3d000a00`
- The delay used in NSCLDAQ stack with `-delay value` option has been corrected as the manufacturer's manual says.
- `-delay value` in the new firmware is **a trigger delay**. So, when a trigger goes in, a busy signal is emitted after the `value` us.
- To make it behave as in the old firmware, use the stack element [delay](https://docs.nscl.msu.edu/daq/newsite/nscldaq-12.0/r92105.html).
- `delay` component takes a delay value in 200 ns unit.

   So, the following example gives 20 us of delay before processing stack while emitting a busy signal with a width of 20 us + stack processing time.
   ```
   delay create stackDelay -value 100
   stack create event -trigger nim1 -modules [list stackDelay someADC] -delay 0
   ```

### Note

- Controller boards earlier than Rev4 need to use firmware files with `_atm` in the filename standing for "Atmel" (PEROM: Programmable and Erasable ROM).
- Rev4 boards have SPI IC memory manual says requiring `_spi` firmware files.
- Rev4 boards have no rotary switch to flash the firmware, instead, they have switch system on the board.

### Known Issues

- `3d000a00`: Clock for scaler stack has constant offset by 5% resulting in 5% more counts.
- `61510a09` (confirmed rev2a-3a) and `61514a09` (rev4): Scaler stack with 2 second period breaks the DAQ.
- CAEN V792, V785, V775 modules fail to read properly with base addresses like 0x00xx0000.  Workaround is to not to use that range of base addresses. 