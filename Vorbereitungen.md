# Vorbereitungen
Ich nutze die Software von [Arduino.cc](https://www.arduino.cc/) in der Version 1.8.12. Nach der Installation unter Windows und dem Start der Software ist unter 
* _Datei -> Voreinstellungen_ in der Zeile "Zusätzliche Boardverwalter-URLs" http://arduino.esp8266.com/stable/package_esp8266com_index.json einzutragen und mit Ok zu speichern. Jetzt erscheint unter 
* _Werkzeuge -> Board:.... -> Boardverwalter_ ganz unten der Block esp8266 und kann installiert werden. Bei mir ist es zur Zeit die Version 3.0.2

## Einstellungen in der IDE
Board: "LOLIN(WEMOS) D1 R2 & mini, 80 MHz, Flash, Legacy (new can return nullptr), All SSL ciphers (most compatible), 4MB (FS:2MB OTA:~1019KB), v2 Lower Memory, Disabled, None, Only Sketch, 921600"