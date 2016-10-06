#### Dateien
```
gear/classes/form.php
gear/classes/form/field.php
gear/classes/form/input.php
gear/classes/form/textarea.php
gear/classes/form/media.php
gear/classes/form/select.php
gear/classes/form/checkbox.php
gear/classes/form/radio.php
gear/classes/form/raw.php
```

#### Beschreibung
Mit der _form_ Klasse kann man ein Formular anlegen (viele verschiedene Felder-Typen) und auswerten.

* [Beispiel](#beispiel)
* [Methoden](#methoden)

## Beispiel

Er werden die Felder angelegt (Übersetzung mit der [lang](https://github.com/aaroniker/gear/wiki/lang-Klasse) Klasse), dann wird geprüft ob das Formular abgeschickt wurde, wenn ja wird erst validiert und dann gespeichert:

```php
// Neues Formular
$form = new form();

// E-Mail Feld, mit dem Attribut class="email"
$field = $form->addTextField('email', '', ['class' => 'email']);
// Namen festlegen
$field->fieldName(lang::get('email'));
// Gültige E-Mail & Pflichtfeld
$field->fieldValidate('valid_email|required');

// Password Feld
$field = $form->addPasswordField('password', '');
// Namen festlegen
$field->fieldName(lang::get('password'));
// Pflichtfeld
$field->fieldValidate();

// Medien Feld (optional mit Dateiendung checken - diese mit Komma trennen)
$field = $form->addMediaField('avatar', '', ['ext' => 'jpg,png']);
// Namen festlegen
$field->fieldName(lang::get('avatar'));

// Falls abgeschickt ...
if($form->isSubmit()) {

    // Wenn alle Felder erfolgreich überprüft
    if($form->validation()) {
        
        // Extension hinzufügen (mit der extension-Klasse)
        extension::add('model_beforeInsert', function($data) {
            $password = password_hash($data['password'], PASSWORD_DEFAULT);
            $data['password'] = $password;
            return $data;
        });
        
        // Daten mit der model-Klasse in die Datenbank schreiben
        $this->model->insert($form->getAll());

        // Erfolgsmeldung
        message::success(lang::get('user_added'));

    } else {
        // Falls Fehler gefunden werden, diese ausgeben (mit der message-Klasse - Meldungen sind automatisch übersetzt - stehen z.B. in der de.json)
        $form->getErrors();
    }

}
```

## Methoden

Feld hinzufügen
```php
/*
    $name = Name vom Feld, zum Speichern (Auch für Übersetzungen in den Fehlermeldungen gebraucht), wird nicht angezeigt
    $value = (optional) Wert vom Feld - Default: ''
    $attributes = (optional) Zusätzliche Attribute (z.B. Klassen) - Default: []
*/
$form->addTextField($name, $value, $attributes);

// Weitere Feld-Typen
$form->addTextField($name, $value, $attributes);
$form->addRawField($html);
$form->addPasswordField($name, $value, $attributes);
$form->addMediaField($name, $value, $attributes);
$form->addTextareaField($name, $value, $attributes);
$form->addHiddenField($name, $value, $attributes);
$form->addCheckboxField($name, $value, $attributes);
$form->addCheckboxInlineField($name, $value, $attributes);
$form->addSwitchField($name, $value, $attributes);
$form->addSwitchInlineField($name, $value, $attributes);
$form->addRadioField($name, $value, $attributes);
$form->addRadioInlineField($name, $value, $attributes);
$form->addSelectField($name, $value, $attributes);
```

Optionen für Select/Checkbox/Radio/Switch - Felder hinzufügen
```php
/*
    $value = Wert vom Feld
    $name = Wird anzeigt
*/
$field->add($value, $name);
```

Namen für das Feld festlegen (label)
```php
/*
    $name = Feld-Name (bestenfalls mit lang::get(''))
*/
$field->fieldName($name);
```

Validierung für das Feld hinzufügen
```php
/*
    $rules = (optional) Wenn leer dann nur Pflichtfeld, Regeln werden durch | getrennt (Unbegrenzt viele)
*/
$field->fieldValidate($rules);
```

Regel | Beschreibung
--- | ---
required | Feld darf nicht leer sein
valid_email | Gültige E-Mail Adresse
max_len,n | Wert darf nicht länger als "n" sein
min_len,n | Wert darf nicht kürzer als "n" sein
exact_len,n | Wert muss so lang wie "n" sein
alpha | Nur a-z und A-Z Zeichen erlaubt
numeric | Nur Zahlen 0-9 erlaubt
valid_url | Gültige URL
url_exists | Existierende URL
min_numeric,n | Zahl gleich oder größer als "n"
max_numeric,n | Zahl gleich oder kleiner als "n"
equalsfield,n | Feld muss gleichen Wert haben wie das Feld mit dem Namen "n"
valid_ip | Gültige IP Adresse
date | Gültiges Datum

Prüfen ob Formular abgeschickt (Rückgabewert: _true/false_)
```php
$form->isSubmit();
```

Daten aus Formular bekommen (Rückgabewert: _Array_)
```php
$form->getAll();
```

Validierung prüfen (Rückgabewert: _true/false_)
```php
$form->validation();
```

Tab hinzufügen (legt einen Tab an, alle nachfolgenden Felder werden in diesem Tab angezeigt)
```php
/*
    $name = Name / Überschrift
*/
$form->addTab($name);
```

Fehler ausgeben
```php
$form->getErrors();
```

Formular-Orientierung setzen
```php
/*
    $bool = (optional) true/false - Default: true
*/
$form->setHorizontal($bool);
```

Formular ausgeben (HTML Ausgabe)
```php
echo $form->show();
```