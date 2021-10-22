# AD469x FPGA Architecture  

 The AD469x digital host consists of DSP (digital signal processor), or an FPGA (Field Programmable Gate Array). In this case we use the Intel Cyclone V SoC FPGA with a dual core ARM Cortex A9 hard processor system (HPS) with the embedded Analog Devices .
<br>
 
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad7606b/ad7606b_fpga_bd.png" width="900" />  
  
<br><br>    

The Intel Cyclone V SoC FPGA serves as the digital host for the AD469x ADCs.  It also implements various interfaces and modules for configuration, control, status, dma, as well as conversion data processing and host processing. Additionally, there are external data/control and video peripheral interfaces implemented in the FPGA for use on the [DataStorm DAQ](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD469x-Platform-Board-Architecture#trenz-cyclone-vs-development-kit).  

The fast conversion time of the AD4695/AD4696 allows low serial clock rates to read back conversions even when running at full throughput. The AD4695/
AD4696 support 4-wire SPI protocol and have optional dual-SDO mode that enable slower SCK rates by shifting out conversion results on multiple data outputs in parallel. 
  
<br>  

 ## Interfaces

* [axi_AD469x](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD469x-Platform-FPGA-Architecture-axi_AD469x)
* [AD469x PACK](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD469x-Platform-FPGA-Architecture-pack)  
* [AD469x DMA](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD469x-Platform-FPGA-Architecture-AD469x-dma)
* [AD469x ADC](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD469x-Platform-FPGA-Architecture-adc)  
  
<br>  

## FPGA I/O

The toplevel ports for the fpga are as follows:
 
| Name | Direction | Description |
|:----------------|:-------|:------------------------------------------|
| sys_clk         | input  | main clock                                |
| ddr3_a[15:0]    | output | HPS DDR3 Address bus                      |
| ddr3_ba[2:0]    | output | HPS DDR3 Bank Address                     | 
| ddr3_reset_n    | output | HPS DDR3 acvite low Reset                 |
| ddr3_ck_p       | output | HPS DDR3 Differential clock positive rail |
| ddr3_ck_n       | output | HPS DDR3 Differential clock negative rail |
| ddr3_cke        | output | HPS DDR3 clock enable                     |
| ddr3_cs_n       | output | HPS DDR3 active-low chip select           | 
| ddr3_ras_n      | output | HPS DDR3 active-low row address strobe    |
| ddr3_cas_n      | output | HPS DDR3 active-low column address strobe |
| ddr3_we_n       | output | HPS DDR3 active-low write enable          |
| ddr3_dq[31:0]   | inout  | HPS DDR3 32-bit bidirectional data bus    |
| ddr3_dqs_p[3:0] | inout  | HPS DDR3 4-bit bidir differential data strobe positive rail |
| ddr3_dqs_n[3:0] | inout  | HPS DDR3 4-bit bidir differential data strobe negative rail | 
| ddr3_dm[3:0]    | inout  | HPS DDR3 4-bit bidir data mask                   |
| ddr3_odt        | output | HPS DDR3 on-die termination               |
| ddr3_rzq        | output | HPS DDR3 output drive calibration (to RZQ resistor) | 
| eth1_tx_clk     | output | HPS ethernet mac transmit interface clock                         |  
| eth1_tx_ctl     | output | HPS ethernet mac transmit interface control                       | 
| eth1_tx_d[3:0]  | output | HPS ethernet mac transmit interface 4-bit data bus               |
| eth1_rx_clk     | input  | HPS ethernet mac receive interface clock                         |  
| eth1_rx_ctl     | input  | HPS ethernet mac receive interface control                       | 
| eth1_rx_d[3:0]  | input  | HPS ethernet mac receive interface 4-bit data bus                |
| eth1_mdc        | output  | HPS ethernet mac management data i/o interface clock            |
| eth1_mdio       | inout   | HPS ethernet mac management data input/output                   |
| link_st         | inout   | HPS ethernet mac link state                                     |
| rx_er           | inout   | HPS ethernet mac receive error                                  | 
| phy_int         | inout   | HPS ethernet PHY interrupt                                  |
| eth_rst         | inout   | HPS ethernet reset  |
| phy_led1        | inout   | HPS ethernet PHY led 1 |
| qspi_ss0        | output  | HPS Quad SPI chip select 0 |
| qspi_clk        | output | HPS Quad SPI clock out | 
| qspi_io[3:0]    | inout  | HPS Quad SPI data 3 to 0 |
| sdio_clk        | output | HPS SDIO Clock |
| sdio_cmd        | inout  | HPS SDIO command |
| sdio_d[3:0]     | inout  | HPS SDIO bidir data |
| usb1_clk        | input  | HPS USB interface clock | 
| usb1_stp        | output  | HPS USB interface STOP signal |
| usb1_dir        | input  | HPS USB interface Direction |
| usb1_nxt        | input  | HPS USB interface Next |
| usb1_d[3:0]     | inout  | HPS USB interface 8-bit bidir data |
| usb1_rst        | inout  | HPS USB interface reset |
| uart0_rx        | input  | HPS UART0 RX data | 
| uart0_tx        | output | HPS UART0 TX data |
| hps_scl         | inout  | HPS I2C interface serial clock |
| hps_sda         | inout  | HPS I2C interface serial data  |
| hdmi_clk        | output | HDMI Clock |
| hdmi_de         | output | HDMI Data enable |
| hdmi_hsync      | output | HDMI Horizontal Sync |
| hdmi_vsync      | output | HDMI Vertical Sync |
| hdmi_data[23:0] | output | HDMI Data |
| hdmi_spdif      | output  | HDMI Sony/Philips Digital Interface |
| hdmi_spdifout   | input  | HDMI Sony/Philips Digital Interface out |
| hmdi_int        | input   | HMDI int | 
| ct_hpd          | output | |
| ls_oe           | output | | 
| cec_clk         | output | Consumer Electronics Control Clk |
| fmc_scl         | inout | FMC I2C clock |
| fcm sda         | inout | FMC I2C data | 
| ad469x_busy    | input | ADC busy in data conversion signal from AD469x ADC |
| ad469x_cnvst   | output | ADC start of conversion signal for AD469x ADC |
| ad469x_csn     | output | Active-low SPI chip select |
| ad469x_sclk    | output | SPI Clock to AD469x ADC |
| ad469x_sdo     | output | SPI data out to AD469x ADC |
| ad469x_sdi[3:0]| input  | SPI data in from AD469x ADC |
| ad469x_wrn     | output | Active low write signal for parallel mode in AD469x ADC|
| ad469x_rdn     | output | Active low read signal for parallel mode in AD469x ADC|
| ad469x_db[15:0]| input  | Parallel interface data line in AD469x ADC|
| ad469x_os0     | output  | Oversampling selection pin0  in AD469x ADC| 
| ad469x_os1     | output  | Oversampling selection pin1 in AD469x ADC| 
| ad469x_os2     | output  | Oversampling selection pin2 in AD469x ADC | 
| ad469x_reset   | output  | Active-low reset for AD469x ADC | 
| ad469x_frstdata| input   | Indication for channel 1 data in transfer in AD469x ADC | 
| ad469x_range   | output  | Voltage range selection in AD469x ADC | 
| ad469x_refsel  | output  | Internal/external reference selection for AD469x  |
| ad469x_serpar  | output  | Serial/parallel interface selection in AD469x ADC|
| ad469x_stby    | output  | Power saving by standby in AD469x ADC |
| fmc_pg_c2m | inout | |
| fmc_prsnt_m2c | inout | |
| cpu_gpio_0 | inout | |
| cpu_gpio_1 | inout | |
| led_hps_1 | inout | |
| led_hps_2 | inout | |
| therm_n | inout | |
| alert_n | inout | |
| user_btn_hps | inout | |
| status | inout | |
| as_rst | inout | |
| qspi_rst | inout | |

<br>  


***

**[Return to AD469x Platform Architecture](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD469x-Platform-Architecture)**

<br>  

<table><tr><td border="0"><i>Information on this site was obtained from</i></td><td>
<a href="https://wiki.analog.com/"><img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/ADI_Wiki.PNG" width="200" align="middle"/></a></td></tr></table>

[1]: https://www.analog.com/media/en/technical-documentation/data-sheets/ad4695_4696.pdf
[2]: https://www.analog.com/media/en/technical-documentation/user-guides/eval-ad4696fmcz-ug-1882.pdf
[3]: https://github.com/ArrowElectronics/hdl/blob/R20.1_TE_DSD_1.0/library/axi_ad7616_06b/axi_ad7616_06b.v
[4]: https://github.com/ArrowElectronics/hdl/blob/R20.1_TE_DSD_1.0/projects/AD469x_fmc/tei0022/system_constr.sdc  
[5]: https://github.com/ArrowElectronics/hdl/blob/R20.1_TE_DSD_1.0/projects/AD469x_fmc/tei0022/system_qsys.tcl


[AD469x]: <https://www.analog.com/media/en/technical-documentation/data-sheets/ad4695_4696.pdf>