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
dir::storage() | /storage/

## Beispiel
```php
include(dir::admin('index.php'));
```

## Methoden

#### Hauptverzeichnis (/)
```php
dir::base($file);
```

#### Gear (/gear/)
```php
dir::gear($file);
```

#### Plugins (/gear/plugins/)
```php
dir::plugins($file);
```
Ein einzelnes Plugin als Parameter (/gear/plugins/Plugin-Name/):
```php
dir::plugins($file, 'Plugin-Name');
```

#### Classes (/gear/classes/)
```php
dir::classes($file);
```

#### Vendor (/gear/vendor/)
```php
dir::vendor($file);
```

#### Functions (/gear/functions/)
```php
dir::functions($file);
```

#### Language (/gear/language/)
```php
dir::language($file);
```

#### Admin (/admin/)
```php
dir::admin($file);
```

#### Assets (/admin/assets/)
```php
dir::assets($file);
```

#### LESS (/admin/assets/less/)
```php
dir::less($file);
```

#### CSS (/admin/assets/css/)
```php
dir::css($file);
```

#### Components (/admin/components/)
```php
dir::components($file);
```

#### Model (/admin/model/)
```php
dir::model($file);
```

#### View (/admin/view/)
```php
dir::view($file);
```

#### Controller (/admin/controller/)
```php
dir::controller($file);
```

#### Tmp (/tmp/)
```php
dir::tmp($file);
```

#### Cache (/tmp/cache/)
```php
dir::cache($file);
```

#### Storage (/storage/)
```php
dir::storage($file);
```