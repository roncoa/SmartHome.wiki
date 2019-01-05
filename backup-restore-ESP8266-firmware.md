## Download di Esptool
Se non si dispone di una copia installata di Python 2.x o 3.x, scaricarla e installarla https://www.python.org/.

Scarica il codice sorgente di Esptool da https://github.com/espressif/esptool/releases in una cartella conosciuta.

## Installazione di Esptool
Andare alla cartella conosciuta e installa Esptool con il comando ``python setup.py install``.

## Backup firmware
Assicurarsi che il dispositivo sia in modalità di caricamento del firmware.  

Eseguire il backup del firmware corrente con il seguente comando:
```
esptool.py --port COM5 read_flash 0x00000 0x400000 image4M.bin
```
NOTA: al termine del comando, il dispositivo non è in modalità di caricamento del firmware!

### Erase firmware
Assicurarsi che il dispositivo sia in modalità di caricamento del firmware.  

Cancellare la memoria flash completa contenente il firmware con il seguente comando:
```
esptool.py --port COM5 erase_flash
```
NOTA 1: al termine del comando, il dispositivo è fuori dalla modalità di caricamento del firmware!  

NOTA 2: bastano pochi secondi per cancellare 1 M di flash.

### Upload firmware
Assicurarsi che il dispositivo sia in modalità di caricamento del firmware.  

Carica il file del firmware Tasmota scaricato * sonoff.bin * con il seguente comando:

```
esptool.py --port COM5 write_flash -fs 1MB -fm dout 0x0 sonoff.bin
```
NOTE1: When the command completes the device is out of firmware upload mode!

NOTE2: For a proper device initialization after first firmware upload power down and power up the device.

### ESPTOOL Executable (Windows & Linux)

La versione eseguibile di esptool è gestita da Ivan Grokhotkov e le versioni sono conservate in 
 
[https://github.com/igrr/esptool-ck/releases](https://github.com/igrr/esptool-ck/releases)

### Download and Install

Ai fini della semplicità, qui verrà spiegata solo la versione di Windows, ma il comando e i parametri sono gli stessi per Windows, Linux e MAC / OSX.

Scarica l'ultima versione da [https://github.com/igrr/esptool-ck/releases](https://github.com/igrr/esptool-ck/releases) ed estrae il file compresso in una posizione nota.

### Download Sonoff-Tasmota

Una volta che il dispositivo si trova in modalità di caricamento del firmware, si raccomandano i seguenti comandi per il completamento del flash del firmware.

Cancella completamente il flash con il seguente comando (sostituendo la porta COM per quella che era stata usata sul tuo computer)
`esptool -cp COM3 -cb 115200 -ce -v`

Una volta completata la cancellazione, ripristinare il dispositivo in modalità di programmazione e quindi caricare il firmware utilizzando il seguente comando

`esptool -cp COM3 -cb 115200 -bm dout -cf sonoff.bin -v`


