```yaml
cover:  
  - platform: mqtt
    name: "Nome che volete"
    command_topic: "Tapparella/1"
    payload_open: "su"
    payload_close: "giu"
    payload_stop: "stop"
    position_topic: "Tapparella/1/ack"
    position_template: "{{value_json.PERCENTUALE}}"
    set_position_topic: "Tapparella/1"
    set_position_template: "%={{position}}"
    state_topic: "Tapparella/1/ack"
    availability_topic: "123456789012"
    qos: 0
    retain: false
    optimistic: false
```
nel campo "command_topic" e "set_position_topic" mettere il topic che avete impostato nel firmware  
nel campo "position_topic" e "state_topic" mettere lo stesso valore del campo "command_topic" + "/ack"  
nel campo "availability_topic" al posto di "123456789012" mettere il MacAddress dell'ESP (12 caratteri in minuscolo senza ':') oppure il valore che avete impostato nel campo "WillTopic" nel firmware
