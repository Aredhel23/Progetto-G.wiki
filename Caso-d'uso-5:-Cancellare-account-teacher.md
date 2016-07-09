## Cancellare account teacher

* PORTATA: applicazione per eliminare account ai teacher  
* OBIETTIVO UTENTE: eliminare account ai teacher  
* ATTORE PRIMARIO: supervisor  
* PARTI INTERESSATE: il supervisor vuole eliminare gli account  
* PRECONDIZIONE: il supervisor è identificato e ha l'email del teacher
* POSTCONDIZIONE: l'account è cancellato  
* SCENARIO DI SUCCESSO:   
-il supervisor vuole eliminare l'account  
-il sistema chiede l'email del teacher  
-il supervisor inserisce l'email del teacher   
-il sistema cancella l'account   
-il sistema dà un messaggio di conferma di avvenuta cancellazione  
* SCENARI ALTERNATIVI:  
A-MANCATA ELIMINAZIONE ACCOUNT  
-il supervisor vuole eliminare l'account  
-il sistema chiede l'email del teacher  
-il supervisor inserisce l'email del teacher   
-il sistema non trova l'account del teacher  
-il sistema mostra un messaggio d'errore  
B-CRASH DEL SISTEMA  
-in qualunque momento il sistema può andare in crash  
-il sistema va in crash  
-il sistema mostra un messaggio d'errore e invita a riprovare più tardi  
* FREQUENZA DI OCCORRENZA: può essere continua  

![sequence](https://github.com/claudio-unipv/Progetto-G/blob/master/docs/sequenceDiagramUseCase5.png)