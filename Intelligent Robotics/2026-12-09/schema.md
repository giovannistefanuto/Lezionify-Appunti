# Navigazione Autonoma in ROS 2: Architettura e Componenti di Nav2

## Overview Didattica

Dopo una breve fase introduttiva di dialogo informale in aula con gli studenti (relativa a dettagli logistici e all'uso di strumenti su schermo), la lezione introduce i concetti fondamentali della **Navigazione Autonoma (Autonomous Navigation)** applicata alla robotica mobile mediante **ROS 2** e il framework **Nav2 (Navigation 2)**, con l'obiettivo di preparare gli studenti all'utilizzo pratico in simulazione su TurtleBot e al relativo esercizio applicativo.

I concetti chiave affrontati nella prima parte della lezione includono:

* **Concetto di Navigazione e Stack di Navigazione (Navigation Stack):** La navigazione autonoma non consiste nel semplice spostamento da un punto a un altro, ma integra percezione ambientale, localizzazione, mappatura e pianificazione nel rispetto della geometria e dei vincoli del robot. **Nav2** rappresenta uno stack di navigazione completo e modulare per ROS 2.
* **Architettura a Server e Controllo tramite Azioni (Actions):** Il cuore di Nav2 è coordinato dal **BT Navigator (Behavior Tree Navigator)**, che orchestra quattro server principali esposti tramite interfacce ad azioni:
  * **Pianificatore Globale (Global Planner / Planner):** Calcola un percorso ammissibile e ottimale dalla posizione corrente all'obiettivo (*goal*) operando su scala globale e su mappa statica (ad esempio tramite *NavFn*), senza gestire gli ostacoli dinamici.
  * **Controllore o Pianificatore Locale (Controller / Local Planner):** Opera in una finestra locale attorno al robot per generare direttamente i comandi di velocità, rispettando i vincoli cinematici ed evitando collisioni imminenti con ostacoli dinamici (ad esempio tramite *MPPI*).
  * **Smoother:** Regolarizza e leviga le traiettorie generate, riducendo angoli acuti e irregolarità geometriche.
  * **Server dei Comportamenti (Behavior Server):** Gestisce i **Comportamenti di Recupero (Recovery Behaviors)** quando il robot rimane bloccato o la navigazione fallisce.
* **Rappresentazione dell'Ambiente tramite Mappa di Costo (Costmap):** Per percepire lo spazio circostante, i server si appoggiano a una griglia 2D i cui valori di costo indicano la pericolosità di ciascuna cella. La costmap utilizza un'architettura a strati suddivisa in **Strato Statico (Static Layer)**, **Strato degli Ostacoli (Obstacle Layer)** alimentato dai sensori per gli elementi dinamici, e **Strato di Inflazione (Inflation Layer)** che espande gli ostacoli con costi decrescenti. Si distingue inoltre tra **Costmap Globale (Global Costmap)** e **Costmap Locale (Local Costmap)**, quest'ultima solidale al movimento del robot.
* **Localizzazione (Localization):** Al momento dell'inserimento nella mappa, il robot non conosce la propria posa iniziale; per determinarla e chiudere la catena delle trasformazioni a partire dal sistema di riferimento centrale del robot (*base_link*), si ricorre tipicamente ad approcci probabilistici come **AMCL (Adaptive Monte Carlo Localization)**, basato su **Filtro Particellare (Particle Filter)**.

---

### Introduzione alla Navigazione Autonoma e Framework Nav2

La **navigazione autonoma** per un robot mobile non consiste semplicemente nello spostarsi da un punto $A$ a un punto $B$. Navigare in modo intelligente significa percepire l'ambiente circostante, comprendere la propria sagoma (*shape*) ed esaminare i vincoli cinematici e dinamici del sistema. Durante il movimento, il robot deve localizzarsi, evitare ostacoli improvvisi e pianificare percorsi ottimali.

In **ROS 2 (Robot Operating System 2)**, il riferimento di default per gestire l'intero stack di navigazione (*Navigation Stack*) è **Nav2**. 

Nav2 è un framework modulare pensato per coordinare la percezione, la pianificazione e il controllo del robot.

---

### Architettura Interna di Nav2: I Server Principali

Nav2 si basa su un'architettura distribuita a server. Il coordinamento centrale è affidato al **BT Navigator** (*Behavior Tree Navigator*), un albero dei comportamenti che gestisce il flusso logico alto livello e comunica con quattro server specializzati tramite le **Azioni ROS 2** (*ROS 2 Actions*).

Nella pratica applicativa (ad esempio utilizzando il robot didattico *TurtleBot*), non ci si interfaccerà direttamente con i singoli sub-server: sarà il BT Navigator a gestire la sequenza di chiamate. È tuttavia indispensabile comprendere il ruolo di ciascun modulo.

```mermaid
flowchart TD
    BTN["BT Navigator<br/>(Behavior Tree)"] -->|"Chiamata Azione"| GP["Pianificatore Globale<br/>(Planner Server)"]
    BTN -->|"Chiamata Azione"| LP["Controllore / Pianificatore Locale<br/>(Controller Server)"]
    BTN -->|"Chiamata Azione"| SM["Levigatore<br/>(Smoother Server)"]
    BTN -->|"Chiamata Azione"| BS["Server dei Comportamenti<br/>(Behavior Server)"]

    CM["Mappa dei Costi<br/>(Costmap)"] --> GP
    CM --> LP
    CM --> SM

    LP -->|"Comandi di Velocità $cmd\_vel$"| ROBOT["Robot / Base Mobile"]

    style BTN fill:#2b5c8f,stroke:#1b3857,stroke-width:2px,color:#fff
    style CM fill:#4a7c59,stroke:#2d4c36,stroke-width:2px,color:#fff
    style ROBOT fill:#d9534f,stroke:#a94442,stroke-width:2px,color:#fff
```

#### 1. Pianificatore Globale (*Global Planner / Planner Server*)
* **Scopo**: Calcola il percorso completo (*full path*) dalla posizione corrente del robot fino alla posizione target (*goal*) sulla mappa.
* **Orizzonte temporale**: Lungo raggio (*long horizon*).
* **Caratteristiche**: Lavora su una mappa statica. Calcola una traiettoria ammissibile e ottimale, **ma non gestisce gli ostacoli dinamici**.
* **Algoritmi tipici**: `NavFn` (basato su Dijkstra/Dijkstra modificato), $A^*$.

> **Concetto Chiave**: Il Pianificatore Globale ignora tutto ciò che si muove in tempo reale nell'ambiente (persone, altri robot). Il suo unico compito è trovare la strada teorica migliore basandosi sulla mappa statica nota.

#### 2. Controllore / Pianificatore Locale (*Controller Server / Local Planner*)
* **Scopo**: Genera i comandi di velocità istantanei inviati ai motori (sul topic `$cmd\_vel$`) per tracciare il percorso globale ed evitare ostacoli improvvisi.
* **Orizzonte temporale**: Breve raggio (*small local window*).
* **Caratteristiche**: Rispetta i vincoli cinematici del robot (es. accelerazione massima, limiti di sterzata) ed evita le collisioni imminenti con ostacoli dinamici.
* **Algoritmi tipici**: `MPPI` (*Model Predictive Path Integral*), `TEB` (*Timed Elastic Band*), `DWB`.

#### 3. Levigatore di Percorso (*Smoother Server*)
* **Scopo**: Riceve la traiettoria generata dal Pianificatore Globale e ne smussa le irregolarità geometriche.
* **Caratteristiche**: Riduce gli angoli acuti e i cambi di direzione improvvisi per rendere il movimento fluido ed efficiente per i motori del robot.

#### 4. Server dei Comportamenti (*Behavior Server / Recovery Behaviors*)
* **Scopo**: Gestisce le situazioni di fallimento o stallo (*robot stuck*).
* **Caratteristiche**: Se il robot finisce in una zona senza via d'uscita o il pianificatore fallisce, questo server esegue azioni di ripristino (*recovery actions*) come ruotare su se stesso (*spin*), fare marcia indietro (*backup*) o resettare la mappa dei costi.

---

### Rappresentazione dell'Ambiente: La Mappa dei Costi (*Costmap*)

Tutti i server descritti necessitano di una rappresentazione spaziale del mondo per funzionare. In Nav2, questa rappresentazione si chiama **Costmap** (*Mappa dei Costi*).

La Costmap è una griglia bidimensionale in cui a ogni cella viene assegnato un valore numerico (costo) che indica quanto sia "pericoloso" o "oneroso" per il robot attraversare quella specifica porzione di spazio.

```mermaid
flowchart LR
    SL["Static Layer<br/>(Mura e ostacoli fissi)"] --> CS["Costmap Finale"]
    OL["Obstacle Layer<br/>(Dati sensori in tempo reale)"] --> CS
    IL["Inflation Layer<br/>(Decadimento del costo attorno agli ostacoli)"] --> CS

    style CS fill:#2b5c8f,stroke:#1b3857,stroke-width:2px,color:#fff
```

#### Struttura a Layer della Costmap
La Costmap è costituita dalla sovrapposizione di diversi strati (*layers*):

1. **Layer Statico (*Static Layer*)**: Contiene gli ostacoli inamovibili dell'ambiente (pareti, pilastri), ricavati dalla mappa fornita al robot.
2. **Layer degli Ostacoli (*Obstacle Layer*)**: Aggiornato continuamente tramite i dati dei sensori in tempo reale (LiDAR, Depth Camera). Rileva ostacoli imprevisti o dinamici.
3. **Layer di Inflazione (*Inflation Layer*)**: Propaga il rischio attorno agli ostacoli. Le celle direttamente occupate dall'ostacolo hanno costo massimo; il costo decade man mano che ci si allontana, tenendo conto delle dimensioni del robot per evitare collisioni con la sagoma (*footprint*).

#### Costmap Globale vs Local Costmap
* **Global Costmap**: Copre l'intera mappa dell'ambiente. Viene usata dal *Global Planner* per calcolare la rotta a lungo raggio.
* **Local Costmap**: Una finestra mobile centrata sul robot che si sposta insieme a esso. Viene usata dal *Controller* per la schivata rapida degli ostacoli.

---

### Localizzazione ed Albero dei Frame di Riferimento (TF Tree)

Quando un robot viene posizionato in un ambiente, non conosce a priori la propria posizione all'interno della mappa. È quindi necessario eseguire l'algoritmo di **Localizzazione**.

#### AMCL (*Adaptive Monte Carlo Localization*)
Il metodo di localizzazione standard in Nav2 è **AMCL**, un algoritmo probabilistico basato su un **Filtro a Particelle** (*Particle Filter*). AMCL ipotizza migliaia di possibili posizioni del robot (particelle) e le aggiorna a ogni passo temporale confrontando le letture del LiDAR con la mappa nota.

> **Concetto Chiave**: AMCL richiede obbligatoriamente un'inizializzazione manuale della prima posizione (*Initial Pose*). Una volta impostata la stima iniziale, AMCL mantiene e affina la localizzazione autonomamente durante la navigazione.

#### Concatenazione dei Reference Frame (*TF Tree*)
Per navigare in modo coerente, la catena delle trasformazioni cinematiche tra i vari sistemi di riferimento (*frame*) deve rimanere chiusa ed esplicita:

1. `base_link`: Il sistema di riferimento solido con il robot (solitamente posizionato al centro geometrico o sull'asse delle ruote).
2. `odom` (*Odometria*): Il sistema di riferimento dell'origine del movimento. Calcolato tramite encoders o IMU. È continuo e molto preciso nel breve termine, ma soggetto a deriva (*drift*) nel tempo.
3. `map`: Il sistema di riferimento globale fisso nel mondo.

La relazione matematica tra le pose è espressa dalla catena di trasformazioni:

$$\mathbf{T}_{\text{map} \rightarrow \text{base\_link}} = \mathbf{T}_{\text{map} \rightarrow \text{odom}} \cdot \mathbf{T}_{\text{odom} \rightarrow \text{base\_link}}$$

```mermaid
graph LR
    map["map<br/>(Mappa Globale)"] -->|"Calcolato da AMCL"| odom["odom<br/>(Odometria)"]
    odom -->|"Calcolato da Encoders/IMU"| base_link["base_link<br/>(Centro Robot)"]

    style map fill:#2b5c8f,stroke:#1b3857,stroke-width:2px,color:#fff
    style odom fill:#4a7c59,stroke:#2d4c36,stroke-width:2px,color:#fff
    style base_link fill:#d9534f,stroke:#a94442,stroke-width:2px,color:#fff
```

* L'odometria del robot fornisce continuamente la trasformazione $\mathbf{T}_{\text{odom} \rightarrow \text{base\_link}}$.
* L'algoritmo **AMCL** calcola la trasformazione correttiva $\mathbf{T}_{\text{map} \rightarrow \text{odom}}$, riassorbendo la deriva odometrica e agganciando la posizione del robot alla mappa globale.

*(Nota: Qualora non si disponga di una mappa previa dell'ambiente, la localizzazione non può avvalersi di AMCL; in tal caso si ricorre a tecniche di **SLAM** - Simultaneous Localization and Mapping).*

---

### Pratica di Navigazione, Gestione delle Pose e Spiegazione dell'Esercizio

Per consentire a un robot di navigare autonomamente all'interno di un ambiente mappato utilizzando lo stack di navigazione **Nav2** in ROS 2, il flusso di lavoro fondamentale si articola in tre fasi principali:
1. Inizializzazione della posa del robot nella mappa.
2. Invio del punto di arrivo bersaglio (*Goal Pose*) tramite interfaccia Action.
3. (Opzionale) Controllo diretto della cinematica bypassed i server di pianificazione.

---

### Inizializzazione della Posa del Robot nella Mappa (Map Pose Initialization)

Prima di poter avviare qualsiasi algoritmo di pianificazione del percorso, è indispensabile inizializzare il modulo di localizzazione. Il sistema di localizzazione standard utilizzato in Nav2 è **AMCL** (*Adaptive Monte Carlo Localization*). 

Se AMCL non conosce la posizione iniziale indicativa del robot all'interno della mappa globale, la catena delle trasformate cinematiche (in particolare la trasformata dal sistema di riferimento globale `$map$` al sistema di riferimento odometrico `$odom$`) non risulta definita correttamente. Di conseguenza, i dati dei sensori (es. *Laser Scan* provenienti da LiDAR) e la *Local Costmap* non possono sovrapporsi correttamente alla *Global Costmap*.

```mermaid
flowchart TD
    A["Nodo Utente / RViz"] -->|"/initialpose<br/>geometry_msgs/msg/PoseWithCovarianceStamped"| B["Nodo AMCL"]
    B -->|Calcola e pubblica| C["TF: map -> odom"]
    C --> D["Allineamento Dati Sensoriali<br/>(LaserScan, Local/Global Costmap)"]
    style A fill:#e1f5fe,stroke:#0288d1,stroke-width:2px
    style B fill:#fff3e0,stroke:#f57c00,stroke-width:2px
```

#### Dettagli del Topic di Inizializzazione
* **Topic:** `/initialpose` (esposto dal nodo AMCL).
* **Tipo di Messaggio:** `geometry_msgs/msg/PoseWithCovarianceStamped`.
* **Sistema di Riferimento (*Frame ID*):** Deve essere rigorosamente impostato al sistema di riferimento globale della mappa, solitamente `"map"`.

#### Concetto Chiave: Tollera dell'Errore Iniziale in AMCL
> **Attenzione:** Se la posa iniziale fornita ad AMCL è **leggermente imprecisa**, l'algoritmo basato sul filtro a particelle è in grado di auto-correggersi non appena il robot inizia a muoversi o a raccogliere scansioni LiDAR, riallineando la mappa locale a quella globale. Se la posa iniziale è **completamente errata**, il filtro decade e occorre reinviare manualmente una nuova stima della posa su `/initialpose`.

#### Modalità di Impostazione della Posa Iniziale
1. **Interfaccia Grafica (RViz):** Utilizzando lo strumento *2D Pose Estimate*, cliccando sulla mappa nel punto in cui si trova il robot e trascinando il cursore per definire l'orientamento.
2. **Interfaccia a Riga di Comando (CLI):** Pubblicando direttamente un messaggio sul topic tramite `ros2 topic pub`:
   ```bash
   ros2 topic pub /initialpose geometry_msgs/msg/PoseWithCovarianceStamped "{header: {frame_id: 'map'}, pose: {pose: {position: {x: 1.0, y: 2.0, z: 0.0}, orientation: {w: 1.0}}}}"
   ```
3. **Nodo C++ Programmato:** All'interno dell'applicazione, creando un *Publisher* che invia un messaggio di tipo `PoseWithCovarianceStamped` non appena l'ambiente di simulazione è pronto.

---

### Invio del Goal e Navigazione Autonoma (Goal Pose & Autonomous Navigation)

Una volta stabilita la posa iniziale, è possibile ordinare al robot di raggiungere una posa bersaglio (*Goal Pose*). Questa operazione non avviene tramite semplice pubblicazione su topic, ma sfrutta il paradigma degli **Action Server** di ROS 2 per garantire un controllo asincrono, con possibilità di cancellazione e monitoraggio del feedback.

L'azione di riferimento fa parte della libreria `nav2_msgs` ed è gestita dal server **BT Navigator** (*Behavior Tree Navigator*).

#### Struttura dell'Azione `NavigateToPose`

L'interfaccia action `nav2_msgs/action/NavigateToPose` è strutturata secondo il formato standard a tre sezioni (Goal, Result, Feedback):

$$\text{Action Interface: } \mathtt{nav2\_msgs/action/NavigateToPose}$$

* **Goal:**
  * `geometry_msgs/msg/PoseStamped pose`: La posa finale espressa nel frame `$map$` (coordinate di posizione $(x, y, z)$ e orientamento espresso tramite quaternione $(q_x, q_y, q_z, q_w)$).
  * `string behavior_tree`: Identificatore dell'albero dei comportamenti (se vuoto, utilizza quello di default).
* **Result:**
  * Contiene lo stato finale (es. codice di successo, codice di errore in caso di fallimento o percorso non trovabile).
* **Feedback:**
  * Fornisce aggiornamenti periodici durante l'esecuzione: posizione corrente del robot, distanza residua dal target, tempo trascorso e numero di ricalcoli della traiettoria effettuati.

```mermaid
sequenceDiagram
    autonumber
    participant Client as Nodo C++ (Action Client)
    participant BT as BT Navigator (Action Server)
    Client->>BT: Send Goal (NavigateToPose)
    BT-->>Client: Goal Accepted / Rejected
    loop Durante il percorso
        BT-->>Client: Send Feedback (Distanza residua, Tempo)
    end
    BT-->>Client: Send Result (Success / Aborted)
```

#### Concetto Chiave: Ruolo di BT Navigator
> **Importante:** Quando inviamo una richiesta di navigazione tramite `NavigateToPose`, non dobbiamo interagire direttamente con i nodi del Pianificatore Globale (*Planner*) o del Controllore Locale (*Controller*). Il nodo **BT Navigator** si occupa di coordinare l'intera catena di esecuzione (generazione percorso, monitoraggio collisioni e controllo cinematico). Il codice utente deve agire unicamente da **Action Client**.

#### Modalità di Invio del Goal
1. **Da RViz:** Utilizzando lo strumento *Nav2 Goal* ed evidenziando sulla mappa il punto di arrivo con relativo orientamento.
2. **Da CLI:** Inviando un goal via terminale:
   ```bash
   ros2 action send_goal /navigate_to_pose nav2_msgs/action/NavigateToPose "{pose: {header: {frame_id: 'map'}, pose: {position: {x: 2.0, y: 0.5, z: 0.0}, orientation: {w: 1.0}}}}"
   ```
3. **Da Codice C++:** Implementando un `rclcpp_action::Client<nav2_msgs::action::NavigateToPose>` all'interno di un nodo dedicato.

---

### Controllo Diretto della Velocità (Direct Velocity Control)

Oltre al flusso di navigazione autonoma coordinato da Nav2, è possibile assumere il controllo manuale o diretto della mobilità del robot inviando direttamente i comandi di velocità.

#### Funzionamento del Topic `/cmd_vel`
Inviando un messaggio sul topic standard `/cmd_vel`, si scavalcano (*bypass*) completamente i server di pianificazione e controllo di Nav2 (inclusi i sistemi di prevenzione delle collisioni basati sulle *costmap*).

* **Topic:** `/cmd_vel`
* **Tipo di Messaggio:** `geometry_msgs/msg/Twist` oppure `geometry_msgs/msg/TwistStamped`.
* **Sistema di Riferimento (*Reference Frame*):** I comandi di velocità sono espressi **sempre** rispetto al sistema di riferimento locale del robot (es. `base_link` o `base_footprint`), non rispetto alla mappa globale `$map$`.

$$\mathbf{v}_{cmd} = \begin{bmatrix} v_x \\ v_y \\ v_z \end{bmatrix}_{base\_link}, \quad \boldsymbol{\omega}_{cmd} = \begin{bmatrix} \omega_x \\ \omega_y \\ \omega_z \end{bmatrix}_{base\_link}$$

#### Confronto Sintetico tra le Modalità di Controllo

| Caratteristica | Navigazione Autonoma (`NavigateToPose`) | Controllo Diretto (`/cmd_vel`) |
| :--- | :--- | :--- |
| **Interfaccia ROS 2** | Action Client/Server | Publisher/Subscriber (Topic) |
| **Frame di Riferimento** | `$map$` (Globale) | `base_link` / `base_footprint` (Locale) |
| **Evitamento Ostacoli** | Attivo (tramite *Costmaps* locale e globale) | Assente (Responsabilità del programmatore) |
| **Pianificazione Percorso**| Calcolata ed eseguita in tempo reale | Nessuna pianificazione di alto livello |

---

### Flusso Logico dell'Esercizio Pratico

L'esercizio proposto richiede la stesura di un nodo ROS 2 in C++ che completi il ciclo di posizionamento e navigazione autonoma simulata su TurtleBot3.

#### Requisiti di Implementazione (Passaggio per Passaggio)

*Nota: Passaggio integrato con chiarezza didattica.*

1. **Inizializzazione dell'Ambiente:** 
   Lanciare la simulazione Gazebo unitamente allo stack Nav2 e verificare tramite i comandi di introspezione ROS 2 che i server per l'azione `/navigate_to_pose` e il topic `/initialpose` siano attivi.
2. **Definizione della Posa Iniziale:** 
   Nel nodo C++, creare un *Publisher* sul topic `/initialpose`. Costruire un messaggio `geometry_msgs/msg/PoseWithCovarianceStamped`, valorizzando opportunamente il `frame_id = "map"` e le coordinate iniziali del TurtleBot3. Pubblicare il messaggio per sincronizzare AMCL.
3. **Creazione dell'Action Client `NavigateToPose`:** 
   Istanziare un client per l'azione `nav2_msgs::action::NavigateToPose`. Attendere che l'Action Server `BT Navigator` sia disponibile.
4. **Composizione ed Invio del Goal:** 
   Definire la posa obiettivo ($x, y$ e orientamento in quaternione $\theta \to (q_z, q_w)$) nel sistema di riferimento `"map"`. Inviare il goal impostando i callback opportuni per la gestione del *Goal Response*, del *Feedback* periodico (es. per monitorare la distanza dal target) e del *Result* finale.

---

In questa parte conclusiva della sessione di laboratorio vengono affrontate le attività di verifica e risoluzione dei problemi (*troubleshooting*) su un ambiente ROS 2 di navigazione e localizzazione, concentrandosi sull'albero delle trasformate, sull'inizializzazione della posa e sulla gestione della simulazione.

### Diagnostica dell'Albero delle Trasformate (`TF2`) e Localizzazione (`AMCL`)

Durante il controllo dello stato del sistema, l'analisi parte dalla verifica delle trasformate geometriche (*Transforms*, gestite dal pacchetto `TF2`) e del nodo di localizzazione `AMCL` (*Adaptive Monte Carlo Localization*).

* **Ispezione del grafo delle trasformate (`tf2_tools`):** utilizzando il tool di diagnostica di `TF2`, viene generato un file PDF nella cartella corrente che rappresenta la struttura ad albero dei sistemi di riferimento (*frames*).
  * *Accortezza pratica:* se nella cartella sono presenti più file PDF generati in sessioni precedenti, occorre verificare la data o il numero progressivo per assicurarsi di aprire il grafo più recente.
* **Anomalia riscontrata:** pur essendo attivo il nodo `AMCL`, nel grafo non compare la trasformata che collega il sistema di riferimento della mappa (`map`) al resto dell'albero delle trasformate del robot. Senza questa trasformata iniziale, il sistema non risulta localizzato rispetto alla mappa.
* **Pubblicazione della posa iniziale (`initial pose`):** per sbloccare l'inizializzazione di `AMCL`, si procede pubblicando manualmente da terminale il messaggio di posa iniziale sul relativo topic, utilizzando il comando di riferimento fornito nelle slide del corso.

### Gestione dei Problemi con il Visualizzatore (`RViz`)

Nel corso dei test, l'interfaccia grafica di `RViz` (strumento di visualizzazione 3D in ROS) manifesta un blocco: modificando i parametri o aprendo i menu a tendina dei topic, la visualizzazione non si aggiorna correttamente.

* **Procedura di ripristino:** quando `RViz` si blocca, il primo tentativo consiste nel chiudere completamente il processo e rilanciarlo da un terminale pulito per verificare se i topic tornano visibili.
* **Isolamento del problema:** per escludere che il mancato avvio della trasformata `map` dipenda dal visualizzatore, conviene chiudere `RViz`, pubblicare nuovamente la posa iniziale direttamente da terminale e rigenerare subito dopo il PDF con `tf2_tools`. Se la trasformata continua a mancare nel PDF, il problema risiede nella configurazione o nell'avvio dei nodi di simulazione/localizzazione e non nell'interfaccia grafica.

> **Concetto Chiave:** `RViz` non è indispensabile per completare l'esercizio. È esclusivamente uno strumento di visualizzazione: l'intera logica di funzionamento (topic attivi, messaggi pubblicati e albero delle trasformate `TF2`) può e deve essere verificata direttamente da terminale.

### Flusso di Verifica e Prossimi Passi Operativi

Quando la trasformata dalla mappa continua a non inizializzarsi nonostante i controlli sui topic e su `AMCL`, il docente suggerisce una strategia incrementale per sbloccare lo sviluppo.

```mermaid
flowchart TD
    A["Genera PDF con tf2_tools"] --> B{"Manca la trasformata da map?"}
    B -- "No" --> C["Sistema localizzato: procedi con il codice"]
    B -- "Sì" --> D["Verifica che AMCL sia attivo"]
    D --> E["Pubblica initial pose da terminale"]
    E --> F["Rigenera PDF escludendo RViz"]
    F --> G{"Trasformata presente?"}
    G -- "Sì" --> C
    G -- "No" --> H["Controlla comando di lancio Gazebo / testa via codice"]

    classDef nodo fill:#f4f6f9,stroke:#3b5998,stroke-width:2px;
    classDef check fill:#fff8e1,stroke:#d97706,stroke-width:2px;
    class A,C,D,E,F,H nodo;
    class B,G check;
```

* **Sviluppo incrementale via codice:** invece di bloccarsi sull'interazione manuale con l'interfaccia grafica, è utile iniziare a scrivere il nodo di controllo almeno fino alla fase di inizializzazione della posa, verificando se l'invio programmatico del messaggio risolve l'avvio della localizzazione.
* **Verifica del lancio della simulazione (`Gazebo`):** se il problema persiste, il passo successivo consiste nel controllare esattamente come è stata avviata la simulazione in `Gazebo` (il simulatore fisico e ambientale).
  * In questo contesto viene richiamata la distinzione legata all'esecuzione in modalità *headless* (senza interfaccia grafica visibile), utile per mantenere attiva una simulazione leggera dei sensori e della fisica in background senza appesantire o complicare il rendering grafico quando non strettamente necessario.

---

> [!NOTE]
> ### Note per l'Esame e Avvisi del Docente
> - **Struttura e modalità della prova d'esame:** Il docente ha precisato che la struttura dell'esame sarà la stessa dell'esercizio proposto a lezione, ossia caratterizzata da parti mancanti (spazi/codice con *gaps*) da completare.