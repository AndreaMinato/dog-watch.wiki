# Stanze persistenti con password verificata lato server

Una Stanza è una riga in Postgres: il nome resta riservato a chi l'ha creata, con la sua password obbligatoria (salvata come hash), finché non resta inutilizzata per 30 giorni. La password è verificata da una Edge Function, che solo allora concede al dispositivo anonimo l'accesso al canale Realtime privato della Stanza (RLS su `realtime.messages`).

## Opzioni considerate

- **Stanze effimere senza server**, con il canale derivato da hash(nome + password): niente database, ma chi sbaglia password finisce in silenzio in una Stanza vuota e chiunque può "riprendersi" un nome appena si svuota. Scartata: per una telecamera dentro casa serve un errore chiaro e un nome che non cambia proprietario.
- **Password facoltativa**: scartata, un nome come `casa-001` è indovinabile e la Stanza mostra l'interno di una casa.
