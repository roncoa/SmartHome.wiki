### Protocollo MQTT (Message Queuing Telemetry Transport) 
e' un protocollo di comunicazione machine-to-machine (M2M) progettato come un protocollo estremamente leggero che implementa un architettura publish/subscribe.

Nella sua essenza un architettura Publish/Subscribe prevede 4 elementi principali:
* Un agent con il ruolo di Publisher: che invia messaggi al broker indirizzati ad uno specifico Topic
* Un agent con il ruolo di Subscriber: che riceve messaggi dal broker provenienti da uno specifico Topic
* Un Broker di comunicazione: un elemento centrale che orchestra tutti i processi di comunicazione e gestisce il ciclo di vita dei topic e dei messaggi
* Un Topic: un canale di comunicazione dedicato. 
