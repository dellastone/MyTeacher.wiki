# Welcome to the MyTeacher wiki!

## Sezione Introduttiva
### Team members:
* Nicola Casagrande nicola.casagrande@studenti.unitn.it nicolacasagrande-unitn 209580
* Daniele Della Pietra daniele.dellapietra@studenti.unitn.it {dellastone e Daniele Della Pietra} (sono lo stesso account ma per un errore per alcuni commit risultano separati) 209238
* Lorenzo Antonio Riva lorenzoantonio.riva@studenti.unitn.it LorenzoUniTN 208938

### Project Idea:
Il progetto MyTeacher ha come obiettivo la realizzazione di un’applicazione web in grado di facilitare la ricerca di un insegnante per le ripetizioni in alcune materie scolastiche da parte di studenti di diverse fasce di età.

### Links:
* Github repository: https://github.com/dellastone/MyTeacher
* Apiray: https://myteacher.docs.apiary.io
* Heroku: https://myteacher2022.herokuapp.com/

## Sezione generale
### Organizzazione repository
Il file index.js è il file che viene eseguito quando l’applicazione viene fatta partire, si occupa di connettere l’applicazione al database utilizzando l’URL specificato nel file .env. 
All’interno della cartella static si trovano tutti i file relativi al front-end, all’interno si trova anche la cartella media che contiene tutte le immagini necessarie per l’applicazione, la cartella script con i file js relativi alla parte frontend e la cartella style con i file css.
Nella cartella db_connection si trova la cartella models nella quale sono definiti i modelli di mongoose utilizzati dall’applicazione.
Nella cartella app si trova il file app.js che inizializza gli endpoint per le API utilizzando express, la cartella authentication in cui si trovano i file relativi al login (authentication.js e tokenchecker.js), alla registrazione e alla restituzione dati utente (userData.js), la cartella ricerca nella quale è presente il file ricerca.js relativo alla ricerca dei professori nel database, la cartella Lections dove si trova l'API per aggiungere nuove lezioni al proprio calendario (addLections.js), i file per restituire la lista delle lezioni prenotate o non prenotate di un utente (lections.js e notBookedLections.js) e l'API per prenotare una lezione (booking.js). Infine ci sono la cartella conto che contiene l'API per restituire il conto dell'utente (getConto.js) e l'API per ricaricare il conto ed effettuare pagamenti (ricarica.js, payLection.js) e la cartella front_end_api che contiene il file checkLogin.js necessario solo alla parte di frontend per controllare lo stato di login dell'utente.


### Strategia di Branching
Gitflow Workflow

### Product backlog
https://docs.google.com/document/d/1zAQUU-qoD3C6EOHP7mcphtL7RXJWkPFzi8Yx1GWHFhQ/edit?usp=sharing

### Definizione di "Done"

* il codice è adeguatamente documentato 
* il codice compila senza dare errori
* l’applicazione è stata testata in versioni recenti dei tre browser più utilizzati: Chrome, Safari e Mozilla Firefox
* l’applicazione è utilizzabile attraverso una pagina web che non presenta elementi non funzionanti
* sono stati scritti dei casi di test ed il codice è stato testato eseguendo tutti i casi di test
* il codice è stato revisionato e testato anche da un altro membro del gruppo
* l’applicazione funziona come atteso dall’utente eseguendo le funzioni previste dalla user story come indicato nella how to demo
* è stato eseguito il commit del codice e il merge con il branch develop


## Sezione Sprint #1

### Goal
Il nostro obiettivo per questo sprint è quello di avere un’applicazione web che permetta ad un utente di registrarsi, di effettuare il login all’applicazione e di ricercare un insegnante per delle ripetizioni in modo da poter poi prenotare una lezione con l'insegnante scelto.

