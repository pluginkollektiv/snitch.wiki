Language: [[en|en Hooks]], [[de|de Hooks]]

Hooks allow the user to extend the functionality of a WordPress plugin. The following hooks are deposited in *Snitch* and can be addressed or controlled via code:

### snitch_cleanup_items
Controls the number of entries to be kept in the *Snitch* log. The daily clearing process considers this number when deleting old data.

*Type: Integer*

### snitch_inspect_request_hosts
Zu blockierende Hosts aus der Nutzer-Blacklist. Werte werden bei der Überprüfung der ausgehenden Verbindungen eingelesen und abgeglichen.

*Type: Array*

### snitch_inspect_request_files
Zu blockierende Dateien aus der Nutzer-Blacklist. Werte werden bei der Überprüfung der ausgehenden Verbindungen eingelesen und abgeglichen.

*Type: Array*

### snitch_inspect_request_insert_post
Aktuell _blockierte_ Verbindung mit ihren Eigenschaften (URL, Status-Code, Host, Datei, Zeile, Quelle, Status=BLOCKED, POST-Daten), die als _Snitch_-Eintrag gespeichert wird.

*Type: Array*

### snitch_log_response_insert_post
Aktuell _genehmigte_ Verbindung mit ihren Eigenschaften (URL, Status-Code, Ausführungsdauer, Host, Datei, Zeile, Quelle, Status=AUTHORIZED, POST-Daten), die als _Snitch_-Eintrag gespeichert wird.

*Type: Array*

***

# Jumping marks
* [[Functions|en Functions]]
* [[Hooks|en Hooks]]
* [[Installation|en Installation]]
* [[Notes|en Notes]]
* [[FAQ|en FAQ]]
* [[Donate|en Donate]]
* [[Changelog|en Changelog]]