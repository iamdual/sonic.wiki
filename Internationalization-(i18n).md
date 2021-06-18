Sonic has a built-in internationalization (i18n) which is integrated with the routing system.

### How it's work
Sonic i18n system is work with GNU gettext and its PHP extension. In the configuration options, you can set default language and supported languages.  Every request path will be checked which has a language code you specified if i18n is enabled. The first segment of the path will be assumed as a selected language code. i.e. for the `http://localhost/fr/about`, `fr` assuming as a language code, and `/about` as a request path.

### How to configure
In the `app/Config/application.php` all the `i18n.*` parameters can configure the i18n.

### Configuration options
| Key          | Value type | Default value     |
|--------------|------------|-------------------|
| i18n.enabled | bool       | false             |
| i18n.default | string     | _Client language_ |
| i18n.charset | string     | "UTF-8"           |
| i18n.locales | array      | []                |
| i18n.domains | array      | []                |

### How to translate
In the `app/Locale` you can find the gettext files. To translate, you need to use a translation file (.po) editor software. The [Poedit](https://poedit.net/) is the most common software that you can use.