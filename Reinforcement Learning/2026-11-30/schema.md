# Metodi Actor-Critic e Richiami sul Policy Gradient

## Overview Didattica

Questa lezione introduce i **Metodi Actor-Critic (Actor-Critic Methods)**, un'evoluzione degli algoritmi di **Apprendimento per Rinforzo (Reinforcement Learning)** che combina i principi degli **approcci basati sul valore (value-based approaches)** e degli **approcci basati sulla policy (policy-based approaches)** per operare efficacemente in problemi reali su larga scala.

La lezione si apre con un richiamo alle motivazioni che rendono vantaggiosi i metodi policy-based rispetto alla sola stima delle **funzioni valore (value functions)** $V$ e $Q$:
* **Semplicità di modellazione:** in diversi scenari risulta molto più diretto rappresentare la policy piuttosto che approssimare la complessità delle funzioni $V$ o $Q$.
* **Apprendimento di policy stocastiche:** agire in modo *greedy* su $Q$ conduce esclusivamente a **policy deterministiche (deterministic policies)**, anche in ambienti stocastici. I metodi policy-based consentono invece di derivare **policy stocastiche (stochastic policies)** ottime, indispensabili in **ambienti parzialmente osservabili (partially observable settings)** o quando l'uso di **feature (features)** e modelli complessi (come il *deep learning*) per scalare il problema provoca una perdita di informazioni sullo stato reale, rendendo di fatto il problema parzialmente osservabile e facendo decadere le garanzie teoriche di convergenza.

Viene inoltre ripreso il quadro operativo dell'**approssimazione di funzione (function approximation)**: analogamente all'aggiornamento dei pesi $w$ per la stima di $V$ o $Q$, nei metodi policy-based si modella una **policy parametrica (parameterized policy)** dipendente dai parametri $\theta$, aggiornandoli tramite **ascesa del gradiente (gradient ascent)** su una funzione di costo da massimizzare, in base a un **passo di apprendimento (step size)** fissato come iperparametro.

* **Concetto Chiave — Teorema del Gradiente della Policy (Policy Gradient Theorem):** costituisce il risultato teorico fondamentale su cui si basano sia l'algoritmo **REINFORCE** (un approccio di tipo **Monte Carlo** che sfrutta il ritorno $G_t$ raccolto a fine episodio), sia le diverse formulazioni dei metodi Actor-Critic. La sua importanza risiede nella capacità di trasformare un'equazione puramente teorica in una regola di aggiornamento calcolabile direttamente dai dati empirici raccolti dall'ambiente.
* **Struttura e requisiti della policy:** una policy probabilistica (come la funzione **Softmax**, analoga a quella vista nel *gradient bandit ascent*) deve assegnare a ogni azione una probabilità compresa tra $0$ e $1$ con somma unitaria, ma il requisito fondamentale per poter applicare questi metodi di ottimizzazione è che la funzione di policy sia **differenziabile (differentiable)** rispetto ai parametri $\theta$.

---

### Richiamo sui Metodi Policy-Based e Motivazioni

I metodi *Actor-Critic* rappresentano un'evoluzione naturale degli approcci *basati sulla Policy (Policy-Based Methods)* e permettono di combinare in un unico schema tutto ciò che si è visto sia nell'ambito *Value-Based* sia in quello *Policy-Based*. In generale, quando affrontiamo problemi reali su larga scala, utilizziamo tecniche di *Approssimazione di Funzione (Function Approximation)*, in cui cerchiamo di approssimare le funzioni di valore ($V$ o $Q$) oppure direttamente la *Policy* ($\pi$).

#### Perché scegliere approcci Policy-Based rispetto ai Value-Based?

Prima di introdurre l'Actor-Critic, è utile richiamare i motivi principali per cui conviene affidarsi a metodi *Policy-Based*:

* **Semplicità di rappresentazione:** In alcuni scenari, scrivere e parametrizzare direttamente la policy $\pi$ è molto più semplice rispetto a gestire la complessità associata alla stima di $V(s)$ o $Q(s,a)$.
* **Necessità di Policy Stocastiche:** Nei metodi *Value-Based*, l'azione viene tipicamente scelta in modo *greedy* rispetto a $Q$: questo porta a ottenere una policy ottimale **deterministica** (anche quando l'ambiente è stocastico). I metodi *Policy-Based*, invece, possono convergere a una **policy ottimale stocastica**, indispensabile in determinati contesti.
* **Osservabilità Parziale e Aliased Features:** Esistono problemi intrinsecamente *parzialmente osservabili (Partially Observable)* — come il Texas Hold'em — in cui una policy stocastica è necessaria. Tuttavia, questo accade anche quando partiamo da uno scenario *completamente osservabile (Fully Observable)*: per scalare su problemi complessi, rappresentiamo lo stato tramite *feature* (ad esempio con il Deep Learning). Attraverso la "lente delle feature" possiamo perdere parte dell'informazione originale, trasformando di fatto il problema in parzialmente osservabile e perdendo le garanzie di convergenza classiche. In queste condizioni, una policy stocastica è molto più ragionevole ed efficace.

---

