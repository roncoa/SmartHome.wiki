## Download SmartHome 
- Scaricare l'ultima versione di _SmartHome_ da https://github.com/roncoa/SmartHome/releases e scomprimerla in una cartella. 
- Scaricare anche le librerie (libraries.zip). 


#### Per tutte le versioni
- Copiare tutto il contenuto dalla cartella *libraries* nella cartella *sketchbook/libraries* (di solito è in Documenti/Arduino/libraries).
- Per quanto riguarda la mancanza di file di intestazione e / o librerie durante la compilazione degli utenti, è possibile che la cartella della libreria si trovi nel posto sbagliato. Questo problema può verificarsi se hai installato il tuo IDE Arduino in un ambiente virtuale. Ciò è emerso dopo alcuni test (6) di un'installazione in `VM-Ware Workstation 14 Pro - 14.1.1 build-7528167` con non tutti gli aggiornamenti correnti di VM-Ware. La cartella della libreria è stata collocata in ** / portable / libraries ** e non in ** / portable / sketchbook / library **. Non possiamo dire perché ciò accada ma c'è la possibilità. Quindi per favore controllalo quando ricevi errori di compilazione con i file di intestazione e / o le librerie mancanti. Dopo aver aggiornato VM-Ware e una nuova installazione di Arduino IDE 1.8.8 il problema era sparito. L'installazione di Arduino IDE 1.8.8 su Windows 7 pro è stata ok al 100% senza alcun problema.
- Copia la cartella del codice sorgente della release Tasmota * sonoff * nel tuo * sketchbook *.
- Nota: la tua posizione * sketchbook * può essere trovata nelle preferenze IDE di Arduino, l'impostazione predefinita su Mac è `` ~ / Documents / Arduino``.

## Configure Arduino IDE

- Select ``Tools`` and verify the following settings for **All Tasmota devices**.

#### ESP8266 Board version 2.3.0:

<img src="https://github.com/arendst/arendst.github.io/blob/master/media/arduinoide230b.png" width="300" />

#### ESP8266 Board version 2.4.0:

<img src="https://github.com/arendst/arendst.github.io/blob/master/media/arduinoide2b.png" width="300" />

#### ESP8266 Board version 2.4.1:

<img src="https://github.com/arendst/arendst.github.io/blob/master/media/arduinoide241b.png" width="300" />

#### ESP8266 Board version 2.4.2:

<img src="https://github.com/arendst/arendst.github.io/blob/master/media/arduinoide242b.png" width="300" />

### Optional: Prepare for OTA upload
Tasmota release Source code provides scripts to be installed in the Arduino IDE and your webserver to copy the compiled binary to your webserver. This webserver can then provide the firmware via OTA to the device.

- If not available install PHP on your webserver and copy the Tasmota release Source code folder *api* to the root of your webserver.
- If not already done in the previous steps replace in Arduino IDE folder *portable\packages\esp8266\hardware\esp8266\2.3.0* file *boards.txt* with the Tasmota Source code file *arduino\version 2.3.0\boards.txt*.
- Replace in Arduino IDE folder *portable\packages\esp8266\hardware\esp8266\2.3.0* file *platform.txt* with the Tasmota Source code file *arduino\version 2.3.0\platform.txt*.
- Copy from the Tasmota release Source code folder *arduino* file *espupload.py* to Arduino IDE folder *portable\packages\esp8266\hardware\esp8266\2.3.0\tools* and change in the script HOST_ADDR to point to your webserver ip address.

After restarting your Arduino IDE you now have an extra option for ``Tools`` - ``Upload Using: "OTA_upload"``.

## Compile Tasmota
Open Arduino IDE and select file *sonoff.ino* from your *sketchbook\sonoff* folder.

- Compile Tasmota with ``Sketch`` - ``Verify/Compile``.

## Upload Tasmota to device
Arduino IDE uses the serial interface to upload the firmware to your device. On Windows these interfaces are named COM1, COM2 etc. On Linux these interfaces are called /dev/ttyUSB0, /dev/ttyUSB1 etc.

In the following commands I use COM5 as an example.

Before using Arduino IDE upload make sure you know to which serial interface name your device is connected to. 

### Put device in firmware upload mode
When performing a firmware upload do **not connect the device to AC** but use the power supply provided by your (FTDI type) serial interface.

- Put the device in firmware upload mode by grounding pin GPIO00 while applying power.

Grounding pin GPIO00 can often be achieved by pressing button 1 on the Sonoff device or using a wire between GPIO00 and Gnd if the button is not available. Deviations may apply.

- Connect the serial interface of your PC to the device while GPIO00 to Gnd.

### Perform serial upload
- Make the correct serial interface selection in the Arduino IDE via ``Tools`` - ``Port: "COM5"``.
- Upload the compiled firmware with ``Sketch`` - ``Upload``.

NOTE: For a proper device initialization after first firmware upload power down and power up the device.

## Optional: Upload Tasmota to OTA server
If a webserver is available you can upload the compiled firmware using optional scripts and prepare it for OTA download by any Tasmota device using the MQTT ``upgrade 1`` or ``upgrade 5.1.2`` command.

- Make sure that ``Tools`` - ``Upload Using: "OTA_upload"`` is selected.
- Upload the compiled firmware to the OTA server with ``Sketch`` - ``Upload``.

