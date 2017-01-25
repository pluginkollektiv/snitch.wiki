* _Snitch_ überwacht nur den Datenverkehr, der über [WordPress HTTP API](http://codex.wordpress.org/HTTP_API) abgewickelt wird. Anderweitige Verbindungsversuche werden ignoriert.
* Blockierung einzelner Domains und/oder Dateien in _Snitch_ kann die Funktionsweise der betroffenen WordPress-Anwendungen beeinträchtigen.
* Ausschließlich Blog-Administratoren verfügen über die Berechtigung, die _Snitch_-Verbindungsübersicht aufzurufen.
* Mithilfe von WordPress-Konstanten [WP_HTTP_BLOCK_EXTERNAL](https://dominikschilling.de/195/wordpress-konstanten/#WP_HTTP_BLOCK_EXTERNAL) und [WP_ACCESSIBLE_HOSTS](https://dominikschilling.de/195/wordpress-konstanten/#WP_ACCESSIBLE_HOSTS) kann der Datenverkehr aus WordPress heraus vollständig deaktiviert oder punktuell freigegeben werden.

---

Weiter zu: [[Häufige Fragen|Häufige-Fragen]]