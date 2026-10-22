# Un solo ambiente, Netlify nativo, TURN solo se serve

Sostituisce le parti operative della spec (#2) e di #16: niente staging, niente release che pubblica, niente wizard.

- **Un solo progetto Supabase** (produzione). Le migrazioni e le Edge Functions vanno online a ogni push su `main` (`deploy.yml`).
- **Netlify collegato al repo**: Deploy Preview native per ogni PR e pubblicazione da `main`. Le anteprime usano il database di produzione.
- **release-please resta** per versioni e changelog da Conventional Commits, ma non pubblica niente.
- **TURN opzionale**: senza i segreti `CLOUDFLARE_TURN_*` le funzioni restituiscono solo lo STUN di Cloudflare. Dalla prima prova reale (22 ottobre 2026) il video funzionava solo sulla stessa rete Wi-Fi, quindi il TURN di Cloudflare è attivo (chiave `little-bread-6d47`): il relay entra in gioco solo quando il collegamento diretto fallisce.
- **Configurazione dei servizi con le CLI** (`gh`, `netlify`, `supabase`), non con uno script.

## Conseguenze

- Un'anteprima di una PR che cambia il database o le funzioni gira contro lo schema di produzione, non contro quello della PR.
- Un merge su `main` è un rilascio: CI deve essere verde prima del merge.
- `supabase … -o json` (CLI 2.121) stampa righe di testo prima del JSON su stdout: per leggerlo da uno script tagliare fino alla prima riga che inizia con `[` o `{`. Uno script che falliva il parsing ha perso la password del database appena generata.
- I runner di GitHub non hanno IPv6 e il token CI non può leggere la config del pooler: le Action si collegano al pooler IPv4 con `--db-url` e la password (variabile `SUPABASE_POOLER_HOST`).
