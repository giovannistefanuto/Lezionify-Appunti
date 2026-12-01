# Rappresentazione delle Mappe e Pianificazione del Percorso nella Robotica Mobile

## Overview Didattica

Questa lezione inaugura il modulo dedicato alla mappatura e localizzazione — noto come **Localizzazione e Mappatura Simultanea (SLAM - Simultaneous Localization and Mapping)** — mostrando come le informazioni raccolte nel tempo dai sensori di un robot vengano integrate per costruire una rappresentazione dell'ambiente.

Il filo logico della prima parte della lezione si articola attorno alla necessità di dotare i robot mobili di una mappa per risolvere il problema della **Pianificazione del Percorso (Path Planning)**, ovvero il calcolo algoritmico di una sequenza di pose o azioni per raggiungere un obiettivo evitando gli ostacoli e ottimizzando risorse come il tempo o il consumo energetico.

I concetti fondamentali introdotti sono:

* **Origine della mappa e SLAM:** Per pianificare un percorso è necessaria una mappa nota a priori rispetto alla fase di calcolo. Questa può essere fornita manualmente dal programmatore (es. per un robot guida in un museo) oppure costruita autonomamente dal robot durante l'esplorazione tramite approcci SLAM (es. un robot aspirapolvere domestico).
* **Mappa Metrica (Metric Map) vs. Mappa Topologica (Topological Map):**
  * La **Mappa Metrica** fornisce una rappresentazione quantitativa nello spazio euclideo (layout, distanze, angoli, ostacoli) indipendente dal punto di vista del robot, simile a una vista dall'alto (*bird's-eye view*).
  * La **Mappa Topologica** offre una rappresentazione qualitativa basata su un grafo che descrive le connessioni e i percorsi possibili tra luoghi (come la mappa di una metropolitana), trascurando le distanze esatte.
  * **Concetto Chiave (Asimmetria tra le rappresentazioni):** Da una mappa metrica è sempre possibile ricavare una mappa topologica eliminando le informazioni metriche; al contrario, **non è possibile ricostruire una mappa metrica partendo dalla sola mappa topologica**. La scelta tra le due dipende dal compito e dal criterio di ottimizzazione richiesto.
* **Gestione delle dimensioni fisiche nello Spazio delle Configurazioni (Configuration Space):** Un robot reale non è puntiforme, ma possiede un ingombro fisico non nullo. **Concetto Chiave:** Per semplificare la pianificazione su una mappa metrica, si ingrandiscono virtualmente gli ostacoli della dimensione caratteristica del robot (ad esempio il raggio di un robot circolare). In questo modo il robot può essere modellato matematicamente come un singolo punto libero di muoversi nello spazio non occupato dagli ostacoli espansi.

---

### Dal modello del robot alla rappresentazione dell'ambiente

Nelle lezioni precedenti abbiamo visto come descrivere un robot tramite un modello matematico che mette in relazione il movimento degli attuatori (ruote o giunti) con lo spostamento effettivo nell'ambiente, e come il robot possa percepire la situazione circostante grazie ai propri sensori. Oltre a comprendere come gestire le azioni e i controlli da inviare al robot, è ora necessario capire come integrare nel tempo le informazioni raccolte dai sensori per costruire e rappresentare una **mappa** (*map*).

Questo tema fa da ponte verso un argomento fondamentale della robotica mobile che verrà approfondito nelle prossime lezioni: la **Localizzazione e Mappatura Simultanea (SLAM, Simultaneous Localization and Mapping)** (che il docente introduce come *Simultaneous Mapping and Localization*). La SLAM è la tecnica con cui un robot costruisce la mappa di un ambiente sconosciuto e, contemporaneamente, stima la propria posizione al suo interno. Oggi si preferisce lasciare che il robot generi autonomamente la propria mappa tramite approcci SLAM piuttosto che fornirgli una mappa già pre-costruita.

---

### Perché servono le mappe: la pianificazione dei percorsi (Path Planning)

Un robot mobile, per raggiungere il proprio obiettivo (*goal*), deve rispondere continuamente a una domanda operativa: qual è la sequenza di pose (*poses*) — o, a un livello più alto, la sequenza di azioni — necessaria per arrivare a destinazione?

Questa attività prende il nome di **Pianificazione dei Percorsi (Path Planning)**:
* Il robot esegue algoritmi specifici per **calcolare** (*calculate*) il miglior percorso (*path*) o la miglior traiettoria (*trajectory*) da un punto di partenza (*starting point*) fino al *goal*.
* Il calcolo deve tenere conto dell'evitamento degli ostacoli (*obstacle avoidance*) e può ottimizzare determinati criteri, come la minimizzazione del consumo energetico o del tempo di percorrenza.
* Esattamente come accade quando visitiamo una nuova città e consultiamo una mappa sul telefono per decidere come spostarci, anche il robot non può pianificare alcuno spostamento senza disporre di una **rappresentazione dell'ambiente**.

Le mappe possono essere ottenute in due modi:
1. Fornite a priori da un progettista.
2. Costruite dinamicamente dal robot stesso mentre si localizza nell'ambiente (tramite SLAM).

Inoltre, la creazione e la rappresentazione della mappa sono strettamente legate alle coordinate del robot e quindi a un concetto già incontrato: lo **Spazio delle Configurazioni (Configuration Space)**.

---

### Rappresentazioni a confronto: Mappe Metriche e Mappe Topologiche

Quando si progetta o si costruisce una mappa, la scelta fondamentale riguarda il tipo di rappresentazione da adottare. Esistono due approcci principali: le **mappe metriche** e le **mappe topologiche**.

