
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
`
msgmerge --update --backup=none fr.po messages.pot
`
inside "locales" folder.
If the file does not already exist use
use `msginit --no-translator --input=translations.pot --locale=fr` inside "locales" folder