#### Parametrizzazione della Policy e Teorema del Gradiente

Il contesto operativo è analogo a quello visto per l'approssimazione della funzione valore, ma con una notazione dedicata per distinguere i due oggetti:
* Nell'approssimazione di $V$ o $Q$, i parametri vengono indicati con $w$.
* Nei metodi *Policy-Based*, la policy è direttamente parametrizzata da un vettore di parametri $\theta$, indicato come $\pi(a \mid s, \theta)$.

Il processo di apprendimento si basa sull'*Ascesa del Gradiente (Gradient Ascent)* rispetto a una funzione obiettivo $J(\theta)$ da massimizzare: raccogliamo esperienza dall'ambiente, stimiamo il gradiente di $J(\theta)$ e aggiorniamo i parametri $\theta$ in quella direzione usando un *passo di apprendimento (Step Size)* $\alpha$, che resta un iperparametro da tarare.

> **Concetto Chiave — Teorema del Gradiente della Policy (Policy Gradient Theorem):**
> Questo teorema fondamentale permette di passare da un'equazione teorica (difficile da calcolare direttamente perché dipende dalle dinamiche incognite dell'ambiente) a un'espressione che sfrutta direttamente i dati raccolti dall'esperienza reale (i ritorni $G_t$ e la policy nota $\pi$). Tutti gli algoritmi *Policy-Based* e *Actor-Critic* si basano su diverse manipolazioni di questo teorema, la cui formula operativa sfrutta la derivata del logaritmo della policy, $\nabla_\theta \ln \pi(A_t \mid S_t, \theta)$.

Affinché tutto questo meccanismo matematico funzioni, la funzione di policy $\pi(a \mid s, \theta)$ deve rispettare due condizioni:
1. **Essere una distribuzione di probabilità valida:** per ogni stato e azione, $0 \le \pi(a \mid s, \theta) \le 1$ e $\sum_a \pi(a \mid s, \theta) = 1$.
2. **Concetto Chiave — Differenziabilità:** La policy $\pi$ *deve* essere differenziabile rispetto a $\theta$. Se non fossimo in grado di calcolare $\nabla_\theta \ln \pi(a \mid s, \theta)$, l'intero apparato di aggiornamento non potrebbe funzionare.

In pratica esistono molte parametrizzazioni possibili (ad esempio la *Gaussian Policy*, molto usata per azioni continue), ma per gli scopi del corso utilizzeremo la **Softmax Policy** (già incontrata nei metodi *Gradient Bandit Ascent*), che è semplice ed efficace per azioni discrete.

---

#### L'esempio del Corridoio (Short Corridor)

Per analizzare il comportamento di questi algoritmi, il docente utilizza un esempio ricorrente: un corridoio lineare composto da $4$ stati:
* Uno stato iniziale (stato 1), due stati intermedi (stato 2 e stato 3) e uno stato obiettivo (*Goal*).
* Ogni passo comporta una ricompensa pari a $-1$ (vogliamo raggiungere il goal nel minor numero di passi possibile).
* **La particolarità dello stato 2:** le azioni sono invertite dall'ambiente. Se ci si trova nello stato 2 e si sceglie *Destra*, l'ambiente spinge a *Sinistra* (tornando allo stato 1); se si sceglie *Sinistra*, l'ambiente spinge a *Destra* (avanzando verso lo stato 3).
* L'agente non osserva direttamente l'identificativo dello stato, ma usa delle *feature* locali che rendono gli stati indistinguibili rispetto alla scelta dell'azione.

In questo scenario, una **policy deterministica fallisce** sempre:
* Se sceglie sempre *Destra*, oscilla all'infinito tra stato 1 e stato 2 senza mai raggiungere il goal.
* Se sceglie sempre *Sinistra*, resta bloccata contro il muro iniziale nello stato 1.

Serve dunque una **policy stocastica** che permetta, con una certa probabilità, di avanzare nonostante l'inversione delle azioni (nelle simulazioni si parte tipicamente da una parametrizzazione iniziale che assegna una probabilità molto bassa di andare a destra).

---

### L'Algoritmo REINFORCE

#### Struttura Monte Carlo e Regola di Aggiornamento

**REINFORCE** è l'algoritmo classico di *Monte Carlo Policy Gradient*. Dato un iperparametro $\alpha > 0$ e una parametrizzazione differenziabile $\pi(a \mid s, \theta)$, l'algoritmo procede per episodi:

1. **Generazione dell'episodio:** Si esegue un intero episodio seguendo la policy corrente $\pi(\cdot \mid \cdot, \theta)$, raccogliendo la sequenza $S_0, A_0, R_1, \dots, S_{T-1}, A_{T-1}, R_T$.
2. **Ciclo sugli istanti temporali:** Solo al termine dell'episodio, per ogni passo $t = 0, 1, \dots, T-1$:
   * Si calcola il *ritorno (Return)* $G_t$ ottenuto dallo step $t$ fino alla fine dell'episodio.
   * Si aggiornano i parametri della policy tramite ascesa del gradiente:

$$\theta \leftarrow \theta + \alpha \gamma^t G_t \nabla_\theta \ln \pi(A_t \mid S_t, \theta)$$

