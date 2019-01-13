Per abitare MQTT discovery in Home Assistant, aggiungere le righe seguenti al file *configuration.yaml* :
```yaml
# Esempio di configuration.yaml 
mqtt:
  discovery: true
  discovery_prefix: homeassistant 
```

Nel tool abilitare *Home assistant discovery* 
  
Il discovery funziona per i nodi Tapparella, Interruttore, Impulso e Temporizzatore. 