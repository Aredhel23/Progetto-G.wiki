## Prenotare un'aula

* PORTATA: applicazione per prenotare un'aula
* OBIETTIVO UTENTE: prenotare un'aula
* ATTORE PRIMARIO: teacher
* PARTI INTERESSATE:  
teacher: vuole prenotare un'aula  
osservatore: vuole verificare la prenotazione dell'aula   
supervisor: vuole assicurasi che tutto funzioni correttamente
* PRECONDIZIONE: il teacher è identificato e autenticato
* POSTCONDIZIONE: l'aula è prenotata  
* SCENARIO DI SUCCESSO
-il teacher inserisce i requisiti dell'aula che vuole prenotare  
-il sistema verifica la presenza di un'aula con i requisiti specificati  
-il sistema trova l'aula  
-il sistema chiede conferma al teacher per assegnare l'aula  
-il teacher conferma la prenotazione      
-il sistema assegna l'aula al teacher      
* SCENARI ALTERNATIVI  
A-AULA NON DISPONIBILE  
-il teacher inserisce i requisiti dell'aula che vuole prenotare  
-il sistema verifica la presenza di un'aula con i requisiti specificati  
-il sistema non trova l'aula  
-il sistema suggerisce un'aula che abbia requisiti simili a quelli specificati  
-il teacher conferma la prenotazione  
-il sistema assegna l'aula al teacher   
B-CRASH DEL SISTEMA   
-il sistema suggerisce al teacher di ripetere l'operazione
* FREQUENZA OCCORRENZA: può essere continua

![sequence](https://github.com/claudio-unipv/Progetto-G/blob/master/docs/sequenceDiagramUseCase1.png)