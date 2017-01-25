Language: [[en|en FAQ]], [[de|de Häufige Fragen]]

### Snitch erzeugt sehr viele Datenbank-Einträge
_Snitch_ wurde konzipiert, um jede ausgehende Verbindung in WordPress zu protokollieren. Läuft die Datenbank schnell voll, sollte man sich als Blog-Betreiber fragen: Warum eigentlich? Warum kommuniziert mein WordPress samt Plugins so oft nach Außen, dass die Datenbanktabelle voll läuft? Geht denn wirklich alles mit rechten Dingen zu und muss diese Kommunikation wirklich sein?

Zur Erinnerung: _Snitch_ soll helfen, die WordPress-Performance zu erhöhen, indem Verbindungen als Flaschenhälse erkannt und aufgezeigt werden. Die Aufgabe des Blog-Administrators ist es, die Quelle der Ursache (Plugin, Theme, etc.) zu eliminieren.

_Snitch_ sorgt automatisch dafür, dass in der Datenbank nicht mehr als 200 Einträge aufbewahrt werden. Sollte es dennoch notwendig sein, _Snitch_-Einträge aus der Datenbank händisch zu entfernen, helfen zwei smarte Datenbank-Befehle:

```sql
DELETE FROM `wp_postmeta` WHERE `post_id` IN ( SELECT `ID` FROM `wp_posts` WHERE `post_type` = 'snitch' )
DELETE FROM `wp_posts` WHERE `post_type` = 'snitch'
```


### Tabelle mit Snitch-Einträgen ist fehlerhaft dargestellt
Das liegt an der Tatsache, dass andere WordPress-Erweiterungen ihre Stylesheets fälschlicherweise auf jeder Seite des Administrationsbereiches einbinden. Diese Einbindung auf „fremden“ Seiten ruiniert die Darstellung „benachbarter“ Plugins. In solchen Fällen lohnt sich, Plugins zwecks Fehlersuche nach und nach zu deaktivieren.


### Werden Verbindungen im Front-End überwacht?
_Snitch_ schreibt jede Verbindung mit, die den Blog über [WordPress HTTP API](http://codex.wordpress.org/HTTP_API) (interne WordPress-Schnittstelle für Datenkommunikation) verlässt. Das betrifft sowohl Back-End wie Front-End einer WordPress-Installation.


### Warum listet Snitch WordPress-Cronjobs auf?
Interne Cronjob-Aufträge ruft WordPress via [WordPress HTTP API](http://codex.wordpress.org/HTTP_API) auf – genau diese Schnittstelle überwacht _Snitch_ und zeichnet entsprechend auch Cronjob-Zugriffe auf.

Werden Cronjobs zu oft gelistet, stimmt möglicherweise etwas nicht. Es empfiehlt sich daher, die Liste mit geplanten Cronjob-Aufträgen zu kontrollieren.

Der nachfolgende Code-Snippet in der WordPress-Konfigurationsdatei `wp-config.php` schaltet die Protokollierung der internen WordPress-Anfragen ab:

```php
define('SNITCH_IGNORE_INTERNAL_REQUESTS', true);
```


### Warum werden Snitch-Einträge durch Google indexiert?
_Snitch_ legt seine Einträge standarisiert als [WordPress Custom Post Types](https://codex.wordpress.org/Post_Types) an. Wichtiger Schritt dabei: Durch ein WordPress-Attribut markiert Snitch alle Protokolleinträge als privat, also nicht öffentlich. Soweit würde die Ideologie mit privaten, nicht zugänglichen Einträgen auch klappen, wenn da nicht WordPress-Plugins wären, die alle – also auch private – Custom Post Types in die Welt tragen und Suchmaschinen kommunizieren würden. Mit für den Blogger fatalen Folgen.

Und so passiert es schnell, dass Google plötzlich auf _Snitch_-Einträge (als Blogseiten) stößt, die für den öffentlichen Zugang gar nicht vorgesehen sind. Zum Beispiel weil _Snitch_-Einträge in der Sitemap-XML des Blogs auftauchen, da ein Sitemap-XML Plugin der Meinung ist, auch private Einträge dahin stecken und für die Indexierung freigeben zu müssen. Da hilft auch keine Sperrung in `robots.txt`, da die Datei `robots.txt` die Indexierung der Seiten nicht verhindert.


### Automatische Shares spielen verrückt
Dass bei jedem neuen _Snitch_-Eintrag automatisch eine Nachricht an Facebook und/oder Twitter rausgeht, liegt eindeutig nicht an _Snitch_. Vielmehr ist die Ursache im eingesetzten Auto-Tweet-Facebook-Plugin zu suchen, welches fehlerhaft bei jedem – auch nicht öffentlichen – [WordPress Custom Post Type](https://codex.wordpress.org/Post_Types) einen automatischen Event auslöst. Und das ist falsch. Der Einsatz solcher Plugins sollte überdacht werden.

***

# Sprungmarken
* [[Funktionen|de Funktionen]]
* [[Hooks|de Hooks]]
* [[Installation|de Installation]]
* [[Hinweise|de Hinweise]]
* [[Häufige Fragen|de Häufige Fragen]]
* [[Unterstützung|de Unterstützung]]
* [[Versionsverlauf|de Versionsverlauf]]