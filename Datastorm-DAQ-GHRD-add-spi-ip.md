## Add SPI Engine

- Double-click the system_bd in the Project Navigator to open Platform Designer

### Add spi_engine_pll
- Find the **PLL Intel FPGA** IP in the IP Catalog,
- Double click it to add it to the System Contents. 
- In the wizard, make the following settings:
   - In the **General** tab, set the **Reference Clock Frequency** to 100.0 MHz,
   - Un-check the **Enable locked output port**,
   - Change the **outclk0** **Desired Frequency** to 148.5 MHz,
   - Click **Finish**.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/hdmi_pll.png" width="500" /> 

### Add spi_engine_execution

### Add spi_engine_interconnect

### Add upscale_converter

### Add axi_spi_engine

### Add spi_dmac

### Add trigger_gen

### Add spi_engine_offload

<br>

**[Return to Modify GHRD](https://github.com/ArrowElectronics/data-storm-daq/wiki/Modify-the-GHRD)**

**[Next - Modify Top Level HDL](https://github.com/ArrowElectronics/data-storm-daq/wiki/Datastorm-DAQ-GHRD-modify-top)**