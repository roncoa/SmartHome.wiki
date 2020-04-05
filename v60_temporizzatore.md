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