> **Concetto Chiave — Ordine di esecuzione in Monte Carlo:**
> Poiché REINFORCE utilizza il ritorno completo $G_t$, ci troviamo in un contesto **Monte Carlo**. Il ciclo esterno deve *prima* generare l'intero episodio fino allo stato terminale $T$, e *solo dopo* è possibile calcolare i ritorni $G_t$ e aggiornare i parametri $\theta$. Eseguire gli aggiornamenti prima della fine dell'episodio in un algoritmo Monte Carlo è un errore concettuale grave. Inoltre, un singolo episodio genera tanti punti dato quanti sono i passi $t$ compiuti (in versione *every-visit*), permettendo di effettuare molteplici aggiornamenti per episodio.

---

#### Il Fattore di Normalizzazione $\gamma^t$

Nella regola di aggiornamento appena scritta compare il termine $\gamma^t$ davanti a $G_t$. Qual è la sua funzione?

L'azione $A_t$ scelta all'istante $t$ non influenza le ricompense ottenute prima di $t$, ma impatta solo la porzione di ritorno futura a partire da quell'istante in poi. Nel calcolo esatto dell'obiettivo scontato a partire da $t=0$, l'effetto dell'azione $A_t$ è pesato dal fattore di sconto $\gamma^t$.

* Senza $\gamma^t$, non si normalizza correttamente l'effetto dell'azione rispetto al momento in cui viene eseguita (*Credit Assignment*).
* In alcune implementazioni o pseudocodici in letteratura il fattore $\gamma^t$ viene omesso e l'algoritmo continua empiricamente a funzionare; tuttavia, la formulazione matematicamente rigorosa derivata dal teorema del gradiente richiede di includere $\gamma^t$.

---

### Il Problema della Varianza e l'Utilizzo della Baseline

#### Perché Monte Carlo soffre di Alta Varianza

Come tutti i metodi Monte Carlo, REINFORCE soffre di **alta varianza**: il ritorno $G_t$ è la somma di molte ricompense casuali raccolte lungo l'intero episodio, il che accumula rumore da un passo all'altro.

Nell'esempio del corridoio, consideriamo una policy che sceglie *Destra* con il $50\%$ di probabilità e *Sinistra* con il $50\%$:
* Il valore atteso nello stato iniziale è $v_\pi(s_1) = -12$.
* Simulando $20.000$ episodi, osserviamo un'enorme dispersione nei ritorni effettivamente campionati: negli episodi molto fortunati l'agente raggiunge il goal nel minimo numero di passi possibile ($G_0 = -3$, cioè destra, poi sinistra nello stato 2 dove viene spinto a destra, poi destra verso il goal), mentre negli episodi sfortunati può impiegare fino a $60$ passi ($G_0 = -60$).

Usare direttamente $G_t$ per aggiornare $\theta$ introduce dunque una fortissima variabilità nelle stime del gradiente.

---

#### REINFORCE con Baseline

Per ridurre drasticamente la varianza senza introdurre bias nella direzione attesa del gradiente, si introduce una **Baseline** $b(S_t)$, tipicamente scelta come una stima della funzione valore di stato $\hat{v}(S_t, w)$.

L'idea intuitiva è semplice: invece di aggiornare la policy in base al valore assoluto di $G_t$, valutiamo la differenza tra quanto ottenuto e quanto ci aspettavamo di ottenere in quello stato, ovvero $G_t - \hat{v}(S_t, w)$:
* Se $G_t > \hat{v}(S_t, w)$ (abbiamo ottenuto *più* del previsto), spostiamo i parametri nella direzione del gradiente per sfruttare maggiormente quell'azione.
* Se $G_t < \hat{v}(S_t, w)$ (abbiamo ottenuto *meno* del previsto), spingiamo i parametri nella direzione opposta.

Questo riduce enormemente la varianza dello stimatore: a parità di algoritmo, REINFORCE con baseline raggiunge la stessa ottimalità di REINFORCE standard impiegando circa un decimo ($1/10$) degli episodi.

Tuttavia, questa efficacia ha un costo in termini di complessità algoritmica. Nei metodi *Policy-Based* puri la funzione $V$ non esiste; per usarla come baseline dobbiamo aggiungere uno stimatore parametrico $\hat{v}(s, w)$ (differenziabile rispetto a $w$) e un secondo passo di apprendimento $\alpha^w$ accanto ad $\alpha^\theta$:

1. Generiamo l'intero episodio seguendo $\pi(\cdot \mid \cdot, \theta)$.
2. Per ogni passo $t = 0, \dots, T-1$:
   * Calcoliamo il ritorno $G_t$ e lo scarto $\delta = G_t - \hat{v}(S_t, w)$.
   * Aggiorniamo i parametri della baseline (stima di $V$):
     $$w \leftarrow w + \alpha^w \delta \nabla_w \hat{v}(S_t, w)$$
   * Aggiorniamo i parametri della policy:
     $$\theta \leftarrow \theta + \alpha^\theta \gamma^t \delta \nabla_\theta \ln \pi(A_t \mid S_t, \theta)$$