#### Mappa Metrica (Metric Map)
* **Natura quantitativa:** fornisce l'effettiva disposizione geometrica (*layout*) dell'ambiente all'interno dello spazio euclideo, preservando misure reali come distanze e angoli.
* **Sistema di riferimento:** si basa sulle **coordinate del mondo (world coordinates)**, all'interno delle quali vengono collocati gli ostacoli, gli oggetti presenti nell'ambiente, il punto di partenza e il *goal*.
* **Indipendenza dal punto di vista:** una mappa metrica offre una sorta di "vista dall'alto" (*bird's eye view*), risultando indipendente dalla posizione istantanea e dall'orientamento del robot.

#### Mappa Topologica (Topological Map)
* **Natura qualitativa:** invece di descrivere la geometria dettagliata dell'ambiente, rappresenta le relazioni di connettività e i possibili itinerari (*route*) per il robot.
* **Struttura a grafo:** descrive come i diversi luoghi siano collegati tra loro, trascurando le misure metriche esatte.

#### Come scegliere e relazione tra i due modelli

Per comprendere la differenza pratica tra i due approcci e come scegliere quello più adatto, il docente propone l'analogia della visita in una nuova città:
* Quando arriviamo in una città, utilizziamo due mappe diverse: la **mappa stradale** (mappa metrica, in cui le distanze sono rispettate) e la **mappa della metropolitana** (mappa topologica, che mostra soltanto quali stazioni esistono e come le linee si intersecano tra loro).
* **La scelta dipende dall'obiettivo della pianificazione:**
  * Se dobbiamo spostarci **a piedi**, ci serve una mappa metrica perché dobbiamo valutare quanto è lungo il tragitto.
  * Se ci spostiamo **in treno o in metro**, ci basta una mappa topologica: percorrere $100\text{ m}$ oppure $500\text{ m}$ in treno richiede quasi lo stesso tempo ed è privo di sforzo, quindi la distanza metrica non è il criterio rilevante per pianificare il viaggio; ciò che conta è solo la connessione tra le stazioni.

> **Concetto Chiave — Asimmetria tra mappa metrica e mappa topologica**
> È fondamentale ricordare che il passaggio tra le due rappresentazioni è **unidirezionale**:
> * Da una **mappa metrica** è sempre possibile ricavare una **mappa topologica**: l'informazione topologica è già contenuta nel *layout* metrico (anche se in forma implicita) e può essere estratta scartando le informazioni su distanze, angoli e direzioni.
> * Da una **mappa topologica** (che è essenzialmente un grafo) **non** è possibile ricostruire la mappa metrica originale, poiché le informazioni geometriche sono andate perdute.

```mermaid
flowchart LR
    accTitle: Relazione asimmetrica tra Mappa Metrica e Mappa Topologica
    accDescr: Schema che mostra come dalla mappa metrica si possa estrarre la mappa topologica scartando le misure geometriche, ma non viceversa.

    M["Mappa Metrica<br>(Layout, distanze, angoli)"] -->|"Scartando distanze e angoli"| T["Mappa Topologica<br>(Grafo di connettività e percorsi)"]
    T -.->|"Impossibile ricostruire<br>la geometria originale"| M

    style M fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
    style T fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
```

Una volta compresa questa distinzione di base sul formato della mappa, il passo successivo per eseguire il *path planning* consiste nel capire quali informazioni aggiuntive associare alla mappa stessa per determinare la sequenza di pose che conduce alla destinazione finale. *(Argomento introdotto al termine della sezione e sviluppato nella parte successiva).*

---

### Dalla Mappa all'Ingombro Fisico del Robot

Nel contesto della pianificazione del percorso (*Path Planning*), l'assunzione di partenza fondamentale è che il robot disponga già di una **mappa a priori** (*a priori map*) dell'ambiente. Questa mappa può avere due origini distinte:
* **Fornita a monte dall'utente/programmatore**: tipico caso di robot di servizio operanti in ambienti strutturati o istituzionali (es. una guida autonoma all'interno di un museo, dove la planimetria viene inserita in memoria).
* **Costruita autonomamente dal robot**: tipico caso dei robot aspirapolvere domestici, i quali effettuano una fase preliminare di esplorazione e mappatura dell'appartamento prima di avviare le normali routine di pulizia.

A prescindere da come venga ottenuta, una mappa geometrica nominale descrive le coordinate degli ostacoli fisici presenti nel mondo reale (ad esempio pareti, pilastri, arredi). 

Tuttavia, sorge un problema geometrico immediato: **un robot reale non è un punto materiale privo di dimensioni**, ma un corpo rigido con una propria estensione spaziale e una specifica geometria. Gestire il movimento di un corpo esteso all'interno di uno spazio occupato da ostacoli estesi introduce una notevole complessità geometrica.

---

### La Rappresentazione Duale: Corpo Esteso vs Ostacolo Ingrandito

Per gestire la collisione tra la sagoma del robot e gli ostacoli dell'ambiente esistono due approcci concettualmente duali:

1. **Rappresentazione nel Mondo Reale (Workspace)**: Si considera l'ostacolo con le sue dimensioni effettive e il robot con il suo volume/poligono reale. In questo caso, verificare una collisione significa controllare se l'intersezione tra due superfici o volumi (es. due poligoni) sia non nulla.
2. **Rappresentazione nello Spazio delle Configurazioni (*Configuration Space* o *C-space*)**: Si riduce il robot a un singolo punto di riferimento (solitamente il centro geometrico o il centro cinematico) e si "gonfiano" gli ostacoli reali della dimensione dell'ingombro del robot. Gli ostacoli così ottenuti prendono il nome di **ostacoli ingranditi** o **ostacoli nello spazio di configurazione** (*C-obstacles* o *augmented obstacles*).

> **CONCETTO CHIAVE: Riduzione a Punto e Test di Collisione**  
> Verificare l'intersezione geometrica tra due poligoni (*polygon-polygon intersection*) è un'operazione computazionalmente onerosa e algoritmicamente complessa.  
> Al contrario, verificare se un singolo punto matematico $(x, y)$ si trovi all'interno di un poligono ingrandito (*point-in-polygon test*) è un calcolo estremamente rapido e standardizzato.  
> Per questo motivo, la prassi fondamentale nella pianificazione consiste nel **ridurre il robot a un punto** e **trasferire il suo ingombro geometrico sugli ostacoli**.

```mermaid
flowchart TD
    accTitle: Dualita del rilevamento collisioni
    accDescr: Confronto tra verifica di collisione nel Workspace e nel C-Space.
    
    subgraph WS["Workspace (Mondo Reale)"]
        R1["Robot con sagoma estesa"]
        O1["Ostacolo a dimensioni nominali"]
        C1["Test: Intersezione Poligono-Poligono<br/>(Computazionalmente pesante)"]
        R1 --> C1
        O1 --> C1
    end

    subgraph CS["C-Space (Spazio di Configurazione)"]
        R2["Robot ridotto a singolo punto (x, y)"]
        O2["Ostacolo Ingrandito (Augmented Obstacle)"]
        C2["Test: Punto interno a Poligono<br/>(Computazionalmente leggero)"]
        R2 --> C2
        O2 --> C2
    end
    
    style C1 fill:#f9d5e5,stroke:#333,stroke-width:2px
    style C2 fill:#d5e8d4,stroke:#333,stroke-width:2px
```

#### Il caso geometrico semplice: robot circolare
Se il robot ha una geometria isotropa (ad esempio, un robot aspirapolvere circolare di raggio $r$), l'ingrandimento dell'ostacolo è uniforme in tutte le direzioni:
* La parete o l'ostacolo nominale viene espanso verso l'esterno di una distanza pari esattamente a $r$.
* Il robot viene trattato come un punto coincidente con il proprio centro.
* Finché il punto centrale del robot rimane all'esterno dell'area ingrandita (spesso visualizzata graficamente con un bordo tratteggiato o colorato), il robot fisico è garantito essere privo di collisioni (*collision-free*).

#### Il caso a geometria non simmetrica a orientazione fissa
Se il robot ha una forma poligonale (ad esempio un triangolo) ma la sua orientazione è bloccata (non può ruotare, compie solo traslazioni pure lungo $x$ e $y$), l'ostacolo ingrandito si ottiene facendo scorrere il perimetro del poligono del robot lungo il perimetro dell'ostacolo (operazione geometrica nota formalmente come somma di Minkowski).

---

### La Dipendenza dall'Orientazione ($\theta$) e il C-Space Tridimensionale

Quando il robot non è circolare e possiede la capacità di ruotare sul posto o cambiare assetto angolare, l'ingombro dell'ostacolo ingrandito non è costante: **dipende dall'angolo di orientazione $\theta$ del robot**.

A seconda dell'orientazione:
* Per un determinato valore di $\theta$, il robot potrebbe passare attraverso due ostacoli senza urtarli.
* Per un altro valore di $\theta$, la sagoma estesa del robot entra in collisione con gli ostacoli pur mantenendo lo stesso identico punto centrale $(x, y)$.

