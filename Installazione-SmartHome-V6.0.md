**<span class="underline">Installazione:</span>**

**Download del firmware:**

  - Scaricare l’ultima release di SmartHome V6.0
    (SmartHome\_v60xxxxx.zip) ad esempio
    <https://github.com/roncoa/SmartHome/releases/download/v60beta11/SmartHome_v60beta11.zip>

  - Scompattare i file in una cartella nota.

**Download del tool FlashESP8266:**

  - Scaricare il tool per il flash da
    <https://github.com/roncoa/SmartHome/blob/master/utility/FlashESP8266.zip>

  - Scompattare i file nella cartella dove sono presenti i file .bin del
    firmware

**Flash del firmware con il tool FlashESP8266:**

  - Aprire la cartella creata precedentemente.

  - Avviare il file FlashESP8266.exe

  - Selezionare la porta COM dalla tendina “COM-Port”.

  - (Opzionale ma consigliato) Cancellare la memoria del dispositivo:
    
      - Selezionare dalla tendina “Firmware” il file “blank\_XMB.bin”
        specifico del vostro dispositivo (es. per Wemos D1mini (4M) -\>
        “blank\_4MB.bin”).
    
      - Premere sul tasto “Flash” ed attendere la fine del processo.

  - Caricare il firmware:
    
      - Selezionare dalla tendina “Firmware” il file
        “SmartHome\_v60beta10.ino.XMB.bin” specifico del vostro
        dispositivo (es. per Wemos D1mini (4M) -\>
        “SmartHome\_v60beta10.ino.4MB.bin”).
    
      - Premere sul tasto “Flash” ed attendere la fine del processo.

  - Per i dispositivi senza circuito di reset (come per esempio ESP-01)
    occorre effettuare un riavvio togliendo e rimettendo l’alimentazione
    o mettendo il pin RST a GND.

> Piccolo video dimostrativo:
> <https://www.youtube.com/watch?v=cC65IcN-Zb4&t>