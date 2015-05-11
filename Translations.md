Translations field contains a list of lexeme translation

Syntax:

    {lang}
    Num. <dialect> """Comment"""
    translaton1 """Comment"""; MARK:translation2; ...
    Num. ...
    translation3 (NUM); ...
    >> Example

Where:
* `{lang}` marks the beginning of a translation group for the `lang` language with ISO 639-3 code.
* `Num.` is a number of a semantic group (a group of semantically close translations). May be a number or an asterisk (`*`).
* `<dialect>` shows that the translations in this semantic group are common only in that dialect. `dialect` must present in the system.
* `"""Comment"""` may be related to the whole semantic group or to a single translation
* `;` is a translation splitter
* `MARK:` is one of:
  * `$:` means that translation was automatically added via reverse translation
  * `!:` means that translation was deleted on the other side
* `(NUM)` helps to disambiguate target lexical item
* `>>` marks beginning of an one-line example text