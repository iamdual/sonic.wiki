Sonic has a built-in internationalization (i18n) which is integrated with the routing system.

### How it's work
The Sonic i18n system works with GNU gettext and its PHP extension. In the configuration options, you can set the default language and supported languages. For every request path, if i18n is enabled, it will be checked for the specified language code. The first segment of the path will be assumed to be the selected language code. For example, for `http://localhost/fr/about`, `fr` is assumed to be the language code, `fr_FR.utf8` as the locale, and `/about` as the request path.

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
There are three languages that have been set via their language codes (en, fr, and tr). Each language has an "LC_MESSAGES" directory, and this directory contains .po and .mo files that are named after the domain (i.e. messages).

### How to translate?
The gettext files can be found in the `app/Locale` directory. To perform translations, you need to use a translation file (.po) editor software. [Poedit](https://poedit.net/) is the most common software that you can use for this purpose.

### How to configure the environment?
If your desired locale for translation is not supported, you can check the list of all supported locales on the system using the command `locale -a`. If you can't find your language in this list, you can try running the following command and then restart your PHP server:



Your system has to be supported the locale which you like to translate. `locale -a` command will list all of your supported locales on the system. If you can't find your language in this list, send the command below, then restart your PHP server:
```bash
sudo locale-gen fr_FR.utf8
sudo update-locale
```
After adding the locale, you should be able to use it for translations.