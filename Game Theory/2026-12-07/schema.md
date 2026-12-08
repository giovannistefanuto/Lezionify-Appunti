# Applicazioni dei Giochi Bayesiani: Giochi di Segnalazione e Scelte Strategiche

## Overview Didattica

Questa lezione esplora le applicazioni pratiche dei **Giochi Bayesiani (Bayesian Games)** a scenari economici e strategici classici, offrendo al contempo spunti modellistici adattabili a contesti ingegneristici, come le reti di telecomunicazione o i sistemi distribuiti. 

La prima parte della trattazione si concentra sull'analisi di un classico **Gioco di Segnalazione (Signaling Game)** applicato al mondo dell'istruzione superiore e del mercato del lavoro: *conviene conseguire una laurea magistrale dopo la triennale, oppure è solo "un pezzo di carta" inutile rispetto all'ingresso immediato nel mondo del lavoro?*

Attraverso questa formulazione game-teorica, vengono introdotti i concetti fondamentali che guidano l'analisi:
* **Asimmetria e Informazione Privata (Private Information):** il candidato (Giocatore 1) conosce perfettamente il proprio livello di competenza — alto ($H$, *highly skilled*) o basso ($L$, *lowly skilled*) — mentre il datore di lavoro (Giocatore 2) dispone solo di una distribuzione di probabilità a priori (*prior*) $p$ sul tipo del candidato (superando così i bias cognitivi della valutazione personale).
* **Struttura dei costi e dei payoff:** ottenere il titolo comporta uno sforzo differenziato in base al tipo ($C_H = 2$ per il profilo alto, $C_L = 5$ per quello basso, contro costo nullo in assenza di titolo), mentre il datore di lavoro assegna posizioni manageriali (salario $10$) o operative (*blue collar*, salario $6$) ottenendo un profitto netto che dipende esclusivamente dalle reali capacità del lavoratore e dal ruolo assegnato.
* **Concetto Chiave — La laurea come segnale:** nonostante l'ipotesi forte che il titolo di studio non aggiunga alcuna produttività intrinseca al lavoratore, la differenza nei costi di conseguimento ($C_H < C_L$) permette di modellare il titolo accademico come un **segnale (signal)**. L'obiettivo dell'analisi è verificare se tale meccanismo possa generare una **strategia separante (separating strategy)**, consentendo al datore di lavoro di distinguere i candidati più capaci e allocare in modo efficiente le posizioni manageriali.

---

### 1. Introduzione: la laurea magistrale come Gioco di Segnalazione

In questa sezione analizziamo un'applicazione classica della teoria dei giochi bayesiani: il **Gioco di Segnalazione (Signaling Game)** applicato all'istruzione superiore. Sebbene l'esempio riguardi uno scenario economico e sociale molto concreto, la stessa logica può essere trasposta a qualsiasi interazione nei sistemi distribuiti o nelle reti di telecomunicazioni in cui un nodo debba comunicare indirettamente le proprie caratteristiche.

Il dilemma di partenza è noto a qualsiasi studente appena uscito da una laurea triennale: **conviene iscriversi alla laurea magistrale oppure è meglio entrare subito nel mercato del lavoro?**
Spesso si sente dire che la laurea sia "solo un pezzo di carta", inutile ai fini pratici, e che convenga iniziare subito a lavorare per accumulare esperienza. Per verificare se questa tesi regga dal punto di vista razionale, modelliamo la situazione assumendo proprio l'ipotesi più sfavorevole per l'università: **supponiamo che studiare per la laurea magistrale non aumenti affatto le competenze dello studente**, ma serva unicamente come potenziale segnale inviato al mercato del lavoro.

---

### 2. Modellazione del gioco: giocatori, tipi, costi e utilità

Il gioco vede interagire due soggetti in un contesto di informazione asimmetrica.

#### Giocatore 1: lo studente e l'informazione privata

Il **Giocatore 1** è uno studente appena laureato alla triennale. In un contesto bayesiano, la Natura (Nature) assegna al Giocatore 1 un **tipo (Type)** privato, noto allo studente ma nascosto al resto del mondo:

* **Tipo $H$ (Highly skilled / brillante):** studente dotato e capace, con probabilità a priori (*prior*) pari a $p$.
* **Tipo $L$ (Lowly skilled / meno brillante):** studente con minori capacità accademiche, con probabilità a priori pari a $1 - p$.

Lo studente può scegliere tra due azioni:
* **$U$ (Undergraduate):** fermarsi alla laurea triennale, con costo nullo ($C = 0$).
* **$D$ (Degree):** conseguire la laurea magistrale.

Il costo della laurea magistrale non è inteso solo in senso economico, ma soprattutto in termini di sforzo e tempo necessari per comprendere le materie e superare gli esami. Di conseguenza, questo costo dipende dal tipo dello studente:
* Per uno studente brillante ($H$), laurearsi è più semplice: $C_H = 2$.
* Per uno studente meno brillante ($L$), laurearsi è comunque possibile, ma richiede uno sforzo molto maggiore: $C_L = 5$.

#### Giocatore 2: il datore di lavoro e i payoff

Il **Giocatore 2** è un datore di lavoro (Employer) che deve assumere il candidato e assegnargli una mansione, scegliendo tra due opzioni:
* **$M$ (Manager position):** posizione manageriale, con salario $w_M = 10$.
* **$B$ (Blue collar job):** posizione operativa di base, con salario $w_B = 6$.

L'utilità complessiva del Giocatore 1 è data dalla differenza tra il salario percepito e il costo sostenuto per studiare:
$$u_1 = w - C$$
Chiaramente, lo scenario ideale per qualsiasi studente sarebbe ottenere una posizione da manager senza dover studiare ($u_1 = 10 - 0 = 10$), mentre lo scenario peggiore si verifica per lo studente di tipo $L$ che sostiene lo sforzo della magistrale ($C_L = 5$) finendo comunque in una posizione operativa ($u_1 = 6 - 5 = 1$).

Per quanto riguarda il **Giocatore 2**, calcoliamo direttamente il suo profitto netto. Come anticipato, assumiamo che il titolo di studio *non influisca sulla produttività*: l'utilità del datore di lavoro dipende esclusivamente dalle capacità intrinseche del lavoratore e dalla mansione assegnata:

| Tipo del lavoratore | Posizione Manager ($M$) | Posizione Operativa ($B$) |
| :--- | :---: | :---: |
| **Brillante ($H$)** | $10$ | $5$ |
| **Meno brillante ($L$)** | $0$ | $3$ |

Questa matrice rispecchia una dinamica reale: un lavoratore capace rende sempre di più, ma l'assegnazione del ruolo da manager è molto più rischiosa per l'azienda. Affidare un ruolo operativo a una persona poco capace produce comunque un piccolo guadagno ($3$), mentre metterla a dirigere l'azienda azzera i profitti ($0$).

#### Struttura ad albero e insiemi informativi

