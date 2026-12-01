# Equilibrio di Nash e Strategie nei Giochi Bayesiani

## Overview Didattica

In questa lezione viene esteso il concetto di Equilibrio di Nash (Nash Equilibrium) al contesto dei Giochi Bayesiani (Bayesian Games), analizzando in particolare il passaggio dai giochi statici e dinamici ai Giochi Bayesiani Statici (Static Bayesian Games). Sebbene in linea di principio ogni gioco bayesiano sia un Gioco Dinamico (Dynamic Game) — poiché prevede una mossa iniziale della Natura (Nature) seguita dalle scelte dei partecipanti — si parla di gioco bayesiano statico quando i giocatori agiscono simultaneamente dopo l'assegnazione dei rispettivi ruoli.

Per formalizzare questo modello, ai tre elementi di base del gioco statico classico (giocatori, spazi delle azioni e payoff) si aggiungono tre nuovi ingredienti fondamentali:

* **Tipi (Types):** ogni giocatore può assumere diverse caratteristiche interne, il che richiede di definire un'azione per ciascun possibile tipo secondo la cosiddetta Rappresentazione a Meta-Agente (Meta-Agent Representation o Type-Agent Representation).
* **Payoff dipendenti dal tipo (Type-dependent Payoffs):** le funzioni di utilità variano in base al tipo assegnato, giustificando scelte strategiche differenti a seconda della propria natura.
* **Credenze (Beliefs):** rappresentano il modo in cui i giocatori stimano i tipi altrui a partire da una distribuzione di probabilità congiunta nota come Conoscenza Comune (Common Knowledge), utilizzando la Regola di Bayes (Bayes' Rule) per calcolare la probabilità condizionata rispetto al proprio tipo (spesso semplificata assumendo l'indipendenza statistica tra i tipi).

Sul piano operativo, la lezione ridefinisce il concetto di Strategia (Strategy) in perfetta analogia con la Forma Estesa (Extensive Form) dei giochi dinamici: invece di associare un'azione a ogni storia di gioco o Insieme Informativo (Information Set), una Strategia Pura (Pure Strategy) diventa una mappa $T \to A$ dall'insieme dei tipi $T$ all'insieme delle azioni $A$. Analogamente alla distinzione tra Strategie Miste (Mixed Strategies) e Strategie Comportamentali (Behavioral Strategies), la strategia va pianificata *ex-ante* prima che la Natura riveli il tipo effettivo, specificando un comportamento completo per ogni eventualità, anche per i tipi che il giocatore non assumerà al momento del gioco.

---

### Dal contesto statico e dinamico ai giochi bayesiani

Nelle lezioni precedenti abbiamo visto come cambia il significato di **strategia** passando dai giochi statici ai giochi dinamici, e come questo influenzi il concetto di Equilibrio di Nash (Nash Equilibrium). Ora compiamo il passo successivo verso i Giochi Bayesiani (Bayesian Games).

In linea di principio, un gioco bayesiano è **sempre un gioco dinamico**: prima che i giocatori prendano qualsiasi decisione, c'è sempre una mossa preliminare compiuta dalla Natura (Nature), che assegna un'informazione privata ai partecipanti. Tuttavia, se dopo questa mossa iniziale della Natura i giocatori scelgono le proprie azioni simultaneamente, possiamo parlare a tutti gli effetti di **Gioco Bayesiano Statico** (Static Bayesian Game).

---

### I sei ingredienti di un gioco bayesiano statico

In un gioco statico classico avevamo bisogno di soli tre ingredienti fondamentali:
* i **giocatori**;
* gli **spazi delle azioni**;
* i **payoff** (le funzioni di utilità).

Per passare a un gioco bayesiano statico dobbiamo aggiungere **tre nuovi ingredienti**:

1. **I tipi (Types):** i giocatori non si limitano a scegliere un'azione, ma possono appartenere a categorie diverse, dette appunto *tipi* ($T_i$ per il giocatore $i$). Di conseguenza, dovremo definire un'azione per ciascun tipo possibile. Questo approccio viene spesso chiamato *rappresentazione a meta-agente* o *a tipo-agente* (Meta-agent / Type-agent representation).
2. **Payoff dipendenti dal tipo:** le funzioni di utilità devono incorporare i tipi dei giocatori, poiché tipi diversi traggono utilità diverse dalle stesse azioni (ed è esattamente questo il motivo per cui giocheranno in modo diverso).
3. **Le credenze (Beliefs):** occorre specificare come ciascun giocatore formi le proprie aspettative riguardo ai tipi degli avversari.

#### Come si formano le credenze

Nella struttura più comune, tutti i giocatori conoscono la distribuzione di probabilità congiunta a priori (*prior*) di tutti i tipi: questa informazione fa parte della Conoscenza Comune (Common Knowledge), ovvero tutti la conoscono, sanno che gli altri la conoscono, e così via.

Una volta che la Natura rivela al giocatore $i$ il proprio tipo $t_i$, quest'ultimo aggiorna le proprie credenze sui tipi degli altri giocatori ($t_{-i}$) applicando la Regola di Bayes (Bayes' Rule), calcolando la probabilità condizionata:

$$p(t_{-i} \mid t_i)$$

* **Caso standard (tipi indipendenti):** spesso si assume che la Natura estragga i tipi in modo indipendente per ogni giocatore. In questo caso la matematica si semplifica notevolmente, poiché conoscere il proprio tipo non modifica la distribuzione di probabilità dei tipi altrui: $p(t_{-i} \mid t_i) = p(t_{-i})$.
* **Caso generale (tipi correlati):** in realtà i tipi possono essere dipendenti. Basti pensare a una variante bayesiana del gioco *Pari e Dispari* (Odds and Evens), in cui un giocatore vince se la somma è pari e l'altro se è dispari: sebbene i giocatori non sappiano inizialmente quale ruolo gli capiterà, nel momento in cui uno scopre di essere il giocatore "Dispari", sa con certezza ($100\%$) che l'altro è il giocatore "Pari", e non assegnerà mai una probabilità del $50/50$. Per mantenere la massima generalità, conserveremo quindi il condizionamento $p(t_{-i} \mid t_i)$ nelle formule.

```mermaid
flowchart LR
    accTitle: Sequenza temporale di un gioco bayesiano statico
    accDescr: Diagramma di flusso che mostra la mossa della Natura, l'osservazione privata del proprio tipo, l'aggiornamento delle credenze e la scelta simultanea delle azioni.
    N["1. Mossa della Natura: estrazione dei tipi"] --> O["2. Ogni giocatore i osserva solo il proprio tipo ti"]
    O --> B["3. Aggiornamento credenze sui tipi altrui p(t-i | ti)"]
    B --> A["4. Scelta simultanea dell'azione ai = si(ti)"]
    A --> P["5. Payoff dipendenti da azioni e tipi ui(a, t)"]
    classDef step fill:#f4f7fb,stroke:#2b5797,stroke-width:2px;
    class N,O,B,A,P step;
```

---

### Il concetto di strategia nei giochi bayesiani

Poiché un gioco bayesiano può sempre essere rappresentato nella sua Forma Estesa (Extensive Form), la definizione di strategia segue la stessa logica vista nei giochi dinamici: bisogna specificare un'azione per ogni Insieme Informativo (Information Set), ovvero per ogni nodo (o gruppo di nodi indistinguibili) in cui il giocatore è chiamato a decidere.

Nel caso di un gioco bayesiano statico, non esiste una storia passata fatta di mosse altrui: l'unica cosa accaduta prima della scelta simultanea è la mossa della Natura. Di conseguenza, **il tipo del giocatore sostituisce la storia del gioco**.

* **Strategia Pura (Pure Strategy):** è una funzione (una mappatura) dall'insieme dei tipi di un giocatore all'insieme delle sue azioni:
  $$s_i : T_i \to A_i$$
  In altre parole, $s_i$ è una $n$-upla di azioni, una per ciascun possibile tipo di $i$ (anche scegliere la medesima azione per tutti i tipi è una strategia perfettamente valida).
* **Strategia Mista (Mixed Strategy):** è semplicemente una versione probabilistica della strategia pura, in cui per ogni tipo il giocatore può randomizzare tra le azioni disponibili.

Proprio come accade per le Strategie Comportamentali (Behavioral Strategies) e miste nei giochi dinamici, la prospettiva teorica fondamentale è **pianificare tutto in anticipo**: prima ancora che la Natura estragga i tipi, il giocatore costruisce un piano d'azione completo che copre ogni possibile tipo in cui potrebbe trovarsi.

