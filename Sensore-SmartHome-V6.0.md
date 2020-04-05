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
