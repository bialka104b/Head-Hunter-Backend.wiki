**Konfiguracja dla zespołu w VSCode**

plik settings.json
```json
{
    "git.autofetch": true,//włączenie automatycznego fetch dla wbudowanego gita VSCode

    "files.associations": { //tryby używanego języka https://code.visualstudio.com/docs/languages/identifiers
        ".json": "jsonc",//umożliwi pisanie komentarzy w plikach json. Przydatny w pliku settings.json
        ".html": "html",
        ".ts": "typescript"
    },

    "files.autoSave": "afterDelay", // Edytor zawierający zmiany jest automatycznie zapisywany po skonfigurowanym czasie
    "files.autoSaveDelay": 1000,//zapis po 1 sekundzie




    "editor.renderWhitespace": "all",//renderowanie białych znaków w postaci spacji (kropka) lub taba (->) w edytorze
    "editor.wordWrap": "on", //automatyczne zawijanie wierszy jeśli tekst wystaje poza widok okna w edytorze
    "editor.formatOnSave": true, //formatowanie pliku przy zapisywaniu ctrl+S
    "editor.formatOnPaste": true, // formatuje wklejoną zawartość
    //ZAINSTALUJ Prettier - Code formatter v9.5.0
    "prettier.printWidth": 80, //maksymalna ilość znaków w 1 linii
    "prettier.trailingComma": "all", //wstawia przecinki na końcu tam gdzie to możliwe, formatując kod
    "prettier.useTabs": true, //Tabulatory będą używane do wcięć
    "prettier.tabWidth": 4,//po zapisaniu pliku zmieni nam 4 spacje na tab (->)
    "prettier.singleQuote": true, //potrzebne do poprawnej obsługi cytatów w json w ciągach typu "I'm"
    "editor.defaultFormatter": "esbenp.prettier-vscode",
    "[typescript]": {
        "editor.defaultFormatter": "esbenp.prettier-vscode"
    },
    "[javascript]": {
        "editor.defaultFormatter": "esbenp.prettier-vscode"
    },
    "[jsonc]": {
        "editor.defaultFormatter": "vscode.json-language-features"
    },
    "[json]": {
        "editor.defaultFormatter": "esbenp.prettier-vscode",
        "editor.quickSuggestions": {
            "strings": true
        },
        "editor.suggest.insertMode": "replace"
    },
    "[less]": {
        "editor.defaultFormatter": "esbenp.prettier-vscode"
    },
    "[scss]": {
        "editor.defaultFormatter": "esbenp.prettier-vscode"
    },
    "[html]": {
        "editor.defaultFormatter": "vscode.html-language-features"
    },
    //ZAINSTALUJ DODATEK Camel Go Brr v0.1.4 aethli 187
    "camelgobrr.cases": [ //zaznacz tekst klasy i ctrl+shift+g lub ctrl+alt+g (windows)
        "camelCase",
        "kebab-case",
        "snake_case"
    ]
}
// ZAINSTALUJ ANGULAR THEME Angular Theme v4.0.0 MichaellAlavedraMunayco
    // dodatek podkreśla nieużywane deklaracje import oraz nieużywane deklaracje zmiennych

```

plik .editorconfig w projekcie
```
# Editor configuration, see http://editorconfig.org
# INstall EditorConfig for VS Code v0.16.4
root = true

[*]
charset = utf-8
indent_style = tab
indent_size = 4
insert_final_newline = true
trim_trailing_whitespace = true
end_of_line = crlf

[*.ts]
indent_style = tab
indent_size = 4

[*.html]
indent_style = tab
indent_size = 4

[*.json]
indent_style = tab
indent_size = 4

[*.less]
indent_style = tab
indent_size = 4

[*.md]
max_line_length = off
trim_trailing_whitespace = true

```