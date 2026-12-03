# Lezione: Giochi Bayesiani, Dinamica e Incertezza (Bayesian Games and Uncertainty)

## Overview Didattica
La lezione introduce gli avvisi tecnici relativi alle imminenti elezioni dei rappresentanti degli studenti e delinea il calendario conclusivo del corso, inclusi i dettagli sulle lezioni online asincrone, le modalità per le sessioni di esercizi e le scadenze per la consegna dei progetti e la pre-valutazione (pre-examination) fissata per il 21 dicembre. 

Dal punto di vista teorico, il docente affronta la transizione verso i **giochi con informazione incompleta (Incomplete Information Games)**, focalizzandosi sui **giochi Bayesiani (Bayesian Games)** e sulla loro interazione con la dimensione dinamica. Viene richiamata l'interpretazione di Harsanyi delle strategie miste (*mixed strategies*), in cui l'incertezza sul comportamento dell'avversario viene modellata introducendo tipi differenti di giocatori. Viene inoltre evidenziato come la capacità di celare il proprio piano d'azione sia fondamentale per l'efficacia strategica, contrapponendo la scelta di giocare strategie miste alla variabilità intrinseca dei tipi di giocatore in un contesto Bayesiano.

---

### Giochi Dinamici Bayesiani e Limiti del Subgame Perfect Equilibrium (SPE)

#### Introduzione ai Giochi Dinamici con Informazione Incompleta
Quando introduciamo l'informazione incompleta nei giochi dinamici, la combinazione tra la natura bayesiana (tratti da una distribuzione di probabilità) e la struttura sequenziale del gioco rende l'analisi più complessa rispetto ai giochi statici.

Sebbene si possa pensare che tutti i giochi bayesiani siano intrinsecamente dinamici (perché la "natura" muove per prima assegnando i tipi ai giocatori), nella letteratura si usa distinguere tra:
1. **Giochi bayesiani statici**: La natura muove per prima, ma le mosse successive dei giocatori avvengono in modo simultaneo (o equivalente a strategie miste, come interpretato da Harsanyi).
2. **Giochi dinamici bayesiani**: Le mosse si susseguono nel tempo e le azioni passate influenzano le credenze e le scelte future.

Nei giochi statici bayesiani utilizziamo il concetto di **Bayesian Nash Equilibrium (BNE)**, che è l'estensione naturale del concetto di equilibrio di Nash. Tuttavia, quando passiamo ai giochi dinamici, l'equilibrio di Nash standard pecca di **irrazionalità fuori dal percorso di equilibrio** (off-the-equilibrium-path), ammettendo minacce non credibili. Per risolvere questo problema nei giochi a informazione perfetta utilizziamo il **Subgame Perfect Equilibrium (SPE)**. La domanda fondamentale è: *possiamo usare ancora l'SPE nei giochi dinamici bayesiani?* La risposta è no, o meglio, l'SPE da solo non è sufficiente.

---

#### Il fallimento dell'SPE: Il Gioco dell'Entrata (Entry Game) con Informazione Incompleta

Per capire il limite dell'SPE, partiamo dal classico **gioco dell'entrata** (entry game): il Giocatore 1 decide se entrare ($E$) o rimanere fuori ($O$). Se il Giocatore 1 entra, il Giocatore 2 decide se accettare ($A$) o combattere ($F$).

Nei giochi standard, l'SPE elimina le minacce non credibili (come il Giocatore 2 che minaccia di combattere, sapendo che combattere gli dà un payoff negativo rispetto ad accettare). 

Cosa succede se introduciamo i **tipi**? Supponiamo che il Giocatore 2 possa essere di due tipi:
* **Normale**: Preferisce accettare l'entrata (o comunque subire un danno minore rispetto al combattere).
* **Pazzo** (Crazy): Adora combattere, quindi il suo payoff nel combattere è strettamente superiore rispetto all'accettare.

Modelliamo l'incertezza assegnando una probabilità priorale $P$ al fatto che il Giocatore 2 sia normale, e $1-P$ che sia pazzo (ad esempio, $P = \frac{2}{3}$).

