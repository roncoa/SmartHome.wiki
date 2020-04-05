**<span class="underline">Istruzioni primo avvio (modalità
“*configAP”*):</span>**

Dopo aver caricato con successo il firmware e resettato il dispositivo,
al primo avvio *SmarHome* partirà in modalità “***configAP”***.

In modalità “***configAP”,*** il dispositivo creerà una propria rete
Wi-Fi nominata “SmartHome-XXXXXXXXXXXX” (dove “XXXXXXXXXXXX” è il
MacAddress del dispositivo).

Per entrare nella pagina di configurazione, basterà collegarci alla rete
“SmartHome-XXXXXXXXXXXX” e successivamente aprire su un browser la
pagina “192.168.4.1”.

![](./media/image2.jpg)

1)  Rete creata dal dispositivo.

2)  Indirizzo pagina di prima configurazione.

A questo punto possiamo configurare il nostro dispositivo.

**<span class="underline">Configurazioni base:</span>**

![](./media/image3.jpg)

**Rete Wi-Fi:**

**SSID e Password:** dati della rete Wi-Fi sulla quale funzionerà
SmartHome.

**Host Name:** Nome identificativo del dispositivo all’interno della
rete Wi-Fi.  
In pratica è l’identificativo che comparirà nella lista delle reti Wi-Fi
del vostro router o scanner Wi-Fi.

![](./media/image4.jpeg)![](./media/image5.png)  
**IP statico:** se abilitato, SmartHome non utilizzerà DHCP per
l’assegnazione dell’indirizzo IP, ma utilizzerà IP, gateway, subnet e
dnsip configurati.  
Se ci dovessero essere errori nei valori configurati, SmartHome
utilizzerà DHCP.

**IP, gateway, subnet e dnsip:** Dati utilizzati in caso di IP
statico.  
Se il campo “subnet” viene lasciato vuoto, verrà utilizzato il valore
“255.255.255.0”, se il campo “dnsip” viene lasciato vuoto, verrà
utilizzato il valore “8.8.8.8”.

**WEB auth. User e Password:** Autenticazione a protezione della pagina
web del dispositivo (non la pagina di configurazione).  
![](./media/image6.jpg)  
Se il campo “password” viene lasciato vuoto, non verrà utilizzata
l’autenticazione.

**MQTT:**

**mqtt server, mqtt user, mqtt password e mqtt port:** Dati del broker
MQTT utilizzato.  
Se il campo “mqtt server” viene lasciato vuoto, non verranno effettuati
tentativi di connessione a MQTT.

**will topic:** Topic sul quale verrà pubblicato lo stato (“online” o
“offline”) del dispositivo. Coincide con il LWT.

**Home Assistant auto discovery:** Abilita il riconoscimento automatico
dei nodi in Home Assistant.

**Configurazione hardware:**

**GPIO config:** Se abilitato, collegando a GND il GPIO configurato per
almeno 10 secondi, il dispositivo verrà resettato e si avvierà in
modalità “configAP”.

**GPIO Status led:** se abilitato, il GPIO configurato va connesso ad un
led che segnala lo stato delle connessioni del dispositivo.

  - 2 lampeggi - reti (Wi-Fi + MQTT) OK.

  - 3 lampeggi - errore MQTT + Wi-Fi OK.

  - 4 lampeggi – errore Wi-Fi.

**I/O: Input PullDown:** Indica se i GPIO utilizzati come ingressi vanno
connessi ad una resistenza di PullUp o PullDown.

  - ![](./media/image7.jpeg)Input PullDown flaggato (resistenza verso
    GND):
    
      - Stato logico H con ingressi a 3v3.
    
      - Stato logico L con ingressi a GND.

  - Input PullDown non flaggato (input PullUP) (resistenza verso 3v3):
    
      - ![](./media/image8.jpeg)Stato logico L con ingressi a 3v3.
    
      - Stato logico H con ingressi a GND.

**I/O: Inversione Output:** Inverte la logica di funzionamento delle
uscite.  
Inversione Output flaggato: logica uscite invertita.  
Inversione Output non flaggato: logica uscite normale.

**Debug Serial, Serial1, Telnet:** Indica dove viene pubblicato i debug
di funzionamento del dispositivo.

  - Serial – su TX0

  - Serial1 – su TX1

  - Telnet – su Telnet (porta 23)

**Tempo Reboot:** Tempo (in secondo) trascorso il quale, in mancanza di
connessioni, il dispositivo viene resettato.  
Se il “Tempo Reboot” viene lasciato a “0”, il dispositivo non viene mai
resettato.

**Reset giornaliero:** Se abilitato, il dispositivo viene resettato ogni
24 ore dall’avvio.

**Descrizione bottoni piè pagina:**

![](./media/image9.jpeg)