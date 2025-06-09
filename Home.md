# Zusatzdisplay für OpenDTU / Ahoy
Dieses Projekt ist ein externes Zusatzdisplay auf Basis eines ESP32-S3 N16R8 und einem SSD1306 oder SH1106 zur Visualisierung von Live-Daten von OpenDTU / Ahoy.

Das Display zeigt Informationen wie z.B. 

-	aktuelle Stromerzeugung
-	Tagesertrag
-	Gesamtertrag
-	eingestelltes Limit
-	Netz / Verbrauch

## Software
Die Software ist in der Arduino IDE umgesetzt. Die Displayausgabe ist im Sketch individuell anpassbar. Es können sämtliche Informationen angezeigt werden, welche über die API bereitgestellt werden.

## Features
- Unterstützung verschiedener Displays (0,96“, 1.3", 1,54“, 2,42“ I2C OLED-Displays) 
- Echtzeitdatenanzeige von OpenDTU / Ahoy, inklusive Leistungsübersicht und Inverterstatus
- Einfaches Pin-Mapping für ESP32 oder D1 Mini 
- Kompatibel mit OpenDTU und AhoyDTU

## Hardware
- ESP32 https://www.amazon.de/dp/B071P98VTG
- D1 Mini https://www.amazon.de/dp/B0754N794H
- 0,96“ https://www.amazon.de/dp/B01L9GC470/
- 1,3“ https://www.amazon.de/dp/B078J78R45/
- 1,54“ https://de.aliexpress.com/item/1005005985453225.html
- 2,42“ https://de.aliexpress.com/item/1005008850969792.html

## Installation
1.	Schließe das Display gemäß dem angegebenen Pin-Mapping an den ESP32 an:

* I2C SCL/CLK   = GPIO 1
* I2C SDA       = GPIO 2
* AM312 PIR     = GPIO 12, Bewegungsmelder, optional
* LED1 Blue     = GPIO 17, (Statusanzeige, optional)
* LED2 White    = GPIO 18, (Statusanzeige, optional)


![](https://github.com/Loetnase/Externe_Anzeige_OpenDTU-OnBattery_und_OpenDTU/blob/main/opendtu-zusatzdisplay-wiring.jpg)
 
2.	Öffne den Sketch in der Arduino IDE. Installieren die fehlenden Bibliotheken (z.B. U8g2lib.h). Konfiguriere in Zeile 22+23 die WLAN Zugangsdaten und in Zeile 28-31 das angeschlossene Display. Trage bei String open_0_IP die IP-Adresse der DTU ein.
3.	Lade den Sketch auf den ESP32-S3 N16R8 hoch.

## Gehäuse-Empfehlung
Das Zusatzdisplay kann mit diversen DTU-Gehäusen umgesetzt werden, da der Aufbau ähnlich einer simplen DTU ist, nur ohne Funkmodule.

## Beispiele

Testaufbau mit 4 Displays
![](https://github.com/Sorbat/Test/blob/main/20240812_ESP8266_1.jpg)
 
Anzeige auf einem 2,42“ Display
![](https://github.com/Sorbat/Test/blob/main/2%2C42%20display.JPG)
![](https://github.com/Loetnase/Externe_Anzeige_OpenDTU-OnBattery_und_OpenDTU/blob/main/open_wifi.jpg?raw=true)
![](https://github.com/Loetnase/Externe_Anzeige_OpenDTU-OnBattery_und_OpenDTU/blob/main/open_wifi.jpg)
![](https://github.com/Loetnase/Externe_Anzeige_OpenDTU-OnBattery_und_OpenDTU/blob/main/open_symbol.jpg)
![](https://github.com/Loetnase/Externe_Anzeige_OpenDTU-OnBattery_und_OpenDTU/blob/main/open_status.jpg)
![](https://github.com/Loetnase/Externe_Anzeige_OpenDTU-OnBattery_und_OpenDTU/blob/main/open_seite_3.jpg)
![](https://github.com/Loetnase/Externe_Anzeige_OpenDTU-OnBattery_und_OpenDTU/blob/main/open_battery.jpg)