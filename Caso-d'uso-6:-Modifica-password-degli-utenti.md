## Modifica password degli utenti

* PORTATA: applicazione per modificare la password di un utente
* OBIETTIVO UTENTE: modificare la password di un utente
* ATTORE PRIMARIO: supervisor o teacher
* PARTI INTERESSATE: l'utente vuole modificare la password
* PRECONDIZIONE: l'utente è identificato
* POSTCONDIZIONE: la password è modificata
* SCENARIO DI SUCCESSO:   
-l'utente vuole modificare la password  
-il sistema chiede i dati dell'utente    
-l'utente inserisce i dati che consistono in e-mail, password attuale e password nuova  
-il sistema controlla che la password rispetti i requisiti di sicurezza      
-il sistema registra i dati  
-il sistema dà un messaggio di conferma di avvenuta modifica   
* SCENARI ALTERNATIVI:  
A-PASSWORD NON SICURA  
-l'utente vuole modificare la password  
-il sistema chiede i dati dell'utente    
-l'utente inserisce i dati che consistono in e-mail, password attuale e password nuova  
-il sistema controlla che la password rispetti i requisiti di sicurezza      
-il sistema mostra un messaggio d'errore perché la password non è sicura e invita a riprovare più tardi  
B-CRASH DEL SISTEMA   
-in qualunque momento il sistema può andare in crash  
-il sistema va in crash  
-il sistema mostra un messaggio d'errore e invita a riprovare più tardi  
* FREQUENZA DI OCCORRENZA: può essere continua  

![sequence](https://github.com/claudio-unipv/Progetto-G/blob/master/docs/sequenceDiagramUseCase6.png)