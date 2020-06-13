Achtung: seit 11. Jun 2020 müssen die WLan-Parameter im EEPROM initialisiert werden! "private.h" kann gelöscht werden.
* Wis&lt;SSID max. 20 Zeichen&gt;
* Wik&lt;WPA Schlüssel max. 20 Zeichen&gt;
* WiD&lt;Gerätename max. 20 Zeichen, nur A-Z a-z 0-9,- gemäß RFC 952 &gt;
* WiO&lt;IP-Adresse OTA-Server&gt;

Für die OTA Funktion muss ein Webserver mit PHP-Unterstützung im lokalen Netz existieren. Nach Hochladen des php-Teils ist das Update möglich mit dem Befehl "B01" (bei Arduino ist das  "nächster Boot mit Bootloader"), update.log muss beschreibbar sein und zeigt dann Status und Fehler der Updates an. V1.67.00 ist das letzte, dass noch unbedingt über die Arduino-IDE hochgeladen werden muss.
