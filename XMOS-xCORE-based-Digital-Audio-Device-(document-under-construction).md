![](figs/3d_image.png)
This is a PCB design for an experimental implementation of a digital audio device wihch features XMOS xCORE embeded processor.
The device are intened to behaive as an USB audio class output device (USB DAC), or an audio media player (Micro SD card player).      
Main objective on this project is to integrate all the major processes in software running on a XMOS processor.
Integrated processes are;
* USB audio class
* Audio sample interpolation
* SPI DAC interface
* OLED control
* Micro SD disk I/O
* FAT file system
* AVI player
* Flac decoder

As I mentioned in the second item avobe, one of the interresting charrange is to implement audio sample inerpolarion process by software. 
In year 2018, an inovative interpalation technique for audio DAC apprication, so called SSDAC (Super Sampling DAC), was introduced on "トランジスタ技術" magagin, one of the popular monthly magagin for electronics engineers and hobiests in Japan. SSDAC doesn't use conventioal FIR filter based interpolation process, but uses interpolation with cubic spline function. Though original SSDAC was implimentad using FPGA based hardware logic, I thought it is a kind of suitable application for XMOS archtecture. It was the triggre for me to started this project.
For detail information on the original SSDAC, refer [article](https://www.cqpub.co.jp/toragi/2008-2020/tabid/879/Default.html) published on Transistor Gijyutsu, issue of October 2018.

# Hardware Configuration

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
TI DAC8811, industrial 16-bit multibit DAC with SPI interface.
## OLED module
‎SH1106 driver based 128 x 64 dot, 1.3 inch monochrome OLED module, i2c interface.
The parts are avairable on net shops by serching with above specification but manufacture and model is unclear.
Let me post some detail information here. 
![](figs/OLED_photo.jpg)
![](figs/OLED_DWG.jpg)
![](figs/OLED_SCH.jpg) 