Di conseguenza, l'ostacolo ingrandito varia dinamicamente la propria forma al variare di $\theta$. Nello Spazio delle Configurazioni a 3 gradi di libertà $\mathcal{C} = \mathbb{R}^2 \times S^1$, le coordinate sono $(x, y, \theta)$:
* L'ostacolo nel C-space non è più un semplice poligono 2D piano, ma un solido tridimensionale la cui sezione orizzontale varia lungo l'asse $\theta$.
* Ogni sezione bidimensionale a $\theta = \theta_0$ costante rappresenta la sagoma dell'ostacolo ingrandito specifica per quell'orientazione.

```mermaid
flowchart LR
    accTitle: Gestione dell'orientazione del robot
    accDescr: Due strategie per gestire la rotazione nella configurazione degli ostacoli.
    
    A["Robot con orientazione variabile theta"] --> B["Approccio Conservativo (Inviluppo Massimo)"]
    A --> C["Approccio C-Space Completo (3D o Discretizzato)"]
    
    B --> B1["Cerchio circoscritto di raggio R_max"]
    B1 --> B2["Ostacolo 2D statico molto grande"]
    B2 --> B3["Perdita di soluzioni in passaggi stretti"]
    
    C --> C1["Ostacolo varia con theta"]
    C1 --> C2["Mappe multiple o volume (x, y, theta)"]
    C2 --> C3["Preserva tutte le traiettorie ammissibili"]
    
    style B fill:#ffe6cc,stroke:#d79b00,stroke-width:2px
    style C fill:#d5e8d4,stroke:#82b366,stroke-width:2px
```

#### Strategie pratiche di gestione dell'orientazione

1. **Inviluppo Circolare Massimo (Approccio Conservativo)**:
   Si approssima l'intero robot con la circonferenza minima circoscritta di raggio $R_{\max}$ che contiene il robot per qualsiasi rotazione:
   $$R_{\max} = \max_{p \in \mathcal{A}} \|p - p_{\text{center}}\|$$
   * **Vantaggi**: L'ostacolo ingrandito è fisso e indipendente da $\theta$. Si pianifica in uno spazio 2D standard $(x, y)$.
   * **Svantaggi**: È eccessivamente conservativo. Se un robot allungato deve superare una strozzatura o una porta, l'inviluppo circolare risulterà troppo grande, indicando un passaggio bloccato anche quando una manovra orientata permetterebbe il transito.

