# Trenz TEI0022 Connector Pin Assignments

This board has a single LPC FMC Connector.

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/images/fmc_lpc_l.png" width="300">

<br><br>
## FMC Pinout

| FMC Pin | FPGA Ball |Signal Name | | FMC Pin | FPGA Ball | Signal Name |
| --- | --- | --- | --- | --- | --- | --- |
| C1 | | GND | | D1 | | FMC_PG_C2M |
| C2 | | DP0_C2M_P | | D2 | | GND |
| C3 | | DP0_C2M_N | | D3 | | GND |
| C4 | | GND | | D4 | | GBTCLK0_M2C_P |
| C5 | | GND | | D5 | | GBTCLK0_M2C_N |
| C6 | | DP0_M2C_P | | D6 | | GND |
| C7 | | DP0_M2C_N | | D7 | | GND |
| C8 | | GND | | D8 | AE23 | LA01_P_CC |
| C9 | | GND | | D9 | AF23 | LA01_N_CC |
| C10 | AK20 | LA06_P | | D10 | | GND |
| C11 | AK21 | LA06_N | | D11 | AG22 | LA05_P |
| C12 | | GND | | D12 | AH22 | LA05_N |
| C13 | | GND | | D13 | | GND |
| C14 | AJ23 | LA10_P | | D14 | AK23 | LA09_P |
| C15 | AK25 | LA10_N | | D15 | AK24 | LA09_N |
| C16 | | GND | | D16 | | GND |
| C17 | | GND | | D17 | AB24 | LA13_P |
| C18 | AD21 | LA14_P | | D18 | AC25 | LA13_N |
| C19 | AE21 | LA14_N | | D19 | | GND |
| C20 | | GND | | D20 | AB27 | LA17_P_CC |
| C21 | | GND | | D21 | AC27 | LA17_N_CC |
| C22 | AD27 | LA18_P_CC | | D22 | | GND |
| C23 | AD28 | LA18_N_CC | | D23 | AH26 | LA23_P |
| C24 | | GND | | D24 | AH27 | LA23_N |
| C25 | | GND | | D25	 | | GND |
| C26 | AJ28 | LA27_P | | D26 | AK29 | LA26_P |
| C27 | AJ29 | LA27_N | | D27 | AK30 | LA26_N |
| C28 | | GND | | D28 | | GND |
| C29 | | GND | | D29 | | FMC_TCK |
| C30 | | SCL | | D30 | | FMC_TDI |
| C31 | | SDA | | D31 | | FMC_TDO |
| C32 | | GND | | D32 | | 3.3V_AUX |
| C33 | | GND | | D33 | | FMC_TMS |
| C34 | | GA0 | | D34 | | FMC_TRST_L |
| C35 | | 12.0V_FMC | | D35 | | GND |
| C36 | | GND | | D36 | | 3.3V_FMC |
| C37 | | 12.0V_FMC | | D37 | | GND |
| C38 | | GND | | D38 | | 3.3V_FMC |
| C39 | | 3.3V_FMC | | D39 | | GND |
| C40 | | GND | | D40 | | 3.3V_FMC |


