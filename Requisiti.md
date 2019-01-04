## Requisiti hardware
* Un dispositivo con ESP8266. 
* Un convertitore USB-Seriale di buona qualità che può fornire 3.3V per alimentare il dispositivo.
  * CH340G o FTDI USB-to-Serial
  * O dispositivi come NodeMCU o Wemos D1, che hanno a bordo un connettore USB 

## Requisiti software
* [Arduino IDE](https://www.arduino.cc/en/Main/Software) ([configurazione](Arduino-IDE))

## Altri requisiti 
* Un broker [MQTT](MQTT)
  * online come per esempio il sevizio free offerto da cloudmqtt.com
  * locale come per esempio Mosquitto installato su Raspberry 
* Un client MQTT per interagire con il modulo 
  * app Android 
  * software di home-automation come per esempio Home assistant 
  * client vari
