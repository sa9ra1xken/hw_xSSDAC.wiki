I have built a audio DA converter board featured XMOS xCORE embeded I have built a audio DA converter board featured XMOS xCORE embeded processor device.
The board functions as USB audio class output device or Micro SD music player.

![](https://github.com/sa9ra1xken/hw_xSSDAC/blob/master/document/block_diagram.png)

# Hardware Configuration
![](https://github.com/sa9ra1xken/hw_xSSDAC/blob/master/Doc/block_diagram.png)
## Processor
XU216-256-TQ128 device from XMOS [xCORE-200](https://www.xmos.com/xcore-200). The device cocsists of two Tiles, each of them are capable to run maximum of eight logical cores in paralel. Device also built-in 256K byte SRAM and USB PHY.
## DA converter
The design does not use a so-called audio DA converter device, but uses an industrial 16-bit multibit DAC with SPI interface instead.
I started this project since I had conceived an idea where interpolation proces of SSDAC could be reasonably implemented by a software on XMOS processor. 
### About SSDAC
SSDAC does not use FIR filter based oversampling technique, but performs interpolation with infinite cubic spline curve.
Original SSDAC was implemented on FPGA based hardware logic, refer an [article](https://www.cqpub.co.jp/toragi/2008-2020/tabid/879/Default.html) published on Transistor Gijyutsu, issue of October 2018. 
## OLED module
‎SH1106 driver chip based 128 x 64 dot, 1.3 inch monochrome OLED module. 
![](https://github.com/sa9ra1xken/hw_xSSDAC/blob/master/document/OLED_photo.jpg)
![](https://github.com/sa9ra1xken/hw_xSSDAC/blob/master/document/OLED_DWG.jpg)
![](https://github.com/sa9ra1xken/hw_xSSDAC/blob/master/document/OLED_SCH.jpg)

 