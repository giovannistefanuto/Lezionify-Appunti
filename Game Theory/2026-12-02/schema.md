# Teoria dei Giochi: Comunicazioni Tecniche, Giochi Bayesiani e Strategie Miste

## Overview Didattica
In questa lezione introduttiva, il docente fornisce importanti comunicazioni organizzative riguardo al calendario delle lezioni rimanenti, le modalità di erogazione (online e in presenza per le esercitazioni) e le scadenze relative ai progetti e all'esame. Successivamente, la lezione si sposta sui contenuti teorici, affrontando la complessità dei giochi con informazione incompleta, noti come **giochi bayesiani (Bayesian games)**. Viene analizzata la relazione concettuale tra i giochi bayesiani e la dinamica di gioco, evidenziando come l'interpretazione di Harsanyi delle **strategie miste (mixed strategies)** possa essere vista come una forma di incertezza assimilabile a tipi bayesiani, in cui il calcolo delle utilità attese gioca un ruolo fondamentale sia nei contesti statici che dinamici.

---

### Avvisi Organizzativi e Logistica del Corso

Prima di entrare nel vivo della lezione, vengono condivisi alcuni importanti avvisi di carattere organizzativo:
- **Elezioni dei rappresentanti degli studenti:** L'invito è a votare, ricordando che esprimere la propria opinione è fondamentale.
- **Calendario delle lezioni e modalità:** La lezione odierna è l'ultima in presenza. Per la prossima settimana, a causa di viaggi, la lezione di lunedì si terrà online su Zoom. La successiva lezione (lunedì 14) sarà dedicata agli esercizi: ci sarà una doppia opzione, ovvero seguire la lezione in presenza nell'aula della seconda canalizzazione (dove un collega risolverà gli esercizi mentre il docente sarà comunque presente per interagire) oppure seguire tramite materiale video registrato caricato online.
- **Seminario ed Esami:** Il seminario del Prof. Marrioro si terrà venerdì 2 dicembre alle 8:30 (orario vincolato dalla canalizzazione online). L'appello di pre-esame è fissato per il **21 dicembre**. Chi sostiene l'esame a dicembre dovrà comunque consegnare il progetto entro gennaio per la verbalizzazione; in alternativa, è possibile sostenere l'esame a febbraio consegnando sempre prima il progetto. Per la gestione dei gruppi e dei titoli dei progetti, eventuali piccoli ritardi nella comunicazione delle preferenze (tramite email a Emanuele) sono tollerati, purché si eviti di consegnare progetti identici.
- **Materiale didattico:** Oltre alle slide ufficiali, verranno messi a disposizione tutti i video delle lezioni passate sui giochi bayesiani dinamici. Questa versione odierna risulterà più diretta ed esecutiva, utile come sintesi, mentre i video passati offrono una trattazione più estesa.

---

### Limiti del Subgame Perfect Equilibrium nei Giochi Bayesiani Dinamici

#### Introduzione ai Giochi Dinamici con Informazione Incompleta
Quando si ha a che fare con giochi che uniscono la componente dinamica (mosse successive) e la componente bayesiana (informazione incompleta modellata tramite l'intervento di un giocatore "Natura" che sceglie i tipi), la complessità aumenta. 

In un gioco bayesiano statico, il concetto di soluzione di riferimento è il **Bayesian Nash Equilibrium (BNE)** (Equilibrio di Nash Bayesiano), che estende il normale equilibrio di Nash tenendo conto delle credenze e delle aspettative di utilità basate sulle distribuzioni di probabilità dei tipi. 
Allo stesso modo in cui la matematica estende i propri insiemi numerici (dai numeri interi alle frazioni, fino ai numeri reali) preservando le regole generali ma introducendo estensioni e definizioni coerenti, la teoria dei giochi estende il concetto di strategia (inizialmente intesa come semplice azione, poi estesa a strategie miste e a strategie dipendenti dal tipo/nodo) e, di conseguenza, ridefinisce il concetto di equilibrio.

Tuttavia, estendendo i giochi statici a giochi dinamici, sorge un limite fondamentale: il normale equilibrio di Nash permette comportamenti irrazionali fuori dal percorso di gioco (*off-the-path*), dando spazio a minacce non credibili. Per risolvere questo problema nei giochi dinamici a informazione perfetta/imperfetta si usa il **Subgame Perfect Equilibrium (SPE)** (Equilibrio Perfetto nei Sotto-giochi), che richiede che la strategia sia un equilibrio di Nash in ogni singolo sotto-gioco.

La domanda centrale è: **possiamo usare direttamente il Subgame Perfect Equilibrium anche quando estendiamo i giochi bayesiani ai contesti dinamici?** La risposta è **no**, o meglio, l'SPE da solo non è più sufficiente a eliminare tutte le anomalie.

---

#### L'Entry Game Classico e il Problema delle Minacce Non Credibili
Per comprendere il limite, partiamo dal più semplice gioco dinamico possibile: l'**Entry Game** (Gioco d'Entrata).

