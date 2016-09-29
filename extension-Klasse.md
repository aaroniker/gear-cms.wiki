#### Datei
`gear/classes/extension.php`

#### Beschreibung
Mit der _extension_ Klasse kann man an verschiedenen Punkten im System eingreifen und dort Funktionen hinzufügen oder Daten/Variablen manipulieren.

* [Beispiel](#beispiel)
* [Methoden](#methoden)

#### Tabellarische Übersicht
Name | Beschreibung | Rückgabewert | Wo?
--- | --- | --- | ---
model_beforeInsert | Bevor Daten in Datenbank eingefügt werden | Array (Mit Daten die in die DB geschrieben werden) | gear/classes/model.php
model_beforeInsertMeta | Bevor Meta-Daten in die Datenbank eingefügt werden | Array (Mit Daten die in die DB geschrieben werden) | gear/classes/model.php
model_beforeSave | Bevor Daten in Datenbank gespeichert werden | Array (Mit Daten die in die DB geschrieben werden) | gear/classes/model.php
model_beforeDelete | Bevor Daten gelöscht werden | Int / Array (ID(s) die gelöscht werden sollen) | gear/classes/model.php

## Beispiel

Password wird verschlüsselt, bevor es in die Datenbank geschrieben wird. Hier in Verbindung mit der [form](https://github.com/aaroniker/gear/wiki/form-Klasse) Klasse.
```php
if($form->isSubmit()) {

    // Wenn alle Felder erfolgreich überprüft
    if($form->validation()) {

        // Extension hinzufügen
        extension::add('model_beforeInsert', function($data) {
            $password = password_hash($data['password'], PASSWORD_DEFAULT);
            $data['password'] = $password;
            return $data;
        });

        // Daten mit der model-Klasse in die Datenbank schreiben
        $this->model->insert($form->getAll());

        // Erfolgsmeldung
        echo message::success(lang::get('user_added'));

    } else {
        // Falls Fehler gefunden werden, diese ausgeben (mit der message-Klasse - Meldungen sind automatisch übersetzt - stehen z.B. in der de.json)
        echo $form->getErrors();
    }

}
```
In der _gear/classes/model.php_ wird dann einfach das Array vorm Speichern definiert:
```php
$save = extension::get('model_beforeInsert', $save);
```

## Methoden

Extension für bestimmte Position hinzufügen
```php
/*
    $name = Name der Extension - Tabelle weiter oben
    $function = Funktion, die aufgerufen werden soll
    $position = (optional) Falls mehrere Extensions für die gleiche Position hinzugefügt werden soll können diese sortiert werden - Default: -1
*/
extension::add($name, $function, $position = -1);
```

Extension anlegen
```php
/*
    $name = Name der Extension (Tabelle weiter oben)
    $object = (optional) Rückgabewert - Default: false
*/
extension::get($name, $object);
```
