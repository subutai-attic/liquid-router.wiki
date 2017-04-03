## Introduction
We have Parallella and Liquit Router board, so we need to communicate Zynq (on Parallella) and Artix (LR) chips through GPIO's in order to access EMMC cards( which are placed on LR and connected to Artix FPGA) from Parallella side.

### Phases of eMMC HC SerDes:
1. Test sending 1 eMMC HC's signals in SDR 4 bit mode (between parallella & LR)
   * Needed to send command line and sd_clock
   * Needed to send data line of HC
   * Test and debug cmd & dataline synchronization between the Parallella & LR's side of eMMC HC
   * Put some identification mode where Artix board is present or not
1. Know the limits of eMMC read/write performance, mining where we can minimize the eMMC HC signals,
1. Make better eMMC LVDS communication where will be decided gaining storage  space or performance