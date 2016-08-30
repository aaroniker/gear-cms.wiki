#### Datei
`gear/classes/filter.php`

#### Beschreibung
Mit der _filter_ Klasse kann man Variablen filtern.

* [Methoden](#methoden)

## Methoden

XSS - Filter (Rückgabewert: Gefilterter Wert)
```php
/*
    $string = String, der gefiltert werden soll
*/
filter::xss($string);
```

URL filtern (Rückgabewert: Gefilterter Wert)
```php
/*
    $string = String, der gefiltert werden soll
*/
filter::url($string);
```