- **Struttura:** Il Giocatore 1 decide se **Entrare (E)** o **Restare fuori (O)**. Se entra, il Giocatore 2 può decidere se **Combattere (F)** o **Accettare (A)**.
- **Payoff:** 
  - Se il Giocatore 1 sta fuori ($O$), l'esito standard porta a $(0, 2)$ (il Giocatore 2 si gode il "tesoro" di valore 2 da solo).
  - Se il Giocatore 1 entra ($E$) e il Giocatore 2 accetta ($A$), si dividono i punti (es. $(1, 1)$).
  - Se il Giocatore 1 entra ($E$) e il Giocatore 2 combatte ($F$), entrambi subiscono un payoff negativo $(-1, -1)$.

Analizzando i sotto-giochi, l'unica scelta razionale per il Giocatore 2 nel sotto-gioco successivo all'entrata è **Accettare ($A$)**, poiché combattere gli garantirebbe un payoff peggiore. Di conseguenza, l'unico Subgame Perfect Equilibrium è $(E, A)$.

Esiste tuttavia un equilibrio di Nash "stabile" ma paradossale: la coppia di strategie $(O, F)$. 
Perché $(O, F)$ è un equilibrio di Nash? 
- Se il Giocatore 2 gioca $F$ (minacciando di combattere), il Giocatore 1 preferisce stare fuori ($O$) per evitare il payoff $(-1, -1)$.
- A sua volta, se il Giocatore 1 sta fuori, al Giocatore 2 non importa cosa fare nel sotto-gioco (può indifferentemente giocare $A$ o $F$), quindi la scelta $F$ non genera una deviazione unilaterale profittevole.

**Il problema:** $(O, F)$ si fonda su una **minaccia non credibile** (*non-credible threat*). Il Giocatore 2 minaccia: *"Se entri, ti combatto"*, ma è una minaccia vuota perché, se l'avversario dovesse effettivamente entrare, combattere non sarebbe più conveniente per il Giocatore 2.

---

#### Introduzione dei Tipi (Il Gioco di Screening)
Supponiamo ora che il Giocatore 2 non sia un unico tipo predefinito, ma possa appartenere a due categorie con una certa probabilità *prior* (probabilità a priori):
1. **Tipo Normale:** Un giocatore standard che preferisce accettare piuttosto che combattere (o subire danni).
2. **Tipo "Crazy" (Pazzo):** Un giocatore che trae effettivamente piacere dal combattere, per cui il suo payoff nel lottare è superiore a quello nell'accettare.

Modellando questo tipo di incertezza, il gioco diventa un **gioco di screening** (o un'applicazione concettuale simile al "Mago di Oz", dove l'entrante deve decidere se superare lo schermo/tenda sapendo che potrebbe trovarsi di fronte a un vero pericolo o a un bluff).

Se definiamo $P$ come la probabilità che il Giocatore 2 sia Normale (es. $P = 2/3$) e $1-P$ la probabilità che sia "Crazy" ($1-P = 1/3$), possiamo calcolare l'utilità attesa per ciascuna combinazione di scelte.

