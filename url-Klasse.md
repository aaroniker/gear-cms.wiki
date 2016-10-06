#### Datei
`gear/classes/url.php`

#### Beschreibung
Mit der _url_ Klasse kann man URLs generieren - diese sind abhängig von der hinterlegten URL in der config.json.

* [Beispiel](#beispiel)
* [Methoden](#methoden)

## Beispiel
Die ersten beiden Beispiele in Verbindung mit der [lang](https://github.com/aaroniker/gear/wiki/lang-Klasse) Klasse.

Verlinkung zur Seite "Benutzer":
```php
<a href="<?=url::admin('user'); ?>"><?=lang::get('user'); ?></a>
```

Einen Benutzer mit der ID = 1 bearbeiten:
```php
<a href="<?=url::admin('user', ['index', 'edit', 1]); ?>"><?=lang::get('edit'); ?></a>
```

CSS/JS Datei hinzufügen (in Verbindung mit der [theme](https://github.com/aaroniker/gear/wiki/theme-Klasse) Klasse)
```php
theme::addCSS(url::assets('css/style.css'));
theme::addJS(url::assets('js/app.js'));
```

## Methoden

URL generieren (Rückgabewert: URL als Text)
```php
/*
    $params = (optional) Unterpunkte als Array - Default: []
*/
url::base(params = []);
```

Admin URL generieren (Rückgabewert: URL als Text)
```php
/*
    $page = (optional) Seite - Default: ''
    $params = (optional) Unterpunkte als Array - Default: []
*/
url::admin($page, $params = []);
```

Assets aufrufen (Rückgabewert: URL als Text)
```php
/*
    $file = (optional) Datei - Default: ''
*/
url::assets($file);
```

Medien aufrufen (Rückgabewert: URL als Text)
```php
/*
    $file = (optional) Datei - Default: ''
*/
url::media($file);
```

Seite neu laden
```php
/*
    $admin = (optional) true/false - Default: true
*/
url::refresh($admin);
```