### Sprint Planning
Durante lo sprint planning meeting abbiamo deciso lo sprint goal e valutato la disponibilità in termini di ore del team, la capacity decisa è stata di 81 ore. Utilizzando un focus factor del 70% abbiamo calcolato la velocity stimata per il primo sprint, il risultato è stato 57 ore. Abbiamo selezionato le user stories una alla volta partendo da quella con maggiore importanza seguendo l’approccio commitment-driven, le abbiamo poi suddivise in task e abbiamo stimato l’impegno in termini di ore richiesto da ogni task utilizzando il planning poker in modo da raggiungere un accordo tra tutti i membri del team. Come risultato abbiamo ottenuto uno sprint backlog con quattro user-stories: registrazione, login, ricerca professori e prenotazione delle lezioni.

Sprint Backlog: https://docs.google.com/spreadsheets/d/1VvESNaH9IBZ9t54knjPB77RqtmLxUkAyMlyd6kZjGk8/edit?usp=sharing

### Test cases
https://docs.google.com/spreadsheets/d/1ptPem9vvzm-lYgE6CGLpBGJQeoNAWSUwaNixcy_4zsk/edit?usp=sharing

### Sprint Review
Alla fine del primo sprint l’applicazione funziona come previsto dal goal dello sprint. Un utente è in grado di registrarsi all’applicazione come studente o come professore, inserendo tutti i dati previsti dalle user stories. L’utente può ricercare un professore e prenotare una lezione in uno degli slot disponibili dal profilo del professore. Ci siamo però resi conto che l’inserimento delle lezioni nel database deve essere eseguito dal professore e per il momento ciò non è possibile, esse possono essere aggiunte solo manualmente nel database, sarà quindi necessario implementare questa funzione nel prossimo sprint.

### Product Backlog Refinement
Abbiamo deciso di aggiungere alcune user stories:
* Come utente voglio visualizzare il mio nome utente e la mia immagine nelle pagine dell’applicazione per sapere se sono loggato oppure no. 
* Come utente vorrei poter visualizzare il mio profilo con tutti i dati che ho inserito al momento della registrazione o in successive modifiche.
* Come utente voglio poter cancellare la prenotazione di una lezione nel caso in cui io non possa più partecipare per qualche motivo.



### Sprint Retrospective
Durante lo sprint retrospective abbiamo discusso di ciò che è andato bene durante lo sprint e di ciò che invece non è andato molto bene.

Cose che sono andate bene:
* La comunicazione tra i membri del team e le decisioni prese si sono rivelate per la maggior parte corrette
* Il software e l’hardware utilizzati si sono rivelati adatti all’applicazione da sviluppare, in particolare l’utilizzo di nodejs e del linguaggio javascript hanno semplificato molto lo sviluppo del back end 
* Alcune delle attività previste hanno richiesto meno tempo di quello stimato, in particolare la parte di documentazione delle API

Cose che sono andate male:
* Ci sono state delle difficoltà iniziali nell’utilizzo di nodejs e MongoDB poiché nessun membro del team li aveva mai utilizzati in precedenza, questo problema però non si ripeterà nel prossimo sprint 
* Alcune attività come la registrazione dell’utente al database, la prenotazione delle lezioni e il design della user interface hanno richiesto più tempo del previsto
* La prenotazione delle lezioni ha come prerequisito il fatto che il professore abbia la possibilità di specificare gli orari in cui è disponibile per dare delle lezioni 

## Sezione Sprint #2

### Goal
Il nostro obiettivo per questo sprint è quello di migliorare la prenotazione delle lezioni implementata precedentemente dando la possibilità ai professori di selezionare gli orari in cui sono disponibili a dare delle lezioni. Vogliamo inoltre permettere a tutti gli utenti di visualizzare il proprio profilo e quello dei professori. Gli utenti potranno inoltre avere un conto in modo da tenere sotto controllo le loro transazioni nel sistema. Il conto può essere ricaricato tramite carta di credito e il denaro presente sul conto può essere utilizzato per pagare le lezioni.

### Sprint Planning

