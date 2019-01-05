![tool](https://raw.githubusercontent.com/wiki/roncoa/SmartHome/Immagini/tool_main.jpg)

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
  - DEBUG - abilita/disabilita il log seriale  
  - TELNET_DEBUG - abilita/disabilita il log attraverso Telnet  
  - WEBSERVER - abilita/disabilita il controllo dell'ESP attraverso browser  
  - OTA - abilita/disabilita l'aggiornamento OTA  

* Topic generali  
  - Will_topic - lasciare vuoto
  - OTAhostname - lasciare vuoto  

* GPIO generali
  - Status_led
  - flag inversione Status_led
  - GPIO pullup/pulldown 
  - flag inversione relè 
