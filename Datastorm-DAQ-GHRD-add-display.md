## Add Video IP

This design uses the Analog Devices&reg; AXI_HDMI_TX IP core to implement the HDMI interface to the display monitor.\
Detailed information about the HDMI IP core can be found [here](https://github.com/ArrowElectronics/data-storm-daq/wiki/Datastorm-DAQ-GHRD-hdmi).

The HDMI interface requires multiple IP cores from the IP Catalog.


###  Add HDMI PLL IP
- Find the **PLL Intel FPGA** IP in the IP Catalog,
- Double click it to add it to the System Contents. 
- In the wizard, make the following settings:
   - In the **General** tab, set the **Reference Clock Frequency** to 100.0 MHz,
   - Un-check the **Enable locked output port**,
   - Change the **outclk0** **Desired Frequency** to 148.5 MHz,
   - Click **Finish**.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/hdmi_pll.png" width="500" /> 

- Rename it **hdmi_pll**,
- Connect its **refclk** port to the **h2f_user1_clock** spine,
- Connect its **reset** port to the **clk_reset** spine,

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/hdmi_pll_connections.png" width="800" /> 


###  Add HDMI DMA IP
- Find the __axi_dma__ in the ___Analog Devices___ Library of the IP Catalog,
- Double click it to add it to the **System Contents**,
- In the wizard, make the following settings and click **Finish**:
   - Change the __Source__ Type to ___Memory-Mapped AXI___
   - Change the __Destination__ Type to ___Streaming AXI___
   - Check the __Features__ boxes for __Cyclic Transfer Support__ and __2D Transfer Support__, 
   - Check the __AXI Stream interface common configuration__ box for ___AXI Stream interface has TLAST___
   - Click __Finish__.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/axi_dmac.png" width="500" /> 

- Connect its __s_axi_clock__, __m_src_axi_clock__, and __if_m_axis_aclk__ ports to the __sys_hps/h2f_user1_clock__ port. 
- Connect its __s_axi_reset__, and __m_src_axi_reset__  ports to the __sys_clk/clk_reset__ spine. 
- Connect its __s_axi__ bus to the __sys_hps/h2f_lw_axi_master__ port. 
- Connect its __interrupt_sender__ port to the __sys_hps/f2h_irq0__ port.
- Connect is __m_src_axi__ bus to the __sys_hps/f2h_sdram0_data__ bus.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/hdmi_dmac_connections.png" width="800" /> 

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