Il gioco ha una struttura dinamica sequenziale. La Natura sceglie il tipo del Giocatore 1 ($H$ o $L$). Il Giocatore 1 conosce il proprio tipo e invia un **segnale (Signal)** scegliendo $U$ o $D$. Il Giocatore 2 non può osservare il tipo dello studente, ma osserva il segnale scelto ($U$ oppure $D$): si trova quindi di fronte a due **insiemi informativi non singoletti (non-singleton information sets)**, uno corrispondente all'osservazione di $U$ e uno all'osservazione di $D$.

```mermaid
flowchart TD
    accTitle: Albero del Gioco di Segnalazione per la laurea magistrale
    accDescr: Rappresentazione in forma estesa del gioco tra studente e datore di lavoro con i relativi insiemi informativi e payoff finali.

    N(["Natura"]):::nature -->|"$p$ (Tipo $H$)"| P1H(["Giocatore 1 ($H$)"]):::p1
    N -->|"$1-p$ (Tipo $L$)"| P1L(["Giocatore 1 ($L$)"]):::p1

    P1H -->|"$U$ (costo $0$)"| P2HU(["$H, U$"]):::infoU
    P1H -->|"$D$ (costo $2$)"| P2HD(["$H, D$"]):::infoD
    P1L -->|"$U$ (costo $0$)"| P2LU(["$L, U$"]):::infoU
    P1L -->|"$D$ (costo $5$)"| P2LD(["$L, D$"]):::infoD

    subgraph InfoU ["Insieme informativo dopo U (credenze: $\mu_U$, $1-\mu_U$)"]
        P2HU
        P2LU
    end

    subgraph InfoD ["Insieme informativo dopo D (credenze: $\mu_D$, $1-\mu_D$)"]
        P2HD
        P2LD
    end

    P2HU -->|"$M$"| T1["$(10, 10)$"]:::leaf
    P2HU -->|"$B$"| T2["$(6, 5)$"]:::leaf
    P2LU -->|"$M$"| T3["$(10, 0)$"]:::leaf
    P2LU -->|"$B$"| T4["$(6, 3)$"]:::leaf

    P2HD -->|"$M$"| T5["$(8, 10)$"]:::leaf
    P2HD -->|"$B$"| T6["$(4, 5)$"]:::leaf
    P2LD -->|"$M$"| T7["$(5, 0)$"]:::leaf
    P2LD -->|"$B$"| T8["$(1, 3)$"]:::leaf

    classDef nature fill:#e2e8f0,stroke:#475569,stroke-width:2px;
    classDef p1 fill:#fef3c7,stroke:#d97706,stroke-width:2px;
    classDef infoU fill:#dbeafe,stroke:#2563eb,stroke-width:2px;
    classDef infoD fill:#f3f4f6,stroke:#4b5563,stroke-width:2px;
    classDef leaf fill:#ffffff,stroke:#94a3b8,stroke-width:1px;
```

---

### 3. Credenze (Beliefs) e Regola di Bayes

Poiché non cerchiamo semplici Equilibri di Nash, ma **Equilibri Bayesiani Perfetti (Perfect Bayesian Equilibria - PBE)**, è obbligatorio specificare le **credenze (Beliefs)** del Giocatore 2 in ciascuno dei suoi due insiemi informativi:
* $\mu_U$: probabilità che il Giocatore 2 attribuisce al fatto che lo studente sia di tipo $H$, avendo osservato il segnale $U$ (di conseguenza, attribuisce probabilità $1 - \mu_U$ al tipo $L$).
* $\mu_D$: probabilità che il Giocatore 2 attribuisce al tipo $H$, avendo osservato il segnale $D$ (con probabilità $1 - \mu_D$ per il tipo $L$).

#### Formulazione generale delle credenze

In generale, il Giocatore 2 può ipotizzare che il Giocatore 1 adotti una strategia mista, scegliendo l'azione $U$ con probabilità $\sigma_H$ quando è di tipo $H$ e con probabilità $\sigma_L$ quando è di tipo $L$ (e quindi scegliendo $D$ con probabilità $1 - \sigma_H$ e $1 - \sigma_L$). Applicando la **Regola di Bayes (Bayes's rule)**, le credenze si calcolano come il rapporto tra la probabilità di trovarsi nello specifico nodo $H$ e la probabilità totale di entrare in quell'insieme informativo:

$$\mu_U = \frac{p \sigma_H}{p \sigma_H + (1 - p)\sigma_L}$$

$$\mu_D = \frac{p (1 - \sigma_H)}{p (1 - \sigma_H) + (1 - p)(1 - \sigma_L)}$$

#### Il problema dei percorsi fuori equilibrio

> **Concetto Chiave — Credenze sui percorsi fuori equilibrio (Off-Equilibrium Path):**
> Le formule di Bayes includono come casi particolari anche le strategie pure ($\sigma_H, \sigma_L \in \{0, 1\}$), ma bisogna prestare molta attenzione al denominatore. Se, ad esempio, nessuno studente consegue mai la laurea ($\sigma_H = \sigma_L = 1$), l'insieme informativo corrispondente a $U$ viene sempre raggiunto e la credenza coincide con il *prior*: $\mu_U = p$.
> Al contrario, l'insieme informativo corrispondente a $D$ non viene mai raggiunto e la formula di $\mu_D$ produce la forma indeterminata $\frac{0}{0}$. Quando la regola di Bayes non è applicabile lungo un percorso fuori equilibrio, la credenza associata ($\mu_D$) diventa **arbitraria**: dovremo poi verificare per quale intervallo di valori di questa credenza arbitraria la strategia resta sequenzialmente razionale.

---

### 4. Rappresentazione in Forma Normale e strategie

Per individuare gli equilibri, possiamo costruire la rappresentazione in **forma normale (Normal Form)** del gioco. Bisogna però fare attenzione a contare correttamente le strategie dei due giocatori, che in entrambi i casi sono $4$, ma per motivi diversi:

1. **Strategie del Giocatore 1 (natura bayesiana):** il Giocatore 1 conosce il proprio tipo e deve decidere cosa fare in entrambe le eventualità (se è $H$ e se è $L$). Le sue $4$ strategie possibili sono coppie ordinate $(\text{azione se } H, \text{azione se } L)$:
   * **$UU$** e **$DD$**: **strategie di aggregazione (Pooling strategies)**, in cui lo studente compie la stessa scelta indipendentemente dal tipo (nessuno si laurea oppure tutti si laureano).
   * **$UD$** e **$DU$**: **strategie di separazione (Separating strategies)**, in cui tipi diversi inviano segnali diversi. In particolare, $DU$ rappresenta lo scenario intuitivo in cui solo gli studenti brillanti conseguono la magistrale, mentre $UD$ lo scenario opposto (solo i meno brillanti si laureano).

2. **Strategie del Giocatore 2 (natura dinamica):** il Giocatore 2 non possiede alcun tipo privato, ma agisce dopo aver osservato la mossa di P1. La sua strategia è una coppia ordinata $(\text{azione dopo } U, \text{azione dopo } D)$, che dà luogo a $4$ strategie: **$MM, MB, BM, BB$**.

