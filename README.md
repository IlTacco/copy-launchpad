# Template Pad

Web app leggera a singolo file HTML (con Service Worker per cache offline) che funziona come una **soundboard di testo** / pad di template cliccabili.

## Funzionalità
- Griglia compatta e responsive di pulsanti copiabili con un clic.
- Gestione completa (`+ Nuovo`, modifica, elimina) direttamente dall'interfaccia.
- **Cache offline** tramite Service Worker (`sw.js`) e `manifest.json`.
- **Salvataggio configurazione** automatico in `localStorage` (`template_pad_config_v1`, include tema e template) + `Esporta JSON` / `Importa JSON`.

## Pubblicazione su GitHub Pages
1. Crea un repository vuoto su GitHub (es. `template-pad`).
2. Esegui in questa cartella:
   ```bash
   git init
   git add .
   git commit -m "Initial commit: Template Pad con cache offline e salvataggio configurazione"
   git branch -M main
   git remote add origin https://github.com/TUO-UTENTE/template-pad.git
   git push -u origin main
   ```
3. Su GitHub vai in **Settings → Pages**, seleziona il branch `main` e la cartella `/ (root)` e salva.
