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