Hooks (auch _Filter_ genannt) erlauben es dem Nutzer, den Funktionsumfang eines WordPress-Plugins zu erweitern. Nachfolgende Hooks sind in _Snitch_ hinterlegt und lassen sich via Code ansprechen bzw. steuern:


### snitch_cleanup_items

Steuerung der Anzahl an Einträgen, die im _Snitch_-Protokoll aufbewahrt werden. Täglicher Aufräumprozess berücksichtigt diese Zahl beim Löschen von Altdaten.

Exemplarischer Code:
```php
add_filter(
    'snitch_cleanup_items',
    function() {
        return 400;
    }
);
```

_Seit Snitch 1.0.5_




---

Weiter zu: [[Hinweise|Hinweise]]