Language: [[en|en Hooks]], [[de|de Hooks]]

Hooks erlauben es dem Nutzer, den Funktionsumfang eines WordPress-Plugins zu erweitern. Nachfolgende Hooks sind in _Snitch_ hinterlegt und lassen sich via Code ansprechen bzw. steuern:

### snitch_cleanup_items
Steuerung der Anzahl an Einträgen, die im _Snitch_-Protokoll aufbewahrt werden sollen. Der tägliche Aufräumprozess berücksichtigt diese Zahl beim Löschen von Altdaten.

*Typ: Integer*

### snitch_inspect_request_hosts
Zu blockierende Hosts aus der Nutzer-Blacklist. Werte werden bei der Überprüfung der ausgehenden Verbindungen eingelesen und abgeglichen.

*Typ: Array*

### snitch_inspect_request_files
Zu blockierende Dateien aus der Nutzer-Blacklist. Werte werden bei der Überprüfung der ausgehenden Verbindungen eingelesen und abgeglichen.

*Typ: Array*

### snitch_inspect_request_insert_post
Aktuell _blockierte_ Verbindung mit ihren Eigenschaften (URL, Status-Code, Host, Datei, Zeile, Quelle, Status=BLOCKED, POST-Daten), die als _Snitch_-Eintrag gespeichert wird.

*Typ: Array*

### snitch_log_response_insert_post
Aktuell _genehmigte_ Verbindung mit ihren Eigenschaften (URL, Status-Code, Ausführungsdauer, Host, Datei, Zeile, Quelle, Status=AUTHORIZED, POST-Daten), die als _Snitch_-Eintrag gespeichert wird.

*Typ: Array*

***

# Sprungmarken
* [[Funktionen|de Funktionen]]
* [[Hooks|de Hooks]]
* [[Installation|de Installation]]
* [[Hinweise|de Hinweise]]
* [[Häufige Fragen|de Häufige Fragen]]
* [[Unterstützung|de Unterstützung]]
* [[Versionsverlauf|de Versionsverlauf]]