Assegnando un valore numerico al *prior*, ad esempio $p = \frac{1}{4}$ (ipotizzando che gli individui molto brillanti siano meno frequenti nella popolazione rispetto a quelli meno dotati), e calcolando i payoff attesi per la matrice $4 \times 4$, emergono due aspetti preliminari importanti:
* La strategia **$UD$** è **strettamente dominata (strictly dominated)**: non è mai razionale uno scenario in cui solo gli studenti meno brillanti affrontano il costo della laurea mentre i più brillanti vi rinunciano.
* Il gioco possiede due Equilibri di Nash in strategie pure (oltre a un equilibrio in strategie miste più complesso, qui tralasciato).

---

### 5. Analisi degli Equilibri Bayesiani Perfetti (PBE)

Analizziamo nel dettaglio i due equilibri in strategie pure e verifichiamo le credenze che li sostengono come Equilibri Bayesiani Perfetti, esaminando il loro significato nel contesto dell'istruzione superiore.

#### Equilibrio Separante: $(DU, BM)$

In questo equilibrio, gli studenti di tipo $H$ conseguono la laurea magistrale ($D$), mentre quelli di tipo $L$ si fermano alla triennale ($U$). Il datore di lavoro assegna una posizione operativa ($B$) a chi non ha la magistrale e una posizione da manager ($M$) a chi la possiede.

* **Sistema di credenze:** poiché la strategia $DU$ è separante, il segnale rivela in modo certo il tipo del candidato. Applicando la regola di Bayes si ottiene:
  $$\mu_D = 1 \qquad \text{e} \qquad \mu_U = 0$$
* **Significato:** anche se la laurea magistrale è "solo un pezzo di carta" che non aumenta le competenze, funziona perfettamente come **filtro informativo**. Il costo ridotto per gli studenti brillanti ($C_H = 2$) rende conveniente laurearsi per accedere al salario da manager ($10 - 2 = 8 > 6$), mentre per gli studenti meno dotati il costo è proibitivo rispetto al beneficio marginale ($10 - 5 = 5 < 6$). Gli studenti si autoselezionano e il datore di lavoro riesce a distinguere i profili senza errori.

#### Equilibrio di Aggregazione (Pooling): $(UU, BB)$

Esiste tuttavia anche un secondo equilibrio, molto meno desiderabile per la società. In questo caso nessuno studente consegue la laurea magistrale ($UU$) e il datore di lavoro assegna a tutti una posizione operativa ($BB$), sia osservando $U$ sia nell'eventualità (fuori equilibrio) in cui osservasse $D$.

* **Sistema di credenze:**
  * Lungo il percorso di equilibrio ($U$), poiché tutti i tipi giocano $U$, osservare questo segnale non fornisce alcuna nuova informazione. La credenza rimane uguale al *prior*:
    $$\mu_U = p = \frac{1}{4}$$
    *(Nota: verifica didattica — con $\mu_U = 1/4$, dopo $U$ il datore di lavoro ottiene $3{,}5$ scegliendo $B$ contro $2{,}5$ scegliendo $M$, quindi $B$ è effettivamente ottimale).*
  * Lungo il percorso fuori equilibrio ($D$), la regola di Bayes restituisce $\frac{0}{0}$: $\mu_D$ è quindi **arbitrario**.

> **Concetto Chiave — Condizione di razionalità sequenziale per l'equilibrio di Pooling:**
> Affinché l'equilibrio $(UU, BB)$ sia un PBE valido, la scelta del Giocatore 2 di assegnare una posizione operativa ($B$) anche nel caso ipotetico in cui qualcuno si laureasse ($D$) deve essere razionale rispetto alla sua credenza $\mu_D$.
> In particolare, $\mu_D$ **non può essere pari a $1$**: se il datore di lavoro fosse certo che il raro laureato sia brillante ($\mu_D = 1$), gli converrebbe offrirgli il ruolo di manager ($M$).
> Affinché $B$ sia preferibile a $M$ dopo aver osservato $D$, l'utilità attesa di $B$ deve superare quella di $M$:
> $$\mu_D \cdot 5 + (1 - \mu_D) \cdot 3 > \mu_D \cdot 10 + (1 - \mu_D) \cdot 0$$
> Svolgendo i calcoli:
> $$3 + 2\mu_D > 10\mu_D \implies 8\mu_D < 3 \implies \mu_D < \frac{3}{8}$$
> Pertanto, l'equilibrio in cui nessuno si laurea è sostenibile se e solo se il datore di lavoro ritiene che, qualora qualcuno presentasse una laurea magistrale, costui sia effettivamente brillante in **meno dei $\frac{3}{8}$ dei casi**.

#### Considerazioni politiche, didattiche e ingegneristiche

L'esistenza di questi due equilibri multipli offre spunti di grande rilevanza pratica:

1. **Il ruolo selettivo dell'università:** se un sistema universitario abbassa eccessivamente l'asticella e permette a troppi studenti non qualificati di laurearsi, la credenza $\mu_D$ scende sotto la soglia critica (qui $\frac{3}{8}$). Quando la laurea smette di essere un segnale affidabile di capacità, l'intera società può scivolare verso l'equilibrio di pooling $(UU, BB)$: nessuno investe più nello studio superiore e tutti finiscono per svolgere mansioni a bassa qualifica. È per evitare questo collasso che i docenti devono mantenere rigorosi gli standard di valutazione.
2. **Indirizzo politico e scelta progettuale:** quando un sistema presenta più equilibri di Nash, verso quale dei due si polarizzerà il sistema dipende dalle scelte di indirizzo. In ambito socio-economico è una scelta di politica industriale e formativa (puntare su settori ad alta tecnologia e università selettive contro economie basate su lavori di base); in ambito ingegneristico, ad esempio nella progettazione di protocolli di rete, rappresenta una vera e propria **scelta progettuale (engineering choice)** su come strutturare i costi di segnalazione per guidare il sistema verso l'equilibrio desiderato.

---

### Introduzione al Reputation Building: cooperazione nei giochi finiti

