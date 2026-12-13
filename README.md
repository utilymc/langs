# UtilyMC translations

Every text of UtilyMC's website [utilymc.net](https://utilymc.net), one folder per language. Fixes and new languages
are welcome as a pull request.

```
web/
  index.yml           the languages and the order of the language menu
  en_us/
    main.json         UtilyMC: header, footer, home page, 404
    utily.json        Utily: overview, roadmap, changelog, wiki
    utily_shield.json Utily Shield
  de_de/
    …
```

## Changing a text

Find the key in `web/<language>/<file>.json` and change the text after it. Keep the key and every `{name}` in the text
as they are: the website fills them in (a number, a date, a version). `*word*` marks a word the page highlights,
`**word**` is bold in the roadmap.

## Adding a language

1. Copy `web/en_us/` to a folder named after the language, like `fr_fr`, and translate the texts. A text you leave out
   is shown in English.
2. Add the language to `web/index.yml`: `id` is the short code in the page address (`fr` for utilymc.net/fr/), `folder`
   the folder from step 1, `name` the language's own name for the language menu, `locale` how dates are written
   (`fr-FR`).
