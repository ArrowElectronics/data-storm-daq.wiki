# Introduction

This section describes how to download the design files needed from the github repository and create the GHRD project from the ground up.

Files needed:

| File | Description |
| --- | --- |
|system_top.v | top-level Verilog file |
|tei0022_system_assign.tcl| Pin Assignment |
|system_constr.sdc | Timing Constraints |


# Building the GHRD Project

## Create the project framework

- Open Quartus&reg; 18.1

- Use the **New Project Wizard** to create a new project. 
- Set up the Project’s working directory (no spaces in folder or project names), Project Name to be **system_top**, and click **Next**.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/project_name.png" width="500" />  
  
- On the next screen select **Empty project** and click **Next**. 
- On the next **Add Files** screen, click **Next** without adding files. 
- On the next screen, select a device. Use the filtering boxes or scroll through the list of available **Cyclone&reg; V SE Mainstream** devices to arrive at the **5CSEMA5F31C8** and select it then click **Next**, then **Finish**.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/device_selection.png" width="600" />  

## Create the Processor System using Platform Designer

- Open Platform Designer from Quartus via one of the 2 methods below: 
   - Tools -> Platform Designer menu, or 
   - Click on its icon in the tool bar. 
A blank project is created with a default name of unsaved.qsys. 
- Do a File -> Save As … to give it the name **system_bd**.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/system_bd.png" width="800" /> 

### Add peripheral modules from the IP Catalog

#### Add the HPS IP

Either type **HPS** in the IP Catalog search bar or, expand the **Processors and Peripherals -> Hard Processor Systems** and double-click **Arria V/Cyclone V Hard Processor System** to add it to the system. 

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/add_hps.png" width="800" /> 

This action opens the **HPS** configuration window.

- In the **FPGA Interfaces** tab, 
   - un-check all boxes.  
   - Leave the **AXI Bridges** set to their defaults.
   - In the **FPGA-to-HPS SDRAM Interface** section do:
     - Change **f2h_sdram0** type to be **Avalon-MM Bidirectional** and keep it 64-bit. 
     - Use the ‘+’ to add 2 more interfaces: **f2h_sdram1** and **f2h_sdram2** as type **AXI-3** 64-bit.
- In the Interrupts section, check the box to **Enable FPGA-to-HPS interrupts**.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/fpga_interfaces.png" width="800" /> 

- Select the Peripheral Pins tab and set the peripheral pins as follows:
   - Ethernet Media Access Controller: EMAC1 pin to **HPS I/O Set 0**, EMAC1 mode to **RGMII**.
   - Quad SPI Flash Controller: QSPI pin to **HPS I/O set 0**, QSPI mode to **1SS**.
   - SD/MMC Controller: SDIO pin to **HPS I/O Set 0**, SDIO mode to **4-bit Data**.
   - USB Controller: USB1 pin to **HPS I/O Set 0**, USB1 PHY interface mode to **SDR with PHY clock output mode**.
   - UART Controller: UART0 pin to **HPS I/O set 0**, UART0 mode to **No Flow Control**.
   - I2C Controller: I2C0 pin to **HPS I/O Set 1**, I2C1 pin to **HPS I/O Set 0**.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/peripheral_pins.png" width="700" /> 

- Scroll down to the bottom of the Peripheral Pins window until the **Peripheral Mux Table** is visible. 
   - Scroll the table to the right until the GPIO column is visible and click the following pins:
       - GPIO00, GPIO09, GPIO35, GPIO40-44, GPIO48, GPIO53-59, GPIO61, GPIO65.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/peripheral_mx_table.png" width="800" /> 

- Select the **HPS Clocks** tab and keep all settings in the Input Clocks sub-tab at defaults.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/input_clocks.png" width="500" /> 

- Select the **Output Clocks** sub-tab and change the following selections from their defaults: 
   - In the **Main PLL Output Clocks** section, change the **Configuration/HPS-to-FPGA user 0 clock frequency** to 80.0 MHz, 
   - In the **HPS-to-FPGA User Clocks** section, 
      - check the boxes for **Enable HPS-to-FPGA user 0 clock**, **Enable HPS-to-FPGA user 1 clock**, and **Enable HPS-to-FPGA user 2 clock**,
      - change the **user 2 clock frequency** to 133.333 MHz.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/output_clocks.png" width="500" /> 

