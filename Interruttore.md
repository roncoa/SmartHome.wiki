## Modulo "interruttore"
Il modulo "interruttore" serve per comandare luci o prese. 
Ad esso sono collegati:
* 2 GPIO vengono usati per comandare 2 relè liberamente gestibili dall'utente.  
* 2 GPIO vengono usati come ingressi fisici da pulsanti per comandare direttamente i 2 relè.

Nello sketch vanno configurati i seguenti parametri:
```
Interruttore_Topic        -> indica il topic MQTT al quale inviare i comandi per muovere/gestire il modulo  
RELE_A_interruttore       -> GPIO usato per comandare il RELE A
RELE_B_interruttore       -> GPIO usato per comandare il RELE B
BOTTONE_A_interruttore    -> GPIO usato per leggere lo stato del pulsante che comanda il RELE A
BOTTONE_B_interruttore    -> GPIO usato per leggere lo stato del pulsante che comanda il RELE B
TIPO_BOTTONE_A_interruttore -> tipo di bottone A "interruttore" o "pulsante"
TIPO_BOTTONE_B_interruttore -> tipo di bottone B "interruttore" o "pulsante"
```
Comandi da inviare al topic "Interruttore_Topic":
```
1on           -> Imposta il relè A a ON  
1off          -> Imposta il relè A a OFF  
2on           -> Imposta il relè B a ON  
2off          -> Imposta il relè B a OFF  
stato         -> restituisce sul topic ACK lo stato dei relè  
stato2        -> restituisce sul topic ACK2 lo stato dei relè  
reset         -> pulisce la memoria EEPROM e resetta l'ESP  
```
