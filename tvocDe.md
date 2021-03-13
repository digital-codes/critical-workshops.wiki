**Achtung: hier steckt noch sehr viel "Google Translate" drin!!!

## Aufbau
Das Sensor-Setup erfordert 4 Komponenten plus Kabel.
Vermutlich werden wir eine kleine Plattform für die Montage der Sensoren bereitstellen.
Falls das nicht geht, wird unser Aufbau etwas unordentlicher sein, wie unten zu sehen. Es sollte jedoch gleich funktionieren.

[[/images/tvoc/setup1.jpg]]

### Mikrocontroller
ESP32-basiertes Entwicklungskit [Atom Matrix] (https://m5stack.com/products/atom-matrix-esp32-development-kit)

### TVOC-Sensor
TVOC / eCO2-Gassensoreinheit [SGP30] (https://m5stack.com/products/tvoc-eco2-gas-unit-sgp30)

### Temperatursensor
Temperatur und Luftdruck [BMP280] (https://m5stack.com/collections/m5-unit/products/barometric-pressure-unitbmp280)

### I2C Hub
Um alles miteinander zu verbinden, benötigen wir den [Hub] (https://wiki.seeedstudio.com/Grove-I2C_Hub/).

### Kabel
Wir benötigen 3 Kabel, um Sensoren und Controller mit dem Hub zu verbinden. Sie haben unterschiedliche Länge, aber im Wesentlichen die gleiche Funktion.

Wir benötigen auch einen USB-Anschluss, um den Atom an Ihren Computer anzuschließen.

## Software
Wir müssen ein Programm schreiben, um dem Mikrocontroller (dem *atom*, erinnerst du dich?) zu sagen, wie er die Sensorwerte lesen und wie er uns die Ergebnisse anzeigen soll.

Um dies zu erreichen, benötigen wir einige Werkzeuge, wie unten gezeigt:

[[/images/tvoc/swarch.jpg]]

Von links nach rechts gegen den Uhrzeigersinn:
 * Der Atom und die Sensoren
 * Ihr Computer, der mit einem USB-Kabel an den atom angeschlossen ist
   * Ihr Computer muss ein Programm namens *M5Burn* ausführen, das einige grundlegende Dinge mit dem Atom über das USB-Kabel erledigt.
   * Ihr Computer muss auf dem M5Stack-Server eine Webseite mit dem Namen [*UIFlow*](https://flow.m5stack.com/) öffnen, auf der Sie das Programm für das Atom schreiben können. UIFlow stellt auch eine Verbindung zu Ihrem Atom her - nicht über USB, sondern direkt über das Internet. Dies ist der Grund, warum Ihr Atom auch eine Verbindung zum Internet herstellen muss. Sie müssen es also mit Ihren drahtlosen Anmeldeinformationen versehen. Dies geschieht mit M5Burn. **Klingt kompliziert?** Wir sind da, um zu helfen. Und es gibt eine Alternative mit USB (siehe weiter unten)
 * Der M5Stack-Server bietet Ihnen eine Liste aller Funktionen Ihres Sensorsystems und deren Verwendung. Es kümmert sich auch darum, **Ihr Programm** in ein für den Mikrocontroller geeignetes Format zu übersetzen: Computer lesen Zahlen, während Menschen Buchstaben und Wörter - oder Bilder - lesen.

Falls Sie noch nie ein Programm geschrieben haben: Haben Sie keine Angst! Auf unserer *einfachen Strecke* wird es einfacher als Sie vielleicht denken.

Falls Sie bereits mit Arduino oder ähnlichen Dingen vertraut sind: Ja, es gibt auch eine Überholspur. Gehen Sie zur [kurzen Einführung](#Kurze Einführung), nachdem Sie den Abschnitt [Downloads](#Software-Downloads) erledigt haben.

### Software-Downloads
Die [Download-Seite](https://m5stack.com/pages/download) von M5Stack bietet einige Programme für alle wichtigen Plattformen (Windows, MacOS und Linux):

[[/images/tvoc/m5downs.png]]

Wir benötigen M5Burner. Bitte laden Sie die Version für Ihr Betriebssystem herunter und installieren Sie sie. Möglicherweise benötigen Sie auch den CP2104-Treiber (wahrscheinlich nicht unter Linux). Dies ist alles, was Sie brauchen, wenn Sie dem *einfachen Weg* folgen.

Die UIFlow-Desktop-IDE entspricht dem M5Stack-Server, sodass Sie die Entwicklungsumgebung direkt auf Ihrem Computer ausführen können. Diese Methode werden wir bevorzugt verwenden, da wir dann nicht unbedingt eine WiFi Verbindung für den Controller benötigen.

Arduino-IDE ist eine völlig andere Art von Werkzeug. Während das Atom in Bezug auf das physikalische Layout kein Arduino ist, ist es weitgehend softwarekompatibel. Die M5Stack-Bibliothek ermöglicht Ihrer Arduino-IDE den Zugriff auf alle Funktionen des Atoms und der Sensoren. Kein *Blockly* und kein *Python* - aber darüber haben wir noch nicht gesprochen.

### Ausführliche Einführung
... noch nicht geschrieben ...


### Kurze Einführung
Alle Controller, die vom ZKM verschickt wurden, sind bereits mit dem Startprogramm ausgerüstet. Es kann aber vorkommen, das beim Programmieren etwas schief geht und wir dann mit M5Burner diese Ausgangskonfiguration wieder herstellen müssen. 

Zum Start packen wir alle Komponenten aus und verbinden Kontroller, Sensoren und den I2C Hub über die mitgelieferten Kabel. Diese 4-farbigen Kabel sind zwar unterschiedlich lang, aber sonst gleich. Man muss also nicht aufpassen, welches Kabel in welcher Schachtel war.

Das schwarze USB Kabel wird mit dem Computer verbunden und dann neben das I2C Kabel in den Controller gesteckt. Danach sollten alle LEDs am 
Controller rot leuchten.

[[/images/tvoc/appBoot.jpg]]

Seitlich am Controller ist ein ausgeklinkter Schalter. Beim Drücken wird der Controller neu gestartet. Das ist der Reset-Knopf.

[[/images/tvoc/resetSwitch.jpg]]

Die gesamte Fläche mit den LEDs ist ebenfalls ein Drucktaster. Man fühlt und hört den Click beim Drücken.

[Click-Video](https://raw.githubusercontent.com/wiki/digital-codes/critical-workshops/images/tvoc/click.m4v)

Der Controller kann in 3 Betriebsarten starten

  * Netzwerk Mode - zur Verbindung mit UIFlow im Internet
  * USB Mode - zur Verbindung mit UIFlow per USB
  * Anwendungsmode - Started die zuletzt programmierte Anwendung

Wenn wir die Controller normal einschalten - also das USB Kabel stecken, starten sie im Anwendungsmode. 
Ohne besondere Programmierung der LEDs werden dabei alle LEDs auf rot geschaltet, siehe oben.

Wenn Sie auf den LED Taster drücken (und gedrückt lassen) und dabei kurz auf den Reset Knopf, wechselt der Controller in einen
Auswahlmodus, was durch Farbwechsel grün - blau - gelb/violett angezeigt wird. 

<video width="320" height="240" controls>
  <source src="https://raw.githubusercontent.com/wiki/digital-codes/critical-workshops/images/tvoc/selectUsbStart.m4v" type="video/mp4">
</video>

[Select-Video](https://raw.githubusercontent.com/wiki/digital-codes/critical-workshops/images/tvoc/selectUsbStart.m4v)

Der Zeitpunkt, zu dem Sie den LED Taster loslassen, bestimmt dann die weitere Betriebsart. Zur Arbeit mit UIFlow im USB Modus müssen
wir bei **blau** loslassen. Das LED Feld bleibt dann auch blau. Falls nicht, war es zu schnell oder zu langsam - bitte nochmal versuchen.

Wenn die LEDs blau leuchten, können Sie die UIFlow IDE starten. Wählen Sie die richtige "COM" Schnittstelle und den Controller links in der 
zweiten Reihe, das ist der Atom Matrix. 

[[/images/tvoc/m5flow1.png]]

Aber was ist die *"COM" Schnittstelle*? 
Je nach Rechner und Betriebssystem wird die USB Verbindung zum Controller entweder sofort gefunden, oder nicht. Dann muß noch ein zusätzliches Programm installiert werden, der CP2104 Treiber, wie oben angegeben. Wenn das erledigt ist, sollte im AUswahlfeld bei "COM" 
etwas zu finden sein. Ggf muss man verschiedene Einstellungen testen, auf "Refresh" clicken und schauen, ob "Connected" angezeigt wird (beides links unten im UIFlow Fenster)

[[/images/tvoc/m5connected.png]]

Wenn "Connected" angezeigt wird, sind Sie bereit, das erste Programm auf den Controller zu laden. Ein Beispielprogramm findet sich im Repository an [dieser Stelle](https://github.com/digital-codes/critical-workshops/blob/main/tvoc/example1.m5f) (*rechts klicken zum Herunterladen*).

Laden Sie das Programm auf den Rechner und öffnen Sie es mit UIFlow über das Menü oben rechts: *Open*

[[/images/tvoc/example1.png]]

Das Programm wird dann auf den Controller geladen, auch über das Menü oben recht mit *Download*. Danach sollte es auf dem Controller 
ausgeführt werden wie [hier zu sehen](https://raw.githubusercontent.com/wiki/digital-codes/critical-workshops/images/tvoc/example1.m4v)

Alles weitere machen wir im Workshop.

Examples:
loop + sleep: example1
Sensor loop, nested + elsif
Sensor loop with variable
Sensor network, needs wifi settings and token

uiflow: (re)start AFTER driver installation
mac: installation rights (settings)
black after download: reset/reconnect usb + bootSelect action => blue
  * probably due to invalid network config

