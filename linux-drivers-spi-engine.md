# ***Under construction***  
  

## SPI Engine Peripheral Linux Driver  


===== Supported Devices =====

  * [[resources:fpga:peripherals:spi_engine|SPI Engine Peripheral]]

====== Source Code ======

==== Status ====

^ Source ^ Mainlined? ^
| [[linux.github>master?drivers/spi/spi-axi-spi-engine.c|git]] | [[git.linux.org>drivers/spi/spi-axi-spi-engine.c|yes (No offloading support)]] |

==== Files ====

^ Function ^ File ^
| driver | [[linux.github>master?drivers/spi/spi-axi-spi-engine.c|spi-axi-spi-engine.c]] |

====== Device initialization ======

==== Devicetree bindings ====

**Required properties:**
  * **compatible**: Must be "adi,axi-spi-engine-1.00.a""
  * **reg**: Physical base address and size of the register map.
  * **interrupts**: Property with a value describing the interrupt number.
  * **clock-names**: List of input clock names - "s_axi_aclk", "spi_clk"
  * **clocks**: Clock phandles and specifiers (See clock bindings for details on clock-names and clocks).
  * **#address-cells**: Must be <1>
  * **#size-cells**: Must be <0>
 
**Optional subnodes**

Subnodes are use to represent the SPI slave devices connected to the SPI master. They follow the generic SPI bindings as outlined in spi-bus.txt.

=== Example ===

<code>
spi@@44a00000 {
	compatible = "adi,axi-spi-engine-1.00.a";
	reg = <0x44a00000 0x1000>;
	interrupts = <0 56 4>;
	clocks = <&clkc 15 &clkc 15>;
	clock-names = "s_axi_aclk", "spi_clk";
	#address-cells = <1>;
	#size-cells = <0>;
	/* SPI devices */
};
</code>
===== More information =====

  *  [[resources:fpga:peripherals:spi_engine|SPI Engine Framework]]

{{page>resources/tools-software/linux-drivers/need_help#need help&noheader&firstseconly&noeditbtn}}

<br>

<table><tr><td border="0"><i>Information on this site was obtained from</i></td><td>
<a href="https://wiki.analog.com/"><img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/ADI_Wiki.PNG" width="200" align="middle"/></a></td></tr></table>
