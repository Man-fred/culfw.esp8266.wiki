## Verdrahtung ESP8266 und CC1101 
<div class="test">

![Verdrahtung](https://raw.githubusercontent.com/Man-fred/culfw.esp8266/master/fritzing/CUNO_esp8266.png )
</div><div style="float: left;">

Connections
1. SPI-interface MOSI/MISO, 
```
Wemos D1 - CC1101
      D5 - 4 SCK
      D6 - 5 MISO
      D7 - 3 MOSI
      D8 - 8 CSN
```
2. direct outputs GDO0 and GDO2 of CC1101
```
Wemos D1 - CC1101
      D1 - 6 GDO2
      D2 - 7 GDO0
```
For completeness the power connection of CC1101
```
Wemos D1 - CC1101
    V3.3 - 1 V3.3
     GND - 2 GND
```
</div>

## Schema
![Schema](https://raw.githubusercontent.com/Man-fred/culfw.esp8266/master/fritzing/CUNO_esp8266_schem.png )

## Fotos
![CC1101](https://raw.githubusercontent.com/Man-fred/culfw.esp8266/master/fritzing/CC1101_868.png )

CC1101 868 MHz 8in1 

![CC1101](https://raw.githubusercontent.com/Man-fred/culfw.esp8266/master/fritzing/CC1101_433_8in2v.png )
![CC1101](https://raw.githubusercontent.com/Man-fred/culfw.esp8266/master/fritzing/CC1101_433_8in2r.png )

CC1101 433 MHz 8in2 

-----------------------------------------

siehe auch https://wiki.fhem.de/wiki/Selbstbau_CUL