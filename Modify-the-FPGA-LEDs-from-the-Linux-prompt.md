The example below shows how a soft (FPGA logic based) PIO can be mapped to the HPS ARM processor. It also shows how the devices (LEDs) connected to that PIO can be manipulated directly from the Linux prompt  

## Overview
The Golden Hardware Reference Design is an important part of the GSRD and consists of the following components:

   - ARM Cortex&reg;-A9 MPCore HPS
   - HDMI Video output
   - One user push-button inputs
   - Eight user DIP switch inputs
   - Two user I/O for LED outputs
   - JTAG UART

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/led_mapping.png" width="400" />