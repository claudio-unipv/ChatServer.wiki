1. subito dopo la connessione il client invia il messaggio `HI!`
2. il server risponde con il messaggio `HI!`
3. il client pu\`o quindi inviare uno dei seguenti comandi
* `REGISTER <nickname> <email> <password>` per registrare un nuovo utente
* `LOGIN <nickname> <password>` per effettuare il login (utente gi\`a registrato)
* `SEND <recipient> <message>` per inviare il testo `<message>` all'utente con nickname `<recipient>`
* `BROADCAST <message>` per inviare un messaggio a tutti gli utenti connessi
* `REQ_FRIENDSHIP <user>` per inviare una richiesta di amicizia a `<user>`
* `ACCEPT_FRIENDSHIP <user>` per accettare la richiesta di amicizia di `<user>`
* `REJECT_FRIENDSHIP <user>` per rifiutare la richiesta di amicizia di `<user>`
* `BYE! per effettuare il logout
4. il server risponde ai comandi con i messaggi `OK` e `ERR <description>` a seconda che il comando abbia avuto esito positivo o negativo
5. infine, il server recapita i messaggi ai client nel formato `MESSAGE <sender> <message>`