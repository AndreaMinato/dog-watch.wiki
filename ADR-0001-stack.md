# Stack: Vue SPA, Supabase, Cloudflare TURN, Netlify

L'MVP è una SPA Vue 3 + Vite + TypeScript (niente Nuxt: nessun bisogno di SSR o SEO, il video vive nel browser) ospitata su Netlify. Supabase fornisce identità anonima, segnalazione WebRTC su canali Realtime privati, Edge Functions e Postgres; il TURN di Cloudflare può fare da relay quando il collegamento diretto fallisce (NAT di operatori mobili), con credenziali temporanee generate lato server; è opzionale e per ora spento (vedi [[ADR-0004|ADR-0004-un-solo-ambiente]]). Scelto per restare nei piani gratuiti (Supabase: 200 connessioni, 2M messaggi/mese; Cloudflare TURN: 1 TB/mese) e per tenere aperte app native future (SDK Supabase per Flutter, Tauri riusa la SPA).

## Conseguenze

- Il progetto Supabase gratuito va in pausa dopo 7 giorni di inattività: una GitHub Action pianificata lo contatta ogni 3 giorni.
- La segnalazione è un protocollo di messaggi indipendente dal client, così le app native potranno parlarlo senza riscritture lato server.
