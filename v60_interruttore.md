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
