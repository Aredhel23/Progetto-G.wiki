 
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

## Caso d'uso 4: Creare account teacher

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

## Caso d'uso 5: Cancellare account teacher

## Caso d'uso 6: Modifica password degli utenti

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

## Caso d'uso 7: Cancellare una prenotazione