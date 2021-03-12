# Installation des M5 Stack -- Windows
Eine funktionierende Internetverbindung ist erforderlich
Es wird empfohlen, das [git repository](https://github.com/digital-codes/critical-workshops/archive/main.zip) herunterzuladen und zu entpacken.

# Installation Treiber und Software

* Für Windows: Download unseres Archivs [m5-software-w10.zip](https://cloud.ok-lab-karlsruhe.de/index.php/s/Y6Pc9Fz9yYx5KyS) entzippen
* Einmal ausführen: driver\1_ftdi\1_CDM1228_Setup.exe
* optional (nur, wenn später nötig) schau in: driver\2_dotnet driver\3_optional_CP210x
* Erzeuge dir Verknüpfungen irgendwo (Desktop?) zum Start dieser Programme:
    * `uiflow\UIFlow-Desktop-IDE.exe`
    * `m5burner\M5burner.exe`

<!--

# Treiberinstallation

## Treiber für USB2serial

Achtung: die bei M5 angegebenen Treiber funktionieren eventuell nicht, weil das Gerät/die Hardware inzwischen geändert wurde.


Die Treibersituation ist etwas unübersichtlich, da die von M5 angebotenen Treiber für Windows nicht funktionieren (sowohl der Download, als auch die Nutzung mit dem M5 ATOM). Unter Linux findet man heraus, dass dort kein CP2102, sondern von FTDI ein FT232BM verbaut ist, was die Firma wohl noch intern noch gar nicht mitbekommen hat und daher falsch dokumentiert.


```
New USB device found, idVendor=0403, idProduct=6001, bcdDevice= 5.00
New USB device strings: Mfr=1, Product=2, SerialNumber=3
Product: M5stack
Manufacturer: Hades2001
SerialNumber: 3156XXXXXX
ftdi_sio 1-4:1.0: FTDI USB Serial Device converter detected
Detected FT232BM
FTDI USB Serial Device converter now attached to ttyUSB0
```
Daher bitte zuerst mit den FTDI Treibern probieren, danach erst die weiteren:

* [FTDI D2XX Treiber Download Seite](https://ftdichip.com/drivers/d2xx-drivers/)
   * 2021-03-10 ist aktuell: [x64 (64-bit) v.2.12.28](https://www.ftdichip.com/Drivers/CDM/CDM%20v2.12.28%20WHQL%20Certified.zip)
* Treiber für ESP8266 V2 (CP2102) for Windows
    * [Windows 10](https://www.silabs.com/documents/public/software/CP210x_Universal_Windows_Driver.zip) - Windows 10 should be able to automatically download these
    * [Windows 7/8/8.1](https://www.silabs.com/documents/public/software/CP210x_Windows_Drivers.zip) - 32-bit version - **not** supporting 64-bit version OS
    * [~~CP210x Treiber via m5stack~~ (dysfunktionaler Link 2021-03-10)](https://m5stack.oss-cn-shenzhen.aliyuncs.com/resource/drivers/CP210x_VCP_Windows.zip)
    * CP210x-Treiber entpacken und installieren:
        * CP210xVCPInstaller_x64_v6.7.0.0 für Win10x64
        * CP210xVCPInstaller_x86_v6.7.0.0 für Win10x32
        * CP210xVCPInstaller_Win7_v5.40.24 für Win7
    * Überprüfen, ob der Treiber korrekt installiert wurde und COM-Port notieren
        * <SUPER/WIN+R> und `devmgmt.msc` eingeben, OK klicken (Gerätemanager aufrufen), *Verbindungen (COM & LPT)* anklicken und die Nummer des COM-Ports des seriellen USB-Anschlusses überprüfen.
        * Wenn einen Fehler angemerkt ist (z. B. Gerät kann nicht gestartet werden, Fehler Coder: 10 etc.), kann die Installation eines alternativen Treibers das Problem lösen. Dazu den [Treiber (FTDI CDM)] (https://www.ftdichip.com/Drivers/CDM/CDM21228_Setup.zip) herunterladen.
        * Nach der Installation muss auch hier der COM-Port im Gerätemanager herausgesucht werden


# Installation von M5Burner und UIFlow

M5 Burner spielt die Basissoftware auf den ATOM, mit UIFlow werden kleine Programme geschrieben, die sich dann auf dem ATOM ausführen lassen.

## M5Burner


* Direktlink (2021-03-11): [M5Burner](https://static-cdn.m5stack.com/resource/software/M5Burner.zip)
    * ansonsten: Download der benötigten Software von der [M5 Download Seite](https://m5stack-store.myshopify.com/pages/download)
* Entpacken und starten Sie den m5Burner
    * Möglicherweise benötigen Sie MS *.net Framework* 3.5; Windows 10 installiert es normalerweise automatisch, falls nicht, verwenden Sie diesen [Link](https://download.microsoft.com/download/2/0/E/20E90413-712F-438C-988E-FDAA79A8AC3D/dotnetfx35.exe), um die Software herunterzuladen und zu installieren.

-->

### Firmware installieren (einmalig)

Um den ATOM mit der benötigten Basis-Software (Firmware) auszustatten, nutzen Sie den M5Burner

* Starten Sie M5Burner.exe
* Klicken Sie in der linken Menüleiste auf *ATOM*. 
* Im mittleren Bildschirm sehen Sie UIFLOW(Matrix) und UIFLOW(lite), klicken Sie auf *Download* im UIFLOW(Matrix) Panel und warten Sie, bis die Firmware vollständig heruntergeladen ist
* COM-Port wählen und die Baudrate (115200 oder 750000) - in der oberen Menüleiste
* *BURN* drücken, um das Firmware-Image zu schreiben
    * WLAN Zugang wird abgefragt (SSID = Name, Passwort)
        * unter *Configuration* können Sie die Zugangsdaten Ihres lokalen WLANs später noch ändern
* *Burn Successfully* Meldung: der Flash-Vorgang ist abgeschlossen
* *COM Monitor*: mit dem COM Monitor können Sie Nachrichten des ATOM lesen, bitte einmal starten
    * drücken Sie Reset (an der Seite) und kopieren bzw. notieren Sie sich den APIKEY
    * Print-Ausgaben ihrer Programme können Sie später hier verfolgen
    * die Ausgabe möglichst immer wieder beenden
        * nur ein Programm kann die serielle Schnittstelle nutzen: wenn Sie in UIFlow arbeiten und Programme raufladen, sollte beim m5burner der Monitor aus sein

```
[...]
       _  __ _               
 _   _(_)/ _| | _____      __
| | | | | |_| |/ _ \ \ /\ / /
| |_| | |  _| | (_) \ V  V / 
 \__,_|_|_| |_|\___/ \_/\_/  

APIKEY: YOURAPIKEY
MicroPython d8113bc60-dirty on 2021-01-22; M5Stack with ESP32
Type "help()" for more information.
>>> 
```

* Drücken Sie die Taste *schließen* und beenden Sie das Programm

## UIFlow-Desktop-IDE

<!--
### Installation UIFlow

* Direktlink (2021-03-11): [UIFlow-Desktop-IDE](https://static-cdn.m5stack.com/resource/software/UIFlow-Desktop-IDE.zip)

### Nutzung UIFLow

-->

* Starten Sie die UIFlow-Desktop-IDE.exe
* Wählen Sie den entsprechenden COM-Port aus, das Gerät (das mit den Punkten im Viereck), Ihre bevorzugte Sprache und das Farb-Design und drücken Sie den OK-Button
* Das Programm startet und Sie sollten oben rechts die Meldung *connected* sehen
* Importiere ein Beispiel (\*.m5f Datei)
    * Am unteren Rand der UIFLow-Desktop-IDE sehen Sie ein kleines Menü, das den COM-Port anzeigt 
    * Klicken Sie auf das kleine Ordnersymbol, um eine \*.m5f-Datei zu importieren
    * Der Explorer öffnet sich, Sie können die aus dem critical-workshops git repo auswählen
        * Navigieren Sie im Explorer-Fenster zu critical-workshops-main\tvoc\ und wählen Sie *example1.m5f* und klicken Sie auf den OK-Button
        * Wenn ein Java-Script-Fehlerfenster erscheint, ignorieren Sie es, indem Sie auf die OK-Schaltfläche klicken.
    * Um den Code in den M5Stack zu schreiben, klicken Sie auf die kleine Schaltfläche, rechts neben der Import-Schaltfläche im unteren Menü.
    * Das Programm informiert Sie oben rechts, ob alles korrekt übertragen wurde. 
    * Ihr M5Stack zeigt eine Linie in abwechselnden Farben von Magenta und Grün an. 

## Soft-Reset des Gerätes, USB Modus

* Klicken und halten Sie die schwarze Bildschirmtaste (ganzer Bildschirm), dann drücken Sie kurz die kleine graue Taste an der Seite (Reset)
* Während die Bildschirm-LED blau leuchtet, lassen Sie die Bildschirmtaste los (Sie befinden sich im USB-Modus)
* Sie können nun wieder *.m5f-Dateien* von der UIFlow-Desktop-IDE hochladen 

---