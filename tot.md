<table>
<tbody>
<tr class="odd">
<td><img src="./media/image1.jpeg" style="width:1.89583in;height:1.89583in" /></td>
<td><p><em><strong>SmartHome</strong></em></p>
<p><strong>Firmware per ESP8266 basato sul protocollo MQTT</strong></p></td>
</tr>
</tbody>
</table>

***SmartHome*** è un firmware per dispositivi basati sul
microcontrollore ***ESP8266*** con lo scopo di realizzare moduli
domotici a basso costo per rendere "*intelligente*" la casa.

La logica del progetto è divisa in nodi ed ogni nodo ha la propria
logica di funzionamento e gestisce i **GPIO** (ingressi ed uscite) ad
esso collegati.

I nodi sono: nodo <span class="underline">tapparella</span>,
<span class="underline">interruttore</span>,
<span class="underline">impulso</span>,
<span class="underline">temporizzatore,</span>
<span class="underline">sensore</span>,
<span class="underline">power</span>,
<span class="underline">termostato</span> e
<span class="underline">display</span>.

Su ogni singolo ***ESP8266***, si possono caricare più nodi, anche non
dello stesso tipo, basta che abbiano tutti un *topic* diverso (ad
esempio: "*Tapparella/sala*", "*Tapparella/cucina*",
"*Interruttore/sala*", ecc.).

Ogni nodo comunica attraverso il protocollo **MQTT** con il broker, che
può essere locale (LAN) o remoto (internet).

Per interagire con i singoli nodi (contraddistinti da un *topic*
**MQTT** univoco), bisogna inviargli specifici comandi. In questo modo
gli facciamo compiere operazioni specifiche oppure possiamo interrogarlo
per avere informazioni come per esempio lo stato. Il nodo risponderà sul
topic "*TopicNodo/ack*".

Tutti i nodi sono gestibili attraverso l’***<span class="underline">app
Android</span>*** dedicata (scaricabile dal Google Play store) oppure
attraverso HUB personali come per esempio
***<span class="underline">Home Assistant</span>***.

