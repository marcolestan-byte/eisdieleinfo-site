# EisdieleInfo.com — nuova grafica (come gelateriaingredienti.com)

Stessa identità visiva del sito italiano: header blu profondo con la foto
`header-gelatoinfo.jpg` al suo posto, confronto e archivio ridisegnati,
promo del manifesto in un angolo.

Tutti i testi restano in tedesco: il markup usa le stesse chiavi i18n del
sito italiano (`title`, `brandSub`, `subtitle`, `gsKicker`, `gsBtnPoster`…),
e il dizionario tedesco di `app.js` le traduce da solo (IT/DE/EN/ES).

## Cosa caricare nel repo `marcolestan-byte/eisdieleinfo-site`

1. **`index.html`** — sostituisci quello attuale (drag & drop, conferma la
   sovrascrittura). Già patchato con header nuovo, sezioni nuove, promo e
   link corretti verso `https://eisdieleinfo.com/…`.
2. **I tre CSS**, in root del repo:
   - `gi-hero-v2.css` (header)
   - `gi-sections-v2.css` (confronto e archivio)
   - `gi-corner.css` (promo in un angolo)

Nessun'altra modifica: gli ID sono invariati, `app.js` non si tocca.

## Differenze rispetto al sito italiano

- brand: **Eisdiele Info** (non "Gelateria Ingredienti")
- link del calcolatore: `/eis-rezept-rechner` (non `/ricetta-gelato-calcolatore`)
- siti collegati: `bilanciamentovetrina.com/de.html`, `rollmatemobil.com`,
  `ninastories.app/#de`
- promo in un angolo: poster **`manifesto-gelato-sicuro-de.jpg`**
- titolo più compatto (il tedesco è più lungo)

## Publish

**Netlify** — il repo è già collegato: basta il commit di `index.html`.
**GitHub Pages** — non è ancora attivo: Settings → Pages → branch `main`,
cartella `/ (root)` → Save.

L'intro animata si mostra una volta per visita: per vedere subito il sito,
salta l'intro o apri con `?intro=0` in fondo all'indirizzo.
