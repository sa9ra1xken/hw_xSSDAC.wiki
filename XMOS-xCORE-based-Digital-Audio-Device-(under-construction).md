![](figs/3d_image.png)
This is a PCB design for an experimental implementation of a digital audio device wihch features XMOS xCORE embeded processor.
The device are intened to behaive as an USB audio class output device (USB DAC), or an audio media player (Micro SD card player).      
Main objective in this project is to integrating all the major processes in software running on a XMOS processor.
Integrated function consist of:
* USB audio class
* Audio sample interpolation
* SPI DAC interface
* OLED control
* Micro SD device I/O
* FAT file system
* AVI player
* Flac decoder
Another challenge is 

RIFF    , Interporation 

nprototyping a on portion hardware design   a I have built a audio DA converter board featured XMOS xCORE embeded I have built a audio DA converter board featured XMOS xCORE embeded processor device.　
The board functions as USB audio class output device or Micro SD music player.
I started this project since I had conceived an idea where interpolation proces of SSDAC could be reasonably implemented by a software on XMOS processor. 
### About SSDAC
SSDAC does not use FIR filter based oversampling technique, but performs interpolation with infinite cubic spline curve.
Original SSDAC was implemented on FPGA based hardware logic, refer an [article](https://www.cqpub.co.jp/toragi/2008-2020/tabid/879/Default.html) published on Transistor Gijyutsu, issue of October 2018. 

# Hardware Configuration
![](figs/block_diagram.png)

```mermaid
graph LR;
host[USB Host];
style host stroke:#FFF
sd[Micro SD Card];
processor["`Processor
            XMOS
            xCORE-200`"];
dac["`D/A converter
      TI DAC8811
      X2`"];
opa["`OpAmp
      OPA2277
      X2`"];
oled["`OLED
    128 x 64 dot`"];
output[Analog];
style output stroke:#FFF
clock["`Audio Master Clock
        Si5351A-B-GT`"];

host --> processor;
sd --> processor;
processor -- SPI --> dac;
processor -- i2c --> oled;
dac --> opa;
opa --> output;
processor -. i2c .-> clock;

```

## Processor
XU216-256-TQ128 device from XMOS [xCORE-200](https://www.xmos.com/xcore-200). The device cocsists of two Tiles, each of them are capable to run maximum of eight logical cores in paralel. Device also built-in 256K byte SRAM and USB PHY.
## DA converter
The design does not use a so-called audio DA converter device, but uses an industrial 16-bit multibit DAC with SPI interface instead.
## OLED module
‎SH1106 driver chip based 128 x 64 dot, 1.3 inch monochrome OLED module. 
![](figs/OLED_photo.jpg)
![](figs/OLED_DWG.jpg)
![](figs/OLED_SCH.jpg) 