- Select the **SDRAM** tab. 
   - In the **PHY Settings** sub-tab, set the **Memory clock frequency** to 333.3 MHz, the **PLL reference clock frequency** to 25MHz.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/sdram_phy_settings.png" width="500" /> 

- Select the Memory Parameters sub-tab. 
   - Set the **Memory device speed grade** to 800.0 MHz, 
   - Set **Total interface width** to 32 which will automatically update the Number of DQS groups to 4. 
   - Set **Row address width** to 16, 
   - Set **Column address width** to 10, 
   - Set **Memory CAS latency setting** to 5, 
   - Set **ODT Rtt nominal value** to RZQ/6, 
   - Set **Memory write CAS latency setting** to 5.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/sdram_memory_parameters.png" width="500" /> 

- Select the **Memory Timing** sub-tab and set the values as show in the figure below:

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/sdram_memory_timing.png" width="500" /> 

- Select the **Board Settings** sub-tab. 
   - In the **Board Skews** section change the setting to match the figure below:

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/sdram_board_settings.png" width="500" /> 

- Click **Finish**.

In the **System Contents** tab do the following:
- Rename the **clk_0** module to **sys_clk** by right click the name -> Rename,
- Rename the **hps_0** module to **sys_hps**, 
- Double-click in the **memory** row **Export** column and call it **sys_hps_memory**,
- Double-click in the **hps_io** row **Export** column and call it **sys_hps_hps_io**,
- Double-click in the **h2f_reset** row **Export** column and call it **sys_hps_h2f_reset**,
- Double-click in the **sys_clk/clk_in** Export column and rename it **sys_clk**,
- Double-click in the **sys_clk/clk_in_reset** Export column and rename it **sys_rst**,
- Connect the **h2f_user0_clock** to the **h2f_axi_clock**, **f2h_axi_clock**, and **2f_lw_axi_clock**.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/sys_hps.png" width="700" /> 

#### Add the HDMI IP
The HDMI interface requires multiple IP cores from the IP Catalog.

#### - Add DMA Clock IP
- Find the **Clock Source** IP in the IP Catalog,
- Double-click it to add it to the System Contents widow, 
- Keep the default settings,
- Click **Finish**, 
- Rename it **sys_dma_clk**,
- Connect its **clk_in** port to the **h2f_user0_clock** spine,
- Connect its **clk_in_reset** port to the **sys_clk/clk_reset** port,
- Connect its **clk** port to the **sys_hps/f2h_sdram2_clock** and **sys_hps/f2h_sdram1_clock** ports.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/sys_dma_clk.png" width="700" /> 

#### - Add HDMI PLL IP
- Find the **PLL Intel FPGA** IP in the IP Catalog,
- Double click it to add it to the System Contents. 
- In the wizard, make the following settings:
   - In the **General** tab, change the **Reference Clock Frequency** to 80.0 MHz,
   - Un-check the **Enable locked output port**,
   - Change the **outclk0** **Desired Frequency** to 74.25 MHz,
   - Click **Finish**.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/hdmi_pll.png" width="600" /> 

- Rename it **hdmi_pll**,
- Connect its **refclk** port to the **h2f_user0_clock** spine,
- Connect its **reset** port to the **clk_reset** spine,
- Connect its **outclk0** port to the **sys_hps/f2h_sdram0_clock** port.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/hdmi_pll_connections.png" width="700" /> 

#### - Add HDMI Clock IP
- Find the **Clock Source** in IP Catalog,
- Double click it to add it to the ***System Contents**. 
- In the wizard, change the **Clock frequency** to 74250000 Hz,
- Click **Finish**.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/hdmi_clock_out.png" width="600" /> 

- Rename it **hdmi_clock_out**,
- Connect its **clk_in** to the **hdmi_pll/outclk0** port,
- Double-click in the **export** column of the **clk** port row and name it **hdmi**.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/hdmi_clock_out_connections.png" width="700" /> 

#### - Add HDMI Frame Buffer IP
- Find the **Frame Buffer II (4K Ready)** in the IP Catalog,
- Double click it to add it to the **System Contents**,
- In the wizard, make the following settings and click **Finish**:
   - In the **Video data Format** section do:
      - Set **Maximum frame width:** to 1280, 
      - Set **Maximum frame height:** to 720, 
      - Set **Bits per color sample:** to 8, 
      - Set **Number of color planes:** to 4.

   - In the **Memory** section, do:
      - Un-check the box for **Use separate clock for the Avalon master interface**, 
      - Set **Avalon port width** to 128.

   - In the **Frame Configuration** section, do:
      - Check the box for **Module is Frame Reader only**, 
      - Check the box for **Frame dropping, 
      - Check the box for **Frame repeating**.

   - In the **Control** section, check the box for **Run-time reader control**.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/frame_buffer.png" width="600" /> 

