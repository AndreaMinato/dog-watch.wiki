# Glossario

dog-watch trasforma dispositivi con fotocamera in un monitor per animali domestici: alcuni dispositivi riprendono una stanza, altri la guardano a distanza.

## Stanza e accesso

**Stanza** (`Room`):
Luogo virtuale in cui Telecamere e Spettatori si incontrano, identificato dalla sua Chiave.
_Evitare_: room, canale, sessione

**Chiave** (`RoomKey`):
Segreto di quattro parole italiane generato alla creazione della Stanza; è l'unico modo per entrarci e la identifica.
_Evitare_: password, codice, PIN, token

**Nome della Stanza** (`RoomName`):
Etichetta leggibile della Stanza (es. "Casa al mare"); non è unica e non dà accesso.
_Evitare_: ID, identificativo

**Rigenerare la Chiave** (`rotateKey`):
Sostituire la Chiave con una nuova, espellendo ogni altro dispositivo; possibile solo da una Telecamera.
_Evitare_: reset password, cambiare password

**Chiudere la Stanza** (`closeRoom`):
Cancellare definitivamente la Stanza e i suoi dati; possibile solo da una Telecamera.
_Evitare_: eliminare, archiviare

## Dispositivi

**Telecamera** (`Camera`):
Dispositivo entrato in una Stanza per trasmettere video e audio dell'ambiente, con un nome unico nella Stanza (es. "soggiorno").
_Evitare_: camera (si confonde con le stanze di casa, es. "camera da letto"), emettitore, sorgente, server, webcam

**Spettatore** (`Viewer`):
Dispositivo entrato in una Stanza per guardarne le Telecamere, con un soprannome visibile agli altri (es. "Andrea").
_Evitare_: visualizzatore, client, osservatore

**Ruolo** (`Role`):
La funzione, Telecamera o Spettatore, che un dispositivo ricopre in una Stanza; un dispositivo ne ha una sola alla volta.

**Mascotte** (`Mascot`):
L'animale che rappresenta un dispositivo nella Stanza, scelto o proposto quando il dispositivo entra; non è unica e non identifica né dà accesso.
_Evitare_: avatar, icona, personaggio
