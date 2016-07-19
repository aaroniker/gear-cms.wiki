#### Datei
`gear/classes/lang.php`

#### Beschreibung
Mit der _lang_ Klasse lassen sich die Sprache und die Übersetzungen verwalten. Die Übersetzungen liegen im Verzeichnis `/gear/language/` (für Deutsch z.b. in der Datei `de.json`).

* [Beispiel](#beispiel)
* [Methoden](#methoden)

Die Datei für die Übersetzungen sieht wie folgt aus (`/gear/language/de.json`):
```json
{
    "user": "Benutzer",
    "add": "Hinzufügen"
}
```

## Beispiel
Sprache aus der config.json setzen (mit der [config](https://github.com/aaroniker/gear/wiki/config-Klasse) Klasse)
```php
lang::setLang(config::get('lang'));
```
Werte auslesen (hier die Übersetzung von _user_)
```php
echo lang::get('user');
```

Eine weitere _.json_ Datei mit Übersetzungen laden (Pfad mit der [dir](https://github.com/aaroniker/gear/wiki/dir-Klasse) Klasse)
```php
lang::loadLang(dir::language('custom.json'));
```

## Methoden

Sprache setzen
```php
/*
    $lang = (optional) Name der Datei im language Verzeichnis (ohne .json) - Default: 'de'
*/
lang::setLang($lang);
```

Wert auslesen (Wert als Rückgabe, wenn nicht gefunden den Namen)
```php
/*
    $name = Name vom Wert
*/
lang::get($name);
```

Sprach-Datei laden
```php
/*
    $file = Pfad zur .json Datei
*/
lang::loadLang($file);
```