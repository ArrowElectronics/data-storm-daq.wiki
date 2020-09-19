## Add SPI Engine

- Double-click the system_bd in the Project Navigator to open Platform Designer

### Add spi_engine_pll
- Find the **PLL Intel FPGA** IP in the IP Catalog,
- Double click it to add it to the System Contents. 
- In the wizard, make the following settings:
   - In the **General** tab, set the **Reference Clock Frequency** to 100.0 MHz,
   - Check the **Enable locked output port**,
   - Change the **outclk0** **Desired Frequency** to 166.667 MHz,
   - Click **Finish**.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/spi_engine_pll.png" width="500" /> 

- Rename it **spi_engine_pll**.
- Connect its **refclk** port to the **h2f_user1_clock** spine.
- Connect its **reset** port to the **clk_reset** spine.
- **outclk0 will be connected later**.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/spi_engine_pll_connections.png" width="800" /> 


### Add spi_engine_execution
- Find the **spi_engine_execution_v1_0** IP in the IP Catalog,
- Double click it to add it to the System Contents. 
- In the wizard, make the following settings:
   - **NUM_OF_CS:** = 1,
   - **DEFAILT_SPI_CFG:** = 0,
   - **DEFAULT_CLK_DIV:** = 0,
   - **DATA_WIDTH:** = 20,
   - ** NUM_OF_SDI:** = 1,
   - **SDO_DWFAULT:** = 0x1,
   - **SDI_DELAY:** = 0x2.
- Click **Finish**.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/spi_engine_execution.png" width="500" /> 

- Rename it **spi_engine_execution_0**.
- Connect its **clk** port to the **spi_engine_pll/outclk0** port.
- Double-click the __Export__ column of the ___spi___ port and name it ___spi_engine_execution_0_spi_out___.
- More connections will be made later.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/spi_engine_execution_connections.png" width="800" /> 


### Add spi_engine_interconnect
- Find the **spi_engine_interconnect_v1_0** IP in the IP Catalog,
- Double click it to add it to the System Contents. 
- In the wizard, make the following settings:
   - **DATA_WIDTH:** = 20,
   - **NUM_OF_SDI:** = 1,
- Click **Finish**.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/spi_engine_interconnect.png" width="500" /> 

- Rename it **spi_engine_interconnect_0**.
- Connect its **clk** port to the **spi_engine_pll/outclk0** port.
- connect its **m_ctrl** port to the **spi_engine_execution_0/ctrl** port.
- More connections will be made later.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/spi_engine_interconnect_connections.png" width="800" /> 


### Add spi_engine_offload
- Find the **spi_engine_offload_v1_0** IP in the IP Catalog,
- Double click it to add it to the System Contents. 
- In the wizard, make the following settings:
   - **ASYNC_SPI_CLK:** = 1,
   - **ASYNC_TRIG:** = 0,
   - **CMD_MEM_ADDRESS_WIDTH:** = 4,
   - **SDO_MEM_ADDRESS_WIDTH:** = 4,
   - **DATA_WIDTH:** = 20,
   - **NUM_OF_SDI:** = 1.
- Click **Finish**.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/spi_engine_offload.png" width="500" /> 

- Connect its **ctrl_clk** and **spi_clk** ports to the **spi_engine_pll/outclk0** port.
- connect its **spi_engine_ctrl** port to the **spi_engine_interconnect_0/s0_ctrl** port.
- More connections will be made later.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/spi_engine_offload_connections.png" width="800" /> 


### Add axi_spi_engine

### Add spi_dmac

### Add upscale_converter

### Add trigger_gen

<br>

**[Return to Modify GHRD](https://github.com/ArrowElectronics/data-storm-daq/wiki/Modify-the-GHRD)**

**[Next - Modify Top Level HDL](https://github.com/ArrowElectronics/data-storm-daq/wiki/Datastorm-DAQ-GHRD-modify-top)**