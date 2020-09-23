The example below shows how a soft (FPGA logic based) PIO can be mapped to the HPS ARM processor. It also shows how the devices (LEDs) connected to that PIO can be manipulated directly from the Linux prompt  

## Mapping
The LED PIO is created in the FPGA using a [PIO IP Core](https://www.intel.com/content/www/us/en/programmable/documentation/sfo1400787952932.html#iga1401394825911) in Platform Designer. It is connected to the ARM Cortex-A9 processor via the Lightweight HPS-to-FPGA bridge. This is shown in the GHRD diagram below.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/led_mapping.png" width="400" />

The FPGA implementation is shown in the Platform Designer snapshot. The Lightweight bridge master port is connected to the led_pio slave port at bridge address 0x0001 0040. The bridge HPS address is 0xFF20 0000. See the [Cyclone V Technical Reference Manual (Section 2.4)](https://www.intel.com/content/www/us/en/programmable/documentation/sfo1410143707420.html#sfo1410067630332) The resultant addressable address from the ARM Cortex-A9 processor is 0xFF21 0040.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/pd_map.png" width="600" />
