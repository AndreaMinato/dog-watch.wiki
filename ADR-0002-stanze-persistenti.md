# Stanze persistenti, identificate da una Chiave generata dal server

Una Stanza è una riga in Postgres identificata dalla sua Chiave: quattro parole italiane casuali (≈44 bit) generate dal server alla creazione, salvate solo come hash. Il Nome della Stanza è un'etichetta non unica. Una Edge Function verifica la Chiave e solo allora concede al dispositivo anonimo l'accesso al canale Realtime privato della Stanza (RLS su `realtime.messages`). La Stanza scade dopo 30 giorni senza ingressi.

Senza account, l'autorità viene dal possesso fisico: solo una Camera (un dispositivo dentro casa) può Rigenerare la Chiave o Chiudere la Stanza, così uno Spettatore intruso non può chiudere fuori i legittimi.

## Opzioni considerate

- **Nome univoco + password scelti dall'utente**: scartata. Il nome univoco rivela quali Stanze esistono ("nome già preso", "Stanza inesistente"), le password umane cadono a un dizionario in 30 giorni, e un blocco dei tentativi per Stanza permetterebbe a chiunque conosca il nome di chiudere fuori il proprietario.
- **Stanze effimere senza server**, con canale derivato da hash(nome + password): scartata, eredita le password deboli e chi sbaglia finisce in silenzio in una Stanza vuota.

## Conseguenze

- Tutti gli errori d'ingresso sono indistinguibili ("Chiave non valida", tempo di risposta costante).
- I tentativi sono limitati per IP (10 falliti/ora, IP salvato come hash per 24 ore), mai per Stanza.
- Un dispositivo perso si neutralizza Rigenerando la Chiave.
