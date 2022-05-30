Sonic has a built-in internationalization (i18n) which is integrated with the routing system.

### How it's work
Sonic i18n system is work with GNU gettext and its PHP extension. In the configuration options, you can set default language and supported languages.  Every request path will be checked which has a language code you specified if i18n is enabled. The first segment of the path will be assumed as a selected language code. i.e. for the `http://localhost/fr/about`, `fr` assuming as a language code, and `/about` as a request path.

### How to configure
In the `app/Config/i18n.php` all of parameters can be configure the internationalization.

### Configuration options
| Key       | Value type | Default value |
|-----------|------------|---------------|
| enabled   | bool       | false         |
| default   | string     | ""            |
| charset   | string     | "UTF-8"       |
| locales   | array      | []            |
| domains   | array      | []            |

### How to translate?
In the `app/Locale` you can find the gettext files. To translate, you need to use a translation file (.po) editor software. The [Poedit](https://poedit.net/) is the most common software that you can use.

### How to configure the environment?
Your system has to be supported the locale which you like to translate. `locale -a` command will list all of your supported locales on the system. If you can't find your language in this list, send the command below, then restart your PHP server:
```bash
sudo locale-gen fr_FR.utf8
sudo update-locale
```