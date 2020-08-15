## Add Video IP

This design uses the Analog Devices&reg; AXI_HDMI_TX IP core to implement the HDMI interface to the display monitor.\
Detailed information about the HDMI IP core can be found [here](https://github.com/ArrowElectronics/data-storm-daq/wiki/Datastorm-DAQ-GHRD-hdmi).

The HDMI interface requires multiple IP cores from the IP Catalog.

###  Add DMA Clock IP
- Find the **Clock Source** IP in the IP Catalog,
- Double-click it to add it to the System Contents widow, 
- Keep the default settings,
- Click **Finish**, 
- Rename it **sys_dma_clk**,
- Connect its **clk_in** port to the **h2f_user0_clock** spine,
- Connect its **clk_in_reset** port to the **sys_clk/clk_reset** port,
- Connect its **clk** port to the **sys_hps/f2h_sdram2_clock** and **sys_hps/f2h_sdram1_clock** ports.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/sys_dma_clk.png" width="700" /> 

###  Add HDMI PLL IP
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

###  Add HDMI Clock IP
- Find the **Clock Source** in IP Catalog,
- Double click it to add it to the ***System Contents**. 
- In the wizard, change the **Clock frequency** to 74250000 Hz,
- Click **Finish**.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/hdmi_clock_out.png" width="600" /> 

- Rename it **hdmi_clock_out**,
- Connect its **clk_in** to the **hdmi_pll/outclk0** port,
- Double-click in the **export** column of the **clk** port row and name it **hdmi**.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/hdmi_clock_out_connections.png" width="700" /> 

###  Add HDMI Frame Buffer IP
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

###  Add HDMI out data IP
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

<br>
<br>

**[ Next - Making Connections in Plaform Builder](https://github.com/ArrowElectronics/data-storm-daq/wiki/Datastorm-DAQ-GHRD-finish-qsys)**