```mermaid
flowchart TD
    A["Inizio Episodio con policy pi(a|s, theta)"] --> B["Generazione completa dell'episodio fino a T"]
    B --> C["Ciclo per ogni step t = 0, ..., T-1"]
    C --> D["Calcolo del ritorno Monte Carlo G_t"]
    D --> E["Calcolo scarto rispetto alla Baseline: delta = G_t - v_hat(S_t, w)"]
    E --> F["Aggiornamento parametri Baseline w usando delta"]
    E --> G["Aggiornamento parametri Policy theta usando delta e gamma^t"]
    F --> H{"Fine passi dell'episodio?"}
    G --> H
    H -- "No" --> C
    H -- "Sì" --> A

    accTitle: Flusso operativo di REINFORCE con Baseline
    accDescr: Diagramma di flusso che mostra la struttura Monte Carlo di REINFORCE con Baseline, evidenziando la generazione completa dell'episodio prima dell'aggiornamento di w e theta.

    style B fill:#fef3c7,stroke:#d97706,stroke-width:2px
    style D fill:#e0f2fe,stroke:#0284c7,stroke-width:2px
    style F fill:#dcfce7,stroke:#16a34a,stroke-width:2px
    style G fill:#dcfce7,stroke:#16a34a,stroke-width:2px
```

---

#### REINFORCE con Baseline è un metodo Actor-Critic?

Vedendo lavorare insieme una parametrizzazione della policy $\pi(\cdot \mid \cdot, \theta)$ e una stima della funzione valore $\hat{v}(\cdot, w)$, verrebbe spontaneo pensare che REINFORCE con Baseline sia già un metodo *Actor-Critic*.

> **Concetto Chiave — Perché REINFORCE con Baseline NON è Actor-Critic:**
> La risposta è **NO**: secondo la letteratura di riferimento, REINFORCE con Baseline rimane un metodo **puramente Policy-Based (Monte Carlo)** e **non** è un metodo Actor-Critic.
> La ragione è che **non c'è alcun *Bootstrapping***: sia la stima $\hat{v}(S_t, w)$ sia l'aggiornamento della policy $\theta$ si basano esclusivamente sul ritorno reale completo $G_t$ di Monte Carlo, e non su una stima costruita a partire da un'altra stima (come accade invece nei metodi *Temporal Difference*, TD). Solo quando introdurremo il *Bootstrapping* per aggiornare la policy parleremo propriamente di *Actor-Critic*.

---

#### Limiti Aperti e Transizione verso TD(0)

Nonostante il notevole miglioramento portato dalla baseline, REINFORCE mantiene i difetti strutturali dell'approccio Monte Carlo:
* **Attesa di fine episodio:** Dobbiamo aspettare la terminazione dell'episodio prima di poter usare l'esperienza raccolta passo dopo passo.
* **Solo task episodici:** Se è necessario attendere la fine dell'episodio per calcolare $G_t$, l'algoritmo in linea di principio funziona solo per *Episodic Tasks* e non si applica nativamente a *Continuing Tasks* (a meno di trucchi con il fattore di sconto).
* **Varianza residua:** Anche con la baseline, il ritorno $G_t$ resta una quantità Monte Carlo affetta da varianza.

Come abbiamo risolto questi limiti nei metodi *Value-Based*? Passando da Monte Carlo a **TD(0)** (introducendo cioè il *Bootstrapping*). Il passo successivo sarà applicare esattamente la stessa idea al contesto *Policy-Based*, dando vita ai metodi **Actor-Critic**.

---

### Dal Monte Carlo al passo singolo: l'idea dell'Actor-Critic

Finora, con metodi come REINFORCE (con o senza baseline), abbiamo lavorato in ottica Monte Carlo: per poter aggiornare i parametri $\theta$ della policy, dovevamo attendere la fine dell'intera traiettoria così da conoscere il ritorno completo $G_t$. Tuttavia, lungo una traiettoria completa possono accadere moltissimi eventi casuali, soprattutto quando la policy è stocastica: questa accumulazione di incertezza introduce un'elevata varianza nelle stime.

La domanda naturale è quindi: **possiamo imparare qualcosa già da un singolo passo (one-step), senza dover aspettare la fine dell'episodio?**
Se eseguiamo un solo passo e proviamo subito a trarre un'informazione di apprendimento, non stiamo inglobando tutta la variabilità dell'intera traiettoria, ma solo una piccola porzione. È esattamente lo stesso principio che ha guidato il passaggio dai metodi Monte Carlo al **TD(0)** nella stima delle funzioni valore, e costituisce l'idea fondamentale del paradigma **Actor-Critic**.

---

### I due componenti: Attore (Actor) e Critico (Critic)

L'architettura Actor-Critic prende il nome dalla separazione netta dei ruoli tra due componenti distinti, che collaborano per risolvere il problema di apprendimento per rinforzo:

