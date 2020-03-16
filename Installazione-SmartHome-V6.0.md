# Download files binari di SmartHome V6.0
- Scaricare l'ultima release di _SmartHome V6.0_ (SmartHome_v60xxxxx.zip) ad esempio https://github.com/roncoa/SmartHome/releases/download/v60beta10/SmartHome_v60beta10.zip  
- Scompattare i files in una cartella nota.

#  Flash del firmware con tool FlashESP8266.exe
- Scaricare il tool per il flash da https://github.com/roncoa/SmartHome/releases/download/v60beta10/FlashESP8266.zip 
- Scompattare i files nella cartella dove sono presenti i files .bin del firmware
- Avviare il file FlashESP8266.exe
- Selezionare la porta COM
- Selezionare il file del firmware specifico del vostro device
- Fremere il tasto "flash"

#  Flash del firmware con esptool
- Se non si dispone di una copia installata di Python 2.x o 3.x, scaricarla e installarla https://www.python.org/
- Scaricare il codice sorgente di Esptool da https://github.com/espressif/esptool/releases in una cartella conosciuta e installare Esptool con il comando  
```
setup.py install
```
- Caricare il file del firmware con il seguente comando:
```
esptool.py --port COMx write_flash 0x0 imageXM.bin
```
dove "imageXM.bin" e' il file specifico del vostro device