```mermaid
flowchart TD
    classDef start fill:#f9f,stroke:#333,stroke-width:2px;
    classDef player fill:#bbf,stroke:#333,stroke-width:2px;
    classDef outcome fill:#bfb,stroke:#333,stroke-width:2px;

    N["Natura (Sceglie il tipo di P2)"]:::start -->|"$P = 2/3$"| P2_Normal["Giocatore 2: Normale"]:::player
    N -->|"$1-P = 1/3$"| P2_Crazy["Giocatore 2: Crazy"]:::player
    
    P2_Normal --> P1_Node["Giocatore 1: Entra (E) o Fuori (O)"]:::player
    P2_Crazy --> P1_Node
```

Attraverso la costruzione della matrice delle forme normali estese, è possibile calcolare gli equilibri di Nash del gioco esteso. Anche in questo caso compaiono strategie basate su minacce non credibili (in cui il giocatore normale minaccia di combattere pur non avendone convenienza), ma l'analisi si fa più sottile a seconda del valore numerico di $P$ (la probabilità prioritaria). Se $P$ è alto (es. $2/3$), conviene entrare perché è altamente probabile trovare il tipo "normale" che accetterà; se $P$ è molto basso (es. $0.1$), il rischio di scontrarsi con il tipo "crazy" è troppo alto e conviene restare fuori.

---

#### Il Fallimento dell'SPE nei Giochi con Insiemi di Informazione
Consideriamo una variante leggermente più complessa in cui è l'**Entrante (Giocatore 1)** ad avere due tipi (es. *Competitivo* o *Debole*), mentre l'Incumbent (Giocatore 2) deve decidere se combattere o accettare senza conoscere con certezza il tipo esatto dell'entrante a causa di un **insieme di informazione** (*information set*) che unisce i nodi decisionali.

```mermaid
flowchart TD
    classDef infoSet fill:#ff9,stroke:#333,stroke-width:2px;
    classDef player fill:#bbf,stroke:#333,stroke-width:2px;

    P1["Giocatore 1 (Competitivo o Debole)"]:::player -->|Entra se Competitivo| Node1["Nodo 1"]
    P1 -->|Entra se Debole| Node2["Nodo 2"]
    
    subgraph "Insieme di Informazione di P2"
        Node1 --- Node2
    end
    
    Node1 --> P2["Giocatore 2: Combatti (F) o Accetta (A)"]:::player
    Node2 --> P2
```

In questa tipologia di giochi dinamici con informazione imperfetta (rappresentata dagli insiemi di informazione):
1. **Impossibilità di applicare l'Induzione a Ritorno (*Backward Induction*):** Non esiste un "ultimo nodo" isolato da cui partire a ritroso, poiché i nodi sono collegati da insiemi di informazione che "tagliano" i sotto-giochi.
2. **Il problema tecnico dell'SPE:** Se convertiamo la forma estesa in forma normale, possiamo individuare molteplici equilibri di Nash. Tra questi, alcuni appaiono irrazionali e basati su minacce non credibili (come l'equilibrio in cui l'Incumbent minaccia di combattere sempre, inducendo l'entrante a restare sempre fuori per paura). 

Tuttavia, applicando rigorosamente la definizione di **Subgame Perfect Equilibrium**:
- Un sotto-gioco deve iniziare con un singolo nodo che costituisce un insieme di informazione singleton e includere tutti i successori di quel nodo.
- A causa della presenza degli insiemi di informazione che uniscono rami diversi dell'albero, **l'unico sotto-gioco propriamente detto dell'intero albero è spesso l'intero gioco stesso**.

Di conseguenza, **qualsiasi equilibrio di Nash dell'intero gioco è tecnicamente anche un Subgame Perfect Equilibrium**, poiché non esistono sotto-giochi propri (proper subgames) interni su cui testare la condizione di ottimalità. 

