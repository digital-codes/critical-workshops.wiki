## Willkommen beim "critical-workshops" Wiki

**English version: [this](Welcome) way**

*Bitte beachten Sie: es gibt noch einige automatisch übesetzte Abschnitte. Wenn Sie bei der Verbesserung helfen wollen, freuen wir uns über Ihren PR!*

Wir planen eine Reihe von Workshops zu verschiedenen Themen im Zusammenhang mit Ausstellungen am ZKM, z.B. [**Critical-Zones**](https://critical-zones.zkm.de/) und [**Biomedien**](https://zkm.de/de/ausstellung/2021/12/biomedien).

## Achtung
Ab 2026 werden die Sensoren mit der [Web-Oberfläche](https://flow.m5stack.com) und der "seriellen" Verbindung über das USB Kabel angesteuert. Wählt die Version 1.0 auf der Startseit der Weboberfläche und den Controller Atom-Matrix im "Settings" Menu. Dort kann auch die Sprache eingestellt werden. Die EIngabe eines API-Keys dort ist nicht mehr notwendig.
Die Benutzung ist nur mit dem Chrome Browser (oder Edge auf Windows) möglich.

### Umgebungssensoren
sind das erste Thema. Es werden zwei Arten von Sensoren verwendet, ein Sensor, der die gesamten [flüchtigen organischen Verbindungen](https://de.wikipedia.org/wiki/Fl%C3%BCchtige_organische_Verbindungen) (*tvoc*, dies ist auch das Kürzel für den Workshop hier im Wiki) in der Raumluft misst, und ein Luftdruck- und Temperatursensor (Baro).

Während des Workshops verwenden wir nur einen Parameter von jedem der Sensoren
 * CO2 aus tvoc
 * Temperatur von Baro

Sie können die Messreihe später selbst erweitern.

Der CO2-Wert wird nicht vom *tvoc* direkt gemessen, sondern aus den anderen Werten abgeleitet, die er erfasst. Daher wird er auch als [*eCO2*](https://en.wikipedia.org/wiki/Carbon_dioxide_sensor#Estimated_CO2_sensor) bezeichnet. Echte CO2-Messsensoren sind aufgrund des komplizierteren internen Aufbaus (Laserdioden usw.), der für das [*NDIR*](https://de.wikipedia.org/wiki/Nichtdispersiver_Infrarotsensor)-Verfahren erforderlich ist, viel teurer.

Die Workshop-Reihe 2022 hat am 15. Januar 2022 begonnen. Bitte überprüfen Sie das genaue Datum und die Registrierung im ZKM-Kalender.

Anleitungen und weitere Infos finden Sie [hier](tvocDe)

