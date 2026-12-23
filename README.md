# Stigliano Ferramenta, sito vetrina

Sito di una pagina per Stigliano Ferramenta Tecnica, via Argine 600, Napoli.

## File

- `index.html`: la pagina. Usa Tailwind CSS via CDN (`@tailwindcss/browser` 4.1.14).
- `img/`: foto e logo presi da stiglianoferramenta.it, ridimensionati in WebP.
- `font/`: il carattere Archivo (licenza SIL OFL), servito dal sito stesso e non da Google Fonts.

Per pubblicare, carica `index.html`, `img/` e `font/` nella cartella principale dell'hosting.

## Modifiche frequenti

- **Orari**: nella tabella `id="orari"` e nel blocco `application/ld+json` in alto, che serve a Google.
- **Marchi**: un `<li>` per marchio nell'elenco `id="elenco"`. La ricerca si aggiorna da sola.
- **Colori**: `--color-blu`, `--color-arancio` (dal logo) e `--color-corten` (dalla facciata), in cima al file.

## Fonte dei contenuti

Testi, orari, contatti e marchi vengono dal sito stiglianoferramenta.it (consultato a dicembre 2026).
Il link alla privacy policy punta alla pagina del vecchio sito: va ricreata prima di spegnerlo.
