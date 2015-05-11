Translations field contains a list of lexeme translation

Syntax:

    {lang}
    Num. <dialect> """Comment"""
    translaton1 """Comment"""; MARK:translation2; ...
    Num. ...
    translation3 (1); ...
    >> Example

Where:
* `{lang}` marks the beginning of a translation group for the `lang` language with ISO 639-3 code.
* `Num.` is a number of a semantic group (a group of semantically close translations). May be a number or an asterisk (`*`).
* `<dialect>` shows that the translations in this semantic group are common only ...