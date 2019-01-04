Per poter compilare correttamente SmartHome, Arduino IDE necessita del file _SmartHome_config.h_.
Per crearlo, bisogna utilizzare il tool _SmartHome_vXX_tool.jar_ (file java eseguibile presente nella cartella dei sorgenti).
Con Java installato, basta fare doppio click sul file per avviarlo.

![tool](https://raw.githubusercontent.com/wiki/roncoa/SmartHome/Immagini/tool.jpg)

Nella prima pagina, bisogna inserire alcuni dati fondamentali per il corretto funzionamento del firmware:
* Numero dei nodi da utilizzare nell'ESP da programmare
* Dati della rete WiFi
  - ssid
  - password
* Dati del broker MQTT
  - mqtt_server
  - mqtt_user
  - mqtt_password
  - mqtt_port

* Altri dati 
  - DEBUG abilita/disabilita il log seriale  
  - TELNET_DEBUG abilita/disabilita il log attraverso Telnet  
  - WEBSERVER abilita/disabilita il controllo dell'ESP attraverso browser  
  - OTA abilita/disabilita l'aggiornamento OTA  

* Topic generali  
  - Will_topic - lasciare vuoto
  - OTAhostname - lasciare vuoto  

* GPIO generali
  - Status_led
  - flag inversione Status_led
  - GPIO pullup/pulldown 
  - flag inversione relè 



