![Diagramma delle classi](https://raw.githubusercontent.com/claudio-unipv/ChatServer/master/uml/chat-project.png)


La comunicazione con i client avviene secondo un [[Protocollo di comunicazione]].

Note
* L'oggetto `Chat` è un Facade Controller.
* La comunicazione con ciascun client è gestita indipendentemente da un thread dedicato. 
* Una versione ridotta del pattern "Command" viene utilizzata per implementare una "dispatch table" che interpreta il protocollo di comunicazione con i client.
* La gestione della persistenza è provvisoria (file di testo che memorizza l'elenco degli utenti registrati).
