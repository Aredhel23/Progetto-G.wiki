 
## Caso d'uso 1: Prenotare un'aula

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

## Caso d'uso 2: Osservare lo stato delle prenotazioni

* PORTATA: applicazione per osservare le aule prenotate
* OBIETTIVO UTENTE: osservare quali aule sono state prenotate
* ATTORE PRIMARIO: osservatore
* PARTI INTERESSATE:  
osservatore: vuole verificare la prenotazione delle aule   
* PRECONDIZIONE: nessuna  
* POSTCONDIZIONE: lo stato delle prenotazioni è stato osservato  
SCENARIO DI SUCCESSO  
-l'osservatore inserisce il link del sito web dove  presente il calendario prenotazioni  
-l'osservatore inserisce il periodo interessato che vuole osservare  
-l'osservatore osserva lo stato prenotazioni sul calendario presente sulla pagina web  
* SCENARI ALTERNATIVI  
A-CRASH DEL SISTEMA  
-il sistema suggerisce all'osservatore di ripetere l'operazione  
* FREQUENZA OCCORRENZA: può essere continua

## Caso d'uso 3: Impostare una prenotazione semestrale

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

## Caso d'uso 4: Gestire Prenotazioni Straordinarie

* PORTATA: applicazione per la gestione straordinaria delle aule
* OBIETTIVO UTENTE: modificare le prenotazioni già esistenti
* ATTORE PRIMARIO: supervisor
* PARTI INTERESSATE: supervisor vuole modificare le prenotazioni, teacher vuol essere avvisato della modifica, osservatore vuole lo stato delle prenotazioni aggiornate
* PRECONDIZIONE: alcune aule già prenotate, il supervisor è identificato
* POSTCONDIZIONE: la modifica della prenotazione ha avuto successo e le parti interessate sono avvisate
* SCENARIO DI SUCCESSO: 
-il supervisor ha bisogno di modificare una prenotazione  
-il supervisor richiede la cancellazione di una prenotazione pre-esistente  
-il sistema chiede di spostare la prenotazione pre-esistente in un'altra aula  
-il supervisor accetta la richiesta del sistema  
-il sistema cancella la prima prenotazione e assegna l'altra aula  
-il sistema avvisa il teacher della modifica  
-il supervisor prenota la prima aula  
-il sistema aggiorna il calendario delle prenotazioni  
* SCENARI ALTERNATIVI:
* A
-il supervisor ha bisogno di modificare una prenotazione  
-il supervisor richiede la cancellazione di una prenotazione pre-esistente  
-il sistema chiede di spostare la prenotazione pre-esistente in un'altra aula  
-il supervisor non accetta la richiesta del sistema  
-il sistema cancella la prima prenotazione  
-il sistema avvisa il teacher della cancellazione  
-il supervisor prenota l'aula  
-il sistema aggiorna il calendario delle prenotazioni  
* B
-il supervisor ha bisogno di cancellare una prenotazione  
-il supervisor richiede la cancellazione di una prenotazione pre-esistente  
-il sistema chiede conferma della cancellazione  
-il supervisor accetta la richiesta del sistema  
-il sistema cancella la prima prenotazione  
-il sistema avvisa il teacher della cancellazione  
-il sistema aggiorna il calendario delle prenotazioni  
* C
-il supervisor ha bisogno di creare una prenotazione  
-il sistema chiede i requisiti della prenotazione   
-il sistema dà la possibilità di scegliere un'aula da prenotare  
-il supervisor sceglie un'aula 
-il sistema chiede conferma della scelta  
-il supervisor conferma la scelta  
-il sistema avvisa il teacher della modifica  
-il sistema aggiorna il calendario delle prenotazioni  
* D CRASH DEL SISTEMA  
in qualunque momento il sistema può andare in crash  
-il sistema va in crash   
-il sistema mostra un messaggio d'errore e invita a riprovare più tardi  
* FREQUENZA DI OCCORRENZA: può essere continua.

## Caso d'uso 5: Creare account teacher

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


