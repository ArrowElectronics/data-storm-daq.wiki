# SPI Engine Control Interface  


The *SPI Engine Control Interface* is used to exchange data between different cores within the *SPI Engine framework*. It is used to exchange the commands and synchronization points as well as the SPI bus *transmit* and *receive* data.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad7768-1/spi_engine_execution_dtl_ad7768-1.png" width="500" hspace="80">

The interface consists of four streams:
  * The _CMD_ stream which carries the _SPI Engine_ commands. (_Master_ to _Slave_)
  * The _SDO_ stream which carries the transmit data for the _SPI_ bus. (_Master_ to _Slave_)
  * The _SDI_ stream which carries the received data from the _SPI_ bus. (_Slave_ to _Master_)
  * The _SYNC_ stream which carries the synchronization events. (_Slave_ to _Master_)

Each of the streams has a _valid_, _ready_ and _data_ signal. They follow the handshaking protocol as defined by the _AMBA AXI_ standard. Meaning the _master_ asserts _valid_ when the data on the data signal is valid and the _slave_ asserts _ready_ when it is able to accept new data. If both _valid_ and _ready_ are asserted at the same time the data has been transmitted from the master to the slave.
<br>  

## Files 

| Name | Description |
|:----:|:-----:|
| [spi_engine_ctrl_rtl.xml][7] | Interface definition file |  
  
[7]: <https://github.com/ArrowElectronics/data-storm-daq/blob/master/spi_engine_ctrl_rtl.xml>

<br>  

## Signal Pins  

| Name | Direction (Master) | Description |  Interface |
|:---|:---|:---|:---|
| | cmd_ready | Input | Ready signal of the CMD stream | |
| | cmd_valid | Output | Valid signal of the CMD stream | |
|  [15:0] | cmd_data | Output | Data signal of the CMD stream | |
| | sdo_ready | Input | Ready signal of the SDO stream | |
| | sdo_valid | Output | Valid signal of the SDO stream | |
|  [DATA_WIDTH-1:0] | sdo_data | Output | Data signal of the SDO stream | |
| | sdi_ready | Output | Ready signal of the SDI stream | |
| | sdi_valid | Input | Valid signal of the SDI stream | |
|  [(NUM_OF_SDI*DATA_WIDTH-1):0] | sdi_data | Input | Data signal of the SDI stream | |
| | sync_ready | Output | Ready signal of the SYNC stream | |
| | sync_valid | Input | Valid signal of the SYNC stream | |
|  [7:0] | sync_data | Input | Data signal of the sync stream | |

<br>

***

<br>

[**Return to AD7768-1 Platform FPGA Architecture**](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD7768‐1-Platform-FPGA-Architecture)  
[**Return to Platform Architecture Table of Contents**](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD7768‐1-Platform-Architecture)  

<br>

<table><tr><td border="0"><i>Information on this site was obtained from</i></td><td>
<a href="https://wiki.analog.com/"><img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/ADI_Wiki.PNG" width="200" align="middle"/></a></td></tr></table>
