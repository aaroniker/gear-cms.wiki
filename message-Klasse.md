#### Datei
`gear/classes/message.php`

#### Beschreibung
Mit der _message_ Klasse lassen sich Nachrichten (Erfolg, Error, Info) anzeigen.
Wenn eine Nachricht hinzugefügt wird, wird diese ein einer _$_SESSION_ Variable gespeichert und mit Ajax nachgeladen (Falls mehrere Nachrichten in der Session stehen, wieder diese nach und nach abgearbeitet).

* [Beispiel](#beispiel)
* [Methoden](#methoden)

## Beispiel

Erfolg-Nachricht (Übersetzung mit der [lang](https://github.com/aaroniker/gear/wiki/lang-Klasse) Klasse)
```php
message::success(lang::get('user_added'));
```

Mehrere Error-Nachrichten (werden in einer durchnummerierten Liste dargestellt)
```php
$error = [
    "Falsche E-Mail Adresse",
    "Bitte Textfeld ausfüllen"
];
message::error($error);
```

## Methoden

Erfolg-Nachricht
```php
/*
    $message = Nachricht, wenn Array dann wird dieses in einer durchnummerierten Liste dargestellt
*/
message::success($message);
```

Error-Nachricht
```php
/*
    $message = Nachricht, wenn Array dann wird dieses in einer durchnummerierten Liste dargestellt
*/
message::error($message);
```

Info-Nachricht
```php
/*
    $message = Nachricht, wenn Array dann wird dieses in einer durchnummerierten Liste dargestellt
*/
message::info($message);
```

Warn-Nachricht
```php
/*
    $message = Nachricht, wenn Array dann wird dieses in einer durchnummerierten Liste dargestellt
*/
message::warning($message);
```

Nachricht ausgeben
```php
/*
    $message = Nachricht, wenn Array dann wird dieses in einer durchnummerierten Liste dargestellt
    $type = Typ (success/error/warning/info)
*/
echo message::getMessage($message, $type);
```