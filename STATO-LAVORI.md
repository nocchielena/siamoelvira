# Stato dei lavori — siamoelvira.com

Aggiornato: 27 novembre 2026

## Dove siamo

- **Codice**: github.com/nocchielena/siamoelvira (pubblico), ramo `main`. Tutto il lavoro è già qui.
- **Pubblicazione**: GitHub Pages, automatica a ogni push (workflow "Pubblica il sito").
- **Dominio**: `siamoelvira.com` punta a GitHub Pages e mostra il sito nuovo, con HTTPS attivo. `www` e `http` reindirizzano a `https://siamoelvira.com/`.
- **Account GitHub su questo Mac** (`gh auth status`): `nocchielena` (attivo) e `elenanocchi-ui`.

## Fatto

- Sito ricostruito come statico (10 pagine, 3 layout: desktop, tablet, telefono), font Inter al posto di Graphik.
- Repository trasferito su `nocchielena`, Pages attivo.
- Correzioni mobile (commit 39b7f6a): footer su tutte le pagine, pulsante "Invia" visibile su sfondo bianco, spazio sotto i moduli, immagine vuota nel menu.
- DNS su Bluehost spostati su GitHub Pages, HTTPS attivo (verificato 27 novembre 2026).
- Verifica responsive (27 novembre 2026): tutte le pagine hanno la stessa altezza dell'originale su telefono, tablet e computer. Corretto il modulo contatti su telefono (casella messaggio troppo alta, striscia bianca in fondo alla pagina).

- SEO (27 novembre 2026): titoli e descrizioni in `src/data/seo.json`, dati strutturati schema.org (WebSite + Organization) sulla home, icone in `src/assets/icons/`, 404 con noindex. Su Readymag l'indicizzazione era disattivata (`allowindex: false`), per questo Google mostrava "Nessuna informazione disponibile".

## Da fare, in ordine

0. Sostituire l'icona provvisoria ("e" su nero) con il logo [elvira] in `src/assets/icons/` e `src/assets/favicon.svg`.
0. Collegare Google Search Console a siamoelvira.com, inviare la sitemap e chiedere l'indicizzazione della home.

1. Controllare siamoelvira.com dal browser, video di sfondo della home compreso (Vimeo blocca i test automatici).
2. Solo dopo, disdire Readymag.

## Da riprendere più avanti

- Home su telefono: il video di sfondo è fermo sotto il titolo, senza l'animazione allo scorrimento (scelta del 27 novembre 2026, per semplicità). Su computer e tablet l'animazione c'è. Le correzioni sono in `src/data/scroll-fix.json`; per riprovare l'animazione su telefono si cambia lì la voce `…@phone`.

## Miglioramenti possibili (dal design critique)

- Testi alternativi (`alt`) per le immagini, soprattutto i loghi dei partner.
- Icona del menu mobile: aggiungere uno sfondo, ora si sovrappone al contenuto.
- Font: se un giorno si compra la licenza web di Graphik, si cambia in un punto solo (`src/assets/css/site.css`).
- Il modulo contatti usa FormSubmit: al primo invio arriva un'email di conferma da cliccare.

## Comandi utili

```
cd ~/Documents/GitHub/siamoelvira
npm run build    # rigenera site/ da src/
npm run serve    # anteprima su http://localhost:8080
```
