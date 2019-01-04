### Download e installazione di Arduino IDE
- Download Arduino IDE da https://www.arduino.cc/en/Main/Software

### Installazione ESP8266 board software
- Aprire Arduino IDE e selezionare ``File`` → ``Impostazioni...`` e aggiungere il seguente testo al campo *URL aggiuntive per il Gestore schede:* ``http://arduino.esp8266.com/stable/package_esp8266com_index.json`` e selezionare *OK*.
- Aprire ``Strumenti`` → ``Scheda:...`` → ``Gestore schede...`` , cercare *esp8266* e installare l'ultima versione di *esp8266 by ESP8266 Community*. Selezionare *Chiudi*.  


## *** VERSIONE E CONFIGURAZIONE SCHEDA CONSIGLIATI ***  

Core:     ESP8266 Community versione **2.4.0**  
Scheda:   Generic ESP8266 Module, 80 MHz, 26 MHz, 40MHz, Flash Mode (tabella sotto), Flash Size (tabella sotto), v2 Prebuilt (MSS=536), 115200  

**Nodemcu**           -> Flash Mode:**DIO**  Flash Size:**4M**(1M SPIFFS)  
**Electrodragon**     -> Flash Mode:**DIO**  Flash Size:**4M**(1M SPIFFS)  
**Hipposwitch**       -> Flash Mode:**DIO**  Flash Size:**4M**(1M SPIFFS)  
**GC**                -> Flash Mode:**DIO**  Flash Size:**2M**(1M SPIFFS)  
**ESP01**             -> Flash Mode:**DIO**  Flash Size:**1M**(256k SPIFFS)  
**SONOFFDUAL**        -> Flash Mode:**QIO**  Flash Size:**1M**(256k SPIFFS)  
**SONOFF 4CH PRO R2** -> Flash Mode:**DOUT** Flash Size:**1M**(256k SPIFFS) oppure Scheda: ESP8285  
**Shelly1**           -> Flash Mode:**DIO**  Flash Size:**2M**(1M SPIFFS)  

