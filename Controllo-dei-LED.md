Il controllo dei LED viene fatto attraverso un decoder [DMX](https://it.wikipedia.org/wiki/Digital_MultipleX).

A livello fisico, la connessione DMX è equivalente a quella della seriale differenziale [RS422/485](https://it.wikipedia.org/wiki/EIA_RS-485). Per la comunicazione si utilizza un integrato [MAX485](https://www.maximintegrated.com/en/products/interface/transceivers/MAX485.html) connesso ad Arduino per convertire a livello fisico il protocollo DMX da un output digitale TTL di Arduino al segnale differenziale.

Siccome utilizziamo Arduino come master DMX, abilitiamo l'uscita del MAX485 e ne disabilitiamo l'ingresso mettendo a 5V sia i pin DE che /RE, mentre connettiamo il segnale digitale in uscita da Arduino al pin DI del MAX485.

Il segnale A (non-invertente) in uscita dal MAX485 va connesso all'ingresso D+ del decoder DMX, mentre il segnale B (invertente) va connesso all'ingresso D-. Fra D+ e D- si inserisce una resistenza di terminazione di 120 Ohm

[[https://github.com/100Makers/serra/blob/master/doc/images/photo_2017-01-10_16-00-17.jpg|alt=DMXSetup]]