In questa sezione analizziamo un secondo esempio di Gioco Bayesiano (Bayesian Game) chiamato **Costruzione della Reputazione (Reputation Building)**, che rappresenta una versione bayesiana del Dilemma del Prigioniero (Prisoner's Dilemma) ripetuto un numero finito di volte. L'obiettivo è capire se e come possa emergere collaborazione tra giocatori egoisti e razionali senza dover ricorrere all'ipotesi poco realistica di un gioco infinito.

#### Il limite della razionalità completa nei giochi finiti
Nel Dilemma del Prigioniero classico, entrambi i giocatori preferiscono tradire anziché collaborare, pur sapendo che cooperare converrebbe a entrambi. Questa dinamica negativa non cambia se ripetiamo il gioco un numero finito di volte $T$ in condizioni di informazione completa:
* All'ultimo round (supponiamo che il mondo finisca tra tre giorni), non c'è alcun motivo per cooperare perché non ci saranno interazioni future.
* Poiché i giocatori sono pienamente razionali e lungimiranti, applicano l'**induzione a ritroso (backward induction)**: anticipando che nessuno coopererà all'ultimo round, non coopereranno nemmeno al penultimo, e così via fino al primo round.
* Di conseguenza, l'unico Equilibrio Perfetto nei Sottogiochi (Subgame Perfect Equilibrium, SPE) prevede la totale assenza di cooperazione.

Per ottenere cooperazione nel caso standard servivano o equilibri multipli (per applicare strategie "bastone e carota", *carrot-and-stick*) oppure un orizzonte **infinitamente ripetuto**, in cui il fattore di sconto $\delta$ riflette la probabilità di continuare a giocare domani e la minaccia di una punizione eterna (*Grim Trigger*) rende conveniente cooperare per sempre.

> **Concetto Chiave:** Assumere un gioco infinito è spesso utopistico. Tuttavia, è possibile ottenere la cooperazione anche in un gioco **finitamente ripetuto** introducendo una dose di **informazione incompleta (incomplete information)**. I giocatori non collaborano perché si vogliano bene, ma per puro interesse egoistico: hanno paura che l'avversario possa essere "vendicativo" e punirli nei round successivi.

---

### Formulazione del Dilemma del Prigioniero Bayesiano

Consideriamo un Dilemma del Prigioniero ripetuto in cui le azioni possibili per ciascun giocatore sono **Cooperare ($C$)** e **Tradire / Defezionare ($D$)**.

*Nota: Passaggio integrato con chiarezza didattica.* Per ricostruire esattamente tutti i calcoli sui payoff attesi svolti a lezione, esplicitiamo la matrice dei payoff del gioco singolo coerente con i valori numerici usati dal docente:

$$
\begin{array}{c|cc}
A \backslash B & C & D \\
\hline
C & (1, 1) & (-1, 2) \\
D & (2, -1) & (0, 0)
\end{array}
$$

Verifichiamo che si tratti di un Dilemma del Prigioniero a tutti gli effetti: per entrambi i giocatori la tentazione di tradire ($2$) supera il premio della cooperazione ($1$), che a sua volta supera la punizione del tradimento reciproco ($0$) e il payoff di chi viene tradito ($-1$). L'unico Equilibrio di Nash (Nash Equilibrium) del gioco singolo a informazione completa è quindi $(D, D)$, con payoff $(0, 0)$.

#### I tipi dei giocatori
Introduciamo l'asimmetria informativa modificando la natura del giocatore $A$:
* **Giocatore $B$:** ha un solo tipo ed è sempre un giocatore **Strategico (Strategic)** standard (razionale ed egoista, massimizza i payoff della matrice sopra).
* **Giocatore $A$:** può appartenere a due tipi diversi estratti dalla Natura prima dell'inizio del gioco:
  1. **Tipo Grim Trigger** (con probabilità a priori $p$): non agisce in modo strategicamente egoistico rispetto alla matrice standard (formalmente è come se avesse utilità modificate). Inizia sempre cooperando ($C$) al primo round e continua a giocare $C$ finché entrambi cooperano; se però l'avversario lo tradisce giocando $D$ anche una sola volta, il Grim Trigger si vendica giocando $D$ per tutto il resto del gioco.
  2. **Tipo Strategico** (con probabilità $1 - p$): è un giocatore razionale classico che massimizza i propri payoff.

Poiché $A$ ha due possibili "menti", è come se stessimo analizzando un gioco con tre agenti: $A$ Grim Trigger, $A$ Strategico e $B$ Strategico.

#### Il caso banale: gioco singolo ($T = 1$)
Se il gioco viene giocato una sola volta, il Grim Trigger gioca automaticamente $C$ (per sua programmazione iniziale). Tuttavia, per $A$ Strategico e per $B$ la strategia dominante nel gioco singolo resta $D$: nessuno dei due giocatori strategici ha interesse a cooperare perché non esistono round futuri in cui subire una punizione.

---

### Analisi del gioco ripetuto su due stadi ($T = 2$)

Quando il gioco viene ripetuto due volte, emerge un risultato sorprendente. Esiste un unico **Equilibrio Bayesiano Perfetto (Perfect Bayesian Equilibrium, PBE)** con le seguenti caratteristiche:
* Al **Round 2** (ultimo stadio), sia $A$ Strategico che $B$ scelgono sempre $D$. Infatti, l'ultimo round rappresenta la "fine del mondo": non essendoci round successivi, la strategia dominante per qualsiasi giocatore razionale è tradire. Il tipo Grim Trigger, invece, segue la sua regola automatica: gioca $C$ se al Round 1 c'è stata cooperazione reciproca $(C, C)$, oppure $D$ se qualcuno ha tradito.
* Al **Round 1**, $A$ Strategico sceglie $D$, mentre il giocatore $B$ (pur essendo puramente strategico!) sceglie di **cooperare ($C$)** se e solo se $p > \frac{1}{2}$.

#### Dimostrazione della soglia $p > \frac{1}{2}$
Al Round 1, $B$ non conosce il tipo di $A$, quindi la sua **credenza a priori (prior belief)** che $A$ sia Grim Trigger è pari a $p$. Sapendo che al Round 2 giocherà sicuramente $D$, confrontiamo le due opzioni di $B$ al Round 1:

1. **$B$ gioca $C$ al Round 1 (strategia complessiva $(C, D)$):**
   * Se $A$ è Grim Trigger (probabilità $p$): al Round 1 si gioca $(C, C)$ e $B$ ottiene $1$. Avendo cooperato, al Round 2 il Grim Trigger gioca ancora $C$, permettendo a $B$ di tradirlo all'ultimo istante giocando $D$ e incassando $2$. Il payoff totale per $B$ è $1 + 2 = 3$.
   * Se $A$ è Strategico (probabilità $1 - p$): al Round 1 $A$ Strategico gioca $D$, quindi $B$ subisce il tradimento e ottiene $-1$. Al Round 2 giocano entrambi $D$ e $B$ ottiene $0$. Il payoff totale per $B$ è $-1 + 0 = -1$.
   * Il payoff atteso per $B$ è quindi:
   $$E[u_B(C, D)] = 3p + (-1)(1 - p) = 4p - 1$$

2. **$B$ gioca $D$ al Round 1 (strategia complessiva $(D, D)$):**
   * Se $A$ è Grim Trigger (probabilità $p$): al Round 1 $B$ tradisce subito il Grim Trigger (che gioca $C$), ottenendo $2$. Ma dal Round 2 il Grim Trigger punisce $B$ giocando $D$, portando a $(D, D)$ e quindi a $0$. Totale: $2 + 0 = 2$.
   * Se $A$ è Strategico (probabilità $1 - p$): si gioca $(D, D)$ in entrambi i round, ottenendo $0 + 0 = 0$.
   * Il payoff atteso per $B$ è quindi:
   $$E[u_B(D, D)] = 2p + 0(1 - p) = 2p$$

Confrontando le due alternative, a $B$ conviene iniziare cooperando quando:
$$4p - 1 > 2p \implies 2p > 1 \implies p > \frac{1}{2}$$

> **Concetto Chiave:** Quando $p > \frac{1}{2}$, il giocatore strategico $B$ coopera al primo round non per amicizia verso $A$, ma per sfruttare l'eventuale fiducia di un Grim Trigger, evitando la sua punizione al secondo round e tradendolo esattamente nell'unico istante in cui non può più vendicarsi (l'ultimo round).

---

### Analisi del gioco ripetuto su tre stadi ($T = 3$): costruzione della reputazione

Supponiamo sempre che valga $p > \frac{1}{2}$, ma ripetiamo il gioco per **tre round**. In questo caso, nell'unico PBE esistente, **tutti i giocatori** — incluso $A$ Strategico! — iniziano il gioco cooperando al Round 1.

Vediamo il perché analizzando i due giocatori al primo stadio:
* **Scelta di $B$ al Round 1:** Se $B$ giocasse $D$, innescherebbe la vendetta sia del Grim Trigger sia di $A$ Strategico, condannando il gioco a $(D, D)$ nei round 2 e 3 (payoff atteso $2p$). Cooperando, invece, ottiene $1$ subito e accede al sottogioco a due round (payoff atteso $1 + (4p - 1) = 4p > 2p$). Quindi $B$ gioca sicuramente $C$.
* **Scelta di $A$ Strategico al Round 1:** Qui avviene il cuore del *Reputation Building*. Indichiamo con $\mu_G$ la credenza (belief) di $B$ sul fatto che $A$ sia di tipo Grim Trigger. All'inizio, $\mu_G = p > \frac{1}{2}$. $A$ Strategico ha due strade:
  1. **Strategia separante (Separating Strategy) — $A$ gioca $D$:** Poiché un Grim Trigger non giocherebbe mai $D$ al primo round, questa mossa rivela immediatamente a $B$ che $A$ è Strategico ($\mu_G$ crolla a $0$). $A$ guadagna $2$ al primo round, ma nei round 2 e 3 $B$ lo punirà giocando sempre $D$. È una deviazione miope che frutta un payoff totale di $2 + 0 + 0 = 2$.
  2. **Strategia aggregante (Pooling Strategy) — $A$ gioca $C$:** $A$ Strategico si comporta esattamente come il Grim Trigger. Osservando $C$, $B$ non acquisisce nuove informazioni sul tipo di $A$ e mantiene il *prior* $\mu_G = p > \frac{1}{2}$. I due round rimanenti diventano quindi identici al gioco $T = 2$ analizzato prima: al Round 2, $B$ gioca $C$ sperando di sfruttare un Grim Trigger, mentre $A$ Strategico lo tradisce giocando $D$ (incassando $2$); al Round 3 entrambi giocano $D$ ($0$). Il payoff totale per $A$ Strategico è $1 + 2 + 0 = 3$.

```mermaid
flowchart TD
    accTitle: Scelta di reputazione di A Strategico al Round 1 per T = 3
    accDescr: Diagramma di flusso che confronta la strategia pooling e la strategia separating per il giocatore A Strategico al primo round
    R1["Round 1: $B$ gioca $C$ (poiché $p > 1/2$)"] --> Choice{"Scelta di $A$ Strategico"}
    Choice -->|"Gioca $C$ (Pooling)"| BelKeep["Belief di $B$ invariato: $\mu_G = p > 1/2$"]
    Choice -->|"Gioca $D$ (Separating)"| BelZero["$B$ scopre il tipo di $A$: $\mu_G = 0$"]
    BelKeep --> Sub2["Round 2-3 come gioco $T=2$: $B$ gioca $(C, D)$, $A$ gioca $(D, D)$"]
    BelZero --> Punish["Round 2-3: punizione reciproca $(D, D)$"]
    Sub2 --> PayPool["Payoff totale $A$: $1 + 2 + 0 = 3$"]
    Punish --> PaySep["Payoff totale $A$: $2 + 0 + 0 = 2$"]

    style PayPool fill:#e6f4ea,stroke:#1e8e3e,stroke-width:2px
    style PaySep fill:#fce8e6,stroke:#d93025,stroke-width:2px
```

Poiché $3 > 2$, ad $A$ Strategico conviene nascondere la propria natura egoistica e fingere di essere un collaboratore affidabile al Round 1.

> **Concetto Chiave:** A differenza del risultato di Friedman sui giochi infiniti (dove si coopera per sempre), qui i giocatori strategici iniziano collaborando pur sapendo benissimo che prima o poi si "pugnaleranno alle spalle" verso la fine del gioco. Inoltre, il PBE è **unico**: collaborare all'inizio per costruirsi una reputazione è l'unica mossa intelligente.

---

### Generalizzazione a $T$ stadi: il risultato di Kreps e il senso ingegneristico

Cosa succede se estendiamo questo gioco a un numero finito molto grande di stadi $T$?

Un noto risultato teorico dimostrato da **Kreps** stabilisce che il numero di round finali $M$ in cui i giocatori strategici smettono di fingere e defezionano è una **costante che dipende unicamente da $p$**, e **non** dalla lunghezza totale $T$ del gioco.

* Supponiamo ad esempio che, per un dato $p$, il numero di round finali di tradimento sia $M = 3$.
* Se il gioco dura $T = 10$ round: i giocatori cooperano nei primi $7$ round e tradiscono negli ultimi $3$.
* Se aumentiamo l'orizzonte a $T = 200$ round: i giocatori mantengono la cooperazione per ben $197$ round, tradendosi comunque solo negli ultimi $3$.

Finché mancano molti round alla fine, conviene continuare a fingersi un buon collaboratore perché il costo di subire la punizione di un eventuale Grim Trigger è troppo alto. Solo negli ultimi $M$ round la fine del gioco è abbastanza vicina da rendere conveniente il tradimento.

> **Concetto Chiave:** Questo risultato riconcilia la teoria con la realtà ingegneristica. Se $p$ è sufficientemente alta e $T$ è molto grande, la cooperazione dura quasi per l'intero orizzonte temporale (metaforicamente, cooperare per "5 miliardi di anni" equivale a una cooperazione infinita dal punto di vista ingegneristico). Non serve quindi ipotizzare un gioco realmente infinito come nel teorema di Friedman: basta un orizzonte finito ma lungo e una piccola incertezza sulla possibile vendicatività dell'avversario per sostenere la cooperazione.

---

### Il gioco del Negoziatore Duro (*Tough Negotiator*)

In quest'ultimo esempio di teoria dei giochi bayesiani analizziamo il modello del **Negoziatore Duro (*Tough Negotiator*)**, un gioco in cui il tipo di un giocatore serve a rappresentare la costruzione di una **reputazione (*reputation*)** attraverso più interazioni successive.

La struttura di base è una versione semplificata del **Gioco dell'Ultimatum (*Ultimatum Game*)** già visto nei giochi dinamici:
* Il Giocatore 1 (*Proposer*) deve proporre come dividere una torta di valore totale pari a $3$. Per semplicità consideriamo solo due offerte possibili:
  * **Offerta Alta per sé ($H$, *High share*)**: $2$ per G1 e $1$ per G2.
  * **Offerta Moderata ($M$, *Moderate share*)**: $1$ per G1 e $2$ per G2 (offerta generosa).
* Il Giocatore 2 (*Responder*) osserva l'offerta e può **Accettare ($A$, *Accept*)** oppure **Rifiutare ($R$, *Refuse*)**, portando entrambi a payoff $(0, 0)$.

#### Richiamo al caso classico (informazione completa)
Senza asimmetria informativa, la strategia di G2 specifica la risposta a ciascuna delle due possibili offerte (ad esempio $AA$ significa "accetta $H$, accetta $M$"). Il gioco possiede tre **Equilibri di Nash (*Nash Equilibria - NE*)**, ma uno solo è **Perfetto nei Sottogiochi (*Subgame Perfect Nash Equilibrium - SPNE*)**:
* **$HAA$ (unico SPNE)**: G1 propone l'offerta più favorevole a sé ($H$) e G2 accetta qualsiasi offerta, poiché $1 > 0$.
* **$HAR$ (NE non perfetto nei sottogiochi)**: sul cammino di equilibrio produce lo stesso esito di $HAA$, ma prevede la scelta irrazionale di G2 di rifiutare l'offerta generosa $M$ (un ramo che di fatto non viene mai raggiunto).
* **$MRA$ (NE non perfetto nei sottogiochi)**: si basa su una **minaccia non credibile (*non-credible threat*)**. G1 si spaventa e offre $M$ temendo che G2 rifiuti $H$; tuttavia, trovandosi davanti a $H$, un G2 razionale non si farebbe del male da solo rifiutando, perché $1$ è comunque meglio di $0$.

---

### Versione bayesiana a un round: lo *Screening Game*

Nella realtà le persone non sempre si comportano secondo la pura razionalità monetaria: se ricevono un'offerta ritenuta offensiva o ingiusta, possono rifiutare per orgoglio o ripicca, preferendo non ottenere nulla piuttosto che accettare le briciole.

Per modellare questo comportamento introduciamo l'incertezza sul **tipo (*type*)** del Giocatore 2, scelto dalla Natura all'inizio del gioco con probabilità di conoscenza comune (*common knowledge*):
* **Tipo Scorbutico / Testardo (*Jerk*)**, con probabilità $P$: percepisce l'offerta $H$ come un insulto. La sua utilità nell'accettare $H$ non è $+1$, bensì $-1$ (payoff $(2, -1)$). Poiché $0 > -1$, rifiutare $H$ diventa per lui la scelta **razionale**.
* **Tipo Normale (*Normal*)**, con probabilità $1 - P$: giocatore razionale standard (payoff $(2, 1)$ se accetta $H$).

> **Concetto Chiave — Utilità percepita vs. valore monetario**
> I payoff nei giochi non rappresentano necessariamente il valore oggettivo della risorsa (es. il denaro), ma l'**utilità percepita** dal giocatore. Modificando il payoff del tipo *Jerk* su $H$ da $+1$ a $-1$, il rifiuto di un'offerta bassa cessa di essere un comportamento irrazionale e diventa la risposta ottima.

#### Struttura ed equilibrio a un solo round
In questo scenario a un round il gioco assume la forma di uno **Screening Game** (gioco di selezione), in cui G1 muove per primo senza sapere chi si trovi "dietro lo schermo":
* La **credenza (*belief*)** di G1 all'unico nodo di scelta coincide con la distribuzione a priori: G2 è *Jerk* con probabilità $P$ e *Normal* con probabilità $1-P$.
* L'offerta **$M$** funge da strategia sicura ("di uscita"): è accettata da entrambi i tipi e garantisce a G1 un payoff certo pari a $1$.
* L'offerta **$H$** è più rischiosa: frutta $2$ se G2 è *Normal*, ma $0$ se G2 è *Jerk* (che rifiuta).

G1 confronta l'utilità attesa delle due azioni:
$$u_1(H) = 2(1 - P) + 0 \cdot P = 2(1 - P), \qquad u_1(M) = 1$$

Pertanto, l'**Equilibrio Bayesiano Perfetto (*Perfect Bayesian Equilibrium - PBE*)** prevede che:
* Se $P < \frac{1}{2}$ (è più probabile avere davanti un giocatore *Normal*), G1 osa e propone **$H$**.
* Se $P > \frac{1}{2}$, G1 evita il rischio e propone **$M$**.
* G2 accetta sempre $M$; accetta $H$ se *Normal* e rifiuta $H$ se *Jerk*.

In questa versione a un round, introdurre formalmente il PBE non aggiunge molto rispetto all'SPNE sui sottogiochi successivi alla mossa di G1 (che già elimina le minacce non credibili). La situazione diventa invece molto più ricca se aggiungiamo un secondo round di contrattazione.

---

### Estensione a due round: contrattazione, sconto e segnalazione

Supponiamo ora che, se G2 rifiuta la prima offerta, il gioco non termini: G1 ha la possibilità di formulare una **seconda offerta** (sempre scegliendo tra $H$ e $M$), e G2 può nuovamente accettare o rifiutare. Se anche la seconda offerta viene rifiutata, il gioco termina con payoff $(0, 0)$. Se invece G2 accetta al primo round, il gioco si chiude subito.

A differenza della contrattazione a turni alternati, qui è **sempre G1** a fare le offerte in entrambi i round. Inoltre, introduciamo un **fattore di sconto (*discount factor*)** $\delta \in (0, 1)$ per tutti i payoff ottenuti al secondo round (con $0 \cdot \delta = 0$ in caso di rifiuto finale):
* Senza $\delta$, un giocatore non avrebbe alcun incentivo a preferire l'accettazione immediata rispetto al ricevere la stessa somma un round dopo. Con $\delta < 1$, invece, ottenere un accordo subito è strettamente preferibile a ottenerlo più tardi.

#### Complessità e aggiornamento delle credenze
In forma normale completa, questo gioco sarebbe intrattabile a mano: per essere pienamente razionale in ogni possibile circostanza, G2 dovrebbe specificare una scelta binaria in $12$ possibili situazioni (incluse le risposte al secondo round dopo aver accettato al primo, che non si verificano ma vanno comunque pianificate), generando $2^{12} = 4096$ strategie.

Tuttavia, l'elemento cruciale del secondo round è il meccanismo di **segnalazione (*signaling*)**:
* Al primo round, la credenza di G1 coincide con la probabilità a priori $P$.
* Se G2 **rifiuta** la prima offerta, invia un **segnale** a G1. Al secondo round G1 dispone quindi di nuova informazione e aggiorna le proprie credenze:
  * $\mu_H$: probabilità che G2 sia *Jerk* dato che ha rifiutato $H$ al primo round.
  * $\mu_M$: probabilità che G2 sia *Jerk* dato che ha rifiutato $M$ al primo round.

#### L'intuizione del bluff
Perché questo gioco a due round è così interessante?
* Se **$P = 0$** (non esistono giocatori *Jerk*), al secondo round ci troviamo in un *Ultimatum Game* standard in cui G2 accetterà qualsiasi cosa. G1 lo sa e offrirà sempre $H$ in entrambi i round ($HH$); G2 lo anticipa e accetta $H$ già al primo round per non subire lo sconto $\delta$.
* Se **$P > 0$**, nasce l'opportunità del **bluff**: un giocatore *Normal* può decidere di **rifiutare $H$ al primo round** fingendosi un *Jerk* (costruendosi la reputazione di negoziatore duro), nella speranza che G1 si spaventi e al secondo round alzi l'offerta a $M$.

---

### Semplificazione per razionalità sequenziale e analisi dell'equilibrio

Per rendere trattabile il gioco, sfruttiamo la **razionalità sequenziale (*sequential rationality*)** eliminando le azioni strettamente irrazionali che non potrebbero mai comparire in un PBE:
1. **L'offerta $M$ viene sempre accettata**: sia nel primo che nel secondo round, nessuno dei due tipi può ottenere un risultato migliore di $M$ (che garantisce $2$ a G2 contro $0$ o $2\delta$). Eliminiamo quindi i rami di rifiuto dopo $M$: ogni volta che G1 offre $M$, il gioco termina istantaneamente con l'accettazione. Di conseguenza, l'unica credenza attiva nell'albero ridotto diventa $\mu_H$.
2. **Al secondo round le scelte di G2 su $H$ sono automatiche**: essendo l'ultimo round, il tipo *Normal* accetta sempre $H$ ($\delta > 0$) e il tipo *Jerk* rifiuta sempre $H$ ($0 > -\delta$).

```mermaid
flowchart TD
    accTitle: Albero semplificato del gioco Tough Negotiator a due round
    accDescr: Rappresentazione in forma estesa ridotta dopo aver fissato l'accettazione automatica su M e le risposte automatiche di G2 al secondo round.
    N["Natura"] -->|"$P$ (Jerk)"| P1J["G1 (Round 1)"]
    N -->|"$1-P$ (Normal)"| P1N["G1 (Round 1)"]
    P1J -.->|"Insieme informativo"| P1N

    P1J -->|"$M$"| EndMJ["Fine: $(1, 2)$"]
    P1N -->|"$M$"| EndMN["Fine: $(1, 2)$"]

    P1J -->|"$H$"| J1["G2 Jerk (Round 1)"]
    P1N -->|"$H$"| N1["G2 Normal (Round 1)"]

    J1 -->|"$A$"| EndJA["Fine: $(2, -1)$"]
    N1 -->|"$A$"| EndNA["Fine: $(2, 1)$"]

    J1 -->|"$R$"| R2J["G1 (Round 2, $\mu_H$)"]
    N1 -->|"$R$"| R2N["G1 (Round 2, $1-\mu_H$)"]
    R2J -.->|"Insieme informativo"| R2N

    R2J -->|"$H$ (R2)"| EndJ2H["Fine: $(0, 0)$"]
    R2J -->|"$M$ (R2)"| EndJ2M["Fine: $(\delta, 2\delta)$"]
    R2N -->|"$H$ (R2)"| EndN2H["Fine: $(2\delta, \delta)$"]
    R2N -->|"$M$ (R2)"| EndN2M["Fine: $(\delta, 2\delta)$"]

    classDef nature fill:#f3e5f5,stroke:#6a1b9a,stroke-width:2px;
    classDef p1 fill:#e3f2fd,stroke:#1565c0,stroke-width:2px;
    classDef p2 fill:#fff3e0,stroke:#ef6c00,stroke-width:2px;
    classDef terminal fill:#eceff1,stroke:#455a64,stroke-width:2px;

    class N nature;
    class P1J,P1N,R2J,R2N p1;
    class J1,N1 p2;
    class EndMJ,EndMN,EndJA,EndNA,EndJ2H,EndJ2M,EndN2H,EndN2M terminal;
```

#### Forma normale ridotta ($4 \times 4$) con $P = 0.1$ e $\delta = 0.9$
In questa versione compressa ciascun giocatore ha esattamente $4$ strategie:
* **Giocatore 1**: sceglie cosa offrire al primo round e, nell'eventualità che $H$ venga rifiutato, cosa offrire al secondo round: $\{HH, HM, MH, MM\}$.
* **Giocatore 2**: decide come rispondere all'offerta $H$ al primo round nei due casi in cui sia *Jerk* oppure *Normal*: $\{AA, AR, RA, RR\}$ (ricordando che la risposta a $M$ è sempre $A$).

Analizziamo il caso numericamente più interessante, in cui i *Jerk* sono rari ($P = 0.1$, cioè il $10\%$) e il futuro è rilevante ($\delta = 0.9$). *(Per esercizio, è istruttivo verificare cosa cambia quando $\delta$ è molto basso oppure $P$ è molto alto).*

*Nota: Passaggio integrato con chiarezza didattica — Calcoliamo i payoff attesi $(u_1, u_2)$ della matrice $4 \times 4$ direttamente dall'albero con $P=0.1$, $1-P=0.9$ e $\delta=0.9$:*
* Se G1 gioca $MH$ o $MM$, offre $M$ al round 1 e G2 accetta sempre: payoff $(1, 2)$ in tutte e quattro le colonne.
* Se G1 offre $H$ al round 1:
  * $(HH, AA)$ e $(HM, AA)$: entrambi accettano $H$ al round 1 $\implies u_1 = 2$, $u_2 = 0.1(-1) + 0.9(1) = 0.8$.
  * $(HH, AR)$: il *Jerk* accetta al round 1 $(2,-1)$, il *Normal* rifiuta al round 1 e accetta $H$ al round 2 $(1.8, 0.9) \implies (1.82, 0.71)$.
  * $(HM, AR)$: il *Jerk* accetta al round 1 $(2,-1)$, il *Normal* rifiuta e accetta $M$ al round 2 $(0.9, 1.8) \implies (1.01, 1.52)$.
  * $(HH, RA)$: il *Jerk* rifiuta in entrambi i round $(0,0)$, il *Normal* accetta al round 1 $(2,1) \implies (1.8, 0.9)$.
  * $(HM, RA)$: il *Jerk* rifiuta e accetta $M$ al round 2 $(0.9, 1.8)$, il *Normal* accetta al round 1 $(2,1) \implies (1.89, 1.08)$.
  * $(HH, RR)$: entrambi rifiutano al round 1, al round 2 il *Jerk* rifiuta $H$ $(0,0)$ e il *Normal* accetta $H$ $(1.8, 0.9) \implies (1.62, 0.81)$.
  * $(HM, RR)$: entrambi rifiutano $H$ al round 1 e accettano $M$ al round 2 $\implies (0.9, 1.8)$.

| G1 \ G2 | $AA$ | $AR$ | $RA$ | $RR$ |
| :--- | :---: | :---: | :---: | :---: |
| **$HH$** | $(2, \; 0.8)$ | $(1.82, \; 0.71)$ | $(1.8, \; 0.9)$ | $(1.62, \; 0.81)$ |
| **$HM$** | $(2, \; 0.8)$ | $(1.01, \; 1.52)$ | $(1.89, \; 1.08)$ | $(0.9, \; 1.8)$ |
| **$MH$** | $(1, \; 2)$ | $(1, \; 2)$ | $(1, \; 2)$ | $(1, \; 2)$ |
| **$MM$** | $(1, \; 2)$ | $(1, \; 2)$ | $(1, \; 2)$ | $(1, \; 2)$ |

#### Eliminazione iterata e calcolo dell'equilibrio
Procediamo per eliminazione di strategie dominate:
1. **Eliminazione di $MH$ e $MM$**: per G1, offrire subito $M$ al primo round è **strettamente dominato** da $HH$ (che garantisce sempre un payoff $> 1$). Poiché i *Jerk* sono pochi e lo sconto è vicino a $1$, a G1 conviene sempre "sondare" G2 partendo con $H$: se accetta ci guadagna subito, altrimenti ha ancora il secondo round per ripiegare su $M$.
2. **Eliminazione di $AA$ e $AR$**: dopo aver eliminato $MH$ e $MM$, per G2 le strategie $AA$ e $AR$ diventano **strettamente dominate** rispettivamente da $RA$ e $RR$ (un *Jerk* non deve mai accettare $H$ al round 1).

> **Concetto Chiave — Attenzione all'ordine di eliminazione**
> Nella matrice iniziale $4 \times 4$, $AA$ e $AR$ **non** possono essere eliminate al primo passo! Sebbene sia intuitivo che un *Jerk* non debba accettare $H$, rispetto alle righe $MH$ e $MM$ tutte le strategie di G2 danno lo stesso payoff ($u_2 = 2$): pertanto $AA$ e $AR$ sono solo *debolmente* dominate nella tabella iniziale, e diventano *strettamente* dominate solo dopo aver eliminato $MH$ e $MM$.

Resta così una sottomatrice $2 \times 2$ tra $\{HH, HM\}$ e $\{RA, RR\}$:
* Non esiste alcun **Equilibrio di Nash in strategie pure**, poiché le migliori risposte si inseguono ciclicamente ($HM$ batte $RA$, $RR$ batte $HM$, $HH$ batte $RR$, $RA$ batte $HH$).
* Per il Teorema di Nash esiste allora un unico **Equilibrio di Nash in strategie miste**, che si dimostra essere anche un **PBE** (poiché tutti gli insiemi informativi della forma ridotta vengono raggiunti con probabilità positiva).

*Nota: Passaggio integrato con chiarezza didattica — Calcoliamo le probabilità di equilibrio rendendo ciascun giocatore indifferente tra le proprie strategie pure:*
* Sia $p$ la probabilità che G1 giochi $HH$ (e $1-p$ che giochi $HM$). G2 è indifferente tra $RA$ e $RR$ quando:
  $$0.9 p + 1.08(1-p) = 0.81 p + 1.8(1-p) \implies 0.09 p = 0.72(1-p) \implies p = \frac{0.72}{0.81} = \frac{8}{9}$$
* Sia $q$ la probabilità che G2 giochi $RA$ (e $1-q$ che giochi $RR$). G1 è indifferente tra $HH$ e $HM$ quando:
  $$1.8 q + 1.62(1-q) = 1.89 q + 0.9(1-q) \implies 0.72(1-q) = 0.81 q \implies q = \frac{0.72}{0.81} = \frac{8}{9}$$

Per una coincidenza numerica dovuta alla scelta dei parametri, entrambe le strategie risultano giocate con probabilità $\frac{8}{9}$ contro $\frac{1}{9}$:
* **G1** gioca $HH$ con probabilità $\frac{8}{9}$ e $HM$ con probabilità $\frac{1}{9}$ (offre sempre $H$ al primo round; se rifiutato, al secondo round insiste con $H$ nell'${8/9}$ dei casi e cede offrendo $M$ nell'${1/9}$ dei casi).
* **G2** gioca $RA$ con probabilità $\frac{8}{9}$ e $RR$ con probabilità $\frac{1}{9}$ (il tipo *Jerk* rifiuta sempre $H$; il tipo *Normal* accetta $H$ al primo round con probabilità $\frac{8}{9}$, ma **bluffa rifiutando** con probabilità $\frac{1}{9}$).

---

### Caratterizzazione del PBE semi-separante e conclusioni

Calcoliamo ora la credenza $\mu_H$ di G1 al secondo round mediante la regola di Bayes, osservando che un rifiuto di $H$ al primo round avviene con probabilità $P \cdot 1 = 0.1$ da parte del *Jerk* e con probabilità $(1-P)(1-q) = 0.9 \cdot \frac{1}{9} = 0.1$ da parte del *Normal*:
$$\mu_H = \frac{0.1}{0.1 + 0.1} = 0.5$$

> **Concetto Chiave — Meccanismo dell'equilibrio semi-separante (*Semi-Separating PBE*)**
> Sebbene la quota reale di giocatori *Jerk* nella popolazione sia solo del $10\%$, il tipo *Normal* calibra il proprio bluff esattamente al livello ($\frac{1}{9}$) che spinge la credenza aggiornata di G1 a $\mu_H = 0.5$ ($50\%$ *Jerk*, $50\%$ *Normal*). Con una credenza di $0.5$, al secondo round G1 diventa perfettamente **indifferente** tra offrire $H$ e offrire $M$, il che giustifica la sua strategia mista e permette al giocatore *Normal* di ottenere talvolta l'offerta generosa $M$.

Per completare formalmente la specifica del PBE sul gioco esteso originario, occorre ricordare due dettagli:
* Al secondo round, dopo $H$ o $M$, le risposte di G2 restano quelle razionali già descritte (e nel primo round $M$ è sempre accettato).
* La credenza $\mu_M$ (dopo un eventuale rifiuto di $M$ al primo round) riguarda un nodo fuori dal cammino di equilibrio ed è quindi indeterminata con la regola di Bayes; tuttavia, affinché le scelte su $M$ restino coerenti e ragionevoli, tale credenza deve mantenersi compresa nell'intervallo $\mu_M \in [0, 0.5]$.

#### Perché proprio un equilibrio semi-separante?
In questo gioco né un equilibrio di *pooling* né uno *fully separating* funzionerebbero:
* **Se fosse *pooling* sull'accettazione**: il *Jerk* subirebbe un danno inaccettabile accettando $H$.
* **Se fosse *pooling* sul rifiuto**: entrambi i tipi rifiuterebbero sempre $H$, G1 non ricaverebbe alcuna nuova informazione dal rifiuto, userebbe la credenza a priori $P = 0.1$ e al secondo round offrirebbe sempre $H$.
* **Se fosse *fully separating*** (il *Jerk* rifiuta e il *Normal* accetta sempre): ogni rifiuto rivelerebbe con certezza il *Jerk* e G1 offrirebbe sempre $H$ al *Normal*.

Giocando una strategia **semi-separante**, invece, il tipo *Normal* imita parzialmente il *Jerk*: non bluffa sempre (altrimenti rovinerebbe la propria credibilità), ma abbastanza da convincere il proponente di avere davanti un negoziatore potenzialmente duro.

#### Implicazioni ingegneristiche
Questo modello è uno dei più complessi ma anche più espressivi del corso: mostra come sia possibile costruirsi in modo razionale una reputazione da **negoziatore duro**, rifiutando un'offerta iniziale pur sapendo che alla fine si accetterà comunque. In molti contesti ingegneristici — ad esempio nelle reti di telecomunicazioni o nell'allocazione di risorse (*Quality of Service*) — un utente può simulare una richiesta di qualità elevata rifiutando una prima allocazione di base, così da indurre il fornitore a concedergli un servizio migliore, a patto di dosare il bluff con precisione per non far fallire l'accordo.