> **Concetto Chiave: Perché definire un'azione anche per i tipi che non si verificheranno?**
> A prima vista potrebbe sembrare ridondante: alla fine il giocatore $i$ avrà un solo tipo reale, quindi perché pianificare cosa fare anche negli altri scenari? La risposta è che **non serve a te stesso, ma serve agli altri giocatori**.
> 
> L'Equilibrio di Nash si basa sul fatto che ciascun giocatore adotta una Risposta Ottima (Best Response) rispetto alle proprie credenze su ciò che faranno gli avversari. Perché si crei un sistema coerente (una sorta di "profezia che si autoavvera"), le credenze degli altri giocatori devono essere corrette. Dato che gli avversari non conoscono il tuo vero tipo, per poter calcolare la propria risposta ottima devono sapere — o ipotizzare coerentemente — quale azione giocheresti in *ciascuno* dei tuoi possibili tipi.

---

### Definizione di Equilibrio di Nash Bayesiano

Una volta chiarito cosa sia una strategia in questo contesto, la definizione di Equilibrio di Nash Bayesiano (Bayesian Nash Equilibrium, BNE) discende in modo diretto: è una situazione in cui ogni giocatore sceglie una strategia che massimizza la propria utilità attesa e **non ha alcun rimpianto** (nessun incentivo a deviare), date le strategie degli altri.

Per scrivere formalmente la condizione di equilibrio, dobbiamo tenere a mente due aspetti fondamentali riguardo all'utilità attesa del giocatore $i$:
1. Il giocatore $i$ **conosce il proprio tipo $t_i$**, quindi non deve calcolare alcuna media sui propri tipi possibili.
2. Il giocatore $i$ **non conosce i tipi degli altri giocatori $t_{-i}$**, quindi applica il teorema della probabilità totale sommando su tutti i possibili vettori di tipi $t_{-i} \in T_{-i}$, pesati tramite la credenza condizionata $p(t_{-i} \mid t_i)$.

#### Formulazione matematica

Un profilo di strategie $s^* = (s_1^*, \dots, s_n^*)$ è un **Equilibrio di Nash Bayesiano** se, per ogni giocatore $i$, per ogni suo possibile tipo $t_i \in T_i$ e per ogni altra strategia ammissibile $s_i$, vale la seguente condizione:

$$\sum_{t_{-i} \in T_{-i}} p(t_{-i} \mid t_i)\, u_i\big(s_i^*(t_i), s_{-i}^*(t_{-i});\, t_i, t_{-i}\big) \ge \sum_{t_{-i} \in T_{-i}} p(t_{-i} \mid t_i)\, u_i\big(s_i(t_i), s_{-i}^*(t_{-i});\, t_i, t_{-i}\big)$$

In forma compatta, utilizzando l'operatore di valore atteso $\mathbb{E}$, possiamo esprimerla equivalentemente come la ricerca del massimo rispetto a $s_i$:

$$\mathbb{E}_{t_{-i}}\big[\, u_i\big(s_i^*(t_i), s_{-i}^*(t_{-i});\, t_i, t_{-i}\big) \mid t_i \,\big] \ge \mathbb{E}_{t_{-i}}\big[\, u_i\big(s_i(t_i), s_{-i}^*(t_{-i});\, t_i, t_{-i}\big) \mid t_i \,\big] \quad \forall s_i, \; \forall t_i \in T_i$$

Nota come nella formula le strategie degli avversari $s_{-i}^*(t_{-i})$ compaiano esplicitamente in funzione dei rispettivi tipi $t_{-i}$: questo conferma ulteriormente perché sia indispensabile specificare l'intera mappa strategia-tipo di ogni giocatore.

#### Una prima estensione concettuale

