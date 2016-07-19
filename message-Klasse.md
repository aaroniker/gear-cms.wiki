#### Datei
`gear/classes/message.php`

#### Beschreibung
Mit der _message_ Klasse lassen sich Nachrichten (Erfolg, Error, Info) anzeigen.

* [Beispiel](#beispiel)
* [Methoden](#methoden)

## Beispiel

Erfolg-Nachricht (Übersetzung mit der [lang](https://github.com/aaroniker/gear/wiki/lang-Klasse) Klasse)
```php
echo message::success(lang::get('user_added'));
```

Mehrere Error-Nachrichten (werden in einer durchnummerierten Liste dargestellt)
```php
$error = [
    "Falsche E-Mail Adresse",
    "Bitte Textfeld ausfüllen"
];
echo message::error($error);
```

## Methoden

Erfolg-Nachricht (HTML Ausgabe)
```php
/*
    $message = Nachricht, wenn Array dann wird dieses in einer durchnummerierten Liste dargestellt
*/
message::success($message);
```

Error-Nachricht (HTML Ausgabe)
```php
/*
    $message = Nachricht, wenn Array dann wird dieses in einer durchnummerierten Liste dargestellt
*/
message::error($message);
```

Info-Nachricht (HTML Ausgabe)
```php
/*
    $message = Nachricht, wenn Array dann wird dieses in einer durchnummerierten Liste dargestellt
*/
message::info($message);
```