Progetto su GitHub: <https://github.com/roncoa/SmartHome>  
Ultima
release: [https://github.com/roncoa/SmartHome/Relèases/latest](https://github.com/roncoa/SmartHome/releases/latest)  
Wiki: <https://github.com/roncoa/SmartHome/wiki>  
APP
Android: <https://play.google.com/store/apps/details?id=roncoa.SmartHome>  
Canale
YouTube: <https://www.youtube.com/channel/UCH0nHGMIiRXIqrjvXte5OcA>  
Gruppo Facebook: <https://www.facebook.com/groups/SmartHome.roncoa>  
Gruppo Telegram: <https://t.me/joinchat/HDit8BbtVrId4Xh89_gBqw>  
Forum HassioHelp: <https://forum.hassiohelp.eu/t/smarthome-by-at-roncoa>

**<span class="underline">Installazione:</span>**

**Download del firmware:**

  - Scaricare l’ultima release di SmartHome V6.0
    (SmartHome\_v60xxxxx.zip) ad esempio
    <https://github.com/roncoa/SmartHome/releases/download/v60beta11/SmartHome_v60beta11.zip>

  - Scompattare i file in una cartella nota.

**Download del tool FlashESP8266:**

  - Scaricare il tool per il flash da
    <https://github.com/roncoa/SmartHome/blob/master/utility/FlashESP8266.zip>

  - Scompattare i file nella cartella dove sono presenti i file .bin del
    firmware

**Flash del firmware con il tool FlashESP8266:**

  - Aprire la cartella creata precedentemente.

  - Avviare il file FlashESP8266.exe

  - Selezionare la porta COM dalla tendina “COM-Port”.

  - (Opzionale ma consigliato) Cancellare la memoria del dispositivo:
    
      - Selezionare dalla tendina “Firmware” il file “blank\_XMB.bin”
        specifico del vostro dispositivo (es. per Wemos D1mini (4M) -\>
        “blank\_4MB.bin”).
    
      - Premere sul tasto “Flash” ed attendere la fine del processo.

  - Caricare il firmware:
    
      - Selezionare dalla tendina “Firmware” il file
        “SmartHome\_v60beta10.ino.XMB.bin” specifico del vostro
        dispositivo (es. per Wemos D1mini (4M) -\>
        “SmartHome\_v60beta10.ino.4MB.bin”).
    
      - Premere sul tasto “Flash” ed attendere la fine del processo.

  - Per i dispositivi senza circuito di reset (come per esempio ESP-01)
    occorre effettuare un riavvio togliendo e rimettendo l’alimentazione
    o mettendo il pin RST a GND.

> Piccolo video dimostrativo:
> <https://www.youtube.com/watch?v=cC65IcN-Zb4&t>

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

**<span class="underline">Descrizione nodi:</span>**

**Nodo Tapparella:<span class="underline">  
</span>**Il nodo "***tapparella***" serve per comandare tapparelle,
serrande, tende, ecc.  
Ad ogni nodo sono collegati:

  - 2 GPIO usati per comandare 2 relè per il movimento della tapparella
    (SU/GIU).

  - 2 GPIO (opzionali) usati come ingressi fisici da interruttori
    interbloccati o pulsanti per comandare direttamente il movimento
    della tapparella (SU/GIU).

  - 2 GPIO (opzionali) usati come ingressi fisici da finecorsa per
    arrestare il movimento della tapparella (SU/GIU).

Il nodo "***tapparella***" gestisce anche il tempo di salita/discesa e
la percentuale.

![](./media/image10.jpg)  
Nella modalità di configurazione (“config” o “configAP”) completare i
campi interessati.  
I campi fondamentali sono “Topic” e “GPIO Relè SU e GIU”.  
Nel campo “Topic” mettere il topic univoco che contraddistingue la
singola tapparella da configurate (es. “Tapparella/1P/cucina”).  
Nei 2 campi GPIO Relè (SU e GIU) mettere i gpio assegnati al comando dei
relè SU e GIU.

I relè lato software sono interbloccati (non possono essere eccitati
contemporaneamente) e hanno un tempo di pausa in caso di inversione di
marcia del motore.

Lo schema elettrico consigliato per il collegamento del motore è questo:

![](./media/image11.jpeg)

Una volta premuto il pulsate ![](./media/image12.jpeg), il dispositivo
si riavvierà in modalità “normal”.

**Pagina web nodi:**

In modalità “normal”, si può accedere alla pagina web del dispositivo
digitando su un web browser il suo indirizzo IP.

![](./media/image13.jpg)

![](./media/image14.jpeg)

**Nodo Interruttore:**

Il nodo "***interruttore***" serve per comandare prese, luci, ecc.  
Ad ogni nodo sono collegati:

  - 1 GPIO usato per comandare il relè.

  - 1 GPIO (opzionale) usato come ingresso fisico da pulsante o
    interruttore (mono/bistabile).

  - 1 GPIO (opzionale) usato come ingresso fisico per la segnalazione
    dello stato effettivo della presa/luce.

  - 1 GPIO (opzionale) usato per comandare un eventuale secondo relè
    (per esempio una spia di segnalazione).

Il nodo " ***interruttore*** " è predisposto a funzionare in qualunque
situazione, anche in presenza di deviatori/invertitori, mantenendo la
gestione dello stato.

![](./media/image15.jpeg)

Nella modalità di configurazione (“config” o “configAP”) completare i
campi interessati.  
I campi fondamentali sono “Topic” e “GPIO Relè”.  
Nel campo “Topic” mettere il topic univoco che contraddistingue il
singolo interruttore da configurate (es. “Interruttore/1P/cucina”).  
Nel campo GPIO Relè mettere il gpio assegnato al comando del relè.

Una volta premuto il pulsate ![](./media/image12.jpeg), il dispositivo
si riavvierà in modalità “normal”.

**Pagina web nodi:**

In modalità “normal”, si può accedere alla pagina web del dispositivo
digitando su un web browser il suo indirizzo IP.

![](./media/image16.jpeg)  
![](./media/image14.jpeg)

**Nodo Impulso:**

Il nodo "***impulso***" serve per comandare portoni, cancelli, ecc.  
Ad ogni nodo sono collegati:

  - 1 GPIO usato per comandare il relè.

  - 1 GPIO (opzionale) usato come ingresso fisico da pulsante.

Al nodo “***impulso***” attiva per 500 millisecondi il relè.  
Può essere abbinato anche un lettore di tag **NFC** e gestisce fino a 25
tag.

![](./media/image17.jpeg)

![](./media/image18.jpeg)

Nella modalità di configurazione (“config” o “configAP”) completare i
campi interessati.  
I campi fondamentali sono “Topic” e “GPIO Relè”.  
Nel campo “Topic” mettere il topic univoco che contraddistingue il
singolo impulso da configurate (es. “Impulso/cancelletto”).  
Nel campo GPIO Relè mettere il gpio assegnato al comando del relè.

Una volta premuto il pulsate ![](./media/image12.jpeg), il dispositivo
si riavvierà in modalità “normal”.

**Pagina web nodi:**

In modalità “normal”, si può accedere alla pagina web del dispositivo
digitando su un web browser il suo indirizzo
IP.![](./media/image19.jpeg)![](./media/image20.jpeg)  
![](./media/image14.jpeg)

**Nodo Temporizzatore:**

Il nodo "***temporizzatore***" serve per comandare prese, luci, ecc.  
Ad ogni nodo sono collegati:

  - 1 GPIO usato per comandare il relè.

  - 1 GPIO (opzionale) usato come ingresso fisico da pulsante.

Il nodo “***temporizzatore***” attiva il relè per un tempo impostabile
dall’utente.

![](./media/image21.jpeg)

Nella modalità di configurazione (“config” o “configAP”) completare i
campi interessati.  
I campi fondamentali sono “Topic” e “GPIO Relè”.  
Nel campo “Topic” mettere il topic univoco che contraddistingue il
singolo temporizzatore da configurate (es.
“Temporizzatore/lucescale”).  
Nel campo GPIO Relè mettere il gpio assegnato al comando del relè.

Una volta premuto il pulsate ![](./media/image12.jpeg), il dispositivo
si riavvierà in modalità “normal”.

**Pagina web nodi:**

In modalità “normal”, si può accedere alla pagina web del dispositivo
digitando su un web browser il suo indirizzo IP.

![](./media/image22.jpeg)  
![](./media/image14.jpeg)

**Nodo Sensore:**

Il nodo "***sensore***" serve per controllare sensori di presenza,
ingressi digitali vari, ecc.  
Ad ogni nodo sono collegati:

  - 1 GPIO usato come ingresso fisico.

Il nodo "***sensore***" monitora l’ingresso e ne invia lo stato tramite
MQTT (*topic e payload* configurabili dall’utente).

![](./media/image23.jpeg)

Nella modalità di configurazione (“config” o “configAP”) completare i
campi interessati.  
I campi fondamentali sono “Topic”, “GPIO sensore, “Topic risposta”,
“Payload risposta ON” e “Payload risposta OFF”.  
Nel campo “Topic” mettere il topic univoco che contraddistingue il
singolo sensore da configurate (es. “Sensore/presenza/corridoio”).  
Nel campo GPIO sensore mettere il gpio assegnato all’ingresso del
sensore.  
Nel campo Topic risposta mettere il Topic verso il quale verranno
inviati i payload di risposta.  
Nel campo Payload risposta ON mettere il payload di risposta in caso che
l’ingresso del sensore sia alto.  
Nel campo Payload risposta OFF mettere il payload di risposta in caso
che l’ingresso del sensore sia basso.

Una volta premuto il pulsate ![](./media/image12.jpeg), il dispositivo
si riavvierà in modalità “normal”.

**Pagina web nodi:**

In modalità “normal”, si può accedere alla pagina web del dispositivo
digitando su un web browser il suo indirizzo IP.

![](./media/image24.jpeg)  
![](./media/image14.jpeg)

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

**Nodo Termostato:**

Il nodo "***termostato***" serve per comandare caldaie, stufe,
climatizzatori, ecc.  
Ad ogni nodo sono collegati:

  - 1 GPIO usato per comandare il relè.

  - 1 GPIO usato come ingresso fisico del sensore (DHT11, DHT22 o
    DS18B20).

  - 2 GPIO (opzionale) usati per il display OLED SSD1306 i2c.

  - 3 GPIO (opzionali) usati per seleziona le funzioni del termostato.

Il nodo “***termostato***” può visualizzare la temperatura/umidità e lo
stato su un display OLED SSD1306 e può funzionare in modalità manuale,
automatico o cronotermostato.

![](./media/image27.jpeg)

Nella modalità di configurazione (“config” o “configAP”) completare i
campi interessati.  
I campi fondamentali sono “Topic”, “GPIO Relè”, “GPIO Sensore” e “Tipo
Sensore”.  
Nel campo “Topic” mettere il topic univoco che contraddistingue il
singolo termostato da configurate (es. “Termostato/primopiano”).  
Nel campo GPIO Relè mettere il gpio assegnato al comando del relè.  
Nel campo GPIO Sensore mettere il gpio assegnato all’ingresso del
sensore.  
Nel campo Tipo Sensore mettere il tipo di sensore usato (DHT11, DHT22 o
).  
I campi Addr. I2C, GPIO SDA e SCL, Più e Meno, servono per configurare
un display OLED SDD1306.  
I campi GPIO Bottone, Più e Meno, se abilitati pilotano dei pulsanti per
il controllo del termostato attraverso il display.

Una volta premuto il pulsate ![](./media/image12.jpeg), il dispositivo
si riavvierà in modalità “normal”.

**Pagina web nodi:**

In modalità “normal”, si può accedere alla pagina web del dispositivo
digitando su un web browser il suo indirizzo IP.

![](./media/image28.jpeg)  
![](./media/image14.jpeg)

**Nodo Display:**

Il nodo "***display***" serve per comandare un piccolo display.  
Ad ogni nodo sono collegati:

  - 2 GPIO usati per il display OLED SSD1306 i2c.

Con il nodo "***display***" possiamo visualizzare 4 righe a piacere su
un display OLED SSD1306.  
![](./media/image29.jpeg)

Nella modalità di configurazione (“config” o “configAP”) completare i
campi interessati.  
I campi fondamentali sono “Topic”, “Addr. I2C”, “GPIO SDA” e “GPIO
SCL”.  
Nel campo “Topic” mettere il topic univoco che contraddistingue il
singolo display da configurate (es. “Display/info”).  
I campi Addr. I2C, GPIO SDA e SCL, Più e Meno, servono per configurare
un display OLED SDD1306.  
Una volta premuto il pulsate ![](./media/image12.jpeg), il dispositivo
si riavvierà in modalità “normal”.

**Pagina web nodi:**

In modalità “normal”, si può accedere alla pagina web del dispositivo
digitando su un web browser il suo indirizzo IP.

![](./media/image30.jpeg)  
![](./media/image14.jpeg)
