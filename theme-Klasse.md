#### Datei
`gear/classes/theme.php`

#### Beschreibung
Mit der _theme_ Klasse kann man _CSS_ & _JS_ Dateien hinzufügen.

* [Beispiel](#beispiel)
* [Methoden](#methoden)

## Beispiel
JS Dateien werden standardmäßig (lässt sich über einen Parameter anpassen) erst vorm schließenden `</body>` Tag geladen, CSS Dateien im `<head>`.
```php
// CSS
theme::addCSS('https://cdn.jsdelivr.net/framy/latest/css/framy.min.css');

// JS
theme::addJS('https://code.jquery.com/jquery-3.0.0.min.js');

// Oder eine lokale Datei
theme::addCSS('admin/assets/css/style.css', true);
theme::addJS('admin/assets/js/app.js', true);

// JS Datei im <head>
theme::addJS('https://code.jquery.com/jquery-3.0.0.min.js', false, 'head');
// Lokale JS Datei im <head>
theme::addJS('admin/assets/js/app.js', true, 'head');
```

## Methoden

CSS Datei hinzufügen
```php
/*
    $css_file = Pfad zur Datei
    $local = (optional) true/false - Default: false
*/
theme::addCSS($css_file, $local);
```

JS Datei hinzufügen
```php
/*
    $js_file = Pfad zur Datei
    $local = (optional) true/false - Default: false
    $type = (optional) head/footer - Default: 'footer'
*/
theme::addJS($js_file, $local, $type);
```

Alle JS Dateien bekommen (HTML Ausgabe)
```php
/*
    $type = (optional) head/footer - Default: 'footer'
*/
theme::getJS($type);
```

Alle CSS Dateien bekommen (HTML Ausgabe)
```php
theme::getCSS();
```