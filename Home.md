# Sezione introduttiva

- Giuseppe Alessio Sciumè, giuseppe.sciume@studenti.unitn.it, @Sciumegpp00
- Alessandro Zanola, alessandro.zanola@studenti.unitn.it, @alezanola
- Giulia Paternolli, giulia.paternolli@studenti.unitn.it, @giuliapaternolli

### Project idea

Il nostro progetto intende fornire uno spazio dove poter lasciare in maniera sicura i propri bagagli (di qualsiasi tipo) e di gestire tali spazi in maniera semplice tramite una web app. Questi armadietti saranno dislocati per varie città in punti strategici come stazioni, centri commerciali, piazze, ecc. I locker possono essere utilizzati soprattutto per depositare bagagli o zaini per visitare senza fatiche la città che si sta visitando.

Attraverso questo applicativo sarà possibile prenotare un armadietto di una data misura, gestire le proprie prenotazioni e visualizzare la posizione di tutti gli armadietti esistenti in un’area richiesta. Sarà inoltre possibile creare il proprio account, accumulare punti fedeltà, accedere a sconti e registrare le proprie carte di credito. La prenotazione degli armadietti potrà avvenire attraverso la mappa disponibile all’interno della web app, oppure visualizzando i locker più vicini alla propria posizione. Per usufruire di un locker sarà necessario scannerizzare un QR code presente sopra il locker e, solo successivamente, questo si aprirà. La lista dei locker prenotati sarà disponibile sia sulla schermata home, che in una sezione dedicata, in cui si avrà anche lo storico delle prenotazioni. Infine, i punti fedeltà saranno acquisiti grazie alla prenotazione di armadietti e potranno poi essere utilizzati per la creazione di buoni acquisto.

### Links

- [Api on GitHub](https://github.com/EasyLocker/api)
- [Apiary](https://easylocker.docs.apiary.io)
- Heroku

# Sezione generale

### Organizzazione Repository + links

Ci sono due repositories della piattaforma:

- [api](https://github.com/EasyLocker/api) → contenente il server rest per offrire i servizi di EasyLocker
- [web](https://github.com/EasyLocker/web) → contenente le interfacce della web app

### Organizzazione repository: Api

L’api contiene nella root i files di configurazione:

- `package.json` → contenente i pacchetti usati dall’applicazione
- `docker-compose.yml` → configurazione di docker per l’uso di MongoDB in locale
- `README.md` → spiega come inizializzare il repository, in particolare come deve essere creato il file con le variabili di sistema `.env`

Inoltre, ha la seguente struttura delle cartelle:

- `public` → cartella con i files statici serviti dal backend
- `src` → cartella contenente tutti i file sorgenti dell’applicazione
    - `config` → files di configurazione dell’applicazione
    - `db_models` → modelli delle collections del database (usando la libreria Mongoose)
    - `routes` → endpoint rest dell’applicazione
    - `utils` → utilities utili per lo sviluppo (string validators)

### Organizzazione repository: Web

Il Web contiene nella root i files di configurazione:

- `package.json` → contenente i pacchetti usati dall’applicazione
- configurazione di eslint per controllare la code quality
- configurazione di typescript
- `index.html` → file root html che importa l’intera applicazione

Inoltre, ha la seguente struttura delle cartelle:

- `public` → files statici serviti dal frontend
- `src` → file sorgenti dell’applicazione
    - `assets` → files statici come immagini, grafiche e fogli di stili
    - `components` → componenti di Vue utilizzati nell’applicazioni
    - `plugins` → files di configurazioni di plugin e librerie esterne
    - `router` → files di configurazione delle routes dell’applicazione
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

# Sezione sprint#1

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

(Commentare conclusioni del meeting, cosa ha funzionato, cosa no, adozione di pratiche “agile”, dinamiche di gruppo, spunti per il prossimo sprint, etc.)

Durante lo sprint ci siamo trovati spesso a lavorare in pair programming per aiutarci a vicenda: non tutti avevamo le stesse conoscenze e, grazie a questo modo di lavorare, siamo riusciti insieme a portare a termine i tasks.

Data la scelta di portare avanti in parallelo sia l’interfaccia che le api, è capitato di dover implementare l’interfaccia senza ancora un server backend completo, in quanto i tempi di stesura dei due componenti erano diversi. Per ovviare a questa discrepanza abbiamo quindi deciso di costruire un’interfaccia mock del server da usare durante lo sviluppo della web app.

I daily meeting fatti durante i giorni di lavoro sono stati un aspetto fondamentale di tutto lo sprint, ci hanno aiutato a capire cosa era stato fatto e ad organizzare il lavoro della giornata, partendo da punti in cui ognuno di noi ha trovato difficoltà.

Un obiettivo per il prossimo sprint è sicuramente l’utilizzo del tempo in modo più distribuito: nelle due settimane appena concluse, il lavoro si è svolto concentrato solo in alcuni giorni. In questo modo sarà possibile alleggerire gli aggiornamenti discussi nei daily meeting.

Infine, la cooperazione che è nata all’interno del team è stata di grande importanza viste le lacune di conoscenze tra i membri.