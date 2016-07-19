#### Datei
`gear/classes/config.php`

#### Beschreibung
Mit der _config_ Klasse kann man Werte zur Config temporär hinzufügen/auslesen oder diese permanent in die _config.json_ (`gear/config.json`) schreiben und natürlich wieder auslesen.

* [Beispiel](#beispiel)
* [Methoden](#methoden)

## Beispiel
```php
// Überprüfen ob Wert vorhanden
config::has('version');

// Wert hinzufügen
config::add('version', '0.1');

// Wert auslesen
echo config::get('version');

// Werte mit $toSave = true in config.json schreiben
config::save();
```

## Methoden

Überprüfen ob Wert vorhanden (_true/false_ als Rückgabe)
```php
/*
    $name = Name vom Wert
*/
config::has($name);
```

Wert hinzufügen
```php
/*
    $name = Name vom Wert
    $value = Der eigentliche Wert
    $toSave = (optional) true/false - Soll in config.json geschrieben werden (config::save()) - Default: false
*/
config::add($name, $value, $toSave);
```

Wert auslesen
```php
/*
    $name = Name vom Wert
    $default = (optional) Ausgabe wenn Wert nicht gefunden - Default: null
*/
config::get($name, $default);
```

Werte speichern (alle mit _$toSave = true_ werden in die `config.json` geschrieben - Rückgabe: _true/false_)
```php
config::save();
```