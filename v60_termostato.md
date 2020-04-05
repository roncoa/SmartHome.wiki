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