Questo dimostra il fallimento e l'insufficienza del concetto di Subgame Perfect Equilibrium quando applicato direttamente ai giochi dinamici con informazione incompleta/asimmetrica: l'SPE fallisce nell'eliminare gli equilibri basati su minacce non credibili perché la struttura degli insiemi di informazione impedisce la scomposizione in sotto-giochi significativi. Per superare questo limite, sarà necessario introdurre concetti di raffinamento più avanzati basati sull'aggiornamento delle credenze (come i *Perfect Bayesian Equilibria*).

---

### Introduzione al Perfect Bayesian Equilibrium (PBE) e Sistema di Credenze

Nei giochi dinamici complessi, l'eliminazione degli equilibri non perfetti (Subgame Perfect Equilibria, SPE) si scontra con un limite tecnico fondamentale: **fuori dal sentiero di equilibrio** (*off the equilibrium path*) le scelte non vengono mai attivate. Di conseguenza, il modello non è in grado di verificare se una mossa non scelta sia effettivamente "sciocca" oppure no. 

Per superare questo limite e formalizzare la razionalità sequenziale anche dove le azioni non vengono osservate, si introduce un'estensione del Bayesian Equilibrium: il **Perfect Bayesian Equilibrium (PBE)** (Equilibrio Bayesiano Perfetto).

#### Il Sistema di Credenze ($\mu$)
Nei giochi bayesiani non possiamo semplicemente assumere di trovarci in un ramo specifico dell'albero decisionale scartando l'altro. Dobbiamo assegnare una probabilità non nulla di trovarci in ciascun nodo di un information set non singleton (un insieme di informazione con più nodi indistinguibili).

*   **Definizione**: Il **sistema di credenze** (system of belief), denotato con $\mu$, è una distribuzione di probabilità valida che assegna a ogni nodo di un information set la probabilità di trovarsi in quel punto specifico.
*   Le probabilità assegnate nei nodi di uno stesso information set devono sommare a 1 (es. $\mu_{X_1} + \mu_{X_2} = 1$).
*   **Stato sul sentiero di equilibrio**: Un nodo è *on the equilibrium path* se viene raggiunto con probabilità maggiore di zero ($\mathbb{P} > 0$). È *off the equilibrium path* se viene raggiunto con probabilità zero ($\mathbb{P} = 0$).

