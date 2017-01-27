Language: [[en|en Functions]], [[de|de Funktionen]]

Jede über die WordPress-Schnittstelle hergestellte Verbindung nach „Außen“ sammelt *Snitch* in Form einer Tabelle, die WordPress-Administratoren zugänglich ist. Die Eigenschaften protokollierter Verbindungen teilt das Plugin in sortierbare Spalten auf.

### Spalten mit Verbindungsdaten
* **Ziel-URL**  
Internet-Adresse, die aus WordPress heraus aufgerufen wurde.

* **Herkunftsdatei**  
Skript-Datei, die den eigentlichen Verbindungsaufbau initiiert hat. Nach dem Doppelpunkt platziert Snitch die betroffene Zeilennummer, um mit der Recherche der Fundstelle starten zu können. Bonus: _Snitch_ versucht, die betroffene Skript-Datei einem Theme oder Plugin zuzuordnen.

* **Zustand**  
Aktueller Zustand der Verbindung: _autorisiert_ oder _blockiert_. In der Auswahlbox oberhalb der Liste lassen sich _Snitch_-Einträge nach Zustand gruppieren.

* **Status**  
Status-Code, der bei aufgebauter Verbindung als Antwort empfangen wurde. So bedeutet der Status-Code _200_ einen erfolgreichen Verbindungsaufbau. Fehlerhafte Verbindungsversuche signalisiert Snitch mithilfe des Status-Codes _-1_.

* **Dauer**  
Ausführungsdauer der Verbindung in Sekunden. Praktischer Wert für die Lokalisierung von Performance-Flaschenhälsen.

* **Zeit**  
Zeitpunkt der Protokollierung.

* **Daten**  
Wurde eine ausgehende Verbindung mit POST-Variablen versehen, speichert _Snitch_ diese Werte zwischen und stellt sie per Klick auf die Schaltfläche dar.

### Blockieren der Verbindungen
Die Spalten _Ziel-URL_ und _Herkunftsdatei_ verfügen jeweils über einen Mouseover-Link zum Blockieren der zukünftigen Verbindungen nach Muster:

* _Zugriffe auf diese Domain blockieren_  
Blockiert alle Verbindungen zu ausgewählter Domain
* _Zugriffe aus dieser Datei blockieren_  
Blockiert alle Verbindungen aus der Datei

Nach dem Klick auf einen der Links befördert _Snitch_ die Domain bzw. Datei in die interne Blacklist und wendet die aktualisierte Regel bei der nächsten Kommunikation an. Übrigens markiert _Snitch_ alle Verbindungen innerhalb der Liste in Orange, wenn sie den Regeln der Blacklist entsprechen. Blockierte Verbindungen bekommen einen leicht roten Hintergrund zugewiesen.

### Freigabe der Verbindungen
Bereits abgewiesene oder erst zum Blockieren markierte Verbindungen in Orange-gefärbten Spalten lassen ihre Aktion invertieren, sprich die Regel aus der Blacklist wieder entfernen. Die Ausführung dieser Aktion findet ebenfalls über einblendbare Links statt. Nach dem Klick wechselt sich die Spaltenmarkierung auf Grün und bedeutet: Verbindungsmuster vom Regelwerk nicht länger erfasst.

### Löschen der Verbindungen
_Snitch_-Einträge können via Plugin-Schaltfläche _Protokoll leeren_ gefahrlos gelöscht werden. Dieser Vorgang hat keinerlei Beeinträchtigungen auf die Funktionsweise des Plugins: Angelegte *Snitch*-Regel zu blockierten Inhalten (Domains bzw. Dateien) bleiben weiterhin bestehen und sind aktiv.

Das Firewall-Plugin verfügt über eine automatische Bereinigung des Datenbestandes, sodass maximal 200 Einträge aufbewahrt werden. Auf diese Weise soll die Datenbank geschont werden. Mithilfe des Plugin-Filters [[snitch_cleanup_items|de Hooks]] kann die Länge des Protokolls benutzerdefiniert justiert werden.

***

# Sprungmarken
* [[Funktionen|de Funktionen]]
* [[Hooks|de Hooks]]
* [[Installation|de Installation]]
* [[Hinweise|de Hinweise]]
* [[Häufige Fragen|de Häufige Fragen]]
* [[Unterstützung|de Unterstützung]]
* [[Versionsverlauf|de Versionsverlauf]]