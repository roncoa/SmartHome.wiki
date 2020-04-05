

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
