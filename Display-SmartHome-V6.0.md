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
