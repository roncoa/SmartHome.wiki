![tool](https://raw.githubusercontent.com/wiki/roncoa/SmartHome/Immagini/tool_interruttore.jpg)

* Inserire il Topic del nodo (ogni topic, anche se di nodi di tipo diversi, connesso allo stesso broker MQTT deve essere diverso)
* Inserire i GPIO che andranno utilizzati
  - per escludere i bottoni dalla compilazione, deflaggare quello interessato

GPIO_stato serve solo per verificare la presenza rete con un eventuale sensore. 
Per il 99% dei casi, nel campo GPIO_stato vs messo lo stesso valore messo in GPIO_relè