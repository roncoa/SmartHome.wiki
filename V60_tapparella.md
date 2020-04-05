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
