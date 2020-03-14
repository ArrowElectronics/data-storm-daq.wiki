

The AD40xx Platform uses 2 boards. The Cyclone-V SoC Development Kit, and the EVAL-AD400x-FMCZ board connects via an FMC interface.

<br><br>

# Table of Contents


<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_1.png" valign="middle" />  [Trenz Cyclone-V SoC Development Kit](#trenz-cyclone-vs-development-kit)

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_2.png" valign="middle" />  [Analog Devices EVAL-AD400x-FMCZ Development Board](#analog-devices-ad400x-fmcz-development-board)  
  


<br><br>


## [Trenz Cyclone-V SoC Development Kit (P/N: )](https://shop.trenz-electronic.de/en/Products/Trenz-Electronic/) 

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/A10S_DK_n.png" width="700" hspace="40"/>

The Trenz Cyclone-V SoC Development Kit is comprised of ...

The major components of the Trenz Cyclone-V SoC Development Kit are identified by numbers:

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_1.png" valign="middle" />  [MitySOM-A10S&reg;](#critical-link-mitysom-a10s-system-on-module)

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_2.png" valign="middle" />  Ethernet RJ-45 interface

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_3.png" valign="middle" />  USB-OTG interface

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_4.png" valign="middle" />  USB-serial interface

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_5.png" valign="middle" />  FMC loopback interfaces supporting gigabit transceivers, LVDS and single-ended I/Os

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_6.png" valign="middle" />  PCIe x8 edge connector (optional). Dev kit with this option P/N: 80-001181

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_7.png" valign="middle" />  Power management

<br><br>


  
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_1.png" valign="middle" />  [Intel Cyclone V SoC&reg;](https://www.intel.com/content/www/us/en/products/programmable/soc/cyclone-v.html)
  - SX Processor:
    -	Single or Dual ARM Cortex&reg; A9 MPU
    -	Up to 925 MHz max clock speed
    -	32KB L1 Program Cache (per core)
    -	32KB L1 Data Cache (per core)
    -	512 KB L2 Cache (shared)
    -	181 HPS I/O pins
    -   1 Hard Memory Controller (LPDDR2, DDR2, DDR3)
  - FPGA Fabric:
    - Up to 110K Logic Elements (LE)
    - Up to 5.5Mb M10K Memory
    - Up to 621Kb MLAB Memory
    - Up To 112 Variable Precision DSP blocks 
    - Up to 224 18x18 multipliers 
    - Up to 288 User FPGA I/O pins
    - 1 Hard Memory Controller (LPDDR2, DDR2, DDR3)

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_2.png" valign="middle" />  Bank 1: Up to 1GB DDR3 
      - 32-bits wide

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_3.png" valign="middle" />  Bank 2: Up to 1GB DDR3
      - 32-bits wide

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_4.png" valign="middle" />  JTAG connector on-module

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_5.png" valign="middle" />  On board MicroSD Card Interface (bottom side)

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_6.png" valign="middle" />  Optional eMMC

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_7.png" valign="middle" />  Hirose 144-pin Board-to-Board Connector

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_8.png" valign="middle" />  FMC (HPC) Board-to-Board Connector
 - Integrated Power Management
 - On Board USB 2.0 PHY
 - On Board RTC
 - 2 On-Board Temperature Sensors
 - Power, Reset and Clock Management

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/A10S_SOM_bd.PNG" width="700" hspace="40"/>

<br><br>

## [Analog Devices AD400x Development Board](https://www.analog.com/en/design-center/evaluation-hardware-and-software/evaluation-boards-kits/EVAL-AD400x-FMCZ.html)

The EVAL-AD400x-FMCZ&reg; FMC card features the [AD4003]&reg; 18-bit 2MSPS ADC Converter. 
 
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/ADRV9371_TB_n.PNG" width="900" hspace="40"/>

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_1.png" valign="middle" /> [AD4003]&reg; - Easy Drive, Differential SAR ADC


The develpment boardcomes with:
* Two 8GB SD cards:
    - One for Linux driver and IIO Scope (AD-FMC-SDCARD)
    - One for Windows-based GUI (AD400x&reg;-SDCARD)

The block diagram of the EVAL-AD400x-FMCZ&reg; Eval board (below) shows the major components.  


<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/adrv9371_bd.PNG" width="400" hspace="40"/>  
  
<br><br>  
  
[**Return to Board Architecture Table of Contents**](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD40xx-Platform-Board-Architecture#table-of-contents)  
  

[**Return to Platform Architecture Table of Contents**](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/ADRV9371-Platform-Architecture)

[AD4003]: <https://www.analog.com/en/products/ad4003.html>
