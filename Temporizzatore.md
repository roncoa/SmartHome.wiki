## Modulo "temperatura"
Il modulo "temperatura" è un termostato, serve per comandare apparecchiature per il riscaldamento.  
Ad esso sono collegati:
* 1 GPIO viene usato per la sonda di temperatura e umidità (DHT22).  
* 1 GPIO viene usato per comandare il relè termostato (se impostato in AUTO, funziona come un normale termostato, se impostato in MAN, lo si può commutare a piacere).  
* 1 GPIO viene usato per comandare un relè liberamente gestibile dall'utente.  
* 2 GPIO vengono usati per interfacciare un display I2C (SSD1306).  

Nello sketch vanno configurati i seguenti parametri:
```
Temperatura_Topic         -> indica il topic MQTT al quale inviare i comandi per muovere/gestire il modulo  
RELE_A_temperatura        -> GPIO usato per comandare il RELE del termostato
RELE_B_temperatura        -> GPIO usato per comandare il RELE AUX
DHTPIN_temperatura        -> GPIO usato per il sensore di temperatura DHT22
I2C_DISPLAY_ADDRESS_temperatura      -> indirizzo I2C Display
SDA_PIN_temperatura       -> GPIO usato per comandare il pin SDA del display
SDC_PIN_temperatura       -> GPIO usato per comandare il pin SDC del display
```
Comandi da inviare al topic MQTT "**Temperatura_Topic**":
```
man           -> Imposta il termostato in "manuale"
auto          -> Imposta il termostato in "automatico"
t=XX o T=XX   -> Imposta il termostato alla temperatura XX
1on           -> Imposta il relè termostato a ON
1off          -> Imposta il relè termostato a OFF
2on           -> Imposta il relè AUX a ON
2off          -> Imposta il relè AUX a OFF
stato         -> restituisce sul topic ACK lo stato dei relè la temperatura impostata e lo stato del termostato
stato2        -> restituisce sul topic ACK2 lo stato dei relè
read          -> legge la temperatura
reset         -> pulisce la memoria EEPROM e resetta l'ESP
```
