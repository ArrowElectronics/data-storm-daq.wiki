## Install Required Hardware (AD40xx)

# Table of Contents

1. [Configuration for local IIO Oscilloscope access](#configuration-for-local-iio-oscilloscope-access)
2. [Configuration for remote IIO Oscilloscope access via ethernet](#configuration-for-remote-iio-oscilloscope-access-via-ethernet)



## Configuration for local IIO Oscilloscope access

The AD40xx Evaluation Platform in this configuration is comprised of the following components:
* Analog Devices [EVAL-AD400x-FMCZ] data converter board
* Trenz Intel&reg; Cyclone&reg; V SoC [TEI0022 Development Board] 
* Signal Generator with differential output capability
* Two (2) [BNC to SMA] Cables
* Monitor with HDMI input
* HDMI cable
* Keyboard and Mouse with USB connectors
* AC-DC 12V power adapter

### Assemble the Hardware

Follow the steps in the order shown below.

1. Insert the EVAL-AD400x-FMCZ FMC connector in to the FMC mating connector on the Trenz TEI0022 board
2. Attach the monitor to the TEI0022 using an HDMI cable
3. Attach the keyboard and mouse to the TEI0022 using any of the 4 USB ports
3. Connect the Signal Generator to the EVAL-AD400x-FMCZ SMA connectors
4. Connect the DC end of the AC-DC power supply to the TEI0022
5. Plug the AC-DC adapter into an AC outlet

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/data_storm_daq_platform_Int.png" width="1000" hspace="40"/>


## Configuration for remote IIO Oscilloscope access via ethernet

The AD40xx&reg; Evaluation Platform in this configuration is comprised of the following components:
The AD40xx Evaluation Platform in this configuration is comprised of the following components:
* Analog Devices [EVAL-AD400x-FMCZ] data converter board
* Trenz Intel Cyclone V SoC [TEI0022 Development Board] 
* Computer with IIO Oscilloscope installed
* Ethernet Cable
* Signal Generator with differential output capability
* Two (2) [BNC to SMA] Cables
* AC-DC 12V power adapter

### Assemble the Hardware

Follow the steps in the order shown below.
1. Insert the EVAL-AD400x-FMCZ FMC connector in to the FMC mating connector on the Trenz TEI0022 board
2. Attach PC via ethernet cable
3. Connect the Signal Generator to the EVAL-AD400x-FMCZ SMA connectors
4. Connect the DC end of the AC-DC power supply to the TEI0022
5. Plug the AC-DC adapter into an AC outlet
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/data_storm_daq_platform_Ext.png" width="1000" hspace="40"/>

1. Insert the EVAL-AD400x-FMCZ FMC connector in to the FMC mating connector on the Trenz TEI0022 board
2. Attach PC via ethernet cable
3. Connect the Signal Generator to the EVAL-AD400x-FMCZ SMA connectors
4. Connect the DC end of the AC-DC power supply to the TEI0022
5. Plug the AC-DC adapter into an AC outlet

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/Fansink_1-clip.png" width="200" hspace="40"/>

4. Plug the fan into J3.

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/fansink_j1.png" width="200" hspace="40"/>

<br><br>
<p>&nbsp;&nbsp;&nbsp; &#x25CF;  &nbsp;Plug the <b>ADRV9371&reg; board</b> <img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_1.png" valign="middle">  into the FMC (J300) connector on the Critical Link carrier card.</p>  

<p>&nbsp;&nbsp;&nbsp; &#x25CF;  &nbsp;Make sure the <b><i>POWER</i></b> switch <img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_5.png" valign="middle"> is in the <b><i>OFF</i></b> position.</p>  

<p>&nbsp;&nbsp;&nbsp; &#x25CF; &nbsp;Connect the <b>12VDC power source</b> <img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_2.png" valign="middle"> to <b>P700</b> of the Critical Link Carrier board </p>

<p>&nbsp;&nbsp;&nbsp; &#x25CF; &nbsp;Connect the <b>Ethernet cable</b> <img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_3.png" valign="middle"> between J400 and a PC</p>

<!--
* #### Connect the microUSB cable (#X) between the J600 ___CONSOLE___  and a PC.
-->

<p>&nbsp;&nbsp;&nbsp; &#x25CF;  &nbsp;Connect an RG316 SMA RF Cable between J306 <img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_6.png" valign="middle"> and J201 <img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_7.png" valign="middle"> of the ADRV9371&reg; board.</p>

<p>&nbsp;&nbsp;&nbsp; &#x25CF;  &nbsp;Connect an RG316 SMA RF Cable between J305 <img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_8.png" valign="middle"> and J200 <img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_9.png" valign="middle"> of the ADRV9371&reg; board.</p>

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/RF_Cables.PNG" width="300" />
<br><br>  

<p>&nbsp;&nbsp;&nbsp; &#x25CF;  &nbsp;Ensure that the <b><i>SOM POWER</i></b> <img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_11.png" valign="middle"> slide switch is in the <b><i>5V</i></b> position.</p>

<p>&nbsp;&nbsp;&nbsp; &#x25CF;  &nbsp;Ensure that the <b><i>BOOT MEDIA</i></b> <img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_10.png" valign="middle"> slide switch <b><i>S200</i></b> is in the <b><i>uSD</i></b> position.</p>

<p>&nbsp;&nbsp;&nbsp; &#x25CF;  &nbsp;<a href="https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/Prepare-and-Install-the-SD-Card-(ADRV9371)">Prepare the microSD card</a> containing the software image and plug it into the slot on the bottom side of the SOM board <img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_4.png" valign="middle"></p>

<p>&nbsp;&nbsp;&nbsp; &#x25CF;  &nbsp;Slide the <b><i>POWER</i></b> switch <img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_5.png" valign="middle"> to the <b><i>ON</i></b> position.</p>  
  

<br></br>

<!--  
* #### Plug the ADRV9371 board ![1](https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_1.png)  into the FMC (J300) connector on the Critical Link carrier card.

* #### Connect the 12VDC power source ![2](https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_2.png) to P700 of the Critical Link Carrier board.

* #### Connect the Ethernet cable ![3](https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_3.png) between J400 and a PC.
-->    

<!--
* #### Connect the microUSB cable (#X) between the J600 ___CONSOLE___  and a PC.
-->
<!--  
* #### Connect an RG316 SMA RF Cable between J306 ![6](https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_6.png) and J201 ![7](https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_7.png) of the ADRV9371 board.

* #### Connect an RG316 SMA RF Cable between J305 ![8](https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_8.png) and J200 ![9](https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_9.png) of the ADRV9371 board.

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/RF_Cables.PNG" width="300" />

* #### Ensure that the ***SOM POWER*** ![11](https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_11.png) slide switch is in the ***5V*** position.

* #### Ensure that the ***BOOT MEDIA*** ![10](https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_10.png) slide switch ___S200___ is in the ***uSD*** position.

* #### [Prepare the microSD card](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/Prepare-and-Install-the-SD-Card-(ADRV9371)) containing the software image and plug it into the slot on the bottom side of the SOM board.

* #### Slide the **POWER** switch ![5](https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_5.png) to the **ON** position.  
-->  
  
<br><br>  
__[Next- Install Required Software](https://github.com/ArrowElectronics/data-storm-daq/wiki/Install-Required-Software-(AD40xx))__
<br>  
__[Return to AD40XX Quick Start Guide](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD40xx-Platform-Quick-Start-Guide)__

[EVAL-AD400x-FMCZ]: <https://www.arrow.com/en/products/search?cat=&q=EVAL-AD400x-FMCZ&r=true>
[TEI0022 Development Board]: <https://github.com/ArrowElectronics/data-storm-daq/wiki/Developr-Resources>

[BNC to SMA]: <https://www.arrow.com/en/products/245101-04-m0.50/amphenol-rf>


