# Collegamenti diretti tra dispositivi, niente SFU

Ogni Camera invia il proprio flusso direttamente a ciascuno Spettatore (mesh WebRTC), con relay TURN solo quando serve. Niente SFU (LiveKit, Cloudflare Calls): per una casa bastano poche Camere e pochi Spettatori, e si evita un servizio in più e il vincolo al suo SDK. Il prezzo è un limite rigido: la Camera carica una copia per Spettatore e l'upload domestico regge 3–4 copie, quindi una Stanza accetta al massimo 4 Camere e 3 Spettatori.

Se servissero più Spettatori, la via d'uscita è un SFU: la segnalazione cambierebbe, il modello Stanza/Camera/Spettatore no.
