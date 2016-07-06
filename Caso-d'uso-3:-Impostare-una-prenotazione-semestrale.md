## Impostare una prenotazione semestrale

* PORTATA: applicazione per impostare una prenotazione semestrale
* OBIETTIVO UTENTE: impostare una prenotazione semestrale di un'aula
* ATTORE PRIMARIO: supervisor
* PARTI INTERESSATE:  
supervisor: vuole prenotare un'aula per un intero semestre  
teacher: vuole che gli sia assegnata un'aula per l'intero semestre  
osservatore: vuole verificare la prenotazione delle aule   
* PRECONDIZIONE: il supervisor si è identificato e autenticato
* POSTCONDIZIONE: l'aula è prenotata per un intero semestre
* SCENARIO DI SUCCESSO  
-il supervisor inserisce i requisiti dell'aula che vuole prenotare  
-il sistema verifica la presenza di un'aula con i requisiti specificati  
-il sistema trova l'aula  
-il sistema chiede conferma al supervisor per assegnare l'aula al teacher  
-il supervisor conferma la prenotazione  
-il sistema assegna l'aula al teacher  
* SCENARI ALTERNATIVI  
A-AULA NON DISPONIBILE  
-il supervisor inserisce i requisiti dell'aula che vuole prenotare  
-il sistema verifica la presenza di un'aula con i requisiti specificati  
-il sistema non trova l'aula  
-il sistema suggerisce un'aula che abbia requisiti simili a quelli specificati  
-il supervisor conferma la prenotazione  
-il sistema assegna l'aula al teacher  
B-CRASH DEL SISTEMA   
-il sistema suggerisce al supervisor di ripetere l'operazione  
* FREQUENZA OCCORRENZA: può essere continua 

![sequence](https://github.com/claudio-unipv/Progetto-G/blob/master/docs/sequenceDiagramUseCase3.png)