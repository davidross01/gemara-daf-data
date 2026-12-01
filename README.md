# Gemara Blocks daf data

One small file per amud for the Gemara Blocks Daf page, made once from
printed Vilna-layout Shas PDFs with `npm run daf:export` (in the app's
repository), so the app never needs the PDFs.

```
index.json                 every masechta and how many amudim it has
Berakhot/index.json        that masechta's amudim, in order
Berakhot/2a.json           one amud
```

Each amud file holds:

- `daf`: the finished page: every printed line of Gemara, Rashi and Tosafot
  and the title line, each word with its exact place (PDF points) and the
  Sefaria segment it belongs to; plus
  - `margin`: the margin notes section by section, each with its kind
    (`ein` עין משפט נר מצוה, `masoret` מסורת הש״ס, `torah` תורה אור השלם,
    `bach` הגהות הב״ח, `gilyon` גליון הש״ס, `musafRashi` מוסף רש״י,
    `musafTosafot` מוסף תוספות, `rch` רבינו חננאל, `nissim` רבינו נסים גאון),
    its heading, its box and its lines of words with their places;
  - `marks`: the small reference letters and numbers inside the text.
- or `hb` instead of `daf`, when the export could not reach Sefaria: the same
  lines and margins as read from the PDF; the app finishes the page itself.

`version` must match `VERSION` in the app's `src/lib/dafPage.functions.ts`.
When the app's reader changes, run the export again with `--redo` and push.

The app reads the files through the jsDelivr CDN, e.g.
`https://cdn.jsdelivr.net/gh/davidross01/gemara-daf-data@main/Berakhot/2a.json`

Known gap: the pointed Torah Ohr verses use a font the reader can't read yet,
so `torah` sections keep only the verse references (book, chapter, verse).
