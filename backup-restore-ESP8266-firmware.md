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
0x400000 per 4M  
0x200000 per 2M  
0x100000 per 1M  
## Erase firmware
Cancellare la memoria flash completa contenente il firmware con il seguente comando:
```
esptool.py --port COMx erase_flash
 ```
## Upload firmware
Caricare il file del firmware *image.bin* con il seguente comando:
```
esptool.py --port COMx write_flash -fs 4MB -fm dio 0x0 image.bin
```
4MB per 4M  
2MB per 2M  
1MB per 1M    
## IMPORTANTE settare correttamente i valori di flash size e flash mode in base al vostro dispositivo.  
Verificare il **flash size** con il comando:
```
esptool.py --port COMx flash_id
```  
Il **flash mode** è:  
**DIO**  per la maggior parte degli ESP32 e ESP8266 ESP-12 (moduli con >= 4 MByte)  
**QIO**  per la maggior parte ESP8266 ESP-01/07 (moduli con 512 kByte)  
**DOUT** per gli ESP8285  

# NOTA: per l'inizializzazione corretta, dopo il caricamento del firmware, spegnere e accendere il dispositivo. 

