
#CASI D'USO IN SINTESI
Un teacher richiede la prenotazione di un'aula con cadenza settimanale, specificando i dettagli. Il sistema riserva un'aula con i requisiti, specificati dall'utente e conseguentemente aggiorna l'elenco delle prenotazioni. L'osservatore può visualizzare l'elenco delle prenotazioni. Il master può osservare e modificare tutto il calendario delle prenotazioni.

#PRENOTARE UN' AULA

* PORTATA: applicazione per prenotare un'aula
* OBIETTIVO UTENTE: prenotare un'aula
* ATTORE PRIMARIO: teacher
* PARTI INTERESSATE:  
teacher: vuole prenotare un'aula  
osservatore: vuole verificare la prenotazione dell'aula   
supervisor: vuole assicurasi che tutto funzioni correttamente
* PRECONDIZIONE: il teacher e identificato e autenticato
* POSTCONDIZIONE: l'aula è prenotatata  
SCENARIO DI SUCCESSO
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

#OSSERVARE LA PRENOTAZIONE DELL'AULA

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
-il sistema suggerisce al teacher di ripetere l'operazione  
* FREQUENZA OCCORRENZA: può essere continua

#IMPOSTARE UNA PRENOTAZIONE SEMESTRALE

* PORTATA: applicazione per impostare una prenotazione semestrale
* OBIETTIVO UTENTE: impostare una prenotazione semestrale di un'aula
* ATTORE PRIMARIO: supervisor
* PARTI INTERESSATE:  
supervisor: vuole prenotare un'aula per un intero semestre  
teacher:vuole che gli sia assegnata un'aula per l'intero semestre  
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
-il sistema suggerisce al teacher di ripetere l'operazione  
* FREQUENZA OCCORRENZA: può essere continua 

