### Open the Platform Designer project

- Open a shell (Ctrl+Alt+T)

- Open [Quartus&reg; 20.1](https://www.youtube.com/watch?v=Ah6XQUHTumo)

        $ ~/intelFPGA_lite/20.1/quartus/bin/quartus &

- Open the Project

        File --> Open Project

        Navigate to /home/soceds/datastorm_daq/hdl/projects/arrow_ghrd/tei0022/partial_source/system_top.qpf

- Open the project in Platform Designer

        Tools --> Platform Designer

        Select system_bd.qsys and press Open

### Add spi_engine_pll
- Find the **PLL Intel FPGA** IP in the IP Catalog,
- Double click it to add it to the System Contents. 
- In the wizard, confirm or update the following settings:
   - In the **General** tab, set the **Reference Clock Frequency** to 100.0 MHz,
   - Check the **Enable locked output port**,
   - Change the **outclk0** **Desired Frequency** to 166.667 MHz,
   - Click **Finish**.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/spi_engine_pll.png" width="500" /> 

- Rename it **spi_engine_pll**.
- Connect the **spi_engine_pll.refclk** port to the **sys_hps.h2f_user1_clock** spine.
- Connect the **spi_engine_pll.reset** port to the **sys_clk.clk_reset** spine.
- **spi_engine_pll.outclk0** will be connected later.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/spi_engine_pll_connections.png" width="800" /> 


### Add spi_engine_execution
- Find the **spi_engine_execution_v1_0** IP in the IP Catalog,
- Double click it to add it to the System Contents. 
- In the wizard, make the following settings:
   - **NUM_OF_CS:** = 1,
   - **DEFAILT_SPI_CFG:** = 0,
   - **DEFAULT_CLK_DIV:** = 0,
   - **DATA_WIDTH:** = 20,
   - **NUM_OF_SDI:** = 1,
   - **SDO_DWFAULT:** = 0x1,
   - **SDI_DELAY:** = 0x2.
- Click **Finish**.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/spi_engine_execution.png" width="500" /> 

- Rename it **spi_engine_execution_0**.
- Connect the **spi_engine_execution_0.clk** port to the **spi_engine_pll.outclk0** port.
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
- Connect the **spi_engine_interconnect_0.clk** port to the **spi_engine_pll.outclk0** port.
- connect the **spi_engine_interconnect_0.m_ctrl** port to the **spi_engine_execution_0.ctrl** port. (In addition to clicking on the node of the spi_engine_interconnect_0.m_ctrl port you must return to the spi_engine_execution_0 component to click on the node of the ctrl port as well.)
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

- Rename it __spi_engine_offload_0__.
- Connect the **spi_engine_offload_0.ctrl_clk** and **spi_clk** ports to the **spi_engine_pll.outclk0** port.
- connect the **spi_engine_offload_0.spi_engine_ctrl** port to the **spi_engine_interconnect_0.s0_ctrl** port.
- More connections will be made later.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/spi_engine_offload_connections.png" width="800" /> 


### Add axi_spi_engine
- Find the **axi_spi_engine_v1_0** IP in the IP Catalog,
- Double click it to add it to the System Contents. 
- In the wizard, make the following settings:
   - **CMD_FIFO_ADDRESS_WIDTH:** = 4,
   - **SYNC_FIFO_ADDRESS_WIDTH:** = 4,
   - **SDO_FIFO_ADDRESS_WIDTH:** = 5,
   - **SDI_FIFO_ADDRESS_WIDTH:** = 5,
   - **MM_IF_TYPE:** = 0,
   - **ASYNC_SPI_CLK:** = 1,
   - **NUM_OFFLOAD:** = 1,
   - **OFFLOAD0_CMD_MEM_ADDRESS_WIDTH:** = 4,
   - **OFFLOAD0_SDO_MEM_ADDRESS_WIDTH:** = 4,
   - **ID:** = 0,
   - **DATA_WIDTH:** = 20,
   - **NUM_OF_SDI:** = 1.
- Click **Finish**.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/axi_spi_engine.png" width="500" /> 

- Rename it __axi_spi_engine_0__.
- Connect the **axi_spi_engine_0.s_axi_aclk**  port to the **sys_hps.h2f_user1_clock** spine.
- Connect the **axi_spi_engine_0.s_axi_aresetn** port to the **sys_clk.clk_reset** spine.
- connect the **axi_spi_engine_0.spi_engine_ctrl** port to the **spi_engine_interconnect_0.s1_ctrl** port.
- connect the **axi_spi_engine_0.spi_engine_offload_ctrl0** port to the **spi_engine_offload_0.spi_engine_offload_ctrl** port.
- connect the **axi_spi_engine_0.s_axi** port to the **sys_hps.h2f_lw_axi_master** port.
- Connect the **axi_spi_engine_0.spi_clk** port to the **spi_engine_pll.outclk0** port.
- Connect the __axi_spi_engine_0.irq__ port to both the __sys_hps.f2h_irq0__ and __sys_hps.f2h_irq1__ ports.
- More connections will be made later.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/axi_spi_engine_connections.png" width="800" /> 


### Add spi_dmac
- Find the __axi_dmac__ in the ___Analog Devices___ Library of the IP Catalog,
- Double click it to add it to the **System Contents**,
- In the wizard, make the following settings and click **Finish**:
   - Change the __Source__ Type to ___Streaming AXI___, **32-bit**,
   - Change the __Destination__ Type to ___Memory-Mapped AXI___, **64-bit**, and Check the **Insert Register Slice** box,
   - Un-check all __Features__ boxes , 
   - Click __Finish__.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/spi_dmac.png" width="500" /> 

- Rename it __spi_dmac_0__.
- Connect the __spi_dmac_0.s_axi_clock__ and __spi_dmac_0.m_dest_axi_clock__ ports to the __sys_hps.h2f_user1_clock__ port. 
- Connect the __spi_dmac_0.s_axi_reset__, and __spi_dmac_0.m_dest_axi_reset__  ports to the __sys_clk.clk_reset__ spine. 
- Connect the __spi_dmac_0.s_axi__ bus to the __sys_hps.h2f_lw_axi_master__ port. 
- Connect the __spi_dmac_0.if_s_axis_aclk__ ports to the __spi_engine_pll.outclk0__ port.
- Connect the __spi_dmac_0.interrupt_sender__ port to both the __sys_hps.f2h_irq0__ and __sys_hps.f2h_irq1__ ports.
- Connect the __spi_dmac_0.m_dest_axi__ port to the __sys_hps.f2h_sdram1_data__ port,
- More connections will be made later.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/spi_dmac_connections.png" width="800" /> 


### Add upscale_converter
- Find the __util_axis_upscale_v1_0__ in the ___Analog Devices___ Library of the IP Catalog,
- Double click it to add it to the **System Contents**,
- In the wizard, make the following settings:
   - **NUM_OF_CHANNELS:** = 1,
   - **DATA_WIDTH:** = 24,
   - **UDATA_WIDTH:** = 32.
   - Click __Finish__.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/upscale_converter.png" width="500" /> 

- Rename it __upscale_converter_0__.
- Connect the __upscale_converter_0.s_axis__ bus to the __spi_engine_offload_0.offload_sdi__ port. 
- Connect the __upscale_converter_0.clk__ port to the __spi_engine_pll.outclk0__ port.
- Connect the __upscale_converter_0.m_axis__ port to the __spi_dmac_0.s_axis__ port. 
- Double-click in the **export** column of the **dfmt_enable** port and name it **upscale_converter_0_dfmt_enable**,
- Double-click in the **export** column of the **dfmt_type** port and name it **upscale_converter_0_dfmt_type**,
- Double-click in the **export** column of the **dfmt_se** port and name it **upscale_converter_0_dfmt_se**,
- More connections will be made later.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/upscale_converter_connections.png" width="800" /> 


### Add trigger_gen
- Find the __util_pulse_gen_v1_0__ in the ___Analog Devices___ Library of the IP Catalog,
- Double click it to add it to the **System Contents**,
- In the wizard, make the following settings:
   - **PULSE_PERIOD:** = 93,
   - **PULSE_WIDTH:** = 1,
   - Click __Finish__.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/trigger_gen.png" width="500" /> 

- Rename it __trigger_gen_0__.
- Connect the __trigger_gen_0.clk__ port to the __spi_engine_pll.outclk0__ port.
- Connect the __trigger_gen_0.pulse__ port to the __spi_engine_offload_0.trigger__ port. 
- Double-click in the **export** column of the **pulse_width** port and name it **trigger_gen_0_pulse_width**,
- Double-click in the **export** column of the **pulse_period** port and name it **trigger_gen_0_pulse_period**,
- Double-click in the **export** column of the **load_config** port and name it **trigger_gen_0_load_config**,
- More connections will be made later.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/trigger_gen_connections.png" width="800" /> 

### Complete Connections and set Base Addresses
- Connect **axi_spi_engine_0.spi_resetn** port to **spi_engine_offload_0.spi_resetn**, **spi_engine_interconnect_0.resetn**, **spi_engine_execution_0.resetn**, **upscale_converter_0.resetn**, and **trigger_gen_0.rstn** ports,

- Set the **axi_spi_engine_0** Base Address to 0x0004_0000 and lock it,
- Set the **axi_spi_engine_0** IRQ number to 6,
- Set the **spi_dmac_0** Base Address to 0x0005_0000 and lock it,
- Set the **spi_dmac_0** IRQ number to 5,

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/spi_engine_connectiuons.png" width="800" /> 

## Conclude settings in Platform Designer

If there are no messages in red color, do:
- Click the **Generate HDL** button in the bottom right of the window, 
- Click **Generate** in the **Generation window** that pops up,
- Click **Close** in the **Save System** window,
- Click **Close** when the **Generate** window finishes.
- Optionally, close the **Platform Designer** by clicking **Finish**.

<br>


**[Next - Modify Top Level HDL](https://github.com/ArrowElectronics/data-storm-daq/wiki/Datastorm-DAQ-GHRD-modify-top)**

**[Return to Modify GHRD](https://github.com/ArrowElectronics/data-storm-daq/wiki/Modify-the-GHRD)**
