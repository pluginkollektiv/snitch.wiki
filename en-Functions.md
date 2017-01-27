Language: [[en|en Functions]], [[de|de Funktionen]]

Any connection to the "outside" made via the WordPress interface are collected by *Snitch* in the form of a table which is accessible to WordPress administrators. The plugin splits the properties of logged connections into sortable columns.

### Columns with connection data
* **Destination**  
Internet address that has been called from WordPress.

* **File**  
Script file that has initiated the actual connection setup. Snitch places the affected line number after the double point to be able to start the search for the reference. Bonus: *Snitch* tries to assign the affected script file to a theme or plugin.

* **State**  
Current state of the connection: *authorized* or *blocked*. *Snitch* entries can be grouped by state in the selection box above the list.

* **Code**  
Status code which was received as a response when the connection was established. Thus the status code *200* means a successful connection. Incorrect connection attempts are signaled by Snitch using the status code _-1_.

* **Duration**  
Execution duration in seconds. Practical value for locating performance bottlenecks.

* **Time**  
Time of logging.

* **Data**  
If an outgoing connection is provided with POST variables, *Snitch* buffers these values and displays them by clicking on the button.

### Block connections
The *Destination* and *File* columns have a mouseover link to block future connections by pattern:

* _Block this host_
Blocks all connections to selected domain
* _Block this file_
Blocks all connections from the file

Nach dem Klick auf einen der Links befördert _Snitch_ die Domain bzw. Datei in die interne Blacklist und wendet die aktualisierte Regel bei der nächsten Kommunikation an. Übrigens markiert _Snitch_ alle Verbindungen innerhalb der Liste in Orange, wenn sie den Regeln der Blacklist entsprechen. Blockierte Verbindungen bekommen einen leicht roten Hintergrund zugewiesen.

### Release connections
Bereits abgewiesene oder erst zum Blockieren markierte Verbindungen in Orange-gefärbten Spalten lassen ihre Aktion invertieren, sprich die Regel aus der Blacklist wieder entfernen. Die Ausführung dieser Aktion findet ebenfalls über einblendbare Links statt. Nach dem Klick wechselt sich die Spaltenmarkierung auf Grün und bedeutet: Verbindungsmuster vom Regelwerk nicht länger erfasst.

### Delete connections
_Snitch_-Einträge können via Plugin-Schaltfläche _Protokoll leeren_ gefahrlos löschen. Dieser Vorgang hat keinerlei Beeinträchtigungen auf die Funktionsweise des Plugins: Angelegte *Snitch*-Regel zu blockierten Inhalten (Domains bzw. Dateien) bleiben weiterhin bestehen und sind aktiv.

Das Firewall-Plugin verfügt über eine automatische Bereinigung des Datenbestandes, sodass maximal 200 Einträge aufbewahrt werden. Auf diese Weise soll die Datenbank geschont werden. Mithilfe des Plugin-Filters [[snitch_cleanup_items|en Hooks]] kann die Länge des Protokolls benutzerdefiniert justiert werden.

***

# Jumping marks
* [[Functions|en Functions]]
* [[Hooks|en Hooks]]
* [[Installation|en Installation]]
* [[Notes|en Notes]]
* [[FAQ|en FAQ]]
* [[Donate|en Donate]]
* [[Changelog|en Changelog]]