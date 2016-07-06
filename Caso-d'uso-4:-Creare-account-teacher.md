## Creare account teacher

* PORTATA: applicazione per creare account ai teacher
* OBIETTIVO UTENTE: creare account ai teacher
* ATTORE PRIMARIO: supervisor
* PARTI INTERESSATE: il supervisor vuole creare gli account, il teacher vuole avere l'account per prenotare le aule
* PRECONDIZIONE: il supervisor è identificato e ha i dati del teacher
* POSTCONDIZIONE: l'account è creato
* SCENARIO DI SUCCESSO:   
-il supervisor vuole creare l'account  
-il sistema chiede i dati del teacher  
-il supervisor inserisce i dati che consistono in nome, cognome ed e-mail, il sistema genera automaticamente una password    
-il sistema registra i dati  
-il sistema dà un messaggio di conferma di avvenuta registrazione  
-il sistema manda una conferma di avvenuta registrazione al teacher  
* SCENARI ALTERNATIVI:
A  
-in qualunque momento il sistema può andare in crash  
-il sistema va in crash  
-il sistema mostra un messaggio d'errore e invita a riprovare più tardi  
* FREQUENZA DI OCCORRENZA: può essere continua  