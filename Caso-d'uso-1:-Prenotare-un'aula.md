## Prenotare un'aula

* PORTATA: applicazione per prenotare un'aula  
* OBIETTIVO UTENTE: prenotare un'aula  
* ATTORE PRIMARIO: teacher o supervisor   
* PARTI INTERESSATE: un teacher o il supervisor vuole prenotare un'aula  
* PRECONDIZIONE: il teacher è identificato  
* POSTCONDIZIONE: l'aula è prenotata  
* SCENARIO DI SUCCESSO
-l'utente inserisce i requisiti dell'aula che vuole prenotare  
-il sistema verifica la presenza di un'aula con i requisiti specificati  
-il sistema trova l'aula  
-il sistema chiede conferma all'utente per assegnare l'aula  
-l'utente conferma la prenotazione      
-il sistema assegna l'aula al teacher      
* SCENARI ALTERNATIVI  
A-AULA NON DISPONIBILE  
-l'utente inserisce i requisiti dell'aula che vuole prenotare  
-il sistema verifica la presenza di un'aula con i requisiti specificati  
-il sistema non trova l'aula  
-il sistema suggerisce un'aula che abbia requisiti simili a quelli specificati  
-l'utente conferma la prenotazione  
-il sistema assegna l'aula al teacher   
B-CRASH DEL SISTEMA   
-il sistema suggerisce all'utente di ripetere l'operazione
* FREQUENZA OCCORRENZA: può essere continua

![sequence](https://github.com/claudio-unipv/Progetto-G/blob/master/docs/sequenceDiagramUseCase1.png)