# Note for translators

Please do not translate any entries that has not at least one dot by instance translate `action.ui_add_fleet` but do not translate `action`, the latter one is probably a text that was not implemented properly in the code.
Also there is no need to translate keys `no_translate.*` as it is used only in the editor as placeholder text.
Moreover incomplete keys like `action.` or `action.key.mouse_key_` can be ignored too.
However do translate keys like `hud.details.fleet.number_of_ship_total %d` where the %d indicate that you should include a %d in the translation.

# Translated text inside Godot

For text to be translated in script use the method `tr(String)` this will use the current local to generate the text.
To change the local use `TranslationServer.set_locale("fr")` to change the local to french.
Moreover some text in scenes are automatically translated.    
Note however that `tr(String)` is not static, if you want a static method use `TranslationServer.translate(String)`.

Some keys might not be found directly inside the code. You can add them inside a text file in locales (any `*.txt`) by adding `_("key")`.
This will instruct the pybabel to add the key to the translation file.

# Generate a translation file

**Requeriement**
- The generation pf the `.pot` use pybabel. To install this tool use `pip install babel babel-godot`
- `gettext` tools. Windows : see [this page](https://mlocati.github.io/articles/gettext-iconv-windows.html), Linux : use your favorite package manager.

The fastest and easiest method to update existing translation is to use
```
make update-translation
```

## Note for Windows user

If you are using windows you may have a problems with `.tscn` as babel-godot has issues extracting files with windows end of line characters.
It is advice to use the UNIX file encoding. By default godot editor use this encoding, please keep it that way. 
Moreover, git might automatically convert en of line char to windows encoding. To deactivate this feature use `git config core.autocrlf false`.


## Alternative methode

### First step generate a `.pot`

In order to generate a `.pot` file simply use the command 

```
pybabel extract -F babelrc -k text -k LineEdit/placeholder_text -k tr -o locales/translation.pot .
```

This will generate the main file that locales will use.

### Second step : generate the locale file `.po`

If a local file already exists use
```
msgmerge --update --backup=none fr.po translation.pot
```
inside `locales` folder.
If the file does not already exist use
use 
```
msginit --no-translator --input=translation.pot --locale=fr
``` 
inside `locales` folder.