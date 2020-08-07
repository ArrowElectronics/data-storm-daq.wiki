To put the finishing touches to the Platform Builder design, we will add a Device ID IP and make all the connections between IP blocks.

## Add the System ID Peripheral IP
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

## Conclude settings in Platform Designer
From the **Platform Designer** menu bar, select **System -> Assign Base Addresses**.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/complete_system_bd.png" width="800" /> 

If there are no messages in red color, do:
- Click the **Generate HDL** button in the bottom right of the window, 
- Click **Generate** in the **Generation window** that pops up,
- Click **Close** in the **Save System** window,
- Click **Close** when the **Generate** window finishes.

<br>
<br>

**[ Next - Creating Top-Level Design](https://github.com/ArrowElectronics/data-storm-daq/wiki/Datastorm-DAQ-GHRD-create-top-level)**
