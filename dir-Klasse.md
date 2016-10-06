#### Datei
`gear/classes/dir.php`

#### Beschreibung
Mit der _dir_ Klasse kann man ganz leicht Dateien / Pfade aufrufen (_include_ z.B.).

* [Beispiel](#beispiel)
* [Methoden](#methoden)

#### Tabellarische Übersicht
Methode | Pfad
--- | --- 
dir::base() | /
dir::gear() | /gear/
dir::classes() | /gear/classes/
dir::plugins() | /gear/plugins/
dir::blocks() | /gear/blocks/
dir::vendor() | /gear/vendor/
dir::functions() | /gear/functions/
dir::language() | /gear/language/
dir::admin() | /admin/
dir::assets() | /admin/assets/
dir::less() | /admin/assets/less/
dir::css() | /admin/assets/css/
dir::components() | /admin/components/
dir::model() | /admin/model/
dir::view() | /admin/view/
dir::controller() | /admin/controller/
dir::tmp() | /tmp/
dir::cache() | /tmp/cache/
dir::media() | /media/
dir::install() | /install/

## Beispiel
```php
include(dir::admin('index.php'));
```

## Methoden

#### Hauptverzeichnis (/)
```php
/*
    $file = (optional) Dateiname / Pfad - Default: ''
*/
dir::base($file);
```

#### Gear (/gear/)
```php
/*
    $file = (optional) Dateiname / Pfad - Default: ''
*/
dir::gear($file);
```

#### Plugins (/gear/plugins/)
```php
/*
    $file = (optional) Dateiname / Pfad - Default: ''
*/
dir::plugins($file);
```
Ein einzelnes Plugin als Parameter (/gear/plugins/Plugin-Name/):
```php
/*
    $file = (optional) Dateiname / Pfad - Default: ''
    $plugin = (optional) Name vom Plugin - Default: false
*/
dir::plugins($file, $plugin);
```

#### Blocks (/gear/blocks/)
```php
/*
    $file = (optional) Dateiname / Pfad - Default: ''
*/
dir::blocks($file);
```

#### Classes (/gear/classes/)
```php
/*
    $file = (optional) Dateiname / Pfad - Default: ''
*/
dir::classes($file);
```

#### Vendor (/gear/vendor/)
```php
/*
    $file = (optional) Dateiname / Pfad - Default: ''
*/
dir::vendor($file);
```

#### Functions (/gear/functions/)
```php
/*
    $file = (optional) Dateiname / Pfad - Default: ''
*/
dir::functions($file);
```

#### Language (/gear/language/)
```php
/*
    $file = (optional) Dateiname / Pfad - Default: ''
*/
dir::language($file);
```

#### Admin (/admin/)
```php
/*
    $file = (optional) Dateiname / Pfad - Default: ''
*/
dir::admin($file);
```

#### Assets (/admin/assets/)
```php
/*
    $file = (optional) Dateiname / Pfad - Default: ''
*/
dir::assets($file);
```

#### LESS (/admin/assets/less/)
```php
/*
    $file = (optional) Dateiname / Pfad - Default: ''
*/
dir::less($file);
```

#### CSS (/admin/assets/css/)
```php
/*
    $file = (optional) Dateiname / Pfad - Default: ''
*/
dir::css($file);
```

#### Components (/admin/components/)
```php
/*
    $file = (optional) Dateiname / Pfad - Default: ''
*/
dir::components($file);
```

#### Model (/admin/model/)
```php
/*
    $file = (optional) Dateiname / Pfad - Default: ''
*/
dir::model($file);
```

#### View (/admin/view/)
```php
/*
    $file = (optional) Dateiname / Pfad - Default: ''
*/
dir::view($file);
```

#### Controller (/admin/controller/)
```php
/*
    $file = (optional) Dateiname / Pfad - Default: ''
*/
dir::controller($file);
```

#### Tmp (/tmp/)
```php
/*
    $file = (optional) Dateiname / Pfad - Default: ''
*/
dir::tmp($file);
```

#### Cache (/tmp/cache/)
```php
/*
    $file = (optional) Dateiname / Pfad - Default: ''
*/
dir::cache($file);
```

#### Media (/media/)
```php
/*
    $file = (optional) Dateiname / Pfad - Default: ''
*/
dir::media($file);
```

#### Install (/install/)
```php
/*
    $file = (optional) Dateiname / Pfad - Default: ''
*/
dir::install($file);
```