* **Attore (Actor)**: rappresenta la policy $\pi_\theta$, parametrizzata dal vettore $\theta$. È il componente che risolve il **problema di controllo (control problem)**: interagisce direttamente con l'ambiente selezionando le azioni e cerca di migliorare progressivamente il proprio comportamento per massimizzare il risultato.
* **Critico (Critic)**: non agisce sull'ambiente ("sta seduto in panchina" a osservare). Risolve invece il **problema di predizione (prediction problem)**: osserva ciò che accade durante l'interazione, cerca di capire se la policy attuale stia facendo bene o male e fornisce un feedback all'attore affinché possa correggersi e migliorare nel tempo.

Per comprendere quanto sia buona la policy corrente, il critico deve necessariamente stimare una funzione valore ($V$ o $Q$) mediante un **approssimatore di funzione (function approximator)**, parametrizzato da un vettore $w$. In altre parole, l'Actor-Critic riutilizza tutto l'apparato di *Value Function Approximation* visto in precedenza, affiancandolo all'ottimizzazione della policy.

Una metafora intuitiva è quella sportiva tra **giocatore (player)** e **allenatore (coach)**: l'attore è il giocatore in campo che compie le azioni, mentre il critico è l'allenatore che osserva la partita, valuta le giocate e suggerisce all'attore come aggiustare il tiro.

```mermaid
flowchart LR
    accTitle: Architettura e flusso di interazione Actor-Critic
    accDescr: Schema che illustra il ciclo di interazione tra Attore, Ambiente e Critico, evidenziando come entrambi i componenti vengano aggiornati tramite l'errore TD.
    Env["Ambiente"]
    Actor["Attore (Policy con parametri theta)"]
    Critic["Critico (Funzione Valore con parametri w)"]
    Delta["Errore TD (delta)"]

    Actor -->|"Azione"| Env
    Env -->|"Nuovo stato e Ricompensa"| Critic
    Env -->|"Nuovo stato"| Actor
    Critic -->|"Calcola"| Delta
    Delta -->|"Aggiorna w (Predizione)"| Critic
    Delta -->|"Fornisce feedback per theta (Controllo)"| Actor

    style Actor fill:#dbeafe,stroke:#2563eb,stroke-width:2px
    style Critic fill:#dcfce7,stroke:#16a34a,stroke-width:2px
```

---

### Il ruolo del Bootstrapping e la riduzione della varianza

#### Perché REINFORCE con baseline non è un Actor-Critic

Anche in REINFORCE con baseline abbiamo due componenti: la policy $\pi_\theta$ e una stima della funzione valore $\hat{v}(S_t, w)$ usata come baseline. Tuttavia, la letteratura **non** classifica REINFORCE con baseline come un approccio Actor-Critic.

> **Concetto Chiave — Il Bootstrapping come elemento distintivo**
> In REINFORCE con baseline, l'aggiornamento della policy utilizza il ritorno reale $G_t$ raccolto fino alla fine dell'episodio: la funzione valore approssimata $\hat{v}(S_t, w)$ funge solo da baseline per centrare gli aggiornamenti, ma non viene usata per stimare i ritorni futuri.
> Nell'**Actor-Critic**, invece, sostituiamo $G_t$ con il **bersaglio TD(0) (TD(0) target)**, ossia la nostra migliore stima del ritorno $G_t$ disponibile dopo un singolo passo:
> $$R_{t+1} + \gamma \hat{v}(S_{t+1}, w)$$
> dove $\gamma$ è il **fattore di sconto (discount factor)**. L'aggiornamento si basa quindi sull'**errore TD (TD error)** $\delta_t$:
> $$\delta_t = R_{t+1} + \gamma \hat{v}(S_{t+1}, w) - \hat{v}(S_t, w)$$
> Poiché aggiorniamo la stima corrente $\hat{v}(S_t, w)$ utilizzando un'altra stima della stessa quantità ($\hat{v}(S_{t+1}, w)$), stiamo effettuando **bootstrapping**. È esattamente la presenza del bootstrapping a definire un metodo Actor-Critic.

Sebbene in linea di principio si potrebbe usare una tabella per $V$, questi approcci sono pensati per problemi su larga scala, motivo per cui si ricorre sempre a una funzione approssimata $\hat{v}(s, w)$.

#### Impatto sulla varianza e frequenza degli aggiornamenti

