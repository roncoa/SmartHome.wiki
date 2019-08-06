# _SmartHome_: Firmware per _ESP8266_ basato sul protocollo _MQTT_

_**SmartHome**_ è un firmware  per dispositivi basati sul _microcontrollore ESP8266_ scritto per Arduino IDE con lo scopo di realizzare moduli domotici a basso costo per rendere "intelligente" la casa.  
La logica del progetto è divisa in moduli ed ogni modulo ha la propria logica di funzionamento e gestisce i GPIO (ingressi ed uscite) ad esso collegati.  
I moduli sono: modulo tapparella, interruttore, termostato, impulso, temporizzatore e sensore.  
Su ogni singolo ESP8266, si possono caricare più moduli, anche non dello stesso tipo, basta che abbiano tutti un _topic_ diverso (ad esempio: "Tapparella/sala", "Tapparella/cucina", "Interruttore/sala", ecc.) .

Ogni modulo comunica attraverso il protocollo [MQTT](MQTT) con il broker, che puo' essere locale (LAN) o remoto (internet).  
Per interagire con i singoli moduli (contraddistinti da un topic MQTT univoco), bisogna inviargli specifici comandi facendogli compiere operazioni specifiche del modulo o interrogandolo. Il modulo risponderà sul topic "_TopicModulo_/ack".  

Piccolo video di esempio [QUI](https://www.youtube.com/watch?v=1_ZGrr2Y1Ds)  
A breve sarà disponibile nel Google Play un [applicazione](https://play.google.com/store/apps/details?id=roncoa.SmartHome) Android dalla quale è possibile gestire tutti i vari moduli.  
Se vuoi diventare un beta tester clicca [QUI](https://play.google.com/apps/testing/roncoa.SmartHome) 

**APP ANDROID**: dalla versione Smarthome v5.0 nel play store è presente una nuova versione dell'[APP](https://play.google.com/store/apps/details?id=roncoa.SmartHome)
Fino alla versione 4.5 di SmartHome installare [QUESTA](https://github.com/roncoa/SmartHome/blob/master/SmartHome_ESP8266/SmartHome_v45/16.apk) versione