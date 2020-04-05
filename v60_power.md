**Nodo Power:**

Il nodo "***power***" serve per controllo carichi.  
Sono utilizzabili i PZEM004 V1 e V3, prese BlitzWolf e SonoffPOW.

  - 2 GPIO usati dal dispositivo controllo carichi.

Il nodo "***power*** " invia tramite MQTT i dati istantanei letti e uno
storico giornaliero/settimanale/mensile.

![](./media/image25.jpeg)

Nella modalità di configurazione (“config” o “configAP”) completare i
campi interessati.  
I campi fondamentali sono “Topic”, “Device” e “GPIO RX-TX” (in caso di
PZEM004 o PZEM004 V3).  
Nel campo “Topic” mettere il topic univoco che contraddistingue il
singolo nodo power da configurate (es. “Power/lavatrice”).  
Nel campo Device mettere tipo di dispositivo usato (PZEM004, PZEM004 V3,
BlitzWolf o Sonoff POW).  
Nel caso di PZEM004 o PZEM004 V3, nel campo GPIO RX-TX mettere i gpio
interessati.

Una volta premuto il pulsate ![](./media/image12.jpeg), il dispositivo
si riavvierà in modalità “normal”.

**Pagina web nodi:**

In modalità “normal”, si può accedere alla pagina web del dispositivo
digitando su un web browser il suo indirizzo
IP.![](./media/image26.jpeg)  
![](./media/image14.jpeg)
