![Class diagram persistence](https://raw.githubusercontent.com/claudio-unipv/ChatServer/master/uml/chat-project-db.png)

Il sottosistema per la persistenza gestisce due tipologie di informazioni rappresentate dalle classi "POJO" `UserData` e `Friendship`.  La sua struttura è ispirata al framework per la persistenza di Larman (mapping indiretto), ma con alcune semplificazioni:
* Non si tratta di un meccanismo generico (la persistenza di ogni classe è gestita esplicitamente).
* `PersistenceFacade` avrebbe potuto essere un Singleton (ma in questo progetto non serve).
* Per gli `UserData` si usa una cache.
* Nessuna cache per `Friendship`.
* Nessuna gestione delle transazioni.
* Nessuna gestione delle associazioni.
* Per il momento la factory si limita a creare le varianti RDB.

La classe `RDBOperations` definisce tutte le query SQL.

## DBMS
Come DBMS si è scelto [HyperSQL](http://hsqldb.org/) che presenta diversi vantaggi
* semplicità di installazione: è sufficiente copiare il file JAR e renderlo accessibile al progetto (in questo caso si trova nella directory `lib`);
* semplicità di gestione: la base di dati è memorizzata in alcuni file (in questo caso sono nella directory `db`).
 
Il database contiene due tabelle, create con i comandi:
```
CREATE TABLE Users (
       Nickname VARCHAR(20) PRIMARY KEY,
       Email VARCHAR(30) NOT NULL,
       Password VARCHAR(15) NOT NULL
)

CREATE TABLE Friendships (
       Requester VARCHAR(20) FOREIGN KEY REFERENCES Users(Nickname),
       Requested VARCHAR(20) FOREIGN KEY REFERENCES Users(Nickname),
       Status CHAR(10),
       PRIMARY KEY (Requester, Requested)
)
```
dove il campo `Status` può assumere i valori `ACCEPTED`, `REJECTED`, e `PENDING`.

Si può accedere alla base tramite il tool di HyperSQL invocabile con il comando
```
java -cp lib/hsqldb.jar org.hsqldb.util.DatabaseManagerSwing
```
lanciato da terminale dalla directory root del progetto.  Nella finestra di connessione indicare "HSQL Database Engine Standalone" nel campo "Type" e  "jdbc:hsqldb:file:db/chat"  nel campo "URL".

