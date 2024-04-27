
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

clock --> processor;
clock --> dac;

```

## Processor
XU216-256-TQ128 device from XMOS [xCORE-200](https://www.xmos.com/xcore-200). The device cocsists of two Tiles, each of them are capable to run maximum of eight logical cores in paralel. Device also built-in 256K byte SRAM and USB PHY.
## DA converter
TI DAC8811, industrial 16-bit multibit DAC with SPI interface.
## OLED module
‎SSH1106 controller based 128 x 64 dot, 1.3 inch monochrome OLED module with i2c interface.
This module looks avairable on several net shops by serching with above specification but manufacture and model is unclear.
Let me post some detail information here [OLED info](https://github.com/sa9ra1xken/hw_xSSDAC/wiki/OLED). 
## Audio Master Clock
Skyworks Si5351A-B-GT
