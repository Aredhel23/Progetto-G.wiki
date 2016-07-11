## Cancellare una prenotazione

* PORTATA: applicazione per cancellare una prenotazione  
* OBIETTIVO UTENTE: cancellare una prenotazione  
* ATTORE PRIMARIO: supervisor  
* PARTI INTERESSATE: il supervisor vuole eliminare una prenotazione  
* PRECONDIZIONE: il supervisor è identificato
* POSTCONDIZIONE: la prenotazione è cancellata  
* SCENARIO DI SUCCESSO  
-il supervisor inserisce il numero identificativo della prenotazione che vuole cancellare  
-il sistema verifica la presenza di una prenotazione con l'id richiesto  
-il sistema trova e cancella la prenotazione      
* SCENARI ALTERNATIVI  
A-PRENOTAZIONE NON TROVATA  
-il supervisor inserisce il numero identificativo della prenotazione che vuole cancellare  
-il sistema verifica la presenza di una prenotazione con l'id richiesto  
-il sistema non trova la prenotazione  
-il sistema mostra un messaggio di errore     
B-CRASH DEL SISTEMA   
-il sistema suggerisce al supervisor di ripetere l'operazione
* FREQUENZA OCCORRENZA: può essere continua

![sequence](https://github.com/claudio-unipv/Progetto-G/blob/master/docs/sequenceDiagramUseCase7.png)