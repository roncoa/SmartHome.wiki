## Download SmartHome 
- Scaricare l'ultima release di _SmartHome_ (SmartHome_vxx.zip) da https://github.com/roncoa/SmartHome/releases. 
- Dalla stessa release, scaricare anche le librerie (libraries.zip). 

#### Installazione sorgenti SmartHome
- Scompattare il file SmartHome_vxx.zip in una cartella nota (preferibilmente all'interno dell cartella *sketchbook*,che di solito è in Documenti/Arduino).

#### Installazione librerie
- Scompattare il file libraries.zip nella cartella *sketchbook/libraries* (che di solito è in Documenti/Arduino/libraries).



## Compilare SmartHome
Aprire Arduino IDE e selezionare il file *SmartHome_vxx.ino* dalla cartella dove sono stati scompattati i sorgenti.
- Compilare SmartHome con ``Sketch`` - ``Verifica/Compila``.

## Caricamento di SmartHome sul dispositivo
Arduino IDE utilizza l'interfaccia seriale per caricare il firmware sul dispositivo. Su Windows queste interfacce sono denominate COM1, COM2 ecc. Su Linux queste interfacce sono chiamate /dev/ttyUSB0, /dev/ ttyUSB1 ecc.
Prima di utilizzare l'upload di Arduino IDE, assicurarsi di sapere a quale interfaccia seriale è collegato il dispositivo.

### Mettere il dispositivo in modalità di caricamento firmware
Quando si esegue un caricamento del firmware, utilizzare l'alimentazione fornita dall'interfaccia seriale (tipo FTDI).

- Mettere il dispositivo in modalità di caricamento firmware collegando il pin GPIO0 a GND.
- Collegare l'interfaccia seriale del PC al dispositivo mentre GPIO0 è a GND.


### Eseguire il caricamento seriale
- Selezione la porta seriale corretta nell'IDE di Arduino tramite ``Strumenti`` - ``Porta: "COMx" ``.
- Caricare il firmware compilato con `` Sketch`` - ``Carica``.

NOTA: per l'inizializzazione corretta del dispositivo dopo il primo caricamento del firmware, spegnere e accendere il dispositivo.


