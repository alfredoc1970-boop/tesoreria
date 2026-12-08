# Tesoreria

App personale per conti correnti, carte ricaricabili, carta di credito e contanti: entrate, uscite, giroconti, saldi e analisi.

**Privacy:** questo repository contiene solo l'app vuota. I tuoi conti e movimenti restano nel browser del telefono (cifrati se imposti il PIN) e non passano mai da GitHub. Non caricare mai qui il file di backup.

## Metterla online (una volta sola)
1. Carica in questo repository tutti i file del pacchetto (anche `.nojekyll`).
2. Settings → Pages → Source: «Deploy from a branch» → Branch: `main`, cartella `/ (root)` → Save.
3. Dopo un paio di minuti l'app è su `https://alfredoc1970-boop.github.io/tesoreria/`.

## Installarla sul telefono
- **Android (Chrome):** apri l'indirizzo, menu ⋮ → «Installa app».
- **iPhone (Safari):** apri l'indirizzo, Condividi → «Aggiungi alla schermata Home».

Dopo la prima apertura funziona anche senza internet.

## File
- `index.html` — l'app
- `manifest.json` — nome, colori e icone per l'installazione
- `sw.js` — tiene l'app in memoria per l'uso offline (non tocca i dati)
- `icon-*.png` — icone
- `.nojekyll` — dice a GitHub di pubblicare i file così come sono
