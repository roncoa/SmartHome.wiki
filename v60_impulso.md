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