È importante notare che, fin qui, il concetto di Equilibrio di Nash Bayesiano non introduce una rivoluzione teorica radicale, ma rappresenta una trasposizione naturale (un'estensione "pigra", per così dire) dell'Equilibrio di Nash classico: abbiamo semplicemente adattato la definizione di strategia al nuovo contesto e sostituito il payoff deterministico con il payoff atteso rispetto alle credenze.

Così come nei giochi dinamici l'Equilibrio di Nash standard non bastava e abbiamo dovuto introdurre concetti più restrittivi — come l'Equilibrio Perfetto nei Sottogiochi (Subgame Perfect Equilibrium) — anche per i giochi bayesiani vedremo in seguito raffinamenti ulteriori ed esempi pratici per mettere alla prova questa definizione.

---

### Dalla teoria agli esempi: il potere dell'Equilibrio di Nash Bayesiano

L'**Equilibrio di Nash Bayesiano (Bayesian Nash Equilibrium)** è, in sostanza, l'estensione del concetto di Equilibrio di Nash a un contesto con informazione incompleta. La sua vera forza emerge negli esempi pratici: in un gioco statico classico (a singolo turno, *one-shot*), un giocatore può limitarsi a scegliere la propria azione migliore, o al più una combinazione probabilistica tramite strategie miste. 

In un contesto bayesiano, invece, anche se il gioco resta statico, è possibile pianificare **strategie molto più sofisticate ed elaborate**. Poiché ogni giocatore possiede un'informazione privata, una strategia non è più una singola azione, bensì un piano contingente che specifica **un'azione per ciascun possibile tipo (*type*)** del giocatore.

---

### Il Gioco del Pollo (Chicken Game) in contesto bayesiano

Un esempio classico, ispirato a celebri scene cinematografiche, è il **Gioco del Pollo (Chicken Game)**. Immaginiamo due ragazzi che guidano auto molto costose su una strada stretta, procedendo in direzioni opposte uno verso l'altro. Ciascuno può scegliere tra due azioni:
* **Sterzare / fare il pollo ($C$, *Chicken*)**: evitare l'impatto.
* **Tirare dritto ($D$, *Drive*)**: mantenere la traiettoria di collisione per dimostrare coraggio e guadagnare il rispetto del gruppo di amici.

#### Struttura dei payoff e ruolo dei genitori

I payoff del gioco dipendono dal rispetto ottenuto dagli amici e dalle conseguenze di un eventuale incidente:
* **Se sterzi ($C$)**: salvi la pelle ma passi per codardo e non ottieni alcun rispetto. Il tuo payoff è sempre $0$, indipendentemente da cosa fa l'altro.
* **Se tiri dritto ($D$) e l'altro sterza ($C$)**: ottieni il pieno rispetto degli amici, che modelliamo con un valore di riferimento pari a $+8$.
* **Se entrambi tirano dritto ($D, D$)**: avviene lo scontro. I due ragazzi condividono il rispetto (ottenendo solo $+4$ a testa anziché $+8$), ma distruggono l'auto comprata dai genitori e subiscono una punizione $P$.

La punizione $P$ dipende dal carattere dei genitori, che possono essere di due tipi:
1. **Genitori severi ($H$, *Hard*)**: all'antica, mettono il figlio in castigo, niente regali né feste. La punizione ha un impatto negativo di $-16$. Il payoff netto in caso di incidente è:
   $$4 - 16 = -12$$
2. **Genitori indulgenti ($L$, *Lenient*)**: credono nel dialogo, fanno una lunga e sentita ramanzina ma non applicano punizioni reali. L'impatto della ramanzina è lieve ($-4$), quindi il bilancio netto in caso di incidente è:
   $$4 - 4 = 0$$

#### Probabilità, indipendenza e Conoscenza Comune

Per completare la descrizione del gioco bayesiano fissiamo le assunzioni probabilistiche:
* I genitori di ciascun giocatore sono di tipo $L$ o $H$ con probabilità $50\%$ e $50\%$ ($\frac{1}{2}$ ciascuno). *(Nota: questa ripartizione simmetrica serve solo a semplificare i calcoli; in modelli ingegneristici o di progetto più realistici si può usare una probabilità generica $p$ per il tipo $L$ e $1-p$ per il tipo $H$).*
* La distribuzione di probabilità è **Conoscenza Comune (Common Knowledge)** tra i giocatori.
* Ogni ragazzo conosce il tipo dei **propri** genitori, ma ignora il tipo dei genitori dell'avversario.
* I tipi dei genitori dei due ragazzi sono **statisticamente indipendenti** (a meno che i due non siano fratelli e appartengano alla stessa famiglia, cosa che escludiamo).

> **Concetto Chiave — Che cosa rappresenta davvero il "tipo" ($Type$)?**
> Un dubbio molto frequente riguarda come identificare il "tipo" di un giocatore quando si modella un gioco (ad esempio in un progetto). Spesso si tende a limitare il concetto di tipo alla natura intrinseca del giocatore o del suo dispositivo (es. *"sono connesso via Wi-Fi o via rete cellulare"*).
> 
> In realtà, in questo esempio **i due ragazzi hanno esattamente lo stesso carattere**: sono entrambi spericolati e vogliono dimostrare coraggio. Eppure appartengono a tipi diversi! Il motivo è che il tipo **è semplicemente un riflesso dei payoff finali** che un giocatore ottiene. Può derivare da preferenze personali diverse, oppure — come qui — da un'**esternalità** (i genitori) che modifica l'utilità finale. Pertanto, i tipi in questo gioco sono: *"ragazzo con genitori indulgenti ($L$)"* e *"ragazzo con genitori severi ($H$)"*.

---

### Rappresentazione in Forma Estesa (Extensive Form)

Per rappresentare questo gioco simultaneo a informazione incompleta in **Forma Estesa (Extensive Form)**, introduciamo all'inizio la mossa della **Natura (Nature)**, che estrae la coppia dei tipi $(t_1, t_2)$, dove la prima lettera indica i genitori del Giocatore 1 e la seconda quelli del Giocatore 2.

Abbiamo $4$ possibili stati del mondo: $LL, LH, HL, HH$. Poiché i tipi sono indipendenti con probabilità $\frac{1}{2}$, ciascuna combinazione si verifica con probabilità:
$$\frac{1}{2} \times \frac{1}{2} = \frac{1}{4}$$
*(Nel caso generale con probabilità $p$ per $L$ e $1-p$ per $H$, le probabilità sarebbero $p^2$ per $LL$, $p(1-p)$ per $LH$ e $HL$, e $(1-p)^2$ per $HH$).*

La struttura dell'informazione e degli **Insiemi Informativi (Information Sets)** segue questa logica:
1. **Scelta del Giocatore 1**: il Giocatore 1 conosce i propri genitori, ma non quelli del Giocatore 2 (la seconda lettera). Non può quindi distinguere i singoli nodi all'interno delle coppie $\{LL, LH\}$ e $\{HL, HH\}$: ha quindi **due insiemi informativi** (uno per $L$, uno per $H$), ciascuno formato da $2$ nodi.
2. **Scelta del Giocatore 2**: dopo la scelta dicotomica ($C$ o $D$) del Giocatore 1, l'albero si ramifica in $4 \times 2 = 8$ nodi. Poiché il gioco è simultaneo (come visto nella *Battaglia dei Sessi*), il Giocatore 2 non osserva la mossa appena fatta dal Giocatore 1, né conosce i genitori del Giocatore 1 (prima lettera). Conosce solo il proprio tipo (seconda lettera). Di conseguenza, gli $8$ nodi sono raggruppati in **due grandi insiemi informativi da $4$ nodi ciascuno**: uno per quando il Giocatore 2 è di tipo $L$ (che unisce le ramificazioni di $LL$ e $HL$) e uno per quando è di tipo $H$ (che unisce $LH$ e $HH$).

```mermaid
flowchart LR
    accTitle: Struttura informativa del Gioco del Pollo Bayesiano
    accDescr: Diagramma di flusso che mostra la scelta della Natura sui tipi dei genitori, la conoscenza parziale dei due giocatori e la simultaneità della decisione fino al calcolo dei payoff.

    N["Natura estrae i tipi con prob. 1/4 ciascuno: LL, LH, HL, HH"] --> G1["Giocatore 1 conosce il proprio tipo t1"]
    N --> G2["Giocatore 2 conosce il proprio tipo t2"]
    G1 -->|"Non conosce t2"| A1["Sceglie C o D in simultanea"]
    G2 -->|"Non conosce t1 e non osserva la scelta di G1"| A2["Sceglie C o D in simultanea"]
    A1 --> E["Esito e Payoff determinati da azioni e tipi reali"]
    A2 --> E

    style N fill:#f4f4f4,stroke:#333333,stroke-width:2px
    style G1 fill:#e8f1fa,stroke:#2b6cb0,stroke-width:2px
    style G2 fill:#e8f1fa,stroke:#2b6cb0,stroke-width:2px
    style E fill:#edf7ed,stroke:#2f855a,stroke-width:2px
```

---

### Rappresentazione in Forma Normale (Normal Form) e calcolo dei payoff attesi

Poiché ciascun giocatore ha due possibili tipi ($L$ e $H$) e due possibili azioni ($C$ e $D$), una strategia pura è una coppia di azioni $(a_L, a_H)$: la prima lettera indica cosa fare con genitori indulgenti ($L$), la seconda cosa fare con genitori severi ($H$). Ogni giocatore dispone quindi di **$4$ strategie**:
$$S_i = \{CC, \, CD, \, DC, \, DD\}$$

Per costruire la matrice $4 \times 4$ della **Forma Normale (Normal Form)** dobbiamo calcolare il **Payoff Atteso (Expected Payoff)** per ciascuna coppia di strategie, pesando i payoff dei $4$ stati della natura ($LL, LH, HL, HH$) per la rispettiva probabilità di $\frac{1}{4}$.

Vediamo nel dettaglio i calcoli svolti a lezione per alcuni profili rappresentativi:

* **Profilo $(CC, CC)$**: entrambi i giocatori sterzano sempre, qualunque sia il tipo dei genitori. Il payoff è ovviamente $(0, 0)$.

* **Profilo $(CD, CC)$**: il Giocatore 2 sterza sempre ($0$ garantito), mentre il Giocatore 1 sterza se ha genitori $L$ ($50\%$ dei casi $\to 0$) e tira dritto se ha genitori $H$ ($50\%$ dei casi $\to +8$, essendo l'unico a non sterzare). Il payoff atteso del Giocatore 1 è:
  $$u_1(CD, CC) = \frac{1}{2}(0) + \frac{1}{2}(8) = 4$$
  Il risultato complessivo nella cella è $(4, 0)$.

* **Profilo $(CD, CD)$**: entrambi sterzano se hanno genitori indulgenti ($L$) e tirano dritto se hanno genitori severi ($H$) — una strategia poco sensata, ma comunque disponibile. Analizziamo i $4$ casi equiprobabili (peso $\frac{1}{4}$) per il Giocatore 1 (per simmetria varrà lo stesso per il Giocatore 2):
  * Stato $LL$: entrambi giocano $C \implies 0$. Contributo: $\frac{1}{4}(0) = 0$.
  * Stato $LH$: G1 gioca $C$, G2 gioca $D \implies$ G1 prende $0$. Contributo: $\frac{1}{4}(0) = 0$.
  * Stato $HL$: G1 gioca $D$, G2 gioca $C \implies$ G1 prende $+8$. Contributo: $\frac{1}{4}(8) = +2$.
  * Stato $HH$: entrambi giocano $D$ (incidente con genitori severi) $\implies$ G1 prende $4 - 16 = -12$. Contributo: $\frac{1}{4}(-12) = -3$.
  
  Sommando i contributi: $u_1(CD, CD) = 0 + 0 + 2 - 3 = -1$. Per simmetria, il payoff del profilo è $(-1, -1)$.

* **Profilo $(CD, DC)$**: G1 fa $C$ se $L$ e $D$ se $H$; G2 fa l'opposto ($D$ se $L$ e $C$ se $H$). Esaminiamo i $4$ stati con peso $\frac{1}{4}$:
  * Stato $LL$: si gioca $(C, D) \implies$ G1 ottiene $0$, G2 ottiene $+8$. Contributo: $(0, +2)$.
  * Stato $LH$: si gioca $(C, C) \implies$ entrambi ottengono $0$. Contributo: $(0, 0)$.
  * Stato $HL$: si gioca $(D, D)$, con G1 di tipo $H$ (punizione $-16$) e G2 di tipo $L$ (punizione $-4$). G1 ottiene $4 - 16 = -12$, mentre G2 ottiene $4 - 4 = 0$. Contributo: $(-3, 0)$.
  * Stato $HH$: si gioca $(D, C) \implies$ G1 ottiene $+8$, G2 ottiene $0$. Contributo: $(+2, 0)$.
  
  Sommando i contributi: $u_1 = 0 + 0 - 3 + 2 = -1$ e $u_2 = 2 + 0 + 0 + 0 = +2$. Il profilo dà quindi $(-1, 2)$.

Applicando esattamente lo stesso metodo della somma pesata a tutte le rimanenti combinazioni, otteniamo la matrice completa del gioco in forma normale *(Nota: Passaggio integrato con chiarezza didattica — sono stati completati tutti i restanti valori della tabella applicando la medesima formula del valore atteso con pesi $\frac{1}{4}$)*:

| Giocatore 1 \ Giocatore 2 | $CC$ | $CD$ | $DC$ | $DD$ |
| :--- | :---: | :---: | :---: | :---: |
| **$CC$** | $(0, 0)$ | $(0, 4)$ | $(0, 4)$ | $(0, 8)$ |
| **$CD$** | $(4, 0)$ | $(-1, -1)$ | $(-1, 2)$ | $(-6, 1)$ |
| **$DC$** | $(4, 0)$ | $(2, -1)$ | **$(2, 2)$** | $(0, 1)$ |
| **$DD$** | $(8, 0)$ | $(1, -6)$ | $(1, 0)$ | $(-6, -6)$ |

---

### Analisi degli equilibri e ruolo quantitativo dell'utilità

Una volta costruita la matrice in forma normale, possiamo individuare le migliori risposte (*best responses*) e trarre diverse conclusioni importanti:

* **L'equilibrio intuitivo $(DC, DC)$**: verificando le migliori risposte nella matrice, si vede che **$(DC, DC)$ è un Equilibrio di Nash Bayesiano**, con payoff atteso $(2, 2)$. Il risultato è matematicamente coerente e molto intuitivo: la strategia migliore per entrambi i ragazzi è osare ($D$) quando si hanno genitori indulgenti ($L$) e tirarsi indietro ($C$) quando si hanno genitori severi ($H$).
* **Confronto con il benessere sociale (*Social Welfare*)**: $(DC, DC)$ produce un payoff totale di $2 + 2 = 4$, ma esistono profili migliori in termini di somma dei payoff. Ad esempio, **$(DD, CC)$** produce $(8, 0)$, con un benessere sociale totale pari a $8$. Naturalmente, un esito simile non è gradito al giocatore che ottiene $0$, ma rappresenta comunque un'opzione molto più efficiente a livello aggregato. Al contrario, esiti come $(DD, DD)$ sono pessimi per tutti, portando a $(-6, -6)$.

> **Concetto Chiave — Dipendenza dai dati e natura quantitativa dei payoff**
> Questo esempio, per quanto semplice, dimostra una proprietà fondamentale dei giochi bayesiani: **l'equilibrio dipende strettamente dai numeri inseriti nel modello**.
> * Se modificassimo l'entità delle punizioni — ad esempio imponendo punizioni severe anche ai genitori "indulgenti" (passando da $-4$ e $-16$ a $-15$ e $-16$) — smorzeremmo l'entusiasmo dei ragazzi e $(DC, DC)$ non sarebbe più l'equilibrio, pur senza aver cambiato l'insieme delle strategie disponibili.
> * Nei giochi bayesiani, l'utilità conta in senso **rigorosamente quantitativo (cardinale)** e non solo ordinale. Il motivo è che calcoliamo **valori attesi**: nelle somme pesate per le probabilità, una punizione pari a $-16$ produce un equilibrio completamente diverso rispetto a una punizione pari a $-1.000.000.000$.

---

### Voto in Comitato (*Committee Voting*)

Un ulteriore esempio molto significativo di gioco statico — e ottimo spunto per modelli semplici ma ricchi a due soli giocatori — è il **voto in comitato (*Committee Voting*)**, che formalizza ciò che accade all'interno delle giurie nei processi penali.

#### Il modello base: voto segreto senza segnalazione

Immaginiamo un processo con un imputato e una giuria composta da soli **due giurati** (*jurors*). Ciascun giurato può scegliere tra due azioni:
* **Assolvere (*Acquit*, $A$)**: dichiarare l'imputato innocente.
* **Condannare (*Convict*, $C$)**: dichiarare l'imputato colpevole.

Per rimanere nell'ambito di un **gioco statico (*static game*)**, assumiamo che i giurati esprimano un **voto segreto (*sealed vote*)**: ciascuno scrive la propria decisione in una busta chiusa senza conoscere la scelta dell'altro. Le buste vengono aperte solo dopo che entrambi hanno effettuato la propria mossa.

Adottiamo inoltre una regola decisionale fortemente **garantista (*guarantist*)**:
* L'imputato viene condannato **solo se entrambi** i giurati indipendenti votano per la colpevolezza (esito $(C, C)$).
* In tutti gli altri casi — ovvero se entrambi votano $A$, oppure in caso di voto discorde $(A, C)$ o $(C, A)$ — l'imputato viene assolto.

L'incertezza del problema riguarda il reale stato dell'imputato, che può essere davvero **Colpevole (*Guilty*, $G$)** oppure **Innocente (*Innocent*, $I$)**. I giurati non conoscono la verità dei fatti, ma conoscono la **probabilità a priori (*prior probability*)** che l'imputato abbia commesso il reato, indicata con $Q$:
$$Q = \Pr(G) > \frac{1}{2}$$
Questa probabilità è **conoscenza comune (*common knowledge*)**: tutti sanno che $Q > \frac{1}{2}$ (l'imputato, essendo a processo, è ritenuto più probabilmente colpevole che innocente).

##### Payoff e analisi strategica del gioco base

Supponiamo che i giurati siano onesti e sinceri: il loro obiettivo è prendere la decisione giusta. Il loro *payoff* è pari a $1$ se condannano un colpevole o assolvono un innocente, ed è pari a $0$ se commettono un errore (condannare un innocente o assolvere un colpevole).

I payoff attesi dipendono quindi da $Q$:
* Se l'esito complessivo è l'**assoluzione** — profili $(A, A)$, $(A, C)$ e $(C, A)$ — la decisione è corretta solo quando l'imputato è davvero innocente, evento che si verifica con probabilità $1 - Q$. Entrambi i giurati ottengono quindi payoff atteso $1 - Q$.
* Se l'esito complessivo è la **condanna** — profilo $(C, C)$ — la decisione è corretta solo quando l'imputato è davvero colpevole, il che avviene con probabilità $Q$. Entrambi ottengono payoff atteso $Q$.

Riassumendo nella matrice dei payoff:

| Giurato 1 \ Giurato 2 | $A$ (Assolvi) | $C$ (Condanna) |
| :--- | :---: | :---: |
| **$A$ (Assolvi)** | $(1 - Q,\; 1 - Q)$ | $(1 - Q,\; 1 - Q)$ |
| **$C$ (Condanna)** | $(1 - Q,\; 1 - Q)$ | $(Q,\; Q)$ |

Poiché $Q > \frac{1}{2}$, vale $Q > 1 - Q$. Guardando la matrice, si nota che giocare $C$ è una strategia **debolmente dominante (*weakly dominant*)**: non è strettamente dominante perché, se l'altro giurato sceglie $A$, giocare $A$ o $C$ produce lo stesso payoff $1 - Q$; tuttavia, se l'altro giurato sceglie $C$, giocare $C$ garantisce $Q > 1 - Q$. Di conseguenza, $(C, C)$ emerge come equilibrio naturale del gioco (in strategie non dominate), riflettendo il fatto che entrambi i giurati assecondano il pregiudizio iniziale verso la colpevolezza.

*(Nota di precisione: in senso puramente formale, anche $(A, A)$ soddisfa la definizione di Equilibrio di Nash poiché una deviazione unilaterale verso $C$ lascia invariato il payoff a $1-Q$; tuttavia, come evidenziato dal docente, $(A, A)$ si regge su strategie debolmente dominate ed è quindi strategicamente debole rispetto a $(C, C)$.)*

> **Concetto Chiave:** Così come lo abbiamo appena formulato, questo gioco **non è ancora un gioco bayesiano (*Bayesian game*)**! Si potrebbe pensare che esista un "tipo" legato al fatto che l'imputato sia colpevole o innocente, ma l'imputato non è un giocatore. I due giurati hanno un solo tipo (condividono la stessa natura di giurati onesti e la stessa struttura di payoff).

---

#### Introduzione della segnalazione (*Signaling*) e analogia con le Telecomunicazioni

Per trasformare il problema in un vero gioco bayesiano, introduciamo la **segnalazione (*signaling*)**. In un processo reale, i giurati non votano alla cieca basandosi solo su $Q$: esaminano le prove, ascoltano i testimoni e le arringhe degli avvocati, formandosi una propria convinzione personale sul caso.

Questo meccanismo crea un ponte diretto tra la Teoria dei Giochi e la **Teoria dell'Informazione (*Information Theory*)** e le **Telecomunicazioni**:
* Possiamo modellare il processo come un **canale di comunicazione rumoroso**: la "Natura" trasmette lo stato reale dell'imputato (un bit binario: $G$ oppure $I$, equivalenti a $1$ o $0$).
* A causa del rumore del canale (prove ambigue, avvocati persuasivi, testimonianze imprecise), il segnale che arriva al singolo giurato può essere distorto.
* Il ricevitore (ciascun giurato) osserva il segnale privato ricevuto e deve decidere come agire (come nei criteri di decisione *MAP* o *Maximum Likelihood, ML*).

Nel nostro modello bayesiano, il segnale ricevuto definisce il **tipo (*type*)** privato del giurato, cioè l'impressione o convinzione interiore che il giurato si è formato dopo aver visto le prove:
* Tipo $T_G$: il giurato è convinto che l'imputato sia colpevole.
* Tipo $T_I$: il giurato è convinto che l'imputato sia innocente.

> **Concetto Chiave:** Il tipo $T_G$ o $T_I$ non descrive l'indole o la moralità del giurato (non è il giurato a essere colpevole o innocente), ma rappresenta l'informazione privata che il giurato possiede sul caso.

Modelliamo il legame tra lo stato reale e il segnale ricevuto tramite un **Canale Simmetrico Binario (*Binary Symmetric Channel, BSC*)** caratterizzato da una probabilità $P$ (anch'essa *common knowledge*) di ricevere il segnale corretto:
$$\Pr(T_G \mid G) = \Pr(T_I \mid I) = P > \frac{1}{2}$$

Di conseguenza, la probabilità di errore — cioè di farsi un'idea sbagliata ricevendo il segnale opposto alla realtà — è inferiore a $\frac{1}{2}$:
$$\Pr(T_I \mid G) = \Pr(T_G \mid I) = 1 - P < \frac{1}{2}$$

*(Nota: e se la probabilità di ricevere il segnale corretto fosse $P < \frac{1}{2}$, cioè con un tasso di errore superiore a $\frac{1}{2}$? Poiché $P$ è conoscenza comune, i giurati saprebbero di essere sistematicamente ingannati e basterebbe loro invertire l'interpretazione del segnale ricevuto, considerando colpevole chi sembra innocente e viceversa.)*

```mermaid
flowchart LR
    N["Stato Reale (Natura)"] -->|Prob. Q| G["Colpevole (G)"]
    N -->|Prob. 1-Q| I["Innocente (I)"]
    G -->|Prob. P| TG["Tipo Giurato TG"]
    G -->|Prob. 1-P| TI["Tipo Giurato TI"]
    I -->|Prob. 1-P| TG
    I -->|Prob. P| TI
    classDef state fill:#e3f2fd,stroke:#1565c0,stroke-width:2px;
    classDef type fill:#fff3e0,stroke:#ef6c00,stroke-width:2px;
    class G,I state;
    class TG,TI type;
    accTitle: Modello di segnalazione come Canale Simmetrico Binario
    accDescr: Diagramma che mostra come lo stato reale colpevole G o innocente I generi i tipi TG e TI del giurato attraverso un canale simmetrico binario con probabilita P di trasmissione corretta e 1-P di errore.
```

##### Spazio delle strategie nel gioco a due giurati

Con l'introduzione dei due tipi ($T_G$ e $T_I$) e delle due azioni ($A$ e $C$), ogni giurato dispone ora di $2^2 = 4$ possibili **strategie**:
$$\{AA,\; AC,\; CA,\; CC\}$$
Con la notazione $XY$ indichiamo la strategia in cui il giurato sceglie l'azione $X$ quando il suo tipo è $T_G$, e sceglie l'azione $Y$ quando il suo tipo è $T_I$. Anche in questa versione bayesiana, il gioco resta un **gioco di coordinamento (*coordination game*)**, perché entrambi i giurati hanno lo stesso obiettivo e vogliono coordinarsi sulla decisione giusta.

---

#### Analisi del singolo giurato (*Single Juror Analysis*)

Prima di affrontare l'equilibrio con due giurati, analizziamo il caso con **un solo giurato** per capire come il segnale modifichi le sue credenze (*beliefs*) e la sua scelta finale.

Senza alcun segnale (prima del processo), il singolo giurato si basa solo sulla probabilità a priori $Q > \frac{1}{2}$ e vota quindi per la condanna ($C$). Vediamo cosa accade quando invece riceve l'evidenza processuale.

##### 1. Il giurato riceve il segnale di colpevolezza ($T_G$)

Calcoliamo la probabilità a posteriori (*posterior probability*) che l'imputato sia davvero colpevole dato il segnale $T_G$, applicando la definizione di probabilità condizionata (Teorema di Bayes):
$$\Pr(G \mid T_G) = \frac{\Pr(G \cap T_G)}{\Pr(T_G)}$$

* Il numeratore è la probabilità che l'imputato sia colpevole e il giurato riceva il segnale giusto: $\Pr(G \cap T_G) = Q P$.
* Il denominatore è la probabilità marginale di ricevere $T_G$, somma dei due possibili casi (colpevole con segnale giusto, oppure innocente con segnale sbagliato): $\Pr(T_G) = Q P + (1 - Q)(1 - P)$.

Otteniamo quindi:
$$\Pr(G \mid T_G) = \frac{QP}{QP + (1-Q)(1-P)}$$

Poiché $P > \frac{1}{2}$, vale $1 - P < P$ *(Nota: passaggio integrato con chiarezza didattica)*. Possiamo quindi maggiorare il denominatore sostituendo $1 - P$ con $P$:
$$QP + (1-Q)(1-P) < QP + (1-Q)P = P(Q + 1 - Q) = P$$
Essendo il denominatore strettamente minore di $P$, la frazione è strettamente maggiore di $\frac{QP}{P}$:
$$\Pr(G \mid T_G) > \frac{QP}{P} = Q$$

Il segnale $T_G$ **rafforza il pregiudizio iniziale**: la convinzione che l'imputato sia colpevole cresce oltre $Q$ (che era già maggiore di $\frac{1}{2}$), per cui il giurato conferma a maggior ragione la condanna ($C$).

##### 2. Il giurato riceve il segnale di innocenza ($T_I$)

Applichiamo lo stesso ragionamento se il giurato riceve l'impressione che l'imputato sia innocente ($T_I$):
$$\Pr(G \mid T_I) = \frac{\Pr(G \cap T_I)}{\Pr(T_I)} = \frac{Q(1-P)}{Q(1-P) + (1-Q)P}$$

In questo caso, poiché $P > 1 - P$, il denominatore è strettamente maggiore di $Q(1-P) + (1-Q)(1-P) = 1 - P$ *(Nota: passaggio integrato con chiarezza didattica)*. Di conseguenza:
$$\Pr(G \mid T_I) < \frac{Q(1-P)}{1-P} = Q$$

Il segnale $T_I$ **indebolisce il pregiudizio iniziale**, instillando un dubbio nella mente del giurato. Tuttavia, il fatto che $\Pr(G \mid T_I) < Q$ **non significa automaticamente** che il giurato scelga di assolvere! Affinché il giurato cambi idea e voti $A$, la sua credenza a posteriori sulla colpevolezza deve scendere al di sotto della soglia di parità $\frac{1}{2}$:
$$\Pr(G \mid T_I) < \frac{1}{2}$$

Sostituendo l'espressione trovata e risolvendo la disequazione *(Nota: passaggi algebrici integrati con chiarezza didattica)*:
$$\frac{Q(1-P)}{Q(1-P) + (1-Q)P} < \frac{1}{2}$$
$$2Q(1-P) < Q(1-P) + (1-Q)P$$
$$Q(1-P) < (1-Q)P \implies Q - QP < P - QP \implies Q < P$$

> **Concetto Chiave:** Quando il singolo giurato riceve il segnale di innocenza $T_I$, sceglie di assolvere ($A$) **se e solo se $P > Q$**.
> * Se $P > Q$, l'affidabilità delle prove raccolte al processo ($P$) è abbastanza alta da superare la forza del pregiudizio iniziale ($Q$), convincendo il giurato dell'innocenza.
> * Se $P < Q$, il pregiudizio iniziale è talmente forte (o il canale processuale così poco affidabile) che, pur avendo qualche dubbio, il giurato continua a ritenere più probabile la colpevolezza e vota $C$.

##### 3. Interpretazione in Teoria dell'Informazione e caso limite del canale inutile ($P = \frac{1}{2}$)

Questo risultato ha un'interpretazione elegante in Teoria dell'Informazione:
* $Q$ misura l'informazione a priori sul caso.
* $P$ determina la **mutua informazione (*mutual information*)** trasferita dal canale. Più $P$ si avvicina a $1$, più il segnale è affidabile e capace di guidare la decisione.

Cosa accade nel caso estremo in cui $P = \frac{1}{2}$? In Telecomunicazioni, un canale binario simmetrico con $P = \frac{1}{2}$ è noto come **canale inutile (*useless channel*)**: l'uscita è completamente casuale e indipendente dal segnale trasmesso. Sostituendo $P = \frac{1}{2}$ nella formula a posteriori per $T_I$:
$$\Pr(G \mid T_I) = \frac{Q \cdot \frac{1}{2}}{Q \cdot \frac{1}{2} + (1-Q) \cdot \frac{1}{2}} = \frac{Q}{Q + 1 - Q} = Q$$
La probabilità a posteriori rimane esattamente identica a $Q$: il segnale non trasporta alcuna informazione utile, non può in nessun modo scalfire il pregiudizio iniziale e il giurato decide sempre basandosi esclusivamente su $Q$.

---

### Voto in comitato a due giocatori: il modello e la matrice delle probabilità

Torniamo ora al nostro problema di Teoria dei Giochi (*Game Theory*) estendendo l'analisi al caso di una decisione congiunta presa da **due giocatori** (due giurati in una giuria).

La regola decisionale assegnata alla giuria è la seguente:
* L'imputato viene **condannato ($C$, *Convict*)** soltanto se **entrambi** i giurati votano per la condanna (regola dell'unanimità per la condanna).
* In tutti gli altri casi (se almeno uno dei due vota $A$), l'imputato viene **assolto ($A$, *Acquit*)**.

A prima vista, questa sembra una regola molto difensiva e garantista nei confronti dell'imputato. La domanda fondamentale che ci poniamo è: **in questo gioco, "seguire il segnale" è un Equilibrio di Nash Bayesiano (*Bayesian Nash Equilibrium*)?**

Con **seguire il segnale (*following the signal*)** intendiamo la strategia $CA$, ovvero:
* votare $C$ se si riceve il segnale/tipo di colpevolezza $T_G$ (*Guilty*);
* votare $A$ se si riceve il segnale/tipo di innocenza $T_I$ (*Innocent*).

Vogliamo quindi verificare se il profilo di strategie $(CA, CA)$ costituisca un Equilibrio di Nash Bayesiano.

Per farlo, dobbiamo prima costruire la tabella con le **probabilità congiunte di ogni coppia di tipi** $(T_1, T_2)$:
* $(T_G, T_G)$: entrambi i giocatori ricevono il segnale di colpevolezza;
* $(T_I, T_G)$: il giocatore 1 riceve $T_I$ e il giocatore 2 riceve $T_G$;
* $(T_G, T_I)$: il giocatore 1 riceve $T_G$ e il giocatore 2 riceve $T_I$;
* $(T_I, T_I)$: entrambi ricevono il segnale di innocenza.

*(Nota: Questa tabella non è una bimatrice o una forma normale del gioco, esattamente come nell'esempio del gioco del pollo visto in precedenza; serve esclusivamente a rappresentare i pesi probabilistici di ogni combinazione di tipi per poter calcolare l'utilità attesa.)*

Ricordiamo le ipotesi di partenza (*Nota: passaggi integrati per chiarezza didattica a partire dalle definizioni del modello*):
* Esiste una probabilità a priori (*prior probability*) che l'imputato sia colpevole pari a $P(G) = q > \frac{1}{2}$ (e quindi di innocenza $P(I) = 1 - q$).
* I due giurati ricevono segnali indipendenti (condizionatamente allo stato reale dell'imputato) con affidabilità $p > \frac{1}{2}$, ossia $P(T_i = T_G \mid G) = p$ e $P(T_i = T_I \mid I) = p$.

---

### Il concetto di Giocatore Pivotale

Per capire se $CA$ sia effettivamente la miglior risposta (*Best Response*) a sé stessa, non serve svolgere subito conti lunghi su tutta la matrice: possiamo usare un ragionamento molto elegante basato sul concetto di **Giocatore Pivotale (*Pivotal Player*)**.

> **Concetto Chiave — Giocatore Pivotale (*Pivotal Player*):**
> Un giocatore è **pivotale** quando la sua scelta ha un'influenza effettiva sul risultato finale del gioco. Se, date le azioni degli altri giocatori, qualsiasi decisione tu prenda il risultato finale non cambia, allora **non sei pivotale**.

Un'analogia immediata è quella dei calci di rigore ai Mondiali: se sei l'ultimo rigorista della tua squadra, ma il punteggio è già $4$ a $1$ per gli avversari, il tuo tiro è irrilevante. Che tu segni o sbagli, la tua squadra ha già perso; non sei pivotale.

Applichiamo questo principio al nostro comitato a due giocatori dal punto di vista del **Giocatore 1**:
* Se il Giocatore 2 sceglie $A$ (assoluzione), l'imputato viene assolto comunque, qualunque cosa voti il Giocatore 1. In questo scenario il Giocatore 1 **non è pivotale** e qualsiasi sua scelta è banalmente una miglior risposta.
* Il Giocatore 1 diventa **pivotale** esclusivamente quando il Giocatore 2 vota $C$ (condanna): solo in quel caso il voto del Giocatore 1 decide se l'imputato verrà condannato o assolto.

Di conseguenza, se il Giocatore 1 ipotizza che il Giocatore 2 stia seguendo la strategia $CA$:
* Quando $T_2 = T_I$, il Giocatore 2 vota $A$: il Giocatore 1 non deve preoccuparsi di cosa fare, perché è ininfluente.
* Per verificare se $CA$ è davvero una miglior risposta a $CA$, il Giocatore 1 deve concentrare la propria attenzione **solo sul caso in cui è pivotale**, ossia l'evento $T_2 = T_G$ (quando il Giocatore 2 vota $C$).

```mermaid
flowchart TD
    A["Giocatore 2 gioca CA"] --> B{"Tipo ricevuto dal Giocatore 2"}
    B -->|"T2 = TI (vota A)"| C["Imputato assolto in ogni caso"]
    C --> D["Giocatore 1 NON è pivotale: ogni voto è miglior risposta"]
    B -->|"T2 = TG (vota C)"| E["Giocatore 1 È PIVOTALE"]
    E --> F["Il Giocatore 1 deve aggiornare la propria credenza su G condizionata a T2 = TG"]

    style E fill:#ffe8cc,stroke:#d9480f,stroke-width:2px
    style D fill:#e9ecef,stroke:#495057,stroke-width:2px
```

---

### Verifica dell'Equilibrio di Nash Bayesiano: $(CA, CA)$ regge?

#### Analisi condizionata sull'essere pivotale ($T_2 = T_G$)

Vediamo come i segnali modificano la probabilità a priori $q$ nella probabilità a posteriori (*posterior probability*) che l'imputato sia davvero colpevole, nell'ipotesi in cui il Giocatore 1 sia pivotale ($T_2 = T_G$).

**Caso 1: Il Giocatore 1 riceve il segnale $T_1 = T_G$ (entrambi hanno $T_G$)**

La coppia $(T_G, T_G)$ può verificarsi in due modi: o l'imputato è davvero colpevole ed entrambi ricevono il segnale corretto (probabilità $q p^2$), oppure l'imputato è innocente ed entrambi ricevono il segnale sbagliato (probabilità $(1-q)(1-p)^2$). Applicando la regola di Bayes:

$$P(G \mid T_1 = T_G, T_2 = T_G) = \frac{q p^2}{q p^2 + (1-q)(1-p)^2}$$

Poiché per ipotesi $p > \frac{1}{2}$, abbiamo che $1 - p < p$, e quindi $(1-p)^2 < p^2$. Ne segue che il denominatore è strettamente minore di $q p^2 + (1-q)p^2 = p^2$. Semplificando:

$$P(G \mid T_1 = T_G, T_2 = T_G) > \frac{q p^2}{p^2} = q > \frac{1}{2}$$

La probabilità a posteriori è persino maggiore di $q$. Ricevendo $T_G$, il Giocatore 1 vuole chiaramente votare $C$.

**Caso 2: Il Giocatore 1 riceve il segnale $T_1 = T_I$ (mentre $T_2 = T_G$)**

Cosa succede quando il Giocatore 1 riceve il segnale di innocenza $T_I$? Se potesse guardare anche il caso in cui entrambi ricevono $T_I$, allora $P(G \mid T_I, T_I)$ sarebbe minore di $q$. **Ma quel caso non conta**, perché se $T_2 = T_I$ il Giocatore 2 vota comunque $A$ e il voto del Giocatore 1 non ha alcun effetto!

Il Giocatore 1 deve ragionare così: *"Ho ricevuto $T_I$. Se l'altro ha ricevuto $T_I$, assolverà comunque e il mio voto non importa. L'unico caso in cui il mio voto conta è quando l'altro ha ricevuto $T_G$. Ma se io ho $T_I$ e lui ha $T_G$, quanto è probabile che l'imputato sia colpevole?"*

Calcoliamo dunque la probabilità congiunta della coppia $(T_I, T_G)$ (*Nota: passaggi integrati con la somma dei due casi al denominatore per chiarezza didattica*):
* L'imputato è colpevole, G1 sbaglia e G2 indovina: $q (1-p) p$.
* L'imputato è innocente, G1 indovina e G2 sbaglia: $(1-q) p (1-p)$.

La probabilità totale di osservare $(T_I, T_G)$ è quindi:

$$P(T_1 = T_I, T_2 = T_G) = q p(1-p) + (1-q)p(1-p) = p(1-p)$$

La probabilità a posteriori che l'imputato sia colpevole risulta esattamente:

$$P(G \mid T_1 = T_I, T_2 = T_G) = \frac{q p (1-p)}{p (1-p)} = q$$

I due segnali opposti si annullano perfettamente, riportando la probabilità di colpevolezza al valore iniziale $q$.

#### La miglior risposta è $CC$ e l'equilibrio $(CC, CC)$

Poiché tutto il problema nasce dall'ipotesi iniziale $q > \frac{1}{2}$, nel momento in cui è pivotale ($T_2 = T_G$) il Giocatore 1 ritiene che l'imputato sia colpevole con probabilità $q > \frac{1}{2}$ **anche quando ha ricevuto il segnale di innocenza $T_I$**.

> **Concetto Chiave — Rottura dell'equilibrio $(CA, CA)$:**
> Se il Giocatore 2 gioca $CA$, per il Giocatore 1 è più conveniente votare $C$ sia quando riceve $T_G$, sia quando riceve $T_I$.
> Pertanto:
> * La miglior risposta a $CA$ **non** è $CA$, bensì **$CC$** (condannare sempre, indipendentemente dal segnale).
> * Di conseguenza, $(CA, CA)$ **non** è un Equilibrio di Nash Bayesiano.
> * Si può verificare che il profilo **$(CC, CC)$** è invece un Equilibrio di Nash Bayesiano: se entrambi giocano $CC$, ciascun giocatore è sempre pivotale rispetto all'altro, e votando $C$ anche con segnale $T_I$ il giocatore sa che se l'altro è davvero convinto di dover assolvere avrebbe comunque avuto la possibilità di salvarlo (in equilibrio $CC$ è miglior risposta a sé stessa, poiché condannare massimizza il payoff atteso dato il pregiudizio iniziale $q > \frac{1}{2}$ e il fatto che nessun segnale individuale da solo porta la credenza sotto $\frac{1}{2}$ quando l'altro gioca $C$ sempre).

---

### Il Paradosso del Pregiudizio e implicazioni

Questo risultato evidenzia un vero e proprio **paradosso**:
1. Il segnale a disposizione dei giurati è **informativo e valido** ($p > \frac{1}{2}$): non stiamo parlando di un segnale inutile o casuale. Eppure, i giocatori **non lo seguono affatto**.
2. Con **un solo giurato**, quel singolo giurato valuterebbe il proprio segnale (seguendolo se abbastanza affidabile rispetto al pregiudizio). Al contrario, aggiungendo un secondo giurato con segnali indipendenti e adottando una regola apparentemente molto garantista (condanna solo all'unanimità), la mancanza di coordinamento e il condizionamento sull'essere pivotale finiscono per **danneggiare l'imputato**, rinforzando il pregiudizio (*bias*) iniziale $q > \frac{1}{2}$.

Il docente sottolinea come questo meccanismo si manifesti in diversi ambiti reali:
* **Sistema giudiziario e pregiudizio cognitivo:** quando una persona finisce sotto processo, scatta spesso il bias psicologico secondo cui *"se la polizia indaga e lo portano a processo, allora deve essere colpevole"* ($q > \frac{1}{2}$). Contro un pregiudizio a priori di questo tipo è difficilissimo far valere la propria innocenza anche se si è davvero innocenti (il docente cita, pur condannando fermamente tali atti, i casi tragici di persone innocenti sottoposte ad accuse che arrivano a gesti estremi proprio perché sopraffatte dall'impossibilità di vincere il bias collettivo).
* **Comitati e reputazione online:** se si introduce un pregiudizio iniziale su un prodotto, una canzone o un ristorante (es. recensioni o suggerimenti preliminari), le valutazioni successive vengono distorte da quel bias.
* **Telecomunicazioni e teoria della segnalazione (*Signaling*):** se si vuole trasmettere un messaggio (espresso qui come un *tipo*), qualunque bias a priori sul messaggio atteso può compromettere la corretta ricezione e l'utilizzo dell'informazione trasmessa, portando il ricevente a ignorare completamente il segnale.

---

### Interpretazione delle Strategie Miste tramite i Giochi Bayesiani

Per concludere il percorso iniziato con l'analisi delle strategie miste, torniamo sul concetto di **Credenze (Beliefs)**. Quando si parla di strategie miste, si usa spesso il termine "credenze" come una sorta di termine ombrello che copre due idee apparentemente diverse:
1. Ciò che un giocatore crede riguardo alla **strategia** giocata dall'avversario (perché non la conosce in un gioco simultaneo).
2. Ciò che un giocatore crede riguardo al **tipo (type)** dell'avversario in un contesto di informazione incompleta.

In realtà, come dimostrato da John Harsanyi (l'inventore stesso dei giochi bayesiani), questi due significati sono facce della stessa medaglia: **un Equilibrio di Nash Misto (Mixed Nash Equilibrium) di un gioco statico classico può essere interpretato come un Equilibrio di Nash Bayesiano (Bayesian Nash Equilibrium) in strategie pure di un gioco molto simile con un piccolo grado di incertezza**.

> **Concetto Chiave:** Le strategie miste non richiedono necessariamente che i giocatori "lancino una moneta" per decidere cosa fare. Possono invece essere viste come il risultato deterministico di strategie pure che dipendono da piccole informazioni private (i tipi) non note all'avversario, quando l'incertezza su queste informazioni diventa infinitesima.

```mermaid
flowchart LR
    accTitle: Collegamento tra Gioco Bayesiano e Strategia Mista
    accDescr: Diagramma che mostra come un gioco a informazione completa con equilibrio misto possa essere interpretato come il limite di un gioco bayesiano con strategie pure a soglia al tendere a zero dell'incertezza
    A["Gioco Statico Classico"] --> B["Aggiunta di rumore privato in 0..X"]
    B --> C["Gioco Bayesiano con Tipi Privati"]
    C --> D["Equilibrio Bayesiano in Strategie Pure a Soglia"]
    D --> E["Limite per X che tende a 0"]
    E --> F["Equilibrio di Nash Misto Classico"]

    classDef box fill:#f4f6f9,stroke:#3b5998,stroke-width:2px;
    class A,B,C,D,E,F box;
```

---

### Modello: La Battaglia dei Sessi con Informazione Incompleta

Per vedere concretamente come funziona questa interpretazione, riprendiamo il classico esempio della **Battaglia dei Sessi (Battle of the Sexes)** con i nostri due giocatori, Anne e Brian.

#### Dal gioco classico al gioco perturbato
Nel gioco statico standard a informazione completa, Anne e Brian devono decidere se andare a vedere un film romantico ($R$) o un film di fantascienza ($S$). Ricordiamo che esistono:
* Due equilibri di Nash in strategie pure: $(R, R)$ (dove entrambi giocano $R$ con probabilità $1$, indicato brevemente come $(1,1)$) e $(S, S)$ (indicato come $(0,0)$).
* Un **Equilibrio di Nash Misto**: Anne sceglie $R$ con probabilità $\frac{2}{3}$ (e $S$ con $\frac{1}{3}$), mentre Brian sceglie $R$ con probabilità $\frac{1}{3}$ (e $S$ con $\frac{2}{3}$).

Immaginiamo ora di trasformare questo scenario in un **Gioco Bayesiano (Bayesian Game)** introducendo un pizzico di **Informazione Incompleta (Incomplete Information)**. Anne e Brian si frequentano da poco e non si conoscono ancora alla perfezione:
* Anne non sa esattamente quanto Brian ami i film di fantascienza;
* Brian non sa esattamente quanto Anne ami i film romantici.

Modelliamo questa incertezza aggiungendo una piccola perturbazione (un rumore) sui payoff quando i due si coordinano sul proprio film preferito:
* Se entrambi vanno a vedere il film romantico $(R,R)$, il payoff di Anne diventa $2 + c$ (anziché $2$), mentre quello di Brian resta $1$.
* Se entrambi vanno a vedere il film di fantascienza $(S,S)$, il payoff di Brian diventa $2 + d$ (anziché $2$), mentre quello di Anne resta $1$.
* Se non si coordinano, cioè in $(R,S)$ o $(S,R)$, entrambi ottengono $0$.

*Nota: Passaggio integrato con chiarezza didattica per esplicitare la matrice completa dei payoff del gioco perturbato richiamata dal docente.*

$$
\begin{array}{c|cc}
\text{Anne} \setminus \text{Brian} & R & S \\
\hline
R & (2+c,\; 1) & (0,\; 0) \\
S & (0,\; 0) & (1,\; 2+d)
\end{array}
$$

Per rendere i conti semplici, assumiamo che $c$ e $d$ siano due variabili casuali indipendenti e distribuite uniformemente nell'intervallo $[0, X]$, dove $X > 0$ rappresenta il valore massimo della perturbazione. 
* Il valore realizzato $c$ è il **Tipo Privato (Private Type)** di Anne: lei lo conosce (sa quanto le piace il film romantico), ma Brian no.
* Il valore realizzato $d$ è il **Tipo Privato** di Brian: lui lo conosce, ma Anne no.

Notiamo che l'informazione incompleta è davvero minima: su $8$ valori presenti nella matrice dei payoff, ogni giocatore ne conosce esattamente $7$ e ha incertezza soltanto su uno.

---

### Analisi dell'Equilibrio di Nash Bayesiano

Proviamo ora a individuare un profilo di strategie pure sensato per questo gioco bayesiano e dimostriamo che costituisce un equilibrio.

#### Strategie a soglia
Prima ancora di scoprire il valore esatto del proprio tipo ($c$ o $d$, assegnato dalla "Natura"), ciascun giocatore può pianificare una **strategia a soglia** basata su una logica molto intuitiva: *"Vado verso il mio film preferito solo se il mio interesse extra supera una certa soglia; altrimenti preferisco accontentare il mio partner"*.

Formalmente, definiamo due soglie $C \in [0, X]$ per Anne e $D \in [0, X]$ per Brian:
* **Strategia di Anne:** gioca $R$ se $c > C$, altrimenti gioca $S$.
* **Strategia di Brian:** gioca $S$ se $d > D$, altrimenti gioca $R$.

Vogliamo dimostrare che, per un'opportuna scelta di $C$ e $D$, questa coppia di strategie forma un **Equilibrio di Nash Bayesiano**, ovvero che la strategia di Anne è la **Risposta Ottima (Best Response)** alla strategia di Brian e viceversa.

#### Verifica della Risposta Ottima di Anne
Anne conosce il proprio valore $c$, ma non conosce $d$. Per confrontare l'azione $R$ e l'azione $S$, deve calcolare il **payoff atteso** rispetto alla distribuzione di probabilità di $d \sim \mathcal{U}(0, X)$, assumendo che Brian segua la sua strategia a soglia $D$.

Poiché $d$ è distribuito uniformemente su $[0, X]$:
* Brian gioca $R$ quando $d \le D$, il che avviene con probabilità:
  $$\mathbb{P}(\text{Brian gioca } R) = \frac{D}{X}$$
* Brian gioca $S$ quando $d > D$, il che avviene con probabilità:
  $$\mathbb{P}(\text{Brian gioca } S) = 1 - \frac{D}{X}$$

Calcoliamo ora il payoff atteso di Anne per ciascuna delle sue due possibili scelte:
1. **Se Anne sceglie $R$:** ottiene $2 + c$ se Brian gioca $R$, e $0$ se Brian gioca $S$.
   $$E[u_A(R)] = (2 + c)\cdot \frac{D}{X} + 0 \cdot \left(1 - \frac{D}{X}\right) = (2 + c)\frac{D}{X}$$
2. **Se Anne sceglie $S$:** ottiene $0$ se Brian gioca $R$, e $1$ se Brian gioca $S$.
   $$E[u_A(S)] = 0 \cdot \frac{D}{X} + 1 \cdot \left(1 - \frac{D}{X}\right) = 1 - \frac{D}{X}$$

Anne sceglierà $R$ se e solo se il payoff atteso di $R$ supera quello di $S$:
$$(2 + c)\frac{D}{X} > 1 - \frac{D}{X}$$

Riordiniamo i termini per isolare $c$:
$$2\frac{D}{X} + c\frac{D}{X} > 1 - \frac{D}{X}$$
$$c\frac{D}{X} > 1 - 3\frac{D}{X}$$
Dividendo entrambi i membri per $\frac{D}{X}$ (supposto positivo):
$$c > \frac{X}{D} - 3$$

Questo risultato conferma esattamente la struttura a soglia ipotizzata per Anne! La sua risposta ottima consiste proprio nel giocare $R$ quando $c > C$, a patto che la soglia $C$ soddisfi la condizione:
$$C = \frac{X}{D} - 3$$

#### Simmetria e calcolo delle soglie
Per perfetta simmetria del gioco, ripetendo lo stesso ragionamento dal punto di vista di Brian si ottiene la condizione analoga per la sua soglia $D$:
$$D = \frac{X}{C} - 3$$

*Nota: Passaggio integrato con chiarezza didattica per completare i calcoli della simmetria, dell'equazione di secondo grado e del limite tramite sviluppo di Taylor mostrati dal docente sulle slide.*

Affinché entrambe le condizioni siano soddisfatte contemporaneamente (consistenza dell'equilibrio), per simmetria poniamo $C = D$, ottenendo un'equazione di secondo grado in $C$:
$$C = \frac{X}{C} - 3 \implies C^2 + 3C - X = 0$$

Risolvendo rispetto a $C$ e selezionando la radice positiva (poiché la soglia deve appartenere all'intervallo $(0, X)$):
$$C = \frac{-3 + \sqrt{9 + 4X}}{2}$$

#### Passaggio al limite per $X \to 0$
Chiediamoci ora con quale probabilità (vista dall'esterno, prima che $c$ venga estratto) Anne sceglierà di giocare $R$. Anne gioca $R$ se $c > C$, quindi:
$$\mathbb{P}(\text{Anne gioca } R) = 1 - \frac{C}{X} = 1 - \frac{-3 + \sqrt{9 + 4X}}{2X} = \frac{2X + 3 - \sqrt{9 + 4X}}{2X}$$

Cosa succede quando l'incertezza scompare, cioè quando $X \to 0^+$? Per calcolare il limite, utilizziamo lo sviluppo di Taylor al primo ordine (equivalente asintotico) di $\sqrt{9 + 4X} = 3\sqrt{1 + \frac{4X}{9}}$ intorno a $X = 0$:
$$\sqrt{9 + 4X} = 3 \left(1 + \frac{1}{2}\cdot \frac{4X}{9} + o(X)\right) = 3 + \frac{2}{3}X + o(X)$$

Sostituendo nell'espressione della probabilità di Anne:
$$\mathbb{P}(\text{Anne gioca } R) = \frac{2X + 3 - \left(3 + \frac{2}{3}X + o(X)\right)}{2X} = \frac{\frac{4}{3}X + o(X)}{2X} \xrightarrow{X \to 0^+} \frac{4/3}{2} = \frac{2}{3}$$

Analogamente, la probabilità che Brian giochi $R$ (cioè $d \le D$) è $\frac{D}{X} = \frac{C}{X} = 1 - \mathbb{P}(\text{Anne gioca } R)$, che per $X \to 0^+$ converge a:
$$\mathbb{P}(\text{Brian gioca } R) \xrightarrow{X \to 0^+} 1 - \frac{2}{3} = \frac{1}{3}$$

> **Concetto Chiave:** Quando il rumore $X$ tende a zero, il gioco bayesiano converge al gioco statico classico. Oltre agli equilibri puri certi $(0,0)$ e $(1,1)$, il punto di bilanciamento determinato dalle soglie $C$ e $D$ converge esattamente all'**Equilibrio di Nash Misto** $\left(\frac{2}{3}, \frac{1}{3}\right)$.

---

### Significato Concettuale e Filosofico dell'Equilibrio Misto

Questo risultato matematico ci fornisce una chiave di lettura fondamentale per sciogliere un dubbio molto comune sull'utilità pratica delle strategie miste: *"Che senso ha dire che in un'unica partita un giocatore sceglie un'azione con probabilità $\frac{2}{3}$?"*.

* **Non è solo un lancio di dadi né una frequenza su partite ripetute:** L'equilibrio misto non va interpretato forzatamente come un giocatore che randomizza in modo artificiale o che ripete il gioco $N$ volte scegliendo un'azione i $\frac{2}{3}$ delle volte.
* **Conseguenza di informazione incompleta o imperfetta:** L'equilibrio misto emerge naturalmente dall'incertezza sull'avversario. In un gioco simultaneo a **Informazione Imperfetta (Imperfect Information)** non so quale mossa giocherà l'altro; in un gioco a **Informazione Incompleta** non conosco perfettamente il suo tipo. Come abbiamo visto, al limite $X \to 0$ le due visioni coincidono.
* **Nascondere il proprio tipo (esempio del Pari e Dispari):** In giochi competitivi e simmetrici come *Pari e Dispari (Odd-Even game)*, giocare 50/50 non serve a "tirare a indovinare", ma a **non rivelare il proprio tipo** all'avversario: se diventassi prevedibile rivelando la mia inclinazione, otterrei un risultato peggiore.
* **Bilanciamento di forze interne (nella Battaglia dei Sessi):** In una singola esecuzione (*one-shot*) della Battaglia dei Sessi, i pesi $\frac{2}{3}$ e $\frac{1}{3}$ rappresentano una tensione interna tra **egoismo** e **generosità/coordinamento**. Poiché i payoff premiano di più il proprio film preferito ($2$ contro $1$), la natura di ciascun giocatore lo spinge verso la scelta egoistica, ma la necessità di coordinarsi con il partner lo frena. Il valore $\frac{2}{3}$ verso sé stessi e $\frac{1}{3}$ verso il partner misura esattamente il punto di equilibrio tra queste due spinte opposte.

---

> [!NOTE]
> ### Note per l'Esame e Avvisi del Docente
> - **Definizione formale di strategia nei giochi Bayesiani:** È fondamentale specificare la strategia in ogni singolo dettaglio, definendo l'azione corrispondente per **tutti i possibili tipi** del giocatore. Il docente specifica che all'esame scritto, se non viene fornita la definizione completa per ciascun tipo, si perdono punti.