- Rename it **hdmi_frame_reader**. 
- Connect its **main_clock** port to the **hdmi_pll/outclk0** port. 
- Connect its **main_reset** port to the **sys_clk/clk_reset** spine. 
- Connect its **control_interrupt** port to the **sys_hps/f2h_irq0* port and assign it number 4 in the **IRQ** column. 
- Connect its **control** port to the **sys_hps/h2f_lw_axi_master** port. 
- Connect its **mem_master_rd** port to the **sys_hps/f2h_sdram0_data** port.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/hdmi_frame_reader_connections.png" width="700" /> 

#### - Add HDMI out data IP
- Find the **Clocked Video Output II (4K Ready)** in the IP Catalog. 
- Double-click it to add it to the **System Contents**. 
- In the wizard, make the following settings and click **Finish**:
   - Set the **Image Data Format** parameters to 1280/720/8/4.
   - Set the **Separate Sync Only – Frame / Field 1** parameters to 40/220/110/5/5/20.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/hdmi_out_data.png" width="600" /> 

- Rename it **hdmi_out_data**.
- Connect its **main_clock** port to the **hdmi_pll/outclk0** port. 
- Connect its **main_reset** to the **sys_clk/clk_reset** spine. 
- Connect its **din** port to the **hdmi_frame_reader/dout** port.
- Double-click in the **Export** column of the **clocked_video** row and name it **hdmi_out_data**.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/hdmi_out_data_connections.png" width="700" /> 

#### Add the System ID Peripheral IP
-Find the **System ID Peripheral** in the IP Catalog. 
- Double-click it to add it to the **System Contents**. 
- In the wizard, make the following settings and change the **32 bit System ID** parameter to 0xacd51302.
- Click **Finish**.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/system_id.png" width="600" /> 

- Rename it **sys_id**. 
- Connect its **clk** port to **h2f_user0_clock** spine. 
- Connect its **reset** port to the **sys_clk/clk_reset** spine. 
- Connect its **control_slave** port to the **sys_hps/h2f_lw_axi_master** port.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/system_id_connections.png" width="700" /> 

### Conclude settings in Platform Designer
From the **Platform Designer** menu bar, select **System -> Assign Base Addresses**.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/complete_system_bd.png" width="800" /> 

If there are no messages in red color, do:
- Click the **Generate HDL** button in the bottom right of the window, 
- Click **Generate** in the **Generation window** that pops up,
- Click **Close** in the **Save System** window,
- Click **Close** when the **Generate** window finishes.

## Top-Level design
Import the top-level files using the Quartus Prime window using __Project -> Add/Remove Files in project …__,
- Navigate to the folder you placed the 3 required files in, and add the **<repository>/system_top.v**,
- Add the **system_bd.qip** located in **<project folder>/system_bd/synthesis/**, 
- Add the timing constraints file **<repository>/system_constr.sdc**
- Click **OK** in the Settings window.

The top level requires a 12-bit DDIO element. 
- Select the IP Catalog <img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/ip_catalog_symbol.png" width="20" /> from the tool bar. 
- Search for DDIO and double-click the **ALTDDIO_OUT**,
- Give it the name **ddr12** and Click **OK**. 
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/save_DDIO.png" width="400" /> 

- In the MegaWizard, set the width to 12 and click **Finish**.
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/altddio.png" width="600" /> 

- Perform the Analysis & Synthesis step to be able to add pin assignments,
- Open a Tcl Console in Quartus Prime by **View -> Utility Windows -> Tcl Console**,
   - At the tcl prompt, source the **<repository>/tei0022_system_assign.tcl**

- Finish compiling the project by pressing the __Start Compilation__ symbol <img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/compile_symbol.png" width="20" />.

### GHRD Block diagram
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/ghrd_bd.png" width="800" /> 


<br>  

**[Next - Build Linux / Devicetree](https://github.com/ArrowElectronics/data-storm-daq/wiki/TEI0022-Build-Linux-&-the-Devicetree)**

**[Return to Build the TEI0022 GHRD](https://github.com/ArrowElectronics/data-storm-daq/wiki/TEI0022-Build-GHRD)**  