2. **C-Space Tridimensionale / Discretizzazione Angolare**:
   Si discretizza l'orientazione in un insieme finito di angoli $\theta_i$ (oppure si modella direttamente lo spazio continuo $(x, y, \theta)$).
   * L'algoritmo calcola una sagoma di ostacolo ingrandito specifica per ciascun orientamento.
   * Permette di risolvere scenari complessi come il classico **Problema del Traslocatore** (*Piano Mover's Problem*): una situazione tipica in cui un oggetto ingombrante (un pianoforte, un divano) non può attraversare un corridoio o una porta nella sua configurazione iniziale, ma richiede una sequenza coordinata di rotazioni e traslazioni nello spazio tridimensionale delle configurazioni per riuscire a passare.

---

### Algoritmi classici di pianificazione dei percorsi: mappe di Voronoi e grafi

Abbiamo visto che un trucco fondamentale per pianificare traiettorie prive di collisioni (collision-free paths) consiste nel cambiare lo spazio di riferimento: invece di ragionare nello spazio di lavoro tridimensionale (workspace) o a sei dimensioni (6D) per oggetti complessi come un divano o un piano, ci si sposta nello **Spazio di Configurazione (Configuration Space)**. 

In questo spazio trasformato, il robot viene ridotto a un semplice punto geometrico, mentre gli ostacoli vengono opportunamente ingranditi di una dimensione pari all'ingombro del robot stesso. 

> [!IMPORTANT]
> **Attenzione agli ingrandimenti eccessivi:** Se dilatiamo troppo gli ostacoli per sicurezza, rischiamo di eliminare passaggi validi. Il pianificatore di percorso potrebbe così restituire un falso negativo, dichiarando che non esiste una soluzione (no free path) pur essendoci una configurazione valida.

Una volta definito lo spazio di configurazione, per applicare algoritmi di motion planning efficienti abbiamo bisogno di rappresentazioni geometriche adatte. Tra i primi approcci storici troviamo le **Mappe di Voronoi (Voronoi Maps)**, i **Grafi Generalizzati di Voronoi (Generalized Voronoi Graphs)**, per poi passare nei sistemi moderni a griglie di occupazione regolari o alberi ottenuti tramite suddivisione ricorsiva (quadtrees).

---

### Mappe di Voronoi e Decomposizione Poligonale

Il punto di partenza è una mappa geometrica dell'ambiente (es. una planimetria con linee solide). Il primo passo consiste nel "crescere" (grow) gli ostacoli delle dimensioni del robot. Lo spazio libero calpestabile diventa quindi la porzione bianca rimanente.

Un metodo classico per trovare la strada dall'ingresso all'uscita di un labirinto è la **decomposizione in poligoni complessi**:
1. Si utilizza un algoritmo di **rilevamento degli angoli (corner detector)**, particolarmente semplice in ambienti formati da linee rette.
2. Si collegano gli angoli opposti della mappa fino ad ottenere una scomposizione completa dello spazio in regioni poligonali.

#### Strategie di navigazione sui poligoni
* **Centro di massa:** Una strategia prevede di calcolare il centro di massa di ogni poligono complesso e muovere il robot sequenzialmente da un centro di massa all'altro. Mantenendosi vicini a questi punti centrali si evitano collisioni con i bordi.
* **Punto medio delle connessioni (Midpoint):** Una soluzione più semplice consiste nel calcolare il punto medio della linea di connessione tra gli angoli affrontati dal robot passo dopo passo. 

Il percorso così generato garantisce l'assenza di collisioni perché ogni obiettivo intermedio si trova (almeno idealmente) equidistante dagli ostacoli circostanti.

#### Limiti delle Mappe di Voronoi Poligonali
Guardando il percorso risultante, emergono evidenti difetti:
* **Percorso a zig-zag (Jigsaw path):** La traiettoria è tutt'altro che ottimale; il robot compie continui movimenti a destra e sinistra, risultando molto inefficiente rispetto a una curva liscia (smooth curve).
* **Ambiguità nella decomposizione:** La regola di collegare gli angoli opposti non è univoca. Esistono molteplici modi per suddividere lo stesso ambiente e bisogna stabilire arbitrariamente dei criteri di arresto (quando smettere di creare connessioni).
* **Sensibilità al rumore dei sensori:** Nella realtà i muri non sono perfetti e gli angoli non sono netti. I sensori reali introducono rumore e misurazioni errate, generando una miriade di falsi angoli che rendono la decomposizione automatica "on-the-fly" estremamente instabile e inaffidabile.

---

### La tecnica del Path Relaxation (Rilassamento del Percorso)

Per correggere il problema del percorso a zig-zag generato dai punti medi, si applica una tecnica secondaria chiamata **Path relaxation** (rilassamento del percorso).

* **Il principio:** Immaginiamo che il percorso spezzato sia un filo elastico teso. Se "tiriamo" il filo, i punti intermedi si muovono.
* **Il risultato:** Il percorso si sposta progressivamente fino a toccare gli ostacoli. Anche se passiamo molto vicini agli ostacoli, il punto di contatto è matematicamente sicuro (senza collisioni). Si ottiene così una traiettoria molto più dritta ed efficiente.

Tuttavia, generare questa divisione iniziale in poligoni rimane un'operazione computazionalmente pesante (computationally demanding), spingendo la ricerca verso soluzioni differenti.

---

### Grafi di Voronoi (Voronoi Graphs)

Un'evoluzione diretta che mantiene l'idea di fondo è l'utilizzo dei **Grafi di Voronoi**.

Un grafo di Voronoi è una mappa topologica in cui l'ambiente è rappresentato da un insieme di punti **equidistanti dagli ostacoli circostanti**. 

```mermaid
flowchart LR
    A["Ostacolo A"] -->|“Luogo dei punti equidistanti”| C["Grafo di Voronoi (Linea mediana)"]
    B["Ostacolo B"] -->|“Equidistanza”| C
    C --> D["Nodi del Grafo (Giunzioni)"]
    D --> E["Navigazione sicura del Robot con Laser Range Finder"]

    style A fill:#f9f,stroke:#333,stroke-width:2px
    style B fill:#f9f,stroke:#333,stroke-width:2px
    style C fill:#bbf,stroke:#333,stroke-width:2px
    style D fill:#ff9,stroke:#333,stroke-width:2px
    style E fill:#bfb,stroke:#333,stroke-width:2px
```

* **Nei corridoi semplici:** Il grafo di Voronoi si riduce alla linea retta centrale che corre esattamente a metà tra i due muri paralleli (luogo dei punti a distanza minima uguale da entrambi i lati).
* **Con ostacoli multipli:** La struttura geometrica si ramifica formando dei nodi nei punti in cui le linee di equidistanza si incontrano.

Sfruttando un sensore di distanza (come un *laser range finder*), il robot può misurare in tempo reale la distanza dagli oggetti circostanti e muoversi agilmente lungo queste linee di forza centrale del grafo.

---

### Le Griglie di Occupazione (Occupancy Grids) e Rappresentazioni Gerarchiche

Una delle tecniche più diffuse in assoluto nella pianificazione del movimento e nella navigazione basata su grafi (graph navigation) è l'utilizzo delle **griglie di occupazione** (*occupancy grids*). 

Si tratta di griglie regolari sovrapposte alla mappa geometrica dell'ambiente. Ciascun elemento della griglia rappresenta un "pixel" (nel caso 2D) della rappresentazione dell'immagine, definito da una specifica risoluzione spaziale che determina la dimensione del singolo pixel.

Un aspetto importante è che le griglie di occupazione non trovano applicazione solo nello spazio reale cartesiano del robot (spazio di lavoro, *world space*), ma possono essere impiegate anche come rappresentazione discreta dello **spazio dei configurazione** (*configuration space*), fungendo di fatto da ponte tra rappresentazione continua e discreta.

#### Informazioni di Occupazione e Gestione della Risoluzione

Il motivo per cui queste strutture sono denominate *occupancy grids* (e non semplicemente griglie o mappe a griglia) risiede nel fatto che ogni cella trasporta un'informazione aggiuntiva rispetto alle semplici coordinate $(X, Y)$: la cella memorizza lo stato di **occupazione**, ovvero indica se in quella determinata regione è presente o meno un ostacolo.

* **Attenzione alla risoluzione:** Può accadere che la dimensione della cella della griglia sia superiore alla dimensione minima dell'ostacolo. In questo scenario, l'ostacolo occuperà solo parzialmente la cella. Tuttavia, poiché la dimensione della griglia è fissa, **qualsiasi cella anche solo parzialmente occupata deve essere considerata interamente occupata**. 
* **Distinzione fondamentale:** Questo comportamento **non** corrisponde all'ingrandimento dell'ostacolo (*obstacle enlargement*). Si tratta semplicemente di un effetto dovuto alla risoluzione finita della griglia. Se considerassimo una cella parzialmente occupata come "libera", il robot rischierebbe la collisione passando proprio in quella frazione di cella occupata dall'ostacolo.

L'informazione associata a ciascuna cella può essere:
1. **Binaria:** Un valore booleano ($0$ o $1$) a seconda che la cella sia libera o occupata.
2. **Probabilistica:** Nelle applicazioni reali, gli ostacoli possono essere dinamici (si muovono) e le letture dei sensori possono essere affette da rumore. Nascono così le **griglie di occupazione probabilistiche** (*probability occupancy grids*). Quando un ostacolo viene rilevato per la prima volta in una certa posizione, gli viene associata una bassa probabilità di occupazione. Se il sensore rileva nuovamente un ostacolo nella stessa posizione in passaggi successivi, la mappa viene aggiornata incrementando la probabilità che quella cella sia effettivamente occupata.

#### Navigazione su Griglia: L'Algoritmo Wavefront

Una griglia di occupazione può essere vista a tutti gli effetti come un grafo, in cui ciascun elemento (nodo) è connesso ai suoi vicini. Questo permette di implementare semplici algoritmi di navigazione da un punto a un altro, come ad esempio il **Wavefront algorithm**.

L'algoritmo funziona in questo modo:
* Si parte dalla posizione di arrivo (il *goal* del robot), assegnandole un costo pari a $0$.
* Si esaminano i vicini immediati, assegnando loro un costo pari a $1$ (numero di mosse necessarie per raggiungere il goal).
* Si procede iterativamente verso l'esterno assegnando costi crescenti ($2$, $3$, ecc.) a tutti i nodi della griglia, ottenendo una mappa dei costi di percorrenza da qualsiasi posizione verso la destinazione.

#### Limiti delle Griglie di Occupazione tradizionali

Nonostante la loro diffusione, le griglie a risoluzione fissa presentano alcune limitazioni critiche:
1. **Quantizzazione fissa e compromesso di memoria:** Per poter navigare in spazi stretti senza perdere passaggi, la griglia deve avere una risoluzione molto fine (celle piccole). Tuttavia, una griglia a risoluzione finissima estesa su grandi ambienti richiede una quantità enorme di memoria RAM e di risorse di calcolo.
2. **Errore di digitalizzazione (*digitalization bias*):** Se i muri o i confini dell'ambiente non sono perfettamente allineati con gli assi della griglia (ad esempio se la griglia risulta ruotata rispetto alle pareti), la quantizzazione diventa estremamente inefficiente, sprecando una grande quantità di spazio e degradando la precisione della rappresentazione.

---

### Alberi di Quadrettoni (Quadtrees)

Per superare i limiti delle griglie a risoluzione fissa, si utilizzano i **Quadtrees** (alberi di quadrettoni). Si tratta di una tecnica di **pixelizzazione dinamica dello spazio** (*dynamic pixelization*), ovvero griglie caratterizzate da elementi di dimensioni differenti basate su una suddivisione ricorsiva in celle più piccole.

```mermaid
flowchart TD
    A["Cella grande (Parzialmente occupata)"] --> B["Quadrante 1 (Libero)"]
    A --> C["Quadrante 2 (Libero)"]
    A --> D["Quadrante 3 (Parzialmente occupato)"]
    A --> E["Quadrante 4 (Occupato)"]
    D --> F["Sub-quadrante 3.1"]
    D --> G["Sub-quadrante 3.2"]
    D --> H["Sub-quadrante 3.3"]
    D --> E2["Sub-quadrante 3.4"]

    style A fill:#f9f,stroke:#333,stroke-width:2px
    style D fill:#ff9,stroke:#333,stroke-width:2px
```

#### Logica di Funzionamento del Quadtree

* Si parte rappresentando l'ambiente con una quantizzazione iniziale molto grossolana (un'unica grande cella).
* Se una cella risulta **completamente libera** o **completamente occupata**, la si lascia così com'è (la cella diventa una foglia dell'albero).
* Se una cella risulta **parzialmente occupata** da un ostacolo, essa viene **suddivisa in quattro sottocelle** uguali (da qui il nome *Quadtree*).
* Il test di occupazione viene ripetuto ricorsivamente per ciascuno dei quattro nuovi quadranti. Il processo di suddivisione continua fino a raggiungere la risoluzione minima desiderata.

