![](figs/3d_image.png)
This is a KiCad project for an experimental implementation of a digital audio device that features XMOS xCORE embeded processor.
The board is intended to behave as a USB audio class output device (USB DAC), or an audio media player (Micro SD card player).      
The main objective of this project is to integrate all the major processes into software running on an XMOS processor.
Integrated processes are;
* USB audio class
* Audio sample interpolation
* SPI DAC interface
* User interface with OLED and buttons
* Micro SD disk I/O
* FAT file system
* AVI player
* Flac decoder

As I mentioned in the second item above, one interesting challenge is to implement an audio sample interpolation process by software. 
In year 2018, an innovative interpolation technique for audio DAC applications, so-called SSDAC (Super Sampling DAC), was introduced in "トランジスタ技術" magazine, a popular monthly magazine for electronics engineers and hobbyists in Japan. SSDAC doesn't use conventioal FIR filter-based interpolation technique but uses cubic spline function to interpolate audio samples. Though the original SSDAC was implemented using FPGA based hardware logic, I thought it was one of the most suitable application for XMOS architecture. So I start this project.
For detailed information on the original SSDAC, refer [article](https://www.cqpub.co.jp/toragi/2008-2020/tabid/879/Default.html) published in "トランジスタ技術" magazine, issue of October 2018.
