## Osservare lo stato delle prenotazioni

* PORTATA: applicazione per osservare le aule prenotate
* OBIETTIVO UTENTE: osservare quali aule sono state prenotate
* ATTORE PRIMARIO: osservatore
* PARTI INTERESSATE:  
osservatore: vuole verificare la prenotazione delle aule   
* PRECONDIZIONE: nessuna  
* POSTCONDIZIONE: lo stato delle prenotazioni è stato osservato  
SCENARIO DI SUCCESSO  
-l'osservatore accede al sistema  
-l'osservatore chiede al sistema di vedere le prenotazioni effettuate fino a quel momento  
-l'osservatore osserva lo stato delle prenotazioni  
* SCENARI ALTERNATIVI  
A-CRASH DEL SISTEMA  
-il sistema suggerisce all'osservatore di ripetere l'operazione  
* FREQUENZA OCCORRENZA: può essere continua

![sequence](https://github.com/claudio-unipv/Progetto-G/blob/master/docs/sequenceDiagramUseCase2.png)