**Vantaggi principali:** Nelle aree completamente vuote o prive di ostacoli complessi, il Quadtree mantiene celle di grandi dimensioni, riducendo drasticamente l'occupazione di memoria e il costo computazionale (per spostarsi da un punto all'altro in uno spazio vuoto bastano pochi passaggi tra macro-celle). Nelle aree complesse, la griglia si infittisce automaticamente garantendo il passaggio.

---

### Ottreeti (Octrees)

Quando la pianificazione del percorso o la rappresentazione dell'ambiente deve avvenire in uno spazio tridimensionale ($3D$ — operazione comune nell'elaborazione di dati $3D$), l'equivalente tridimensionale del Quadtree prende il nome di **Octree** (ottreeto).

#### Logica di Funzionamento dell'Octree

* Si parte con un volume tridimensionale iniziale (un grande cubo o "pixel $3D$") associato a una determinata risoluzione.
* Si verifica lo stato di occupazione del volume rispetto all'oggetto:
  * Se il volume è completamente vuoto o completamente pieno, ci si ferma (il nodo diventa una foglia dell'albero).
  * Se il volume è **parzialmente occupato**, il cubo viene **suddiviso in otto cubi più piccoli** ($2 \times 2 \times 2$).
* Il test viene ripetuto ricorsivamente per ciascuno degli otto nuovi sotto-elementi, generando una struttura ad albero in cui ogni nodo possiede esattamente otto rami (*eight sons*).

---

### Rappresentazioni Tridimensionali Avanzate per la Robotica

Nella robotica mobile e nella manipolazione, i robot operano in un ambiente tridimensionale ($3\text{D}$). Per evitare ostacoli o interagire con gli oggetti, è indispensabile costruire modelli $3\text{D}$ dello spazio circostanti. Esistono diverse strutture dati per rappresentare lo spazio $3\text{D}$, ciascuna con specifici vantaggi e svantaggi.

---

### OctoMap e Alberi Ottari ($3\text{D}$ Octrees)

Una delle strutture dinamiche più utilizzate per rappresentare ambienti $3\text{D}$ estesi è **OctoMap**, un framework basato sulla struttura dati ad **Albero Ottario (Octree)**.

*   **Funzionamento:** Uno spazio $3\text{D}$ viene suddiviso ricorsivamente in 8 sotto-volumi (ottanti).
*   **Modello Probabilistico:** Ad ogni nodo foglia dell'albero viene associata una probabilità $P(\text{occupato}) \in [0, 1]$, che esprime il grado di certezza riguardo all'occupazione di quel determinato volume di spazio.
*   **Vantaggi:** Estremamente efficiente dal punto di vista della memoria per rappresentare ambienti molto grandi o spazi vuoti compatti.
*   **Svantaggi:** L'aggiornamento della struttura dati risulta complesso e oneroso dal punto di vista computazionale, specialmente in presenza di oggetti dinamici o quando si integrano misurazioni percepite da punti di vista differenti.

---

### Nuvole di Punti (Point Clouds)

La **Nuvola di Punti (Point Cloud)** è attualmente la rappresentazione $3\text{D}$ più comune, generata direttamente da sensori di profondità come le telecamere $3\text{D}$ (RGB-D) e i sensori LiDAR.

 una nuvola di punti è un insieme non ordinato di punti descritti dalle loro coordinate spaziali continue:

$$\mathbf{p}_i = \begin{bmatrix} x_i \\ y_i \\ z_i \end{bmatrix} \in \mathbb{R}^3$$

Oltre alle coordinate geometriche, a ciascun punto possono essere associate informazioni aggiuntive. La sovrapposizione più frequente è il canale cromatico RGB, ottenendo un vettore esteso $\mathbf{p}_i = [x_i, y_i, z_i, R_i, G_i, B_i]^T$.

```mermaid
flowchart LR
    Sensore["Sensore 3D (RGB-D / LiDAR)"] --> P3D["Coordinate Geometriche (x, y, z)"]
    Sensore --> PColor["Informazioni Cromatiche / Spettrali (R, G, B)"]
    P3D --> PC["Nuvola di Punti (Point Cloud)"]
    PColor --> PC
    
    style Sensore fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
    style PC fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
```

#### Perché integrare il colore o altri attributi?
1.  **Interpretabilità Umana:** Rende il modello $3\text{D}$ immediatamente comprensibile agli operatori umani.
2.  **Riconoscimento per il Robot:** Consente al robot di identificare la tipologia di un oggetto non solo dalla sua forma geometrica, ma anche dalla sua riflettanza o aspetto visivo.
3.  **Estensioni Multispettrali:** È possibile memorizzare informazioni provenienti da altre lunghezze d'onda, come l'infrarosso (IR) o l'ultravioletto (UV).

#### Vantaggi e Svantaggi delle Point Cloud

*   **Vantaggi:**
    *   **Assenza di Quantizzazione:** Non c'è discretizzazione dello spazio; la precisione è limitata solo dalla risoluzione del sensore.
    *   **Mappatura di Grandi Aree:** È possibile accumulare ed allineare (*stitching*) nuvole di punti successive tramite algoritmi di registrazione (es. ICP), creando mappe estese e coerenti.
*   **Svantaggi:**
    *   **Memoria Non Predefinita:** Impossibile stimare a priori l'occupazione di memoria necessaria.
    *   **Assenza di Informazione sullo Spazio Libero:** Una nuvola di punti rappresenta solo le superfici impattate dai raggi del sensore; **non distingue in modo esplicito tra spazio libero (*free space*) e spazio inesplorato (*unexplored space*)**.

---

> ### CONCETTO CHIAVE: Modellazione delle Aree Inesplorate nella Navigazione Robotica
> Quando un robot naviga in un ambiente sconosciuto, una griglia di occupazione (*Occupancy Grid*) non deve limitarsi a classificare lo spazio come Libero (*Free*) o Occupato (*Occupied*). Per una corretta esplorazione, è fondamentale gestire formalmente uno stato aggiuntivo: **Inesplorato / Sconosciuto (Unexplored / Unknown)**.
>
> Inizialmente, la mappa viene allocata impostando tutte le celle al di fuori della portata iniziale come *Inesplorate*. Durante il movimento, la portata massima del sensore ($R_{\max}$) definisce il confine tra ciò che è stato verificato e ciò che rimane sconosciuto.

```mermaid
flowchart TD
    A["Raggio del Sensore (es. LiDAR)"] --> B{"Distanza misurata d rispetto a R_max"}
    B -- "d < R_max (Lungo il raggio)" --> C["Cella: LIBERA (Free)"]
    B -- "d = R_hit (Impatto con ostacolo)" --> D["Cella: OCCUPATA (Occupied)"]
    B -- "d > R_max (Oltre il range massimo)" --> E["Cella: INESPLORATA (Unexplored)"]

    style A fill:#e1f5fe,stroke:#0288d1,stroke-width:2px
    style C fill:#c8e6c9,stroke:#388e3c,stroke-width:2px
    style D fill:#ffcdd2,stroke:#d32f2f,stroke-width:2px
    style E fill:#fff9c4,stroke:#fbc02d,stroke-width:2px
```

#### Dinamica dell'Esplorazione
1.  **Inizializzazione:** Il robot si trova nell'origine del sistema di riferimento. Le celle limitrofe entro il raggio d'azione del sensore vengono classificate come *Libere* o *Occupate*.
2.  **Orizzonte Percettivo:** Le celle poste esattamente al limite del raggio d'azione $R_{\max}$ delimitano il confine dell'esplorazione e rimangono marcate come *Inesplorate*.
3.  **Avanzamento:** Muovendosi verso le zone di confine, l'orizzonte percettivo del robot trasla, trasformando progressivamente le celle *Inesplorate* in celle *Libere* o *Occupate*.
4.  **Utilità:** Questa distinzione consente ad algoritmi di pianificazione (come l'algoritmo **Wavefront**, che verrà trattato nelle prossime lezioni) di guidare autonomamente il robot verso i confini della mappa per completare la copertura dell'ambiente.

---

### Griglie Voxel $3\text{D}$ (3D Voxel Grids)

Una **Griglia Voxel $3\text{D}$** è l'estensione tridimensionale diretta delle griglie di occupazione $2\text{D}$. Lo spazio viene suddiviso discretizzandolo in elementi volumetrici regolari di dimensione fissa chiamati **voxel** (volumetric pixels).

```mermaid
stateDiagram-v2
    [*] --> DiscretizzazioneSpazio
    DiscretizzazioneSpazio --> AllocazioneMemoria: Dimensione Griglia Fissa (Nx x Ny x Nz)
    AllocazioneMemoria --> AccessoDati: Indicizzazione Diretta O(1)
    AllocazioneMemoria --> ErroreQuantizzazione: Risoluzione Voxel Fissa
```

#### Caratteristiche Principali

*   **Tempo di Accesso Costante $O(1)$:** Data una coordinata generica $(x, y, z)$, l'indice del voxel corrispondente $(i, j, k)$ nella memoria si calcola immediatamente tramite la risoluzione spaziale $\Delta$:
    
    $$i = \left\lfloor \frac{x}{\Delta} \right\rfloor, \quad j = \left\lfloor \frac{y}{\Delta} \right\rfloor, \quad k = \left\lfloor \frac{z}{\Delta} \right\rfloor$$

*   **Svantaggio - Occupazione di Memoria Elevata:** A differenza delle nuvole di punti, occorre stimare e pre-allocare l'intero volume dell'ambiente $N_x \times N_y \times N_z$ fin dall'inizio. Per ambienti grandi, la memoria richiesta cresce in modo cubico $O(L^3)$.
*   **Svantaggio - Errore di Discretizzazione (Quantizzazione):** Poiché la dimensione del voxel è fissa, anche se un ostacolo occupa solo una minima porzione del volume del voxel, l'intero voxel viene considerato come completamente *Occupato*.

---

### Confronto Sinottico delle Rappresentazioni $3\text{D}$

| Proprietà | Nuvola di Punti (*Point Cloud*) | Griglia Voxel $3\text{D}$ (*Voxel Grid*) | Albero Ottario (*OctoMap*) |
| :--- | :--- | :--- | :--- |
| **Discretizzazione Spaziale** | Nessuna (coordinate continue) | Elevata (dimensione voxel fissa) | Adattiva (dimensione variabile dei nodi) |
| **Tempo di Accesso** | Lento / Non uniforme | Immediato $O(1)$ | Logaritmico $O(\log N)$ |
| **Uso della Memoria** | Variabile (dipende dai punti registrati) | Elevato (allocazione cubica iniziale) | Molto efficiente (spazi vuoti compressi) |
| **Gestione Spazio Inesplorato** | Non supportata nativamente | Possibile (con stato aggiuntivo) | Supportata nativamente |
| **Aggiornamento Dinamico** | Semplice (per accumulo/allineamento) | Immediato | Calcolo oneroso per ri-strutturazione |

---

### Mappe 2.5D o Mappe di Elevazione (2.5D Maps / Elevation Maps)

Una prima alternativa alle mappe tridimensionali complete — decisamente più semplice e molto più leggera in termini di memoria occupata — è la **Mappa 2.5D (2.5D Map)**, spesso chiamata anche **Mappa di Elevazione (Elevation Map)**.

#### Come funziona la rappresentazione
L'idea di base è partire da una classica griglia bidimensionale con coordinate orizzontali $(x, y)$ e memorizzare, all'interno di ciascuna cella della mappa, un singolo valore numerico $z$ che rappresenta l'altezza (o l'altezza massima) a cui si trova la superficie o l'ostacolo.

- **Quando funziona bene:** Questa rappresentazione è estremamente comoda quando dobbiamo descrivere una superficie continua, come ad esempio una montagna o una strada che sale in pendenza. In questi casi, per ogni coppia di coordinate $(x, y)$, esiste un unico punto della superficie corrispondente e il valore $z$ lo identifica in modo univoco.

#### I limiti delle mappe 2.5D

> **Concetto Chiave:** Nonostante il grande risparmio di memoria, le mappe 2.5D presentano forti limitazioni strutturali non appena l'ambiente contiene veri oggetti 3D o strutture sovrapposte.

In particolare, emergono quattro problemi principali:

1. **Ambiguità con oggetti 3D complessi (es. un albero):** Se osserviamo un albero di lato, in corrispondenza di una stessa coordinata orizzontale $(x, y)$ si trovano moltissimi punti appartenenti all'oggetto (il terreno, i rami bassi, la chioma in alto). La mappa 2.5D ci obbliga a scegliere un solo valore di altezza $z$ da memorizzare: quale punto associamo alla cella, il primo o l'ultimo?
2. **Incapacità di rappresentare oggetti verticali:** Per lo stesso motivo appena visto, un oggetto puramente verticale (come un muro o un tronco) possiede una continuità di punti lungo l'asse $z$ alla medesima coordinata $(x, y)$, ma la mappa riesce a rappresentare un solo livello.
3. **Il problema dei ponti e dei sottopassi:** Immaginiamo un robot che si muove su una strada e incontra un ponte. Poiché per la posizione $(x, y)$ viene memorizzata la quota più alta vista dall'alto (il lato superiore o la carreggiata del ponte), la mappa perde completamente l'informazione che *sotto* il ponte esiste dello spazio vuoto attraverso cui il robot potrebbe passare liberamente.
4. **Limiti probabilistici e di navigazione:**
   - **Nessuna distinzione tra spazio libero e sconosciuto:** Proprio come visto per i passaggi coperti, non siamo in grado di distinguere tra **Spazio Libero (Free Space)** e **Spazio Sconosciuto (Unknown Space)** al di sotto della superficie memorizzata.
   - **Mappa non probabilistica:** Il numero memorizzato in ogni cella è semplicemente un'altezza $z$, non una probabilità di occupazione. Non è quindi possibile costruire direttamente una mappa probabilistica con questa formulazione base.

---

### Mappe di Elevazione Estese (Extended Elevation Maps)

Per superare il limite del singolo livello per cella, è possibile adottare una rappresentazione evoluta chiamata **Mappa di Elevazione Estesa (Extended Elevation Map)**.

L'idea consiste nell'estendere la normale mappa di elevazione introducendo una **quantizzazione lungo la direzione verticale** (oltre alla griglia di quantizzazione orizzontale sul piano $(x, y)$), assegnando a ciascun elemento verticale l'informazione di occupazione o non occupazione.

In questo modo, invece di salvare un solo numero, possiamo classificare e annotare le celle (ad esempio usando diversi codici colore) in base alla loro conformazione verticale:
- **Superfici viste dall'alto:** celle che non hanno nulla sopra di sé.
- **Presenza di un *gap* verticale (Vertical Gap):** situazioni in cui, alla stessa coordinata $(x, y)$, troviamo elementi occupati a quota zero (il suolo), seguiti da spazio libero, e poi nuovamente elementi occupati a una certa quota superiore (es. un ponte o un soffitto).
- **Oggetti verticali:** celle in cui, per ogni quota $z$ lungo l'altezza, è presente una continuità di occupazione (ad esempio una parete o una colonna).

---

### Mappe di Superficie Multi-Livello (Multi-Level Surface Maps - MLS)

Il passo successivo, più ricco e complesso, è rappresentato dalle **Mappe di Superficie Multi-Livello (Multi-Level Surface Maps - MLS)** (talvolta citate nella trascrizione come *MLS map*). 

Il principio è analogo a quello della mappa di elevazione estesa, ma con una risoluzione più fine e la capacità di gestire in modo strutturato più livelli sovrapposti per ogni cella $(x, y)$.

#### Applicazioni pratiche e confronto con i robot domestici
Questo tipo di rappresentazione è fondamentale per la navigazione autonoma di veicoli e robot mobili che operano in ambienti complessi, come le **Auto Autonome (Autonomous Cars)**. In questi scenari non basta gestire semplici ponti e sottopassi, ma diventa necessario mappare strutture articolate come i **parcheggi multipiano (multi-floor garages)**.

Per capire la differenza pratica, è utile il confronto con un comune **robot aspirapolvere (vacuum cleaner robot)**:
- Un aspirapolvere domestico assume quasi sempre di lavorare su un singolo pavimento piatto, mappando solo le coordinate $(x, y)$.
- Anche i modelli più recenti capaci di gestire più piani di una casa non fondono i piani in un'unica struttura tridimensionale: creano semplicemente più mappe 2D separate (come se il proprietario possedesse più case diverse). Il robot può al massimo riconoscere in quale piano si trova osservando l'ambiente, ma non costruisce alcun collegamento spaziale tra i piani — e deve essere spostato manualmente, anche perché non ha le gambe per salire le scale.
- Un'auto autonoma, al contrario, cambia continuamente quota (affronta salite, discese, rampe) e il suo sistema di navigazione deve sapere con precisione in un'unica mappa coerente se si trova al piano terra o al quarto piano di un edificio.

#### Informazioni memorizzate in una cella MLS
Grazie alla quantizzazione sull'asse verticale, ciascuna cella (e ciascun livello o *patch* presente in quella cella) di una mappa MLS memorizza un set di parametri metrici e statistici, tra cui:
- La **media dell'altezza** ($\mu_z$) della superficie in quella cella.
- La **varianza dell'altezza** ($\sigma_z^2$) in quella cella, per rappresentare la dispersione o l'irregolarità dei punti.
- Il **valore di profondità / spessore (depth value)** associato a quel livello o porzione di superficie.

---

### Sintesi evolutiva delle rappresentazioni metriche di elevazione

Il passaggio dalle mappe 2.5D alle mappe MLS mostra come si possa guadagnare espressività tridimensionale senza pagare il costo di memoria di una griglia 3D piena:

```mermaid
flowchart LR
    A["Mappa 2.5D / Elevation Map: singolo valore z per ogni (x, y)"] --> B["Extended Elevation Map: quantizzazione verticale e gestione dei gap"]
    B --> C["MLS Map: piu livelli per cella con media, varianza e profondita"]

    accTitle: Evoluzione delle mappe di elevazione
    accDescr: Diagramma che mostra il passaggio dalle mappe 2.5D alle extended elevation map fino alle multi-level surface map
    style A fill:#f3f4f6,stroke:#4b5563,stroke-width:2px
    style B fill:#e0f2fe,stroke:#0284c7,stroke-width:2px
    style C fill:#dcfce7,stroke:#16a34a,stroke-width:2px
```

| Rappresentazione | Cosa memorizza per cella $(x, y)$ | Gestione ponti / più piani | Oggetti verticali |
| :--- | :--- | :--- | :--- |
| **Mappa 2.5D (Elevation Map)** | Un solo valore di altezza $z$ | No (perde lo spazio libero sottostante) | No (ambiguità sulla quota) |
| **Extended Elevation Map** | Quantizzazione verticale con stato di occupazione | Sì (rileva i *vertical gap*) | Sì (continuità di celle occupate) |
| **Multi-Level Surface Map (MLS)** | Più livelli, ciascuno con altezza media, varianza e profondità | Sì (adatta a garage multipiano e rampe) | Sì (rappresentazione multi-livello ad alta risoluzione) |

---

### Riepilogo della Lezione: Mappe Metriche e Semplificazione dell'Ambiente

In questa parte conclusiva della lezione viene sintetizzato il passaggio dalle rappresentazioni tridimensionali complesse alla gestione pratica della navigazione robotica mediante **Mappe Metriche** (*Metric Maps*).

#### Mappe a Griglia di Occupazione (*Occupancy Grid Maps*)
Abbiamo analizzato come rappresentare l'ambiente operativo del robot tramite griglie. Esistono due approcci principali per la strutturazione della griglia:

*   **Griglie Adattative** (*Adaptive Grid Maps*): Suddividono lo spazio con risoluzione variabile (ad esempio tramite *Quadtree*), addensando le celle solo in prossimità degli ostacoli.
*   **Griglie Regolari** (*Regular Grid Maps*): Discretizzano lo spazio in celle di dimensione uniforme e costante.

> **[Concetto Chiave]** 
> Nonostante le griglie adattative siano teoricamente più efficienti nel ridurre l'uso di memoria, nella pratica moderna si preferiscono quasi sempre le **griglie regolari**. 
> I vincoli di memoria hardware non sono più rigidi come in passato: la semplicità computazionale e la facilità di gestione di una griglia a spaziatura fissa compensano ampiamente il consumo aggiuntivo di memoria rispetto a una rappresentazione dinamica o adattativa.

#### Tecnica dell'Espansione degli Ostacoli (*Grown Obstacles*)
Calcolare continuamente l'intersezione tra la forma geometrica reale del robot (con la sua cinematica e il suo ingombro) e la forma degli ostacoli durante la **Pianificazione di Percorso** (*Path Planning*) è un'operazione computazionalmente gravosa.

Per semplificare il problema nello **Spazio delle Configurazioni** (*Configuration Space* o *C-Space*):
1. Si riduce la rappresentazione del robot a un singolo **punto geometrico** $P = (x, y)$.
2. Si espandono geometricamente gli ostacoli presenti nella mappa di una quantità pari al raggio d'ingombro del robot $r_{robot}$.

```mermaid
flowchart LR
    subgraph Spazio Reale
        A["Robot Esteso (Raggio r)"] --> C["Intersezione Geometria Robot / Ostacolo"]
        B["Ostacolo Reale"] --> C
    end

    subgraph Spazio delle Configurazioni (C-Space)
        D["Robot Puntiforme (r = 0)"] --> F["Check di Collisione Punto-in-Poligono"]
        E["Ostacolo Espanso (+ r)"] --> F
    end

    C -->|"Semplificazione Computazionale"| F

    style A fill:#e1f5fe,stroke:#0288d1,stroke-width:2px
    style B fill:#ffe0b2,stroke:#f57c00,stroke-width:2px
    style D fill:#e8f5e9,stroke:#388e3c,stroke-width:2px
    style E fill:#ffcdd2,stroke:#d32f2f,stroke-width:2px
```

Matematicamente, se l'ostacolo è definito dall'insieme di punti $O \subset \mathbb{R}^2$ e il robot è modellato come un disco di raggio $r$, l'ostacolo espanso $O_{grown}$ corrisponde alla somma di Minkowski ($\oplus$) tra l'ostacolo e la forma del robot:

$$O_{grown} = O \oplus B_r(0) = \{ p + q \mid p \in O, \|q\| \le r \}$$

In questo modo, la verifica di collisione si riduce a un semplice controllo: verificare se il punto che rappresenta il robot appartiene o meno all'insieme $O_{grown}$.

---

### Assunzioni di Determinismo e Gestione del Rumore nel Mondo Reale

La maggior parte degli algoritmi classici di pianificazione (come $A^*$, Dijkstra o grafi di visibilità) lavorano sotto l'ipotesi di un **ambiente deterministico** e perfettamente noto.

#### Algoritmi Teorici vs. Realtà Operativa

> **[Concetto Chiave]**
> Negli algoritmi di pianificazione teorici si assume che:
> 1. La mappa sia perfettamente precisa e priva di incertezze.
> 2. Le azioni di controllo del robot siano completamente deterministiche (ossia, inviare un comando di avanzamento di $1\text{ m}$ sposti il robot esattamente di $1\text{ m}$).
>
> Nella realtà fisica, sia la percezione dell'ambiente (tramite sensori) che l'attuazione (tramite motori) sono affette da **rumore** (*noise*) e incertezza stocastica.

Quando si applica un piano teorico su una piattaforma reale, il robot deve integrare costantemente meccanismi di compensazione in tempo reale (come filtri di stima dello stato e pianificazione locale/reattiva) per correggere le deviazioni causate dal rumore di odometria e da ostacoli dinamici non previsti nella mappa metrica iniziale.

---

### Sguardo alla Prossima Lezione: Dalle Mappe Metriche a Quelle Topologiche

Nelle prossime lezioni il focus si sposterà dalle rappresentazioni puramente geometriche a quelle ad alto livello di astrazione:

*   **Mappe Metriche** (*Metric Maps*): Definizione precisa delle coordinate $(x, y, z)$ degli oggetti e delle distanze nello spazio. Utili per il controllo a basso livello e l'evitamento degli ostacoli.
*   **Mappe Topologiche** (*Topological Maps*): Rappresentazione dell'ambiente tramite grafi, in cui i **nodi** rappresentano luoghi di interesse o stati significativi (es. "Corridoio", "Laboratorio", "Stanza A") e gli **archi** rappresentano le connettività o le azioni necessarie per spostarsi tra di essi.

Il ragionamento a livello topologico permette di pianificare percorsi su larga scala senza dover elaborare l'enorme quantità di dati geometrici caratteristica delle mappe a griglia.

---

### Pianificazione del Movimento nel $C$-Space e Limiti di Perfezione Geometrica

#### Rappresentazione Puntiforme nello Spazio delle Configurazioni

Nella formulazione classica della Pianificazione del Movimento (*Motion Planning*), la complessa geometria del robot viene semplificata riducendo il sistema a un **singolo punto** che si muove all'interno di uno Spazio delle Configurazioni (*Configuration Space* o $C$-space) $n$-dimensionale.

Se consideriamo ad esempio un robot operante in uno spazio delle configurazioni 3D (definito da parametri di posizione e orientamento, come $x$, $y$ e $\theta$), è possibile analizzarne il comportamento proiettando il sistema lungo una delle dimensioni. Sezionando lo spazio 3D lungo l'asse $y$, la posizione istantanea del robot viene rappresentata semplicemente come un punto di coordinate $(\theta, x)$ all'interno di un piano 2D.

```mermaid
flowchart TD
    accTitle: Confronto tra Modello Ideale e Realtà Fisica
    accDescr: Diagramma che confronta l'ipotesi deterministica del motion planning con i limiti di percezione del mondo reale.

    subgraph Ideale ["Assunzione del Motion Planning Tradizionale"]
        A["Robot = Singolo Punto nel C-Space $(\theta, x)$"] --> B["Geometria dell'Ambiente Perfetta e Deterministica"]
        B --> C["Traiettoria Calcolata"]
    end

    subgraph Reale ["Realtà Operativa (Mondo Reale)"]
        D["Rumore di Percezione (*Perception Noise*)"] --> E["Superfici e Ostacoli Irregolari"]
        E --> F["Posizione degli Oggetti Apparentemente Fluctuante"]
    end

    C <-->|"Scostamento/Discrepanza"| F

    style Ideale fill:#e1f5fe,stroke:#0288d1,stroke-width:2px
    style Reale fill:#ffebee,stroke:#d32f2f,stroke-width:2px
```

#### Il Limite Ideale dei Modelli Deterministi

> **Concetto Chiave**: La maggior parte degli algoritmi di *motion planning* tradizionali assume una **conoscenza geometrica perfetta e deterministica dell'ambiente** (*perfect geometric knowledge*). Nella realtà operativa, questa assunzione decade a causa dell'incertezza sensoriale.

Le criticità principali legati a questa semplificazione risiedono nella discrepanza tra modello matematico e mondo reale:

* **Geometrie non Ideali**: Gli ostacoli reali non corrispondono mai esattamente a primitive geometriche perfette. Ad esempio, un pilastro cilindrico non sarà mai una circonferenza perfetta nello spazio di lavoro.
* **Irregolarità delle Superfici**: Le superfici reali non sono mai perfettamente liscie o regolari come descritto dai modelli CAD.
* **Incertezza e Rumore di Percezione (*Perception Noise*)**: A causa del rumore intrinseco ai sensori (camere, LiDAR, sensori di profondità), la percezione degli oggetti non è statica. Gli ostacoli, pur essendo fisicamente fermi, mostrano piccole fluttuazioni continue nella mappa percepita, apparendo "in continuo movimento".

In conclusione, la pianificazione del percorso teorica fornisce una soluzione ottimale nel dominio delle configurazioni geometriche ideali, ma deve essere integrata con sistemi di controllo robusti o algoritmi basati sul tracciamento dell'incertezza per operare efficacemente in ambienti reali.