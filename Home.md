# _SmartHome_: Casa domotica per _ESP8266_ basato sul protocollo _MQTT_

_**SmartHome**_ è un firmware alternativo per dispositivi basati sul _microcontrollore ESP8266_ scritto per Arduino IDE.  
Il progetto _**SmartHome**_ ha lo scopo di realizzare dei moduli domotici a basso costo per rendere "intelligente" la casa.  
La logica del progetto è divisa in moduli ed ogni modulo ha la propria logica di funzionamento e gestisce i GPIO (ingressi ed uscite) ad esso collegati.  
I moduli sono: modulo tapparella, interruttore, termostato, impulso, temporizzatore e sensore.  
Su ogni singolo ESP8266, si possono caricare più moduli, anche dello stesso tipo, basta che abbiano tutti un _topic_ diverso (ad esempio: "tapparella/sala", "tapparella/cucina", "tapparella/bagno", ecc.) .

Ogni modulo comunica attraverso il protocollo MQTT con il broker, che puo' essere locale (LAN) o remoto (internet).  
Per interagire con i singoli moduli (contraddistinti da un topic MQTT univoco), bisogna mandare ad esso specifici comandi.   
Inviando i comandi al modulo (topic), si interagisce con esso, facendogli fare delle operazioni o interrogandolo. Il modulo risponderà sul topic "_TopicModulo_/ack".  

### Protocollo MQTT (Message Queuing Telemetry Transport) 
e' un protocollo di comunicazione machine-to-machine (M2M) progettato come un protocollo estremamente leggero che implementa un architettura publish/subscribe.

Nella sua essenza un architettura Publish/Subscribe prevede 4 elementi principali:
* Un agent con il ruolo di Publisher: che invia messaggi al broker indirizzati ad uno specifico Topic
* Un agent con il ruolo di Subscriber: che riceve messaggi dal broker provenienti da uno specifico Topic
* Un Broker di comunicazione: un elemento centrale che orchestra tutti i processi di comunicazione e gestisce il ciclo di vita dei topic e dei messaggi
* Un Topic: un canale di comunicazione dedicato. 


Piccolo video di esempio [QUI](https://www.youtube.com/watch?v=1_ZGrr2Y1Ds)  
A breve sarà disponibile nel Google Play un [applicazione](https://play.google.com/store/apps/details?id=roncoa.SmartHome) Android dalla quale è possibile gestire tutti i vari moduli.  
Se vuoi diventare un beta tester clicca [QUI](https://play.google.com/apps/testing/roncoa.SmartHome)  