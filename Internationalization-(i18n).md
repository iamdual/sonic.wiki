Sonic has a built-in internationalization (i18n) which is integrated with the routing system.

### How it's work
Sonic i18n system is work with GNU gettext and its PHP extension. In the configuration options, you can set default language and supported languages.  Every request path will be checked which has a language code you specified if i18n is enabled. The first segment of the path will be assumed as a selected language code. i.e. for the `http://localhost/fr/about`, `fr` assuming as a language code, `fr_FR.utf8` as a locale, and `/about` as a request path.

### Configuration file
The `app/Config/i18n.php` file is contains all of parameters which is can be used to configure the internationalization.
```php
<?php // An example configuration
return [
    'enabled' => true, // make sure it's set to true
    'default' => 'en',
    'languages' => ['en', 'fr', 'tr'],
    'locales' => [
        'en' => 'en_US.utf8',
        'fr' => 'fr_FR.utf8',
        'tr' => 'tr_TR.utf8'
    ],
    'domains' => ['messages'],
];
```

### Configuration options
| Key       | Value type | Default value   | Description                                                         |
|-----------|------------|-----------------|---------------------------------------------------------------------|
| enabled   | bool       | `false`         | Enable Sonic's internationalization support.  |
| default   | string     | `""`            | Default language code. |
| languages | array      | `[]`            | Supported language codes. |
| locales   | array      | `[]`            | Gettext locales. Must match with the language code. |
| domains   | array      | `[]`            | Gettext domain names. |

### Example directory struct
```bash
app/
├─ Locale/
│  ├─ en/
│  │  ├─ LC_MESSAGES/
│  │  │  ├─ messages.po
│  │  │  ├─ messages.mo
│  ├─ fr/
│  │  ├─ LC_MESSAGES/
│  │  │  ├─ messages.po
│  │  │  ├─ messages.mo
│  ├─ tr/
│  │  ├─ LC_MESSAGES/
│  │  │  ├─ messages.po
│  │  │  ├─ messages.mo
```
"There are three languages that have been set via their language codes (en, fr, and tr). Each language has an "LC_MESSAGES" directory, and this directory contains .po and .mo files that are named after the domain (i.e. messages)."

### How to translate?
In the `app/Locale` you can find the gettext files. To translate, you need to use a translation file (.po) editor software. The [Poedit](https://poedit.net/) is the most common software that you can use.

### How to configure the environment?
Your system has to be supported the locale which you like to translate. `locale -a` command will list all of your supported locales on the system. If you can't find your language in this list, send the command below, then restart your PHP server:
```bash
sudo locale-gen fr_FR.utf8
sudo update-locale
```