## SmartHome 
# 1 
## 2
### 3

# SmartHome: Casa domotica per ESP8266 basato sul protocollo MQTT

SmartHome è un firmware alternativo per dispositivi basati su _ESP8266_. 
Scritto per Arduino IDE.
Il progetto SmartHome ha lo scopo di realizzare dei moduli domotici a basso costo per rendere "intelligente" la casa.  
Si divide in moduli realizzati con il microcontrollore ESP8266: modulo tapparella, modulo temperatura, modulo interruttore e modulo cancello.  
Ogni modulo, ha una propria logica di funzionamento e gestisce i GPIO (ingressi ed uscite) ad esso collegati.  
Ogni modulo comunica attraverso il protocollo MQTT con il broker, che puo' essere locale (LAN) o remoto (internet).  
Per interagire con i singoli moduli bisogna mandare ad esso specifici comandi (contraddistinto da un topic MQTT univoco). Si possono avere piu' moduli dello stesso tipo, basta che abbiano tutti un topic diverso (ad esempio: "tapparella_sala", "tapparella_cucina", "tapparella_bagno", ecc.) .  
Inviando i comandi al modulo (topic), si interagisce con esso, facendogli fare delle operazioni o interrogandolo. Il modulo risponderà sul topic "ack".  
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