```mermaid
flowchart TD
    N["Natura sceglie il tipo del giocatore 2"] -->|"Normale con probabilità P; pazzo con probabilità 1-P"| P1["Giocatore 1: non osserva il tipo"]
    P1 -->|"Resta fuori (O)"| Out["Payoff: (0, 2)"]
    P1 -->|"Entra (E)"| P2["Giocatore 2: conosce il proprio tipo"]
    P2 -->|"Tipo normale"| A["Preferisce accettare (A)"]
    P2 -->|"Tipo pazzo"| F["Preferisce combattere (F)"]
```

Trasformando il gioco in forma normale (tramite il calcolo dei valori attesi basati sulle probabilità dei tipi), troviamo gli equilibri di Nash. Anche in questo contesto, l'SPE ci aiuta a scartare le strategie basate su minacce non credibili (come il Giocatore 2 che minaccia di combattere anche quando è normale). In questo primo scenario, l'approccio basato sui sotto-giochi funziona ancora abbastanza bene, spesso etichettato come un **screening game** (un gioco in cui si cerca di "filtrare" o scoprire il tipo dell'avversario prima che sia troppo tardi, analogamente alla celebre scena del *Mago di Oz*).

---

#### Quando il sotto-gioco sparisce: L'Entrante con Tipi Multipli

Le cose si complicano ulteriormente se a possedere tipi multipli non è il Giocatore 2, bensì l'**entrante** (il Giocatore 1). 

Immaginiamo che il Giocatore 1 possa essere di tipo **competitivo** o di tipo **debole**. Il Giocatore 2 (l'incumbent, ovvero l'azienda già sul mercato) osserva la mossa ma non sa con certezza se l'entrante sia forte o debole.

Se proviamo ad applicare il concetto di SPE a questa struttura, incontriamo un ostacolo strutturale insormontabile: **non possiamo isolare sotto-giochi propri che tagliano gli insiemi di informazione**.

* **Perché l'SPE fallisce?** 
  Un sotto-gioco deve iniziare in un nodo appartenente a un insieme di informazione singleton e contenere tutti i suoi successori senza tagliare alcun insieme di informazione (information set). Nei giochi bayesiani dinamici, le azioni si dipanano spesso da nodi racchiusi in insiemi di informazione causati dall'incertezza del giocatore che riceve la mossa. 
  
  In questo specifico esempio, l'unico sotto-gioco valido è **l'intero gioco stesso**; non è una proprietà di tutti i giochi bayesiani dinamici. 

Se l'unico sotto-gioco è l'intero albero, ogni **Subgame Perfect Equilibrium coincide semplicemente con un equilibrio di Nash**. 

#### Il Problema degli Equilibri Basati su Minacce Non Credibili

Consideriamo un profilo di equilibrio in cui:
* Il Giocatore 1 (entrante) decide di rimanere sempre fuori ($OO$, indipendentemente dal suo tipo).
* Il Giocatore 2 minaccia di combattere ($F$).

Questo profilo di strategie è, tecnicamente, un equilibrio di Nash (e quindi, per il ragionamento di cui sopra, viene etichettato come "SPE" poiché non esistono veri sotto-gioco propri). 

Tuttavia, questo equilibrio è **fortemente irrazionale**:
1. Il Giocatore 2 sta minacciando di combattere fuori equilibrio, ma se l'entrante entrasse davvero (specialmente se competitivo), combattere sarebbe una scelta sub-ottimale.
2. Il Giocatore 1 rimane fuori solo per una paura ingiustificata (la minaccia non credibile dell'avversario).

Nei giochi a informazione perfetta, l'SPE risolveva brillantemente questo problema imponendo che la strategia fosse un equilibrio in *ogni* sotto-gioco (anche quelli fuori dal percorso di equilibrio). Ma qui, a causa degli insiemi di informazione legati all'informazione incompleta, **non possiamo isolare sotto-giochi** che contengano le decisioni fuori dal percorso, perché i nodi sono "legati" dall'incertezza del giocatore.

Di conseguenza, abbiamo bisogno di strumenti concettuali più potenti (come i *Perfect Bayesian Equilibria*) capaci di imporre la razionalità e la consistenza delle credenze anche quando gli eventi non si svolgono sul cammino di equilibrio stabilito.

---

### Il Perfetto Equilibrio Bayesiano (PBE) e i Sistemi di Credenze

#### Dalla Razionalità Sequenziale ai Giochi Bayesiani
Quando analizziamo alberi decisionali complessi, ci imbattiamo spesso in scelte apparentemente irrazionali (come la mossa $F$, considerata debole o "stupida" in certi rami). Per dimostrare rigorosamente perché una determinata azione non dovrebbe mai essere compiuta, non possiamo semplicemente ignorare parti dell'albero di gioco assumendo che "forse non siamo lì". In ciascun insieme di informazione dobbiamo assegnare una distribuzione di probabilità ai suoi nodi: alcuni possono avere probabilità zero, ma la somma deve essere uno.

Questo ci porta a definire formalmente il concetto di **Perfetto Equilibrio Bayesiano (Perfect Bayesian Equilibrium - PBE)**, che estende il tradizionale equilibrio di Nash introducendo un elemento fondamentale: un **sistema di credenze (system of belief)**.

#### Sistemi di Credenze e Regola di Bayes
Un sistema di credenze (solitamente denotato con la lettera greca $\mu$) rappresenta la probabilità di trovarsi in uno specifico nodo decisionale all'interno di un insieme di informazioni non singleton (cioè quando un giocatore non sa esattamente in quale nodo si trovi tra più opzioni possibili).

- **Validità della distribuzione:** Le probabilità assegnate ai nodi di un Information Set devono sommare a 1. Ad esempio, se abbiamo due nodi $X_1$ e $X_2$ in uno stesso insieme d'informazione:
  $$
  \mu(X_1) + \mu(X_2) = 1
  $$

  Spesso, per comodità, poniamo $\mu(X_1) = \mu$ e $\mu(X_2) = 1 - \mu$.
- **Percorsi di equilibrio (On/Off Equilibrium Path):**
  - Un nodo si dice **sull'equilibrio di gioco (on the equilibrium path)** se può essere raggiunto con probabilità maggiore di zero ($P > 0$). In questi nodi, le credenze *devono* essere aggiornate rigorosamente tramite la **regola di Bayes (Bayes' rule)**, giustificando il nome di *giochi bayesiani (Bayesian games)*.
  - Un nodo si dice **fuori dall'equilibrio di gioco (off the equilibrium path)** se viene raggiunto con probabilità zero ($P = 0$).

#### Esempio Applicativo: Ingresso Competitivo
Consideriamo un gioco in cui un'impresa entrante può essere *forte* o *debole*. Sia $Q_C$ la probabilità che un'impresa competitiva decida di entrare e $Q_W$ la probabilità che un'impresa debole faccia lo stesso. 

La credenza di trovarsi nel nodo $X_1$ (dopo aver osservato una determinata mossa) si calcola tramite la regola di Bayes:

$$
\mu(X_1) = \frac{P \cdot Q_C}{P \cdot Q_C + (1 - P) \cdot Q_W}
$$

dove $P$ è la probabilità a priori del tipo competitivo e $X_1$ è il nodo competitivo dopo l'entrata. La formula segue da queste definizioni e dalla regola di Bayes; la lettura letterale della formula nella trascrizione è incerta. 

*Nota:* Se l'evento condizionante ha probabilità zero, Bayes produce $0/0$ e non determina le credenze in quell'insieme fuori sentiero. Le credenze devono comunque essere distribuzioni valide e le azioni devono essere risposte ottime date quelle credenze. Non tutte le credenze rendono automaticamente subottimale la stessa azione.

---

### Quando usare i diversi concetti di equilibrio?

Il professore offre una utile metafora per capire quale strumento analitico utilizzare nei giochi, paragonandolo a un'operazione matematica (es. sommare numeri interi vs numeri reali):

1. **Giochi Statici con Informazione Completa:** È sufficiente utilizzare il classico **Equilibrio di Nash (Nash Equilibrium)**. Concetti più complessi come il *Subgame Perfect Equilibrium* o il *PBE* collassano e restituiscono lo stesso identico risultato.
2. **Giochi Dinamici:** Lo **Subgame Perfect Equilibrium (SPE)** impone un equilibrio in ogni sotto-gioco. Con informazione perfetta elimina le minacce non credibili; con insiemi di informazione non singleton può non bastare, come nell'esempio discusso.
3. **Giochi di Screening e Segnalazione (Signaling Games):** Quando entra in gioco l'asimmetria informativa sui "tipi" dei giocatori (es. concorrente forte vs debole), l'uso dei **Sistemi di Credenze** e del **PBE** diventa lo strumento essenziale per risolvere l'interazione.

---

### Teoria dei Signaling Games (Giochi di Segnalazione)

I **giochi di segnalazione (signaling games)** sono una classe fondamentale di giochi dinamici bayesiani. Il loro studio è cruciale non solo in economia, ma anche in ambiti ingegneristici come le **reti di comunicazione (networking)** e la **cybersecurity** (es. l'invio di segnali o pacchetti criptati per distinguere nodi legittimi da nodi malevoli).

#### Struttura Generale di un Signaling Game
Un signaling game coinvolge tipicamente due giocatori (più la "Natura"):
1. **Il Giocatore 1 ha un "tipo" (type)** privato (es. forte, debole, malevolo, ecc.).
2. **La Natura** muove per prima, scegliendo il tipo del Giocatore 1 secondo una certa probabilità a priori (prior) $v$ e $1 - v$.
3. **Il Giocatore 1** osserva il proprio tipo ed esegue una mossa. Questa mossa funge da **segnale (signal)** per il secondo giocatore.
4. **Il Giocatore 2** (che nel modello considerato non ha un tipo privato e non conosce il tipo esatto del Giocatore 1) osserva il segnale, aggiorna le proprie credenze (passando dal *prior* a un valore posteriore) e compie la sua mossa.

```mermaid
flowchart TD
    classDef nature fill:#f9f,stroke:#333,stroke-width:2px;
    classDef p1 fill:#bbf,stroke:#333,stroke-width:2px;
    classDef p2 fill:#bfb,stroke:#333,stroke-width:2px;

    N["Natura sceglie il tipo"]:::nature -->|"$v$"| T1["Giocatore 1 (Tipo A)"]:::p1
    N -->|"$1 - v$"| T2["Giocatore 1 (Tipo B)"]:::p1

    T1 -->|Mossa A1| S1["Insieme d'Informazione Giocatore 2"]:::p2
    T2 -->|Mossa A2| S1

    S1 -->|Risposta X| Pay1["Payoff finali"]
    S1 -->|Risposta Y| Pay2["Payoff finali"]

    accTitle: Struttura generale di un Signaling Game
    accDescr: Albero decisionale a farfalla che mostra la mossa della natura, le scelte del giocatore 1 e l'aggiornamento delle credenze del giocatore 2.
```

#### Tipologie di Equilibri nei Signaling Games
A seconda di come il segnale del Giocatore 1 influisce sulle credenze e sulle risposte del Giocatore 2, la letteratura individua tre macro-categorie di equilibri:

1. **Equilibri Separanti (Separating Equilibria):**
   - Il Giocatore 1 sceglie azioni completamente differenti in base al proprio tipo (es. il tipo A sceglie sempre $A$, il tipo B sceglie sempre $B$).
   - **Sistema di credenze:** Estremo (es. $\mu = 1$ oppure $\mu = 0$).
   - **Risultato:** Osservando il segnale, il Giocatore 2 deduce con assoluta certezza quale sia il tipo del Giocatore 1. Il segnale è perfettamente *rivelatore*.

2. **Equilibri Accorpanti (Pooling Equilibria):**
   - Il Giocatore 1 compie esattamente la stessa azione indipendentemente dal proprio tipo (es. sia il tipo A che il tipo B scelgono l'azione $A$).
   - **Sistema di credenze:** Inalterato rispetto al *prior* iniziale ($\mu = \text{prior}$), poiché il segnale non trasporta alcuna informazione utile per distinguere i tipi.
   - **Risultato:** Il Giocatore 2 non riceve alcuna informazione aggiuntiva dalla mossa.

3. **Equilibri Parzialmente Accorpanti / Semi-Separanti (Partially Pooling / Semi-Separating Equilibria):**
   - Rappresentano casi intermedi, in cui alcuni tipi si comportano allo stesso modo (accorpandosi) e altri no, oppure in cui i giocatori fanno uso di strategie miste.

---

### Studio di Caso Avanzato: Il Gioco di Segnalazione della Gelosia

Per comprendere a fondo la complessità dei giochi di segnalazione (signaling games) senza fermarci alla teoria astratta, analizziamo un caso studio originale. Questo esempio non si trova nei libri di testo ed è particolarmente istruttivo perché supera la normale casistica accademica, spesso limitata a equilibri di separazione o di agglomerazione banali.

#### La Narrazione e i Tipi dei Giocatori
Il gioco modella una dinamica di coppia tra **Ann** e **Brian**. 
* **Il contesto:** Brian ha una nuova collega di nome Zoe, la quale lo ha invitato fuori per un caffè. Brian racconta l'accaduto alla sua fidanzata Ann.
* **I Tipi di Ann:** Ann può essere di due tipi, definiti all'inizio della mossa natura:
  * **Gelosa** con probabilità $0.8$.
  * **Tranquilla** (easygoing) con probabilità $0.2$.
* **Lo Spazio delle Azioni:** 
  1. Ann muove per prima e sceglie un segnale (azione): può rimanere **silenziosa ($S$)** oppure **criticare/insultare Zoe ($T$, trash)** con un atteggiamento passivo-aggressivo.
  2. Brian osserva la reazione di Ann e decide se **andare ($C$, accept/cooperate)** a prendere il caffè con Zoe oppure **declinare ($D$, decline)** l'invito.

Le utilità (payoffs) rispecchiano le preferenze dei giocatori:
* Un'Ann gelosa subisce una forte penalizzazione se Brian accetta.
* Un'Ann tranquilla subisce comunque una penalizzazione se Brian accetta, ma molto meno severa.
* Ann preferisce evitare la fatica di insultare Zoe ($S$ preferito a $T$), a meno che non sia strettamente necessario per farsi capire dal "semplice" Brian.
* Brian vorrebbe uscire con Zoe (è carina), ma solo se Ann è d'accordo; altrimenti sa che è meglio declinare.

#### Rappresentazione in Forma Normale (Matrice $4 \times 4$)
A causa della struttura del gioco di segnalazione, ciascun giocatore possiede quattro strategie:
* **Le 4 strategie di Ann** (che deve specificare un'azione per ciascuno dei suoi due tipi): ad esempio, la strategia $ST$ significa *"rimani silenziosa se sei gelosa, insulta Zoe se sei tranquilla"*.
* **Le 4 strategie di Brian** (che deve reagire a entrambe le possibili mosse di Ann, $S$ o $T$): ad esempio, la strategia $CD$ significa *"accetta se Ann sta silenziosa, declina se Ann insulta Zoe"*.

Costruendo la matrice in forma normale, calcoliamo i payoff medi ponderati sulle probabilità dei tipi. La risoluzione standard passa attraverso l'identificazione di tutti i **1. Equilibri di Nash** e, successivamente, la verifica dei **2. Sistemi di Credenze (beliefs)** per determinare quali di essi costituiscono un *Equilibrio Bayesiano Perfetto (Perfect Bayesian Equilibrium, PBE)*.

---

### Analisi degli Equilibri di Nash e dei Sistemi di Credenze

Un profilo di strategie non è un PBE se non è sostenuto da un sistema di credenze coerente (aggiornato tramite la regola di Bayes dove possibile). Indichiamo con:
* $\mu_S$: la credenza di Brian che Ann sia gelosa *dopo aver osservato il segnale $S$* (silenzio).
* $\mu_T$: la credenza di Brian che Ann sia gelosa *dopo aver osservato il segnale $T$* (insulto a Zoe).

Nel caso in studio emergono ben **cinque equilibri di Nash** (tre in strategie pure e due in strategie miste), una ricchezza insolita per la letteratura standard:

#### 1. Primo Equilibrio di Nash (Strategie Pure: $SS, DD$)
* **Profilo:** Ann gioca sempre $S$ (indipendentemente dal tipo) e Brian gioca $DD$ (declina sempre, a prescindere dal segnale di Ann).
* **Interpretazione:** È l'equilibrio di una "buona coppia" in cui Ann non dice nulla e Brian capisce al volo che è meglio evitare Zoe.
* **Sistema di Credenze:** 
  * Poiché il segnale $S$ viene sempre emesso da entrambi i tipi, la credenza dopo aver osservato $S$ coincide semplicemente con la probabilità a priori:
    $$
    \mu_S = 0.8
    $$

  * Il segnale $T$ non viene mai osservato lungo il percorso di equilibrio (sentiero fuori equilibrio, *off-the-path*). Tuttavia, dobbiamo assegnare un valore a $\mu_T$ per garantire la razionalità di Brian anche in circostanze che non si verificano. Affinché Brian trovi ottimale giocare $D$ anche a fronte di $T$, la sua percezione del pericolo deve essere sufficientemente alta. Matematicamente, imponendo che il payoff di $D$ (pari a $0$) sia preferito al payoff atteso di $C$, si ricava la condizione:
    $$
    \mu_T \ge 0.4
    $$

#### 2. Secondo Equilibrio di Nash (Strategie Pure: $SS, DC$)
* **Profilo:** Ann gioca $SS$ e Brian gioca $DC$ (declina se $S$, accetta se $T$).
* **Sistema di Credenze:** È il caso duale del precedente. Poiché $T$ non viene mai giocato, Brian può azzardare l'idea che Ann non sia così gelosa se dovesse mai dire $T$. Sotto l'ipotesi opposta, ovvero per credenze basse:
    $$
    \mu_T \leq 0.4
    $$

  La disuguaglianza stretta $\mu_T < 0.4$ citata nella lezione rende $C$ strettamente preferibile; a $\mu_T = 0.4$, Brian è indifferente tra $C$ e $D$, quindi anche $C$ è una risposta ottima.
  Brian sceglie di rischiare e andare a prendere il caffè, fortunato poiché non subirà conseguenze negative dato che $T$ non viene effettivamente mai scelto da Ann.

#### 3. Terzo Equilibrio di Nash (Strategie Pure: $TT, CD$)
* **Profilo:** Ann gioca sempre $T$ (entrambi i tipi insultano Zoe) e Brian gioca $CD$ (accetta se $S$, declina se $T$).
* **Sistema di Credenze:** In questo caso di agglomerazione (pooling) sul segnale $T$, la credenza a seguito di $T$ è data dal prior:
  $$
  \mu_T = 0.8
  $$

  La credenza dopo il segnale silenzioso $S$ (che non viene osservato) deve sostenere la scelta di Brian di giocare $C$: con i payoff discussi, $\mu_S \leq 0.4$.

#### 4. Quarto Equilibrio di Nash (Strategia Mista)
Esiste un equilibrio in cui Ann gioca $TT$ e Brian mescola tra $CD$ e $DD$, nell'esempio con probabilità $1/2$ ciascuna. Poniamo $q = \Pr(CD)$: Brian accetta dopo $S$ con probabilità $q$ e declina sempre dopo $T$. 
* Per sostenere questo comportamento, la credenza fuori equilibrio sul silenzio deve essere esattamente:
  $$
  \mu_S = 0.4
  $$

* Occorre anche che Ann non abbia incentivo a deviare. La famiglia discussa richiede $q \geq 1/2$; una miscela non degenere ha quindi $1/2 \leq q < 1$. Per $q=1$ si ritrova il profilo puro $TT,CD$. Sul sentiero, $\mu_T=0.8$.

#### 5. Quinto Equilibrio di Nash (Entrambi i Giocatori in Strategie Miste)
Questo è l'equilibrio più ricco e descrittivo, in cui **entrambi i giocatori adottano strategie miste**:
* **Ann** mescola tra la strategia costante $SS$ e la strategia $TS$ (il tipo tranquillo sceglie sempre $S$, mentre il tipo geloso a volte sceglie $T$ per farsi capire dal "semplice" Brian).
* **Brian** mescola tra $CD$ e $DD$: quando Ann insulta Zoe, Brian riceve chiaramente il messaggio e non esce; quando Ann sta zitta, Brian a volte tenta la sorte con Zoe.

**Calcolo delle credenze tramite la regola di Bayes (Bayes' rule):**
1. Osservando il segnale $T$, la deduzione è immediata poiché solo il tipo geloso sceglie $T$:
   $$
   \mu_T = 1
   $$

2. Osservando il segnale $S$, Brian si trova in una situazione analoga alla *Battaglia dei Sessi (Battle of the Sexes)*. Imponendo la condizione di indifferenza per Brian tra il giocare $C$ e $D$, si ricava:
   $$
   \mu_S = 0.4
   $$

   Ponendo $r=\Pr(S\mid J)$, dove $J$ indica il tipo geloso, il tipo tranquillo sceglie sempre $S$. Pertanto:

   $$
   \mu_S=\frac{0.8r}{0.8r+0.2}=0.4
   \quad\Longrightarrow\quad r=\frac{1}{6}.
   $$

   Ann mescola quindi $SS$ con probabilità $1/6$ e $TS$ con probabilità $5/6$. La trascrizione riporta per Brian $CD$ con probabilità $2/9$ e $DD$ con probabilità $7/9$, ottenute imponendo anche l'indifferenza di Ann. Non basta verificare l'indifferenza di un solo giocatore. Il segnale $T$ rivela il tipo geloso, mentre $S$ non rivela perfettamente il tipo: il comportamento è semi-separante, non completamente misto su tutte le quattro strategie.

---

> [!NOTE]
> ### Note per l'Esame e Avvisi del Docente
> - **Pre-esame del 21 dicembre:** è un'opzione aggiuntiva e non sostituisce la sessione ordinaria di febbraio.
> - **Progetto obbligatorio e voto:** chi sostiene il pre-esame deve comunque consegnare il progetto; il voto viene registrato dopo la consegna prevista entro fine gennaio. Anche chi sceglie febbraio deve consegnare il progetto; in quel caso il voto d'esame tiene già conto del progetto.
> - **Iscrizione al progetto:** chi non si è iscritto deve scrivere a Emanuele, comunicando titolo o idea e componenti del gruppo. Il docente ammette un piccolo margine sulla scadenza, ma chiede progetti sufficientemente differenziati e non copie identiche.
> - **Prossime lezioni:** la lezione online del lunedì successivo è asincrona, tramite video registrato, senza collegamento Zoom in diretta. La lezione di esercizi di lunedì 14 può essere seguita in presenza, nell'aula dell'altro canale alle 16:30; saranno disponibili anche materiali registrati per gli esercizi.
> - **Materiale per il ripasso:** slide e video sono resi disponibili per recuperare gli argomenti; alcuni video precedenti possono contenere parti non più svolte. Il docente rinvia ai materiali anche l'esempio classico della laurea magistrale come segnale.
> - **Seminario:** il docente annuncia un seminario del professor Marrioro per venerdì 2 dicembre alle 8:30. È la data pronunciata nella registrazione, non una verifica del calendario corrente.
> - **PBE all'esame:** indicare un equilibrio di Nash non basta: bisogna specificare e verificare anche il sistema di credenze e la razionalità sequenziale.
> - **Equilibrio misto avanzato:** il docente dice esplicitamente di non aspettarsi che il caso complesso venga risolto interamente a mano durante l'esame. Occorre però capire il passaggio alla matrice, l'uso di Bayes e l'indifferenza di entrambi i giocatori.
