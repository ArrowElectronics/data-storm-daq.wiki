## Load Compiled GHRD

- Open Quartus Prime Lite 18.1 and click the Open Project icon, or File -> Open Project...
- Navigate to the GHRD project folder and select the system_top.qpf, click **Open**.

## Create a new Revision for the AD40xx Reference Design

- Click Project -> Revisions... 

  <img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/revisions.png" width="300" />
- Double-click the **<<new revision>>** and enter a new Revision Name. 
   - Check the boxes for "Copy database" and "Set as current Revision"
- Notice the new revision name displayed in the Quartus task bar.

## Add SPI Engine

- Double-click the system_bd in the Project Navigator to open Platform Designer

### Add spi_engine_pll

### Add spi_engine_execution

### Add spi_engine_interconnect

### Add upscale_converter

### Add axi_spi_engine

### Add spi_dmac

### Add trigger_gen

### Add spi_engine_offload


<br>

**[Return - Adding SPI for the EVAL-AD400x-FMCZ interface](https://github.com/ArrowElectronics/data-storm-daq/wiki/Datastorm-DAQ-add-ad40xx-spi)**

**[Next - ]**