| FMC Pin | FPGA Ball |Signal Name | | FMC Pin | FPGA Ball | Signal Name |
| --- | --- | --- | --- | --- | --- | --- |
| G1 | | GND | | H1 | | FMC_VREF_A_M2C |
| G2 | | CLK1_M2C_P | | H2 | | FMC_PRSNT_M2C_L |
| G3 | | CLK1_M2C_N | | H3 | | GND |
| G4 | | GND | | H4 | AF22 | CLK0_M2C_P |
| G5 | | GND | | H5 | AG23 | CLK0_M2C_N |
| G6 | AD2 | LA00_CC_P | | H6 | | GND |
| G7 | AE24 | LA00_CC_N | | H7 | AF20 | LA02_P |
| G8 | | GND | | H8 | AF21 | LA02_N |
| G9 | AG20 | LA03_P | | H9 | | GND |
| G10 | AH20 | LA03_N | | H10 | AH21 | LA04_P |
| G11 | | GND | | H11 | AJ21 | LA04_N |
| G12 | AJ22 | LA08_P | | H12 | | GND |
| G13 | AJ23 | LA08_N | | H13 | AG25 | LA07_P |
| G14 | | GND | | H14 | AH25 | LA07_N |
| G15 | AA20 | LA12_P | | H15 | | GND |
| G16 | AB20 | LA12_N | | H16 | AE25 | LA11_P |
| G17 | | GND | | H17 | AF25 | LA11_N |
| G18 | AC22 | LA16_P | | H18 | | GND |
| G19 | AD22 | LA16_N | | H19 | AC24 | LA15_P |
| G20 | | GND | | H20 | AD24 | LA15_N |
| G21 | AF26 | LA20_P | | H21 | | GND |
| G22 | AF27 | LA20_N | | H22 | AJ26 | LA19_P |
| G23 | | GND | | H23 | AK26 | LA19_N |
| G24 | AJ27 | LA22_P | | H24 | | GND |
| G25 | AK28 | LA22_N | | H25 | AG27 | LA21_P |
| G26 | | GND | | H26 | AG28 | LA21_N |
| G27 | AC26 | LA25_P | | H27 | | GND |
| G28 | AD26 | LA25_N | | H28 | AG30 | LA24_P |
| G29 | | GND | | H29 | AH30 | LA24_N |
| G30 | AE28 | LA29_P | | H30 | | GND |
| G31 | AF28 | LA29_N | | H31 | AE30 | LA28_P |
| G32 | | GND | | H32 | AF30 | LA28_N |
| G33 | AD29 | LA31_P | | H33 | | GND |
| G34 | AE29 | LA31_N | | H34 | AB29 | LA30_P |
| G35 | | GND | | H35 | AB30 | LA30_N |
| G36 | AC29 | LA33_P | | H36 | | GND |
| G37 | AC30 | LA33_N | | H37 | Y30 | LA32_P |
| G38 | | GND | | H38 | AA30 | LA32_N |
| G39 | | FMC_VADJ | | H39 | | GND |
| G40 | | GND | | H40 | | FMC_VADJ |

<br><br>
## PMOD Pinout

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/images/pmod_connectors.png" width="500" hspace="40" />

| Pmod P1 Pin | Signal Schematic Name | FPGA Pin |
| --- | --- | --- |
| 1 | P0_IO1 | Pin AD9 | 
| 2 | P0_IO2 | Pin AD11 | 
| 3 | P0_IO3 | Pin AD12 | 
| 4 | P0_IO4 | Pin AC12 | 
| 5 | GND | |
| 6 | 3.3V | |
| 7 | P0_IO5 | Pin AC9 | 
| 8 | P0_IO6 | Pin AD10 | 
| 9 | P0_IO7 | Pin AA12 | 
| 10 | P0_IO8 | Pin AB12 | 
| 11 | GND | |
| 12 | 3.3V | |

| Pmod P2 Pin | Signal Schematic Name | FPGA Pin |
| --- | --- | --- |
| 1 | P1_IO1 | Pin AG2 | 
| 2 | P1_IO2 | Pin AF4 | 
| 3 | P1_IO3 | Pin AF8 | 
| 4 | P1_IO4 | Pin AD7 | 
| 5 | GND | |
| 6 | 3.3V | |
| 7 | P1_IO5 | Pin AG1 | 
| 8 | P1_IO6 | Pin AF5 | 
| 9 | P1_IO7 | Pin AE7 | 
| 10 | P1_IO8 | Pin AE9 | 
| 11 | GND | |
| 12 | 3.3V | |

| Pmod P3 Pin | Signal Schematic Name | FPGA Pin |
| --- | --- | --- |
| 1 | P2_IO1 | Pin AH5 | 
| 2 | P2_IO2 | Pin AH3 | 
| 3 | P2_IO3 | Pin AJ2 | 
| 4 | P2_IO4 | Pin AG3 | 
| 5 | GND | |
| 6 | 3.3V | |
| 7 | P2_IO5 | Pin AG5 | 
| 8 | P2_IO6 | Pin AH4 | 
| 9 | P2_IO7 | Pin AH2 | 
| 10 | P2_IO8 | Pin AJ1 | 
| 11 | GND | |
| 12 | 3.3V | |

| Pmod P4 Pin | Signal Schematic Name | FPGA Pin |
| --- | --- | --- |
| 1 | P3_IO1 | Pin AE12 | 
| 2 | P3_IO2 | Pin AF9 | 
| 3 | P3_IO3 | Pin AG8 | 
| 4 | P3_IO4 | Pin AG6 | 
| 5 | GND | |
| 6 | 3.3V | |
| 7 | P3_IO5 | Pin AE11 | 
| 8 | P3_IO6 | Pin AF10 | 
| 9 | P3_IO7 | Pin AG7 | 
| 10 | P3_IO8 | Pin AF |
| 11 | GND | |
| 12 | 3.3V | |

<br><br>
#### [Return to Developer Resources Page](https://github.com/ArrowElectronics/data-storm-daq/wiki/Developr-Resources)
