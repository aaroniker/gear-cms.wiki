#### Datei
`gear/classes/theme.php`

#### Beschreibung
Mit der _theme_ Klasse kann man _CSS_ & _JS_ (oder _JS_ Code) Dateien hinzufügen.

* [Beispiel](#beispiel)
* [Methoden](#methoden)

## Beispiel
JS Dateien werden standardmäßig (lässt sich über einen Parameter anpassen) erst vorm schließenden `</body>` Tag geladen, CSS Dateien im `<head>`.
Lokale Dateien mithilfe der [url](https://github.com/aaroniker/gear/wiki/url-Klasse) Klasse bekommen.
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

// Oder eine lokale Datei (mit der _url_ Klasse)
theme::addCSS(url::assets('css/style.css'));
theme::addJS(url::assets('js/app.js'));

// JS Datei im <head>
theme::addJS('https://code.jquery.com/jquery-3.0.0.min.js', 'head');
// Lokale JS Datei im <head>
theme::addJS(url::assets('js/app.js'), 'head');
```

## Methoden

CSS Datei hinzufügen
```php
/*
    $css_file = Pfad zur Datei
*/
theme::addCSS($css_file);
```

JS Datei hinzufügen
```php
/*
    $js_file = Pfad zur Datei
    $type = (optional) head/footer - Default: 'footer'
*/
theme::addJS($js_file, $type);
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