#### Applicazione della Regola di Bayes
Per i nodi situati sul sentiero di equilibrio, le credenze devono essere rigorosamente aggiornate tramite la **Regola di Bayes** (*Bayes' rule*). 

Supponiamo che il giocatore 1 entri con una strategia mista in cui gioca *Enter* con probabilità $Q_C$ (se competitivo) e $Q_W$ (se debole). La credenza di trovarsi nel nodo $X_1$ (cioè che il giocatore sia debole, dato che è entrato) si calcola come:

$$\mu(X_1) = \frac{\mathbb{P}(\text{Entrata} \mid \text{Debole}) \cdot \mathbb{P}(\text{Debole})}{\mathbb{P}(\text{Entrata})}$$

Che esplicitando i termini diventa:

$$\mu_{X_1} = \frac{P \cdot Q_C}{P \cdot Q_C + (1 - P) \cdot Q_W}$$

Se si genera una forma indeterminata del tipo $\frac{0}{0}$ nell'applicazione della regola di Bayes (tipica di nodi *off the equilibrium path*), i valori delle credenze diventano formalmente arbitrari, ma l'equilibrio richiede comunque che almeno una scelta irrazionale venga scartata da qualsiasi sistema di credenze coerente.

---

### Giochi di Segnalazione (Signaling Games)

I **giochi di segnalazione** (*signaling games*) sono una categoria affascinante e fondamentale dei giochi bayesiani dinamici, con enormi applicazioni nella crittografia, nella sicurezza informatica e nei sistemi di comunicazione distribuiti.

```mermaid
flowchart TD
    N["Natura"] -->|"Sceglie il tipo (v, 1-v)"| P1["Giocatore 1 (Invia il Segnale: A o B)"]
    P1 -->|"Osserva il segnale"| P2["Giocatore 2 (Aggiorna le credenze con μ)"]
    P2 -->|"Scelta finale: X o Y"| PAY["Payoff Finali"]

    style N fill:#e1f5fe,stroke:#01579b,stroke-width:2px;
    style P1 fill:#fff9c4,stroke:#fbc02d,stroke-width:2px;
    style P2 fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
    style PAY fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px;
```

#### Struttura Generale
1. La **Natura** muove per prima, scegliendo il **tipo** (*type*) del Giocatore 1 con una determinata probabilità (es. $v$ e $1-v$).
2. Il **Giocatore 1** osserva il proprio tipo ed esegue una mossa (azione) che funge da **segnale** (*signal*) per il Giocatore 2.
3. Il **Giocatore 2** osserva il segnale (ma non conosce il tipo originario del Giocatore 1) e sceglie la propria azione. A tal fine, il Giocatore 2 aggiorna le proprie stime sul tipo del Giocatore 1 passando dal *prior* al *posterior* tramite il sistema di credenze $\mu$.

#### Tipologie di Equilibrio nei Giochi di Segnalazione
Nell'analisi dei giochi di segnalazione si ricercano principalmente due configurazioni di equilibrio standard:

*   **Equilibrio Separante (Separating Equilibrium)**: Il Giocatore 1 compie azioni diverse in base al proprio tipo (es. se è di tipo 1 sceglie $A$, se è di tipo 2 sceglie $B$). In questo modo, il segnale rivela perfettamente il tipo: il sistema di credenze del Giocatore 2 assegna probabilità $100\%$ a un tipo e $0\%$ all'altro.
*   **Equilibrio di Accorpamento (Pooling Equilibrium)**: Il Giocatore 1 compie esattamente la stessa azione indipendentemente dal proprio tipo (es. sceglie sempre $A$). Il segnale non fornisce alcuna informazione aggiuntiva, e il sistema di credenze del Giocatore 2 coincide semplicemente con la distribuzione a priori (*prior*).
*   **Equilibri Parzialmente Accorpanti o Semi-Separanti (Partially Pooling / Semi-Separating)**: Situazioni intermedie in cui alcuni tipi si confondono e altri si separano, spesso coinvolgendo strategie miste.

---

### Caso Studio: Il Gioco di Segnalazione "Zoe"

Per comprendere la complessità computazionale e la traduzione in forma normale di un signaling game, analizziamo un esempio pratico (ispirato a una dinamica relazionale):

*   **Giocatore 1 (Ann)**: Ha un tipo nascosto. Può essere *Gelosa* (con probabilità $0.8$) o *Tranquilla/Easygoing* (con probabilità $0.2$).
*   **Segnale di Ann**: Può rimanere in silenzio ($S$) oppure criticare/insultare Zoe ($T$).
*   **Giocatore 2 (Brian)**: Riceve il segnale e decide se uscire con Zoe ($C$) o declinare l'invito ($D$).

#### Spazio delle Strategie
Poiché il Giocatore 1 ha due tipi e due possibili azioni per ciascuno, e il Giocatore 2 deve rispondere a due differenti reazioni di Ann ($S$ oppure $T$), entrambi i giocatori possiedono uno spazio strategico esteso (**matrici $4 \times 4$**):

*   **Strategie di Ann**: Vengono definite specificando l'azione per ogni tipo (es. *rimani in silenzio se gelosa, insulta se tranquilla* $\to ST$).
*   **Strategie di Brian**: Vengono definite come coppie di risposte condizionate al segnale ricevuto (es. *Accetta se silenzio, Dechina se insulta* $\to CD$).

#### Criterio di Calcolo dei Payoff nella Forma Normale
Il calcolo dei payoff all'interno della matrice normale richiede di mediare i risultati dei rami dell'albero ponderandoli sulle probabilità dei tipi di Ann e sulle risposte strategiche di Brian:

1.  **Casi Semplici (es. Strategia $SS$ di Ann)**: Ann sceglie sempre il silenzio ($S$) indipendentemente dal tipo. Di conseguenza, il secondo ramo dell'albero (relativo a $T$) non viene mai percorso. Il payoff atteso si calcola ponderando unicamente i risultati associati a $S$ in base alla probabilità del tipo ($0.8$ per gelosa, $0.2$ per tranquilla):
    
    $$\text{Payoff atteso} = (-6 \cdot 0.8) + (-1 \cdot 0.2) = -5$$

2.  **Casi con Strategie Miste/Condizionate (es. $ST$ o $TS$)**: Quando le scelte di Ann dipendono strettamente dal tipo (es. se gelosa fa $S$, se tranquilla fa $T$), la valutazione richiede di considerare separatamente i sottoinsiemi dei rami corrispondenti nell'albero decisionale, tenendo traccia della colonna di risposta corrispondente di Brian ($CC, CD, DC, DD$).

---

### Analisi dei 5 Equilibri di Nash e dei Credences

Riprendendo l'esempio precedente, la dinamica si arricchisce notevolmente perché saltano fuori ben cinque **Equilibri di Nash (Nash Equilibria)**. Nella letteratura standard ci si ferma solitamente a uno o due, ma qui la complessità è maggiore: abbiamo tre equilibri in strategie pure (*pure strategies*) e due in strategie miste (*mixed strategies*). 

**Concetto Chiave**: *Attenzione all'esame!* Se mi dite che un certo profilo è un *Perfect Bayesian Equilibrium* (PBE) solo perché è un equilibrio di Nash, la risposta è no. Manca la verifica fondamentale: dobbiamo sempre specificare e validare il **sistema di credenze (system of belief)**. Senza credenze coerenti, non può essere un PBE.

Per analizzare le credenze in questo gioco, introduciamo due variabili chiave per le incertezze di Brian:
- $\mu_S$: la probabilità che Anne sia gelosa dato che sceglie di stare in silenzio ($S$).
- $\mu_T$: la probabilità che Anne sia gelosa dato che sceglie di giocare $T$.

#### 1. Equilibri in Strategie Pure e Pooling

Iniziamo a valutare i possibili scenari:
* **Strategie Separanti (Separating Strategies)**: Se fossimo in un equilibrio separante, Anne giocherebbe cose diverse in base al suo tipo (es. $ST$). Le credenze sarebbero immediate: $\mu_S = 1$ e $\mu_T = 0$. Tuttavia, nessuno dei cinque equilibri di Nash in questo gioco sfrutta una strategia puramente separante.

* **Primo Equilibrio ($SS \ DD$)**: Corrisponde all'equilibrio ideale per una coppia tranquilla. Anne non dice nulla ($SS$) e Brian capisce al volo, cancellando Zoe ($DD$). 
  - Poiché Anne sceglie $S$ indipendentemente dal suo tipo, osservare $S$ non dà informazioni aggiuntive. Brian deve usare la probabilità a priori (*prior*): $\mu_S = (0.8, 0.2)$.
  - Per quanto riguarda $\mu_T$ (azione $T$ mai giocata), dobbiamo comunque definirla per assicurarci che Brian agisca in modo razionale anche fuori dal percorso di gioco (*off-the-equilibrium path*). 
  - Se Brian sceglie $D$ quando Anne gioca $T$, il suo payoff certo è $0$. Scegliere $C$ gli darebbe $-3$ o $2$. Affinché $D$ sia una scelta ottimale, la probabilità di subire una reazione violenta deve essere sufficientemente alta da rendere sconveniente il caffè con Zoe. Matematicamente, imponendo la condizione di ottimalità:
    $$0 \geq -3\mu_T + 2(1 - \mu_T)$$
    Da cui ricaviamo che il sistema di credenze deve soddisfare $\mu_T \geq 0.4$.

* **Secondo Equilibrio ($SS \ DC$)**: Speculare al precedente. In questo caso, se per assurdo Anne giocasse $T$, Brian andrebbe comunque a prendere il caffè ($C$). Questo è sostenibile se Brian è ottimista (o incosciente) e crede che la probabilità che lei sia gelosa sia bassa, ovvero $\mu_T < 0.4$.

* **Terzo Equilibrio ($TT \ CD$)**: Un equilibrio *pooling* in cui Anne gioca sempre $T$ ($TT$). 
  - La credenza dopo aver visto $T$ è banalmente la prior, cioè $\mu_T = 0.8$.
  - Per sostenere la scelta di Brian di giocare $C$ quando Anne sta in silenzio (azione $S$ che non si osserva mai), le credenze $\mu_S$ devono essere tali da fargli credere che in fondo non sia così gelosa.

#### 2. Equilibri in Strategie Miste

Oltre alle strategie pure, il sistema supporta configurazioni miste piuttosto articolate.

* **Equilibrio Misto (PD4)**: 
  - Anne gioca sempre $T$ ($TT$).
  - Brian è indifferente tra $CD$ e $DD$, mescolandole. Questa indifferenza richiede che la credenza fuori dal percorso di gioco sia $\mu_S = 0.4$.
  - In realtà, esiste un'intera classe infinita di equilibri in cui Anne sceglie $D$ e Brian risponde con la prior e un mix di $CD$.

* **Il "Best" Equilibrium (Mescolamento Completo)**:
  Il caso più realistico e complesso in cui entrambi i giocatori mescolano le proprie strategie:
  - Anne usa un mix tra le strategie $SS$ e $TS$ (il tipo tranquillo sta sempre in silenzio, la gelosa a volte "asfalta" Zoe per mandare un segnale chiaro).
  - Brian mescola tra $CD$ e $DD$.
  - Applicando la regola di Bayes (*Bayes' rule*):
    $$\mu_T = 1$$ (poiché l'unico caso in cui si gioca $T$ è quando lei è gelosa).
    Mentre per $\mu_S$, imponendo che Brian sia indifferente tra $C$ e $D$ (ricordando le dinamiche della *Battle of the Sexes*), otteniamo $\mu_S = 0.4$ e una probabilità di mescolamento $q = 1/6$.

```mermaid
flowchart TD
    Start["Analisi dei PBE nell'Esercizio"] --> Pure["Equilibri in Strategie Pure / Pooling"]
    Start --> Mixed["Equilibri in Strategie Miste"]
    
    Pure --> P1["SS DD ($\mu_T \geq 0.4$)"]
    Pure --> P2["SS DC ($\mu_T < 0.4$)"]
    Pure --> P3["TT CD ($\mu_S$ coerente)"]
    
    Mixed --> M1["Pooling su T con mix Brian ($CD / DD$)"]
    Mixed --> M2["Mix Completo: Anne ($SS / TS$) & Brian ($CD / DD$)"]
    
    style Start fill:#f9f,stroke:#333,stroke-width:2px
    style Pure fill:#bbf,stroke:#333,stroke-width:2px
    style Mixed fill:#bfb,stroke:#333,stroke-width:2px
```

---

> [!NOTE]
> ### Note per l'Esame e Avvisi del Docente
> - **Pre-esame (Pre-examination):** Fissato per il **21 dicembre**. Il docente ricorda che è un'opzione extra che non preclude la sessione regolare di febbraio. Se si sceglie di sostenere l'esame a dicembre, è comunque necessario consegnare il progetto (project) e il voto finale verrà registrato dopo la consegna del progetto a gennaio (entro la fine di gennaio). Lo stesso vale per chi sostiene l'esame a febbraio.
> - **Progetti:** Per chi ha dimenticato di iscriversi al progetto, il docente indica di scrivere a Emanuele per sistemare la situazione (la scadenza non era rigidissima, ma è importante fornire un'idea del titolo/idee e dei componenti del gruppo, evitando progetti identici).
> - **Lezioni successive e recupero esercizi:** La prossima settimana ci sarà una lezione online lunedì, e un'altra lezione lunedì **14** (che sarà una lezione di esercizi). Per il 14, gli studenti possono seguire in presenza (nell'aula e orario indicati insieme all'altro canale) oppure seguire tramite video registrati online che il docente caricherà per coprire gli esercizi mancanti.
> - **Seminario:** È previsto un seminario del Professor Marrioro venerdì **2 dicembre** (alle 8:30).