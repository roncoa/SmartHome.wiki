## Download di Esptool
Se non si dispone di una copia installata di Python 2.x o 3.x, scaricarla e installarla https://www.python.org/  
Scarica il codice sorgente di Esptool da https://github.com/espressif/esptool/releases in una cartella conosciuta.
## Installazione di Esptool
Andare alla cartella conosciuta e installa Esptool con il comando  
```
python setup.py install
```
## Backup firmware
Assicurarsi che il dispositivo sia in modalità di caricamento del firmware.  
Eseguire il backup del firmware corrente con il seguente comando:
```
esptool.py --port COMx read_flash 0x00000 0x400000 image.bin
```
NOTA: al termine del comando, il dispositivo non è in modalità di caricamento del firmware!
### Erase firmware
Assicurarsi che il dispositivo sia in modalità di caricamento del firmware.  
Cancellare la memoria flash completa contenente il firmware con il seguente comando:
```
esptool.py --port COMx erase_flash
```
NOTA 1: al termine del comando, il dispositivo è fuori dalla modalità di caricamento del firmware!  
### Upload firmware
Assicurarsi che il dispositivo sia in modalità di caricamento del firmware.  
Carica il file del firmware scaricato * image.bin * con il seguente comando:
```
esptool.py --port COMx write_flash -fs 1MB -fm dout 0x0 image.bin
```
NOTA 1: al termine del comando, il dispositivo è fuori dalla modalità di caricamento del firmware!  
NOTA 2: per l'inizializzazione corretta del dispositivo dopo il primo caricamento del firmware, spegnere e accendere il dispositivo.  
```
esptool.py --port com6 flash_id
esptool.py --port com6 chip_id
```  
la modalità flash è QIO per la maggior parte ESP8266 ESP-01/07 (512 kByte moduli) e DIO per la maggior parte ESP32 e ESP8266 ESP-12 (> = 4 moduli MByte). ESP8285 richiede DOUT.

