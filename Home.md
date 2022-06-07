# Sezione introduttiva

- Giuseppe Alessio Sciumè, 209171, @Sciumegpp00
- Alessandro Zanola, 210547, @alezanola
- Giulia Paternolli, 213459, @giuliapaternolli

### Project idea

Il nostro progetto intende fornire uno spazio dove poter lasciare in maniera sicura i propri bagagli (di qualsiasi tipo) e di gestire tali spazi in maniera semplice tramite una web app. Questi armadietti saranno dislocati per varie città in punti strategici come stazioni, centri commerciali, piazze, ecc. I locker possono essere utilizzati soprattutto per depositare bagagli o zaini per visitare senza fatiche la città che si sta visitando.

Attraverso questo applicativo sarà possibile prenotare un armadietto di una data misura, gestire le proprie prenotazioni e visualizzare la posizione di tutti gli armadietti esistenti in un’area richiesta. Sarà inoltre possibile creare il proprio account, accumulare punti fedeltà, accedere a sconti e registrare le proprie carte di credito. La prenotazione degli armadietti potrà avvenire attraverso la mappa disponibile all’interno della web app, oppure visualizzando i locker più vicini alla propria posizione. Per usufruire di un locker sarà necessario scannerizzare un QR code presente sopra il locker e, solo successivamente, questo si aprirà. La lista dei locker prenotati sarà disponibile sia sulla schermata home, che in una sezione dedicata, in cui si avrà anche lo storico delle prenotazioni. Infine, i punti fedeltà saranno acquisiti grazie alla prenotazione di armadietti e potranno poi essere utilizzati per la creazione di buoni acquisto.

### Links

