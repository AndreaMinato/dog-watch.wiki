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
