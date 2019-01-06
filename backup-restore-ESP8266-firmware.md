## Download di Esptool
Se non si dispone di una copia installata di Python 2.x o 3.x, scaricarla e installarla https://www.python.org/  
Scaricare il codice sorgente di Esptool da https://github.com/espressif/esptool/releases in una cartella conosciuta.
## Installazione di Esptool
Andare alla cartella conosciuta e installare Esptool con il comando  
```
setup.py install
```
## Backup firmware
Eseguire il backup del firmware corrente con il seguente comando:
```
esptool.py --port COMx read_flash 0x00000 0x400000 image.bin
```
### Erase firmware
Cancellare la memoria flash completa contenente il firmware con il seguente comando:
```
esptool.py --port COMx erase_flash
 ```
### Upload firmware
Carica il file del firmware scaricato * image.bin * con il seguente comando:
```
esptool.py --port COMx write_flash -fs 4MB -fm dout 0x0 image.bin
```
NOTA: per l'inizializzazione corretta del dispositivo dopo il primo caricamento del firmware, spegnere e accendere il dispositivo.  
```
esptool.py --port com6 flash_id
esptool.py --port com6 chip_id
```  
La modalità flash è:  
DIO  per la maggior parte degli ESP32 e ESP8266 ESP-12 (>=4 moduli MByte)  
QIO  per la maggior parte ESP8266 ESP-01/07 (512 kByte moduli)  
DOUT per gli ESP8285