Confrontando empiricamente gli aggiornamenti su un problema semplice come il corridoio:
* Nel caso di **Monte Carlo con baseline**, il segnale usato per l'aggiornamento ($G_t - \hat{v}(S_t, w)$) viene spostato dalla baseline attorno allo zero (per un confronto equo), ma mostra comunque un'ampia dispersione dei valori dovuta all'accumulo di casualità lungo l'intera traiettoria.
* Nel caso di **TD(0) / Actor-Critic**, i segnali raccolti passo dopo passo (anch'essi centrati attorno allo zero dopo alcuni passi) presentano una variabilità drasticamente inferiore.

È importante non confondersi sul numero di aggiornamenti effettuati: in un episodio di durata $T$, il numero totale di aggiornamenti del gradiente su $\theta$ è comunque pari a $T$ in entrambi i metodi. La differenza è che Monte Carlo attende la fine dell'episodio per eseguire un ciclo di $T$ aggiornamenti tutti insieme, mentre l'Actor-Critic esegue ciascuno dei $T$ aggiornamenti **lungo il cammino**, subito dopo ogni singolo passo, beneficiando di una varianza molto minore.

---

### L'algoritmo One-Step Actor-Critic

La versione base di questo paradigma è chiamata **One-Step Actor-Critic** (poiché usa aggiornamenti a un solo passo; esistono poi varianti multi-step).

#### Struttura e componenti richiesti
L'algoritmo mantiene una complessità implementativa analoga a REINFORCE con baseline e richiede:
* **Due approssimatori di funzione differenziabili**:
  * Uno per la policy $\pi(a \mid s, \theta)$ (ad esempio una parametrizzazione softmax).
  * Uno per la funzione valore $\hat{v}(s, w)$ (ad esempio un'approssimazione lineare oppure una rete neurale / deep learning).
* **Due step size (tassi di apprendimento) disaccoppiati**: $\alpha_\theta$ per la velocità di aggiornamento dell'attore e $\alpha_w$ per quella del critico.

#### Logica dell'aggiornamento passo-passo
A differenza di REINFORCE, non si genera l'intera traiettoria prima di imparare. Ad ogni singolo passo temporale $t$ nell'ambiente (in cui dallo stato $S_t$ si sceglie l'azione $A_t \sim \pi(\cdot \mid S_t, \theta)$ e si osservano la ricompensa $R_{t+1}$ e il nuovo stato $S_{t+1}$):

1. Si calcola l'**errore TD** $\delta_t$:
   $$\delta_t = R_{t+1} + \gamma \hat{v}(S_{t+1}, w) - \hat{v}(S_t, w)$$
2. **Aggiornamento del Critico (Predizione)**: si aggiornano i parametri $w$ usando $\delta_t$ tramite un passo di **semi-gradiente (semi-gradient)** (chiamato così perché, come visto per TD(0) con approssimazione di funzione, non corrisponde al vero gradiente della funzione obiettivo).
3. **Aggiornamento dell'Attore (Controllo)**: si aggiornano i parametri $\theta$ utilizzando lo **stesso** $\delta_t$.

In questo modo, l'attore non si basa solo sulla ricompensa immediata raccolta in quel passo, ma sfrutta l'intera valutazione fornita dal critico tramite $\delta_t$: è come se il critico calcolasse $\delta_t$ e lo passasse all'attore per guidarne il miglioramento.

---

### Dinamica di apprendimento e scelta degli step size ($\alpha_\theta$ e $\alpha_w$)

Poiché l'attore dipende dal feedback del critico, la qualità dell'apprendimento è fortemente legata a quanto il critico sia accurato. Riprendendo l'analogia sportiva: se un allenatore non capisce il gioco e dà suggerimenti sbagliati, il giocatore non migliorerà.

* Se all'inizio il critico non ha ancora appreso nulla (ad esempio, le stime $\hat{v}(S_1), \hat{v}(S_2), \hat{v}(S_3)$ nel corridoio partono tutte da zero), l'attore non mostra grandi miglioramenti finché il critico non inizia a formarsi una buona stima del valore degli stati.
* Nella pratica, utilizzando lo stesso segnale $\delta_t$, critico e attore apprendono e migliorano insieme progressivamente.

> **Concetto Chiave — Regola pratica per il tuning di $\alpha_\theta$ e $\alpha_w$**
> Nel calibrare gli iperparametri $\alpha_\theta$ e $\alpha_w$, bisogna evitare che l'attore aggiorni i propri parametri troppo velocemente rispetto al critico.
> Se l'attore è troppo veloce ($\alpha_\theta$ troppo alto rispetto ad $\alpha_w$), il critico non riesce a stargli dietro: le stime di $\hat{v}$ diventano inadeguate o obsolete, l'attore riceve feedback di scarsa qualità e l'apprendimento può diventare instabile fino a non convergere più.
> **Linea guida:** non rendere mai il critico più lento dell'attore (o, equivalentemente, fare in modo che l'attore non sia mai più veloce del critico). Nella pratica si scelgono spesso valori simili tra loro, mantenendo però il critico almeno veloce quanto l'attore.

---

### Confronto pratico e fondamento teorico

#### Quando usare One-Step Actor-Critic rispetto a REINFORCE
* **Traiettorie brevi** (es. corridoio a 3 stati): le prestazioni di One-Step Actor-Critic e REINFORCE con baseline risultano piuttosto simili.
* **Traiettorie lunghe** (es. corridoio a 6 stati): One-Step Actor-Critic diventa nettamente più efficace, perché non deve aspettare segnali molto lontani nel futuro per iniziare a correggere la policy.
* **Task continui (episodi che non terminano)**: l'uso di One-Step Actor-Critic diventa **obbligatorio**, poiché un metodo Monte Carlo come REINFORCE richiederebbe la fine dell'episodio, che non viene mai raggiunta.

#### Il filo conduttore teorico
Tutto ciò che è stato costruito finora poggia sul **Teorema del Gradiente della Policy (Policy Gradient Theorem)**, il cui obiettivo è aggiornare $\theta$ lungo una direzione proporzionale al gradiente $\nabla J(\theta)$ della funzione di costo/obiettivo associata alla massimizzazione del ritorno atteso.
Se inizialmente l'ambizione dei metodi *policy-based* puri (come REINFORCE base) era quella di evitare del tutto la stima di una funzione valore, l'evoluzione verso REINFORCE con baseline e poi verso **Actor-Critic** ha progressivamente reintrodotto e sfruttato appieno il meccanismo di approssimazione di $V$ (o $Q$) per ottenere aggiornamenti più stabili, frequenti e a varianza ridotta.

---

### Approcci Avanzati di Actor-Critic

Riprendendo il percorso fatto finora, siamo partiti dall'aggiornamento dei parametri della politica basato sui ritorni $G$ (stile Monte Carlo o con baseline basata su $V$) fino ad arrivare a stimare direttamente le funzioni di valore. Ci chiediamo quindi: cosa succede se proviamo a utilizzare direttamente una stima della funzione di qualità delle azioni, la Q-function ($Q$), invece della funzione di valore dello stato ($V$)?

#### Actor-Critic con Q-Critic (Q-Actor-Critic)

In questo secondo approccio, che chiamiamo **Actor-Critic con Q-Critic**, modifichiamo la struttura in modo che il critico cerchi di stimare direttamente $Q(s, a)$ anziché $V(s)$.

*   L'**Attore (colore blu)** continua a occuparsi del problema di controllo, aggiornando i parametri della politica $\theta$.
*   Il **Critico (colore verde)** si muove in uno stile simile a SARSA (State-Action-Reward-State-Action) o a un TD(0) (Temporal Difference) di controllo, stimando direttamente $Q$.

A differenza dei metodi visti in precedenza, in questo schema ci impegniamo a scegliere l'azione successiva $A'$ prima di effettuare gli aggiornamenti dei parametri (sia per i pesi del critico $W$ che per quelli dell'attore $\theta$), proprio come in SARSA. 

Osservazione empirica: all'atto pratico, questo approccio con $Q$ non mostra differenze di rendimento macroscopiche rispetto ai metodi basati su $V$ a un solo passo (*one-step*), ma ci spinge a valutare l'introduzione di una baseline per ridurre la varianza.

---

### La Funzione di Vantaggio (Advantage Function)

Nel tentativo di introdurre una baseline basata su $V$ per il nostro critico basato su $Q$, ci scontriamo con un aumento della complessità computazionale: dobbiamo gestire contemporaneamente sia un estimatore per $Q$ che un estimatore per $V$. Tuttavia, questa combinazione naturale dà vita a un concetto fondamentale che avremmo potuto introdurre anche prima nel corso: la **Funzione di Vantaggio (Advantage Function)**.

La funzione di vantaggio, dipendente dalla politica $\pi$, si definisce come:
$$A^{\pi}(s, a) = Q^{\pi}(s, a) - V^{\pi}(s)(s)$$

**Interpretazione intuitiva:** 
Mentre seguiamo una determinata politica $\pi$, la funzione di vantaggio ci permette di valutare cosa accadrebbe se prendessimo un'azione diversa $a$ rispetto a quella normalmente suggerita dalla politica ($a = \pi(s)$). Ci dice, in sostanza, se deviare dalla politica ci offre un "vantaggio" oppure no.

*   **Se la politica $\pi$ è ottimale ($\pi = \star$):** La funzione di vantaggio sarà pari a zero per tutte le azioni ottimali, e negativa per le azioni sub-ottimali. Non esiste alcuna azione che possa offrire un vantaggio rispetto a una scelta già ottimale.

```mermaid
flowchart TD
    A["Politica Corrente pi"] --> B["Stato S"]
    B --> C["Q(s, a): Valore di un'azione specifica"]
    B --> D["V(s): Valore atteso dello stato"]
    C --> E["Advantage Function A(s, a) = Q(s, a) - V(s)"]
    D --> E
    E --> F{"A(s, a) > 0?"}
    F -->|Sì| G["Azione migliore della media"]
    F -->|No| H["Azione peggiore o uguale"]

    style A fill:#4169E1,stroke:#000000,stroke-width:2px
    style B fill:#FFA500,stroke:#000000,stroke-width:2px
    style C fill:#32CD32,stroke:#000000,stroke-width:2px
    style D fill:#32CD32,stroke:#000000,stroke-width:2px
    style E fill:#9370DB,stroke:#000000,stroke-width:2px
    style F fill:#FFD700,stroke:#000000,stroke-width:2px
    style G fill:#32CD32,stroke:#000000,stroke-width:2px
    style H fill:#FF4500,stroke:#000000,stroke-width:2px
```

---

### Perchè serve una Baseline? (Il punto di vista dell'Ottimizzazione)

Anche se l'uso di una baseline viene spesso motivato con la riduzione della varianza (tipica dei metodi Monte Carlo), c'è una ragione più profonda legata al **gradiente della discesa/salita (Gradient Descent/Ascent)**.

Immagina di applicare la discesa del gradiente in un problema di deep learning: se ricevi continuamente ricompense positive, l'algoritmo continuerà a spingere i parametri sempre di più nella stessa direzione. Tuttavia, accumulare aggiornamenti in un'unica direzione senza correzioni può portare fuori strada. 
La baseline agisce come un punto di riferimento per "girare il volante": ci dice se ci stiamo muovendo davvero nel verso giusto o se il guadagno ottenuto è semplicemente dovuto alla casualità o a una tendenza generale, aiutandoci a correggere la traiettoria dei nostri iperparametri.

---

### Advantage Actor-Critic (A2C)

Utilizzando direttamente la funzione di vantaggio complessa ($Q$ e $V$ insieme), ci troviamo a gestire tre diversi approssimatori (uno per la politica, uno per $Q$, uno per $V$). Per semplificare, i ricercatori hanno sfruttato un'importante equivalenza matematica: l'errore di differenza temporale atteso (**Expected TD Error**, $\delta$) coincide proprio con la funzione di vantaggio.

Ricordiamo la definizione dell'errore TD ($\delta$):
$$\delta_t = R_{t+1} + \gamma V(S_{t+1}) - V(S_t)$$

Sfruttando questa equivalenza, possiamo ridefinire l'aggiornamento dell'attore non più basandoci su $Q$, bensì direttamente sull'errore TD $\delta$:
$$\nabla_\theta J(\theta) \propto \mathbb{E} \left[ \nabla_\theta \ln \pi(A_t | S_t, \theta) \delta_t \right]$$

Questo ci porta al terzo e più efficiente approccio: l'**Advantage Actor-Critic (A2C)**. 
Con questo metodo:
1.  Utilizziamo un **unico approssimatore basato su $V$** per stimare $\delta$.
2.  Non abbiamo più bisogno di stimare $Q$, riducendo drasticamente la complessità computazionale del critico.
3.  La stima di $V$ risulta spesso molto più semplice e stabile rispetto alla stima di $Q$.

#### Recap dei tre approcci Actor-Critic visti:
*   **Primo approccio:** Basato esclusivamente sulla stima di $V$ (One-step Actor-Critic).
*   **Secondo approccio:** Basato sulla stima combinata di $Q$ e $V$ (Q-Actor-Critic con baseline).
*   **Terzo approccio:** Basato sulla funzione di vantaggio tramite l'errore TD e la stima del solo $V$ (**Advantage Actor-Critic - A2C**).

---

### Gestione della Velocità e Prossimi Passi

Un aspetto cruciale nella dinamica tra attore e critico riguarda la velocità di apprendimento: **il critico deve essere almeno tanto veloce quanto l'attore, idealmente più veloce**, per fornire valutazioni affidabili. 

Inoltre, così come abbiamo visto in passato l'utilizzo di approcci intermedi tra Monte Carlo e TD(0) come **$TD(\lambda)$** e le *tracce di eligibilità (eligibility traces)*, possiamo estendere l'architettura Actor-Critic integrando $TD(\lambda)$ sia sull'attore che sul critico. Se si comprende a fondo questo meccanismo, si sono compresi i concetti chiave dell'intero corso.

*Nota per le prossime lezioni:* Fino ad ora abbiamo visto i fondamenti teorici e gli algoritmi tabulari o con approssimazione lineare, che rappresentano le fondamenta di algoritmi allo stato dell'arte come DQN (Deep Q-Network). Dalla prossima lezione faremo ufficialmente il salto verso il **Deep Reinforcement Learning**, iniziando con i casi discreti per poi passare a quelli continui.

---

> [!NOTE]
> ### Note per l'Esame e Avvisi del Docente
> - **Secondo esame parziale (iscrizione):** È aperto il Google Form per iscriversi alla seconda prova parziale; chi intende partecipare deve registrarsi entro la fine della prossima settimana.
> - **Argomenti NON richiesti all'esame:** Il docente ha precisato che non chiederà all'esame le diverse formulazioni alternative per definire una *policy function* (nel corso verrà utilizzata la *softmax*, salvo voler sperimentare altro nel progetto).
> - **Errore grave nello pseudocodice (Monte Carlo vs TD(0)):** Il docente ha avvisato che confondere l'ordine delle operazioni in Monte Carlo — ad esempio effettuare gli aggiornamenti prima che l'episodio sia stato generato — rappresenta un errore grave sia nei parziali sia all'esame. Pur non pretendendo uno pseudocodice perfetto al 100%, richiede che all'esame sia chiara la distinzione tra quando si eseguono le operazioni in Monte Carlo e quando in TD(0).
> - **Domanda esplicita su REINFORCE con baseline:** Il docente ha indicato che, qualora chiedesse all'esame se *REINFORCE with baseline* sia un metodo *actor-critic*, bisogna rispondere **"no"** spiegando che non è presente il *bootstrapping*.
> - **Possibile esercizio su Actor-Critic:** Il docente ha segnalato che, in un contesto molto semplificato e con numeri piccoli (avendo a disposizione lo pseudocodice scritto correttamente), potrebbe chiedere di scrivere/eseguire uno o due passi di aggiornamento dell'algoritmo *one-step actor-critic*.