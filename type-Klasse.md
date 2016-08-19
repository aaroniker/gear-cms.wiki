#### Datei
`gear/classes/type.php`

#### Beschreibung
Mit der _type_ Klasse kann man die globalen Variablen auslesen ($_GET, $_POST usw.).

* [Beispiel](#beispiel)
* [Methoden](#methoden)

## Beispiel
$_GET / $_POST Variable ausgeben
```php
// $_GET['page']
echo type::get('page');
// $_GET['id'] - der Typ ist 'int'
echo type::get('id', 'int', 0);
// $_POST['email']
echo type::post('email');
```

Typ | Wert
--- | ---
bool | true/false
int / integer | Ganze Zahl
double | Zahl
float | Zahl
string | Text
object | Objekt
array | Array

Sessions
```php
// Hinzufügen
type::addSession('UserID', 1);
// Auslesen (Als Default-Wert 0)
echo type::session('UserID', 'int', 0);
// Löschen
type::deleteSession('UserID');
```

Cookies
```php
// Verfällt in 1 Stunde
type::setCookie('UserID', 1, time() + 3600);
// Zum Löschen z.B. setzen des Verfallsdatums auf 1 Stunde in die Vergangenheit
type::setCookie('UserID', 1, time() - 3600);
```

## Methoden

$_GET
```php
/*
    $var = Name der Variable
    $type = (optional) Typ aus der Liste (bool, string, int, array ...)
    $default = (optional) Wert wenn der eigentliche nicht gefunden wird - Default: null
*/
type::get($var, $type, $default);
```

$_POST
```php
/*
    $var = Name der Variable
    $type = (optional) Typ aus der Liste (bool, string, int, array ...)
    $default = (optional) Wert wenn der eigentliche nicht gefunden wird - Default: null
*/
type::post($var, $type, $default);
```

$_FILES
```php
/*
    $var = Name der Variable
    $type = (optional) Typ aus der Liste (bool, string, int, array ...)
    $default = (optional) Wert wenn der eigentliche nicht gefunden wird - Default: null
*/
type::files($var, $type, $default);
```

$_POST, wenn nicht gefunden dann $_GET
```php
/*
    $var = Name der Variable
    $type = (optional) Typ aus der Liste (bool, string, int, array ...)
    $default = (optional) Wert wenn der eigentliche nicht gefunden wird - Default: null
*/
type::super($var, $type, $default);
```

$_COOKIE
```php
/*
    $var = Name der Variable
    $type = (optional) Typ aus der Liste (bool, string, int, array ...)
    $default = (optional) Wert wenn der eigentliche nicht gefunden wird - Default: null
*/
type::cookie($var, $type, $default);
```

$_SERVER
```php
/*
    $var = Name der Variable
    $type = (optional) Typ aus der Liste (bool, string, int, array ...)
    $default = (optional) Wert wenn der eigentliche nicht gefunden wird - Default: null
*/
type::server($var, $type, $default);
```

$_SESSION
```php
/*
    $var = Name der Variable
    $type = (optional) Typ aus der Liste (bool, string, int, array ...)
    $default = (optional) Wert wenn der eigentliche nicht gefunden wird - Default: null
*/
type::session($var, $type, $default);
```

Session hinzufügen
```php
/*
    $name = Name der Session
    $value = Wert
*/
type::addSession($name, $value);
```

Session löschen
```php
/*
    $name = Name der Session
*/
type::deleteSession($name);
```

Cookie setzen
```php
/*
    $name = Name des Cookie
    $value = Wert
    $time = Zeit Verfallsdatum (time() + 3600 - für eine Stunde)
*/
type::setCookie($name, $value, $time);
```

Cookie löschen
```php
/*
    $name = Name des Cookie
*/
type::deleteCookie($name);
```