- GitHub
    - Web
        - [https://github.com/EasyLocker/web](https://github.com/EasyLocker/web)
    - Api
        - [https://github.com/EasyLocker/api](https://github.com/EasyLocker/api)
- Apiary:
    - [https://easylocker.docs.apiary.io](https://easylocker.docs.apiary.io/)
- Heroku
    - Production: web - api
        - Web: [https://easylocker.herokuapp.com](https://easylocker-staging.herokuapp.com/)
        - Api: [https://easylocker-api.herokuapp.com](https://easylocker-api.herokuapp.com)
    - Staging
        - Web: [https://easylocker-staging.herokuapp.com](https://easylocker-staging.herokuapp.com/)
        - Api: [https://easylocker-staging-api.herokuapp.com](https://easylocker-staging-api.herokuapp.com)

# Sezione generale

### Organizzazione Repository

Ci sono due repositories della piattaforma:

- [api](https://github.com/EasyLocker/api) → contenente il server rest per offrire i servizi di EasyLocker
- [web](https://github.com/EasyLocker/web) → contenente le interfacce della web app

### Organizzazione repository: Api

L’api contiene nella root i files di configurazione:

- `.github` → files di configurazione delle GitHub Actions
- `package.json` → contenente i pacchetti usati dall’applicazione
- `docker-compose.yml` → configurazione di docker per l’uso di MongoDB in locale
- `README.md` → spiega come inizializzare il repository, in particolare come deve essere creato il file con le variabili di sistema `.env`
- `index.js` → inizializza la connessione al database ed espone il server http

Inoltre, ha la seguente struttura delle cartelle:

- `public` → cartella con i files statici serviti dal backend
- `src` → cartella contenente tutti i file sorgenti dell’applicazione
    - `config` → files di configurazione dell’applicazione
    - `db_models` → modelli delle collections del database (usando la libreria Mongoose)
    - `middlewares` → middleware usati con Express
    - `routes` → endpoint rest dell’applicazione
    - `utils` → utilities utili per lo sviluppo (string validators)

### Organizzazione repository: Web

Il Web contiene nella root i files di configurazione:

- `.github` → files di configurazione delle GitHub Actions
- `package.json` → contenente i pacchetti usati dall’applicazione
- configurazione di eslint per controllare la code quality
- configurazione di typescript
- `index.html` → file root html che importa l’intera applicazione

Inoltre, ha la seguente struttura delle cartelle:

- `public` → files statici serviti dal frontend
- `src` → file sorgenti dell’applicazione
    - `assets` → files statici come immagini, grafiche e fogli di stili
    - `components` → componenti di Vue utilizzati nell’applicazioni
    - `models` → interfacce TypeScript utili per la tipizzazione degli oggetti utilizzati nei componenti
    - `plugins` → files di configurazioni di plugin e librerie esterne
    - `router` → files di configurazione delle routes dell’applicazione
    - `stores` → files di inizializzazione dello store con Pinia dell’applicazione
    - `views` → contiene tutte le *views* dell’applicazione, cioè tutti i componenti di Vue che rappresentano le pagine della piattaforma

### Strategia di Branching

È stato applicato GitFlow, modello che prevede due branches principali:

- `main` → contiene la versione stabile pubblicata in *production*
- `develop` → contiene la versione beta che contiene tutte le ultime funzioni implementate che potrebbero contenere ancora dei bug. Questa versione è pubblicata in un ambiente di staging per la verifica del corretto funzionamento della piattaforma.

Per lo sviluppo di ogni feature deve essere creato un *feature branch* che rimarrà aperto finché la feature non sarà completata. Alla sua conclusione, avviene il merge in develop delle modifiche apportate.

In seguito alle implementazioni delle funzioni previste per lo sprint in corso, si procede con l’apertura di una release e il merge nel branch `main` di tutte le ultime funzioni.

### Product backlog

> [Link a product backlog (foglio excel google)](https://docs.google.com/spreadsheets/d/1XnYjN8ky-jLP8L0GTr5hr5amuzxlMypDKjgAMYytmyg/edit?usp=sharing)
> 

### Definition of done

- Il codice è opportunamente commentato
- Le API sono documentate correttamente e in modo completo (non ci devono essere endpoint non documentati)
- Il codice è opportunamente testato con tutti i corner-cases
- Non ci sono bug conosciuti
- Ogni parte di codice è testata da almeno uno degli altri membri
- Il codice deve avere almeno l’80% di coverage degli unit tests

# Sezione Sprint #1

### Goal

Inizializzazione dei progetti e implementazione del sistema di registrazione e autenticazione.

### Sprint Planning

Durante il meeting abbiamo compreso le difficoltà in quanto a tempistiche e a conoscenze per questo primo sprint. Per questo motivo si è deciso di fissare come capacity un valore iniziale di 75 story points, con l’obiettivo di coprirne almeno il 70%. Si è inoltre stabilito di considerare in un secondo momento il testing ed il deployment di ogni use case, il primo perché doveva ancora essere approfondito in classe ed il secondo perché, essendo il progetto in una fase iniziale, è infruttuoso effettuare fin da subito un deployment di una piattaforma senza funzioni di base.

Durante la discussione per la definizione di story points ed efforts, il team si è dimostrato per lo più in accordo. Infine, per avere una certezza maggiore di rispettare la capacity dello sprint ed avere un prodotto pronto all’uso, si è deciso di iniziare con le 3 user stories più importanti: registrazione, login e logout. La suddivisione in task di queste user stories aveva in comune il design delle API e l’implementazione dei metodi rest, mentre le task relative al database e alla UI erano relative solo a due delle tre.

> [Link backlog (spreadsheet)](https://docs.google.com/spreadsheets/d/1WuoTyBb0Rik4nKrK5Pg9WRZq7Pc2YFs7LvfBloKNu54/edit?usp=sharing)
> 

### Test cases

> [Test cases table](https://www.notion.so/5d805b6832ab433f8918d8b0404c23a9)
> 

### Sprint review

Durante il meeting a metà sprint abbiamo discusso sul lavoro fatto e da finire. 

Dopo aver constatato i tempi impiegati per svolgere ognuno i suoi compiti, abbiamo preso alcune decisioni insieme in merito all’importanza e al tempo rimasto per il lavoro che c’era ancora da fare. Abbiamo quindi deciso di non implementare alcune funzionalità che non sono strettamente necessarie come ad esempio il checkbox remember me al momento del login, facendo sì che l’utente rimanga loggato fino a che non decide lui stesso di fare logout e di accantonare il meccanismo per il recupero password.

### Product backlog refinement

Durante la revisione del product backlog, gli elementi con criticità sono stati gli efforts e gli how to demo. Con una vista più precisa delle implementazioni e di ciò che era necessario, è stato più semplice dare una valutazione migliore degli efforts e descrivere in maniera più precisa gli how to demo. Inoltre sono stati aggiunti gli use cases “Mappa armadietti” e “Cerca armadietto”, i quali hanno esteso e specificato lo use case “Lista armadietti”.

### Sprint retrospective

Durante lo sprint ci siamo trovati spesso a lavorare in pair programming per aiutarci a vicenda: non tutti avevamo le stesse conoscenze e, grazie a questo modo di lavorare, siamo riusciti insieme a portare a termine i tasks.

Data la scelta di portare avanti in parallelo sia l’interfaccia che le api, è capitato di dover implementare l’interfaccia senza ancora un server backend completo, in quanto i tempi di stesura dei due componenti erano diversi. Per ovviare a questa discrepanza abbiamo quindi deciso di costruire un’interfaccia mock del server da usare durante lo sviluppo della web app.

I daily meeting fatti durante i giorni di lavoro sono stati un aspetto fondamentale di tutto lo sprint, ci hanno aiutato a capire cosa era stato fatto e ad organizzare il lavoro della giornata, partendo da punti in cui ognuno di noi ha trovato difficoltà.

Un obiettivo per il prossimo sprint è sicuramente l’utilizzo del tempo in modo più distribuito: nelle due settimane appena concluse, il lavoro si è svolto concentrato solo in alcuni giorni. In questo modo sarà possibile alleggerire gli aggiornamenti discussi nei daily meeting.

Infine, la cooperazione che è nata all’interno del team è stata di grande importanza viste le lacune di conoscenze tra i membri.

# Sezione Sprint #2

### Goal

Il goal di questo sprint era quello di avere una web app funzionante con tutte le sue principali funzionalità, quali autenticazione e registrazione di un utente, creazione, modifica, eliminazione e prenotazione dei locker. Il tutto deve essere accompagnato da continuous integration, continuous deployment e un’istanza del servizio http pubblicata tramite Heroku (servizio di hosting).

### Sprint Planning

Durante questo meeting sono state definite le user story da realizzare e l’obiettivo dello sprint. In particolare l’obiettivo principale definito è quello di avere un’applicazione finale completamente funzionante, con le funzionalità principali implementate e con qualche funzionalità extra. La suddivisione delle ore per ogni singola task è stata frequente oggetto di discussioni e i dubbi sono stati vari. In conclusione l’approccio è stato quello di lasciare stimare allo studente a cui era richiesto di sviluppare la task un tempo necessario per la stessa, sempre però tenendo in considerazione le note dei compagni di gruppo. Inoltre sono state prese decisioni implementative specifiche degli use case scenario, come ad esempio la decisione di un expiration time per il token di autenticazione di un’ora, oppure la scelta di fornire l’ID del locker tramite il body o i parametri della richiesta.

> [Link Sprint Backlog](https://docs.google.com/spreadsheets/d/1WuoTyBb0Rik4nKrK5Pg9WRZq7Pc2YFs7LvfBloKNu54/edit?usp=sharing)
> 

### Test cases

> [Link test cases tabella](https://www.notion.so/5d805b6832ab433f8918d8b0404c23a9)
> 

### Sprint review

Durante questo meeting è stata presa la decisione di concentrarsi sulle funzionalità principali dell’applicazione. Nel primo meeting dello sprint si erano prese in considerazione anche funzionalità secondarie, nella speranza di riuscire ad avere non solo l’applicazione base ma anche qualche funzionalità aggiuntiva. Purtroppo durante questa revisione si è appurato come fosse necessario diminuire le task e user story prese in considerazione e adattare il lavoro a ciò che le nostre abilità riuscissero realmente a fare, al momento. L’utilità di questo meeting è stata proprio quella di prendere coscienza del lavoro svolto fino a quel punto e quindi di avere una visione migliore dell’obiettivo finale.

### Product backlog refinement

Nel riguardare il product backlog si è deciso di rivalutare la descrizione di alcune user story e di ampliare alcune di queste a funzionalità aggiuntive. Questo ci ha permesso di dare un significato più coerente con la loro definizione, e di non avere user story che comprendessero poche tasks.

> [Link Product Backlog](https://docs.google.com/spreadsheets/d/1XnYjN8ky-jLP8L0GTr5hr5amuzxlMypDKjgAMYytmyg/edit?usp=sharing)
> 

### Sprint retrospective

In quest’ultimo meeting abbiamo appurato come le difficoltà incontrate da ognuno abbiano fatto in modo che il contributo dato al progetto variasse molto a seconda dello studente. Questo è dovuto sicuramente alle diverse conoscenze di base e al fatto che ognuno ha incontrato difficoltà diverse. Uno degli aspetti che più ha funzionato è l’uso dei meccanismi di git e la gestione delle diverse modifiche fatte da ognuno. Le difficoltà maggiori si sono invece trovate nell’utilizzo dello sprint backlog e del conteggio delle ore date ad ogni task: non è stato sempre semplice riuscire a dividere e determinare il tempo dedicato ad ognuna di esse. Tuttavia, grazie allo sprint backlog siamo riusciti a dividere le task opportunamente tra i membri e questo ha permesso una divisione del lavoro migliore, anche se una buona parte dello sviluppo è stata fatta in sinergia con gli altri componenti del gruppo. Infine, un elemento molto importante delle giornate di lavoro sono stati i daily meeting, grazie ai quali si riusciva a chiarire il focus della giornata e ad aggiornare gli altri componenti dei progressi fatti. In uno sprint futuro le conoscenze acquisite permetteranno sicuramente di portare avanti il lavoro in maniera più bilanciata e con una velocità maggiore. La metodologia agile ci ha aiutato molto nel comprendere giorno dopo giorno la reale capacità del team e soprattutto nell’adattare gli obiettivi in base a tutto ciò.

# Sezione finale

### Diagramma infrastrutturale del deploy finale, CI/CD, stack tecnologico utilizzato

![Diagramma infrastrutturale.png](Milestones%20#5%20#6%20c0e72a804428449b88f1577f465312be/Diagramma_infrastrutturale.png)

Come si nota dal diagramma, le istanze di Heroku contengono i files statici della web app di Vue e il server RestFUL di express. Queste istanze sono duplicate: una coppia ospita l’ambiente di produzione, mentre l’altra coppia ospita l’ambiente di staging. Entrambi i repository `web` e `vue` hanno due branch `main` e `develop` che pubblicano gli aggiornamenti rispettivamente in produzione e staging. La pubblicazione automatica è garantita dalle GitHub Actions che vengono richiamate ad ogni push che avviene sul rispettivo branch.

### Conclusioni

Il gruppo è complessivamente soddisfatto del lavoro svolto. Ogni componente si è interfacciato con l’intera infrastruttura ed ha imparato molto non solo a livello di implementazione, ma anche a livello teorico. La metodologia agile ha reso tutto il lavoro più dinamico e soprattutto adattabile ai molteplici cambi di prospettiva e considerazioni che sono venute fuori nel corso dello sviluppo dell’applicazione. Il lavoro è completo e tutte le funzionalità principali del progetto sono implementate, il che rende possibile una prima release.