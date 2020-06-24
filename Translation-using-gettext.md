## Note for translators

Please do not translate any entries that has not at least one dot by instance translate `action.ui_add_fleet` but do not translate `action`, the latter one is probably a text that was not implemented properly in the code.
Also there is no need to translate keys `no_translate.*` as it is used only in the editor as placeholder text.
Moreover incomplete keys like `action.` `action.key.mouse_key_` can be ignored too

## translated text

For text to be translated in script use the method `tr(String)` this will use the current local to generate the text.
To change the local use `TranslationServer.set_locale("fr")` to change the local to french

Some keys might not be found directly inside the code. You can add them inside a text file in locales (any `*.txt`) by adding `_("key")`.
This will instruct the pybabel to add the key to the translation file.

## Generate a translation file

The generation use pybabel. To install this tool use `pip install babel babel-godot`
In order to generate a `.pot` file simply use the command 

```
pybabel extract -F babelrc -k text -k LineEdit/placeholder_text -k tr -o locales/translations.pot .
```

This will generate the main file that locales will use

## Generate a translation file `.po`

if a local file already exists use
```
msgmerge --update --backup=none fr.po translations.pot
```
inside "locales" folder.
If the file does not already exist use
use 
```
msginit --no-translator --input=translations.pot --locale=fr
``` 
inside "locales" folder