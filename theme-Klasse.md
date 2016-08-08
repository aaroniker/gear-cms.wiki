#### Datei
`gear/classes/theme.php`

#### Beschreibung
Mit der _theme_ Klasse kann man _CSS_ & _JS_ (oder _JS_ Code) Dateien hinzufügen.

* [Beispiel](#beispiel)
* [Methoden](#methoden)

## Beispiel
JS Dateien werden standardmäßig (lässt sich über einen Parameter anpassen) erst vorm schließenden `</body>` Tag geladen, CSS Dateien im `<head>`.
```php
// CSS
theme::addCSS('https://cdn.jsdelivr.net/framy/latest/css/framy.min.css');

// JS
theme::addJS('https://code.jquery.com/jquery-3.0.0.min.js');

// JS Code (nicht jQuery)
theme::addJSCode('
    alert("Test");
', false);

// JS Code (jQuery) - wird in $(document).ready(); ausgegeben
theme::addJSCode('
    $("body").css("background", "#000");
');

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

JS Code hinzufügen
```php
/*
    $code = JS Code
    $jquery = (optional) true/false - Default: true
*/
theme::addJsCode($code, $jquery);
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

JS Code ausgeben (HTML Ausgabe - jQuery und nicht jQuery in _script_ - Tag)
```php
theme::getJSCode();
```