Durante lo sprint planning meeting abbiamo deciso lo sprint goal e abbiamo valutato la capacity del team per questo secondo sprint, nello sprint precedente siamo quasi riusciti a mantenere la velocity ideale, per questo motivo abbiamo deciso di aumentare la velocity a 66. 
Abbiamo deciso di rimuovere alcune user stories: ricevere pagamenti e visualizzare il calendario degli insegnanti che sono state integrate in altre user stories, rispettivamente pagare per le lezioni e prenotare una lezione. Le priorità di alcune user stories sono inoltre state cambiate poiché rappresentavano in realtà dei prerequisiti per altre user stories che erano state identificate come più importanti. 
Abbiamo selezionato le user stories una alla volta partendo da quella con maggiore importanza seguendo l’approccio commitment-driven, le abbiamo poi suddivise in task e abbiamo stimato l’impegno in termini di ore richiesto da ogni task utilizzando il planning poker in modo da raggiungere un accordo tra tutti i membri del team. Abbiamo ottenuto uno sprint backlog composto da sette user stories: prenotare una lezione, visualizzare stato login, visualizzare profilo utente, modificare il proprio calendario, avere un conto legato all’account, ricaricare il proprio conto e pagare per le lezioni. Inoltre abbiamo inserito la fase di testing dell’applicazione e considerato anche il deploy finale. 

Nota Pagamento: 
In questo progetto non può essere implementato un reale pagamento per le lezioni, per questo motivo abbiamo deciso di implementare una simulazione del pagamento in cui l’utente inserisce un numero di carta di credito per ricaricare il proprio conto MyTeacher, ovviamente il denaro non viene realmente prelevato dalla carta ma viene aggiunto al conto dell’utente senza effettuare nessun controllo sull’effettiva validità della carta o sul denaro presente sulla carta. Successivamente i pagamenti effettuati dagli utenti avvengono normalmente utilizzando i propri conti MyTeacher.

Sprint Backlog: https://docs.google.com/spreadsheets/d/1vC14XydFFsS8IuS8nudjRH_ur9W2KZQpoh2XanNecuw/edit?usp=sharing 

### Test cases
https://docs.google.com/spreadsheets/d/1ptPem9vvzm-lYgE6CGLpBGJQeoNAWSUwaNixcy_4zsk/edit?usp=sharing

### Sprint Review
Alla fine del secondo sprint l’applicazione funziona come previsto dal goal dello sprint. Nel primo sprint erano stati riscontrati dei problemi in quanto un utente non poteva visualizzare il proprio stato di login oppure aggiungere una lezione al proprio calendario. Nello sprint due questi problemi sono stati risolti e ora un utente è in grado di visualizzare il proprio stato di login e di aggiungere una lezione al proprio calendario. Un utente può inoltre visualizzare i dati registrati nel proprio profilo e le lezioni da lui create (nel caso sia un professore). Per quanto riguarda il pagamento delle lezioni è stato aggiunto un conto MyTeacher per ogni utente ed ora gli utenti possono visualizzare il proprio saldo e ricaricare il proprio conto tramite carta di credito, possono inoltre effettuare dei pagamenti ad altri utenti tramite il proprio conto. 
Tutti i test previsti a inizio sprint sono stati disegnati ed implementati, inoltre sono state implementate le GitHub Actions ed è stato effettuato il deploy dell’applicazione su Heroku.

### Product Backlog Refinement
Durante questo sprint ci siamo resi conto di alcune funzioni mancanti all’interno dell’applicazione che potrebbero essere utili nel caso in cui un utente voglia cancellare la prenotazione di una lezione o nel caso in cui un professore voglia rimuovere una lezione una volta che essa è già stata prenotata, infatti è necessario che venga effettuato un rimborso nel caso in cui vi sia una rimozione di una lezione da parte di uno dei due utenti coinvolti.
Inoltre abbiamo pensato che un utente possa anche voler cancellare il proprio account MyTeacher.

Abbiamo quindi aggiunto le seguenti user stories:
* Come studente voglio poter ricevere un rimborso nel caso in cui il professore decida di cancellare una lezione che avevo prenotato o nel caso in cui io abbia cancellato una prenotazione entro un determinato periodo.
* Come utente voglio poter cancellare il mio account nel caso in cui io non abbia più intenzione di utilizzare il servizio MyTeacher, in questo modo tutti i miei dati verranno rimossi dall’applicazione.

### Sprint Retrospective
Sprint Retrospective
Durante lo sprint retrospective abbiamo discusso di ciò che è andato bene durante lo sprint e di ciò che invece non è andato molto bene.

