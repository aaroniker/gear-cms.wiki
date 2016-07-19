#### Datei
`gear/classes/admin.php`

#### Beschreibung
Mit der _admin_ Klasse kann man verschiedene Bereiche im Admin-Interface steuern.

* [Beispiel](#beispiel)
* [Methoden](#methoden)

## Beispiel

Ganz einfach Menü-Punkte hinzufügen (hier in Verbindung mit der [lang](https://github.com/aaroniker/gear/wiki/lang-Klasse) Klasse):

```php
admin::addMenu(lang::get('dashboard'), '');
admin::addMenu(lang::get('content'), 'content');

admin::addMenu(lang::get('user'), 'user');
admin::addSubmenu(lang::get('list'), '', 'user');
admin::addSubmenu(lang::get('rights'), 'rights', 'user');
```

Oder z.B. das aktuelle Untermenü auslesen (die URL mit der [config](https://github.com/aaroniker/gear/wiki/config-Klasse) Klasse bekommen):
```php
$submenu = admin::getSubmenu();

foreach($submenu as $url => $array) {

    $class = ($array['class']) ? ' class="'.$array['class'].'"' : '';

    echo '
        <li'.$class.'>
            <a href="'.config::get('url').'admin/'.$url.'">'.$array['name'].'</a>
        </li>
    ';

}
```

## Methoden

Hauptmenü-Punkt hinzufügen
```php
/*
    $name = Name der angezeigt wird
    $url = URL
    $type = (optional) Auswahl des Menüs - Default: 'menu'
*/
admin::addMenu($name, $url, $type);
```

Submenü-Punkt hinzufügen
```php
/*
    $name = Name der angezeigt wird
    $url = URL
    $parentUrl = URL des Hauptmenü-Punktes - z.B. 'user'
*/
admin::addSubmenu($name, $url, $parentUrl);
```

Hauptmenü auslesen (Rückgabewert: _Array/false_)
```php
/*
    $type = (optional) Name des Menüs - Default: 'menu'
*/
admin::getMenu($type);
```

Submenü auslesen (Rückgabewert: _Array/false_)
```php
/*
    $parentUrl = (optional) Name des Menüs - Default: Aktuelle URL vom Hauptmenü-Punkt
*/
admin::getSubmenu($parentUrl);
```