Cose che sono andate bene:
* La comunicazione tra i membri del team e le decisioni prese si sono rivelate per la maggior parte corrette
* Durante questo secondo sprint i membri del team avevano una conoscenza maggiore dello stack tecnologico utilizzato, di conseguenza la velocity è stata maggiore rispetto a quella del primo sprint e lo è stata più di quanto ci aspettavamo

Cose che sono andate male:
* L’implementazione dei casi di test ha richiesto molto più tempo del previsto, questo a causa di alcuni problemi con le mocking functions di jest utilizzate per eseguire il mock dei metodi di mongoose e al numero dei casi di test necessari per la nostra applicazione

## Sezione finale

### Diagramma infrastrutturale del deploy finale
Il client può comunicare con il server effettuando delle richieste HTTP ( come GET, POST, DELETE) alle API da noi sviluppate.
Le API, utilizzando NodeJs e librerie come ExpressJS e Mongoose, comunicano con il database (MongoDB), elaborano una risposta in formato JSON e la inviano alla UI. Quest'ultima invierà al client una pagina HTML.

![](https://github.com/dellastone/MyTeacher/blob/main/wiki_images/Blankdiagram.jpeg)

### CI/CD
All'interno della repository Github abbiamo utilizzato una Github Action per fare in modo che ad ogni evento di "Push" all'interno del branch principale vengano eseguiti i test necessari a garantire l'affidabilità alla nostra Web App.
Utilizzare CI e CD ci ha quindi permesso di rilasciare con frequenza un prodotto parziale ma allo stesso tempo funzionale. Per quanto riguarda la fase di deploy abbiamo riscontrato alcuni problemi utilizzando la Github action fornitaci durante le lezioni per questo motivo abbiamo utilizzato un tool presente sul sito di Heroku che permette di collegare la repository con Heroku e fare in modo che ad ogni push sul branch main venga effettuato il deploy automaticamente una volta passati i test.


### Stack tecnologico utilizzato
Per l’implementazione del back-end abbiamo utilizzato NodeJS e il linguaggio JavaScript, abbiamo utilizzato il modulo “express” di NodeJS per implementare le API e il modulo “jsonwebtoken” per creare un token di login per l’utente. Abbiamo poi utilizzato il modulo “express-validator” per verificare la validità delle informazioni inserite dall’utente.
Abbiamo utilizzato il database non relazionale MongoDB e il modulo “mongoose” per comunicare con il database da NodeJS.
Per il testing delle API abbiamo utilizzato Jest e il modulo “supertest” per effettuare i test senza dover avviare l’applicazione. Invece di effettuare le operazioni relative al testing direttamente sul database abbiamo utilizzato le mock functions di Jest per simulare l’esecuzione dei metodi di mongoose.
Per il front-end abbiamo utilizzato HTML, CSS e Bootstrap per la struttura e l’aspetto della pagina, abbiamo utilizzato JavaScript e jQuery per la manipolazione del DOM e l’implementazione degli aspetti dinamici della pagina.
Per il deploy abbiamo utilizzato la piattaforma Heroku e le GitHub Actions in modo da effettuare il testing e il deploy in automatico ad ogni push nel branch main.

### Conclusioni
In conclusione durante questi due sprint siamo riusciti a implementare molte delle user stories previste dal nostro progetto, l’obiettivo iniziale dell’applicazione MyTeacher era quello di mettere in comunicazione degli studenti in cerca di professori per le ripetizioni e i professori stessi. Dopo questi due sprint l’applicazione permette già a studenti e professori di registrarsi ed effettuare il login, permette inoltre agli studenti di prenotare delle lezioni con i professori per una materia e un argomento da loro scelti tra quelli offerti dal professore e di pagare la lezione. Crediamo quindi che l’applicazione offra già dei servizi sufficienti rispetto a quelli che erano gli obiettivi prefissati all’inizio del progetto, nonostante questo ci sono ancora vari miglioramenti che possono essere implementati seguendo le user stories con priorità minore che non siamo riusciti a implementare in questi due sprint.
