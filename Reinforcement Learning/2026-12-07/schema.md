# Apprendimento per Rinforzo Profondo: Spazi di Azione Continui e Architetture Actor-Critic

## Overview Didattica

In questa lezione viene affrontato il passaggio fondamentale dall'apprendimento per rinforzo con azioni discrete al controllo in **Spazi di Azione Continui** (*Continuous Action Spaces*). Vengono analizzate le limitazioni strutturali dei metodi basati sui valori di azione (*value-based methods*), come i **Deep Q-Network (DQN)**, la cui applicazione diretta risulta inefficiente in domini con scelte d'azione infinite o ad alta dimensione (ad esempio, l'angolo di sterzata di un veicolo o il controllo articolare di un braccio robotico a $7$ gradi di libertà), a causa dell'impossibilità di calcolare agevolmente l'operatore di massimo $\max_a Q(s,a)$.

Per superare tali criticità, la lezione riprende e approfondisce l'architettura **Attore-Critico ad un passo** (*One-Step Actor-Critic*), strutturata su due componenti differenziabili e complementari:
*   L'**Attore** (*Actor*), responsabile del problema di controllo (*control problem*), il quale parametrizza e aggiorna la politica $\pi_\theta(a|s)$.
*   Il **Critico** (*Critic*), responsabile del problema di predizione (*prediction problem*), il quale stima la funzione di valore $V_w(s)$ per guidare l'apprendimento dell'Attore.

Infine, viene discusso il bilanciamento dei passi di apprendimento (*step-size* o *learning rate*), formalizzando la regola fondamentale secondo cui il Critico deve apprendere più rapidamente dell'Attore per evitare che le decisioni di controllo vengano condizionate da stime di valore imprecise.

---

### Introduzione e panorama del Deep Reinforcement Learning

Questa lezione conclude la trattazione dell'Apprendimento per Rinforzo Profondo (Deep Reinforcement Learning), completando gli argomenti del Capitolo 13 del libro di testo e introducendo tecniche moderne fondamentali per affrontare scenari reali più complessi.

Nel contesto delle architetture di Apprendimento Profondo (Deep Learning) applicate al controllo, abbiamo a disposizione due famiglie principali di approcci, che riprenderemo e adatteremo nel corso della lezione:
* **Metodi basati sul valore (Value-Based Methods):** come le reti Q profonde, note come Deep Q-Network (DQN), in cui si stima la funzione valore delle azioni $Q$ per poi derivare la strategia di scelta.
* **Metodi basati sulla policy (Policy-Based Methods):** in cui si parametrizza direttamente la politica di comportamento dell'agente, come negli algoritmi Attore-Critico (Actor-Critic).

---

### Richiamo all'architettura One-Step Actor-Critic

Prima di introdurre il nuovo scenario, richiamiamo il funzionamento dell'algoritmo Attore-Critico ad un passo (One-Step Actor-Critic), che costituirà la base per gli sviluppi successivi. L'architettura si fonda sulla cooperazione tra due componenti distinte:

* **Attore (Actor):** risolve il problema di **controllo (Control)**, scegliendo quali azioni intraprendere. È parametrizzato da un vettore $\theta$ che definisce la policy $\pi(a \mid s, \theta)$.
* **Critico (Critic):** risolve il problema di **predizione (Prediction)**, valutando quanto è buono lo stato (o la coppia stato-azione) in cui si trova l'agente. Nella versione basata sulla funzione valore di stato $V$, è parametrizzato da un vettore $w$ per approssimare $\hat{v}(s, w)$ (in alternativa può stimare $Q$).

In linea di principio, sia l'Actor sia il Critic possono essere implementati come approssimatori lineari (Linear Approximators) oppure come reti neurali (Neural Networks). Il requisito essenziale è che entrambe le funzioni siano **differenziabili (Differentiable)** rispetto ai propri parametri ($\theta$ e $w$), così da poter calcolare i gradienti e applicare le rispettive regole di aggiornamento.

Oltre al fattore di sconto (Discount Factor) $\gamma \in [0, 1)$, l'algoritmo utilizza due iperparametri separati per i passi di apprendimento (Step Size): uno per l'aggiornamento di $\theta$ e uno per l'aggiornamento di $w$.

> **Concetto Chiave — Velocità di apprendimento tra Critic e Actor:**
> Come regola generale di progetto, è fondamentale che il **Critic apprenda più velocemente dell'Actor**. Il motivo è intuitivo: l'Actor modifica la propria policy seguendo i suggerimenti e le valutazioni fornite dal Critic. Se la stima del Critic è ancora molto imprecisa, l'Actor riceverà indicazioni fuorvianti e spingerà la policy verso direzioni indesiderate.

```mermaid
flowchart LR
    accTitle: Architettura One-Step Actor-Critic
    accDescr: Diagramma di flusso che illustra l'interazione tra stato, Critic per la stima del valore e Actor per la selezione dell'azione
    S["Stato $S_t$"] --> C["Critic: stima $\hat{v}(S_t, w)$ (apprendimento rapido)"]
    S --> A["Actor: policy $\pi(a \mid S_t, \theta)$ (apprendimento più lento)"]
    C -->|"Suggerimento / Valutazione"| A
    A -->|"Azione $A_t$"| E["Ambiente"]

    classDef actor fill:#e3f2fd,stroke:#1565c0,stroke-width:2px;
    classDef critic fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
    class A actor;
    class C critic;
```

---

### Il problema delle azioni continue

Fino a questo momento, quando abbiamo parlato di estensione al caso continuo, ci siamo concentrati soprattutto sullo **spazio degli stati (State Space)** continuo, affrontandolo ad esempio tramite codifica a tasselli (Tile Coding) o reti neurali:
* Nel problema classico del *CartPole*, la posizione e la velocità sono grandezze continue, ma le azioni restano discrete e binarie (spingere a sinistra o a destra).
* Nei giochi *Atari* con DQN, l'input è un'immagine ad alta dimensionalità (assimilabile a uno spazio degli stati continuo o comunque molto grande), ma l'output seleziona comunque un numero finito di comandi.

Tuttavia, molti problemi reali presentano uno **spazio delle azioni continuo (Continuous Action Space)**, ovvero infinite scelte possibili ad ogni istante:
* **Guida autonoma:** l'angolo di sterzata del volante è un valore continuo (es. sterzare esattamente di $19^\circ$, $12.1^\circ$ o $120^\circ$).
* **Robotica:** un braccio robotico può avere $7$ giunti, ognuno controllabile tramite un valore continuo di posizione o coppia.

#### Perché gli approcci visti finora non bastano

Le tecniche viste finora per le policy non coprono questo scenario. Si potrebbe pensare che una **policy Softmax (Softmax Policy)** sia già "continua", ma occorre fare attenzione a una distinzione fondamentale:
* La policy Softmax è effettivamente continua nello **spazio dei parametri $\theta$** (possiamo variare con continuità i pesi $\theta$, ad esempio scegliendo $14.19$, $17.3$, ecc.).
* Tuttavia, l'uscita della Softmax è una distribuzione di probabilità su un insieme **finito ed enumerabile di azioni discrete** (es. *avanti*, *indietro*, *fermo*). Non è strutturata per restituire un valore numerico continuo come un angolo di sterzata.

---

### Limiti di DQN e della discretizzazione negli spazi d'azione continui

Poiché i metodi *value-based* come DQN funzionano molto bene con stati complessi, viene naturale chiedersi perché non si possa applicare direttamente DQN anche quando le azioni sono continue, oppure aggirare il problema discretizzando le azioni. Entrambe le strade presentano ostacoli critici.

#### Limiti applicativi di Deep Q-Network (DQN)

DQN opera in modo simile al Q-Learning, utilizzando una rete neurale per stimare il valore $Q(s, a)$ delle azioni. Trasportare direttamente questo schema su azioni continue genera due problemi principali:

1. **Complessità dell'operazione di massimo:** ad ogni passo, DQN necessita di calcolare il valore massimo su tutte le azioni possibili ($\max_a Q(s, a)$). Con azioni discrete, la rete restituisce un vettore di valori e basta leggere l'elemento più grande. Con azioni continue, invece, valutare il massimo significa dover risolvere un **problema di ottimizzazione continuo** ad ogni singolo istante temporale solo per individuare l'azione migliore.
2. **Impossibilità dell'esplorazione $\varepsilon$-greedy ($\varepsilon$-greedy Exploration):** la strategia $\varepsilon$-greedy prevede che, con probabilità $\varepsilon$, l'agente scelga un'azione casuale con distribuzione uniforme tra tutte le alternative disponibili. Se però la cardinalità dello spazio delle azioni è infinita (azioni continue), scegliere un'azione in modo uniforme tra infinite opzioni diventa impraticabile e inefficiente. *(Nota: durante la spiegazione orale il docente cita per lapsus la cardinalità dello "state space", riferendosi chiaramente alla cardinalità infinita dello spazio delle azioni appena introdotto).*

#### Perché la discretizzazione non è una soluzione scalabile

Un primo tentativo di semplificazione consiste nella **discretizzazione (Discretization)** dello spazio delle azioni continue: si suddivide l'intervallo continuo in un numero finito di scelte o *cluster*. Questo approccio mostra però due gravi limiti:

* **Subottimalità inevitabile:** discretizzando si perde la capacità di scegliere il valore esatto. Se la manovra ottimale richiede di sterzare di $12.1^\circ$, ma i valori discreti disponibili sono soltanto $10^\circ$ o $15^\circ$, l'agente sarà costretto a una prestazione subottimale.
* **Esplosione combinatoria in spazi multidimensionali:** se si controlla una sola variabile continua (come l'angolo di un volante) e la si divide in $10$ intervalli, il problema rimane trattabile pur essendo subottimale. Se però si controlla un braccio robotico con $7$ giunti indipendenti e si discretizza ciascun giunto in $10$ scelte possibili, il numero totale di combinazioni di azioni esplode a $10^7$ azioni discrete distinte, rendendo l'approccio computazionalmente intrattabile.

> **Concetto Chiave — Necessità di nuovi metodi:**
> A causa del problema della massimizzazione continua in DQN e dell'esplosione combinatoria della discretizzazione in presenza di più gradi di libertà, per gestire efficacemente le azioni continue occorre adottare strategie diverse da quelle viste finora.

---

### Policy Gaussiana nel Caso Lineare

Fino ad ora abbiamo considerato contesti in cui lo *Spazio delle Azioni (Action Space)* era discreto e finito (es. muoversi a destra, sinistra, alto, basso). Tuttavia, in molte applicazioni reali — come la robotica — il controllo richiede azioni continue (es. applicare una coppia torcente ad un giunto, sterzare di un certo angolo, variare una tensione).

Per gestire uno *Spazio delle Azioni Continuo (Continuous Action Space)*, abbandoniamo strutture come la funzione Softmax e introduciamo una **Polizza Gaussiana (Gaussian Policy)** parametrizzata.

---

### Definizione e Derivazione Matematica

In una polizza Gaussiana monodimensionale, l'azione $a \in \mathbb{R}$ viene campionata da una distribuzione normale caratterizzata da una media $\mu(s)$ e uno scarto quadratico medio (deviazione standard) $\sigma(s)$:

$$a \sim \mathcal{N}\left(\mu(s, \theta_\mu), \sigma^2(s, \theta_\sigma)\right)$$

La densità di probabilità della polizza è espressa come:

$$\pi(a | s, \theta) = \frac{1}{\sigma(s, \theta_\sigma) \sqrt{2\pi}} \exp \left( -\frac{\left(a - \mu(s, \theta_\mu)\right)^2}{2\sigma(s, \theta_\sigma)^2} \right)$$

Per applicare gli algoritmi di gradient policy (come *REINFORCE* o *Actor-Critic*), è necessario calcolare la **Score Function**, ossia il gradiente del logaritmo della polizza rispetto ai parametri $\theta$: $\nabla_\theta \ln \pi(a | s, \theta)$.

#### Derivazione del Logaritmo della Polizza

Sfruttando le proprietà dei logaritmi, decomponiamo $\ln \pi(a | s, \theta)$ in tre termini distinti:

$$\ln \pi(a | s, \theta) = \ln \left( \frac{1}{\sqrt{2\pi}} \right) - \ln \left( \sigma(s, \theta_\sigma) \right) - \frac{\left(a - \mu(s, \theta_\mu)\right)^2}{2\sigma(s, \theta_\sigma)^2}$$

*(Nota: Passaggio integrato con chiarezza didattica)*.

Consideriamo ora la parametrizzazione lineare delle feature dello stato $x(s) \in \mathbb{R}^d$:
1. **Media parametrizzata:** $\mu(s) = \theta_\mu^T x(s)$
2. **Deviazione standard parametrizzata:** $\sigma(s) = \exp(\theta_\sigma^T x(s))$ (l'esponenziale garantisce che $\sigma(s) > 0$).

#### Calcolo dei Gradienti

Deriviamo il logaritmo rispetto ai due insiemi di parametri del modello:

1. **Gradiente rispetto ai parametri della media ($\theta_\mu$):**
   $$\nabla_{\theta_\mu} \ln \pi(a | s, \theta) = \frac{a - \mu(s, \theta_\mu)}{\sigma(s, \theta_\sigma)^2} x(s)$$

2. **Gradiente rispetto ai parametri della deviazione standard ($\theta_\sigma$):**
   $$\nabla_{\theta_\sigma} \ln \pi(a | s, \theta) = \left( \frac{\left(a - \mu(s, \theta_\mu)\right)^2}{\sigma(s, \theta_\sigma)^2} - 1 \right) x(s)$$

Queste due formulazioni analitiche costituiscono le regole di aggiornamento per l'Attore nel caso lineare.

---

### Dinamica dell'Aggiornamento ed Esempi Intuitivi

Per comprendere l'effetto pratico di questi aggiornamenti, analizziamo come varia la distribuzione della polizza $\pi(a|s)$ a fronte di una singola azione campionata $a$ e del corrispondente *Errore di Differenza Temporale (Temporal Difference Error / TD Error)* $\delta_t$.

Ipotizziamo uno stato singolo, con una polizza iniziale centrata in $\mu = 0$ e con deviazione standard $\sigma = 1$.

```mermaid
flowchart TD
    A["Azione Campionata $a$"] --> B{"Valutazione TD Error ($\delta$)"}
    
    B -->|"$\delta > 0$ (Premio inatteso)<br/>Azione Lontana"| C["Spostamento della media $\mu \to a$<br/>Aumento dell'incertezza $\sigma \uparrow$"]
    B -->|"$\delta > 0$ (Premio inatteso)<br/>Azione Vicina"| D["Piccolo spostamento di $\mu$<br/>Riduzione dell'incertezza $\sigma \downarrow$"]
    B -->|"$\delta < 0$ (Punizione inattesa)<br/>Azione Lontana"| E["Allontanamento della media da $a$<br/>Riduzione dell'incertezza $\sigma \downarrow$"]

    style A fill:#f9f9f9,stroke:#333,stroke-width:1px
    style B fill:#e1f5fe,stroke:#0288d1,stroke-width:2px
    style C fill:#e8f5e9,stroke:#388e3c,stroke-width:1px
    style D fill:#e8f5e9,stroke:#388e3c,stroke-width:1px
    style E fill:#ffebee,stroke:#d32f2f,stroke-width:1px
```

#### Analisi dei Casi di Studio:

1. **Caso 1: Azione improbabile e positiva ($a = 1.5$, $\delta = +1$)**
   * **Contesto:** L'agente tenta un'azione lontana dalla media attuale ($\mu=0$), ottenendo un esito positivo ($\delta > 0$).
   * **Effetto su $\mu$:** La media si sposta verso $1.5$ per rendere questa azione più probabile in futuro.
   * **Effetto su $\sigma$:** La deviazione standard **aumenta**. L'agente ha scoperto che un'azione che riteneva improbabile ha dato ottimi risultati: la sua "certezza" diminuisce e l'esplorazione viene ampliata per verificare se ci sono azioni ancora migliori nelle vicinanze.

2. **Caso 2: Azione probabile e positiva ($a = 0.3$, $\delta = +2$)**
   * **Contesto:** L'agente tenta un'azione molto vicina alla media attuale ($\mu=0$), ottenendo un esito positivo.
   * **Effetto su $\mu$:** La media subisce un lieve aggiustamento verso $0.3$.
   * **Effetto su $\sigma$:** La deviazione standard **diminuisce**. L'esito positivo conferma che l'attuale stima della media è corretta; l'agente consolida la propria conoscenza riducendo la varianza per concentrare i campionamenti attorno a $\mu$.

3. **Caso 3: Azione improbabile e negativa ($a = 1.5$, $\delta = -2$)**
   * **Contesto:** L'agente tenta un'azione lontana dalla media, ma riceve una punizione ($\delta < 0$).
   * **Effetto su $\mu$:** La media si sposta nella direzione opposta ad $1.5$ (allontanandosi dall'azione penalizzata).
   * **Effetto su $\sigma$:** La deviazione standard **diminuisce**. L'agente conferma che allontanarsi dalla media verso quella direzione è un'idea errata, riducendo l'incertezza e restringendo la distribuzione attorno alla regione considerata sicura.

---

### Algoritmo Actor-Critic con Polizza Gaussiana (Caso Lineare)

L'integrazione della polizza Gaussiana all'interno di un'architettura *Actor-Critic ad un passo (One-step Actor-Critic)* consente di gestire problemi continui in modo efficiente.

#### Struttura dei Componenti:
* **Critic (Critico):** Approssima la funzione valore di stato $V(s, w)$ tramite parametri $w$.
* **Actor (Attore):** Mantiene due insiemi di parametri: $\theta_\mu$ (per apprendere la media) e $\theta_\sigma$ (per apprendere la deviazione standard).

#### Pseudo-codice del Processo di Aggiornamento:

1. **Campionamento:** In ciascuno stato $S_t$, si calcolano $\mu(S_t)$ e $\sigma(S_t)$ e si campiona l'azione continua $A_t \sim \mathcal{N}(\mu(S_t), \sigma^2(S_t))$.
2. **Esecuzione e Osservazione:** Si esegue l'azione $A_t$, osservando il premio $R_{t+1}$ e lo stato successivo $S_{t+1}$.
3. **Calcolo del TD Error ($\delta_t$):**
   $$\delta_t = R_{t+1} + \gamma V(S_{t+1}, w) - V(S_t, w)$$
4. **Aggiornamento del Critico:**
   $$w \leftarrow w + \alpha_w \delta_t \nabla_w V(S_t, w)$$
5. **Aggiornamento dell'Attore (Media e Deviazione Standard):**
   $$\theta_\mu \leftarrow \theta_\mu + \alpha_\mu \delta_t \frac{A_t - \mu(S_t, \theta_\mu)}{\sigma(S_t, \theta_\sigma)^2} x(S_t)$$
   $$\theta_\sigma \leftarrow \theta_\sigma + \alpha_\sigma \delta_t \left( \frac{\left(A_t - \mu(S_t, \theta_\mu)\right)^2}{\sigma(S_t, \theta_\sigma)^2} - 1 \right) x(S_t)$$

---

### Concetto Chiave: Trade-off Esplorazione/Sfruttamento Autonomo

> **CONCETTO CHIAVE**
> 
> A differenza delle strategie e-greedy in spazi d'azione discreti — in cui il parametro di esplorazione $\epsilon$ deve essere decresciuto manualmente tramite un *decay schedule* definito dall'utente — la **Polizza Gaussiana apprende e adatta la propria esplorazione in modo completamente automatico**.
> 
> * **Alta Deviazione Standard ($\sigma$ elevata):** Equivale a un'elevata **Esplorazione** (*Exploration*), in quanto vengono campionate azioni distribuite su un intervallo ampio attorno alla media.
> * **Bassa Deviazione Standard ($\sigma$ ridotta):** Equivale a un elevato **Sfruttamento** (*Exploitation*), poiché le azioni sono fortemente concentrate attorno al valore di media stimato $\mu$.
> 
> L'algoritmo riduce la varianza $\sigma$ nei contesti stazionari man mano che aumenta la certezza sul valore delle azioni, regolando il compromesso tra esplorazione e sfruttamento direttamente tramite il gradiente della funzione di ottimo.

---

### Oltre il Caso Lineare: Considerazioni Generali sulla Continuità

Nel Reinforcement Learning la continuità può manifestarsi in tre ambiti distinti:

1. **Spazio degli Stati Continuo:** Gestito tramite estrazione di feature lineari $x(s)$ o approssimatori di funzione non lineari come le Rete Neurali Deep.
2. **Spazio delle Azioni Continuo:** Gestito tramite distribuzioni parametrizzate (come le polizze Gaussiane qui descritte).
3. **Tempo Continuo:** Sebbene teoricamente modellabile tramite Equazioni Differenziali Stocastiche, nella pratica ingegneristica il tempo viene quasi sempre discretizzato in base al tempo di campionamento del sistema di calcolo.

---

### Estensione al Deep RL per Azioni Continue: Policy Gaussiana con Reti Neurali

Finora abbiamo visto come gestire spazi d'azione continui tramite una policy Gaussiana basata su una rappresentazione lineare dello spazio degli stati. Tuttavia, nella pratica moderna del *Deep Reinforcement Learning*, questo approccio viene potenziato sostituendo il modello lineare con una **Rete Neurale (Neural Network)** per stimare i parametri della distribuzione Gaussiana.

Questo passaggio comporta un classico compromesso ingegneristico (*trade-off*):
* **Da un lato**, l'algoritmo diventa più complesso dal punto di vista architetturale e dell'addestramento.
* **Dall'altro**, la progettazione del problema diventa molto più semplice, poiché non è più necessario costruire manualmente le *feature* dello stato (*hand-crafted features*). La complessità non sparisce, ma viene semplicemente spostata dalla modellazione manuale alla rete neurale.

---

#### Architettura della Rete Neurale a Due Teste (Two-Headed Neural Network)

Per parametrizzare una policy Gaussiana $\pi_\theta(a|s) = \mathcal{N}(\mu_\theta(s), \sigma_\theta(s)^2)$ mediante *Deep Learning*, la soluzione più diffusa consiste nell'utilizzare **un'unica rete neurale condivisa** che termina con **due teste (two heads)** distinte:
1. Una testa che stima la **media** $\mu_\theta(s)$.
2. Una testa che stima la **deviazione standard** $\sigma_\theta(s)$.

Condividere la stessa rete di base (*backbone*) richiama la stessa logica per cui, nel caso lineare, si preferiva utilizzare parametri o tassi di apprendimento condivisi invece di gestire modelli del tutto separati.

Un grande vantaggio di questo approccio è che **non dobbiamo più ricavare analiticamente a mano le formule di aggiornamento** per $\mu$ e $\sigma$. Ci si affida invece al *framework* generale del *Policy Gradient* basato sulla *Score Function*:
$$\nabla_\theta \log \pi_\theta(a|s)$$
Saranno poi la funzione di costo e la retropropagazione (*backpropagation*) automatica della rete neurale a calcolare i gradienti rispetto a tutti i pesi $\theta$.

```mermaid
flowchart LR
    accTitle: Architettura della Policy Gaussiana con Rete Neurale e PPO
    accDescr: Flusso dallo stato alla rete neurale a due teste per media e deviazione standard fino al campionamento dell azione e al confronto PPO
    S["Stato $s_t$"] --> NN["Rete Neurale Condivisa"]
    NN --> H1["Testa Media: attivazione $\tanh$"]
    NN --> H2["Testa Dev. Standard: attivazione $\exp$"]
    H1 --> MU["$\mu_\theta(s_t)$"]
    H2 --> SIG["$\sigma_\theta(s_t) > 0$"]
    MU --> G["Policy Gaussiana $\pi_\theta(a|s_t) = \mathcal{N}(\mu_\theta, \sigma_\theta^2)$"]
    SIG --> G
    G --> A["Campionamento azione $a_t$"]
    G --> PPO["Rapporto PPO: $\frac{\pi_\theta(a_t|s_t)}{\pi_{\theta_{\text{old}}}(a_t|s_t)}$"]
    classDef net fill:#e3f2fd,stroke:#1565c0,stroke-width:2px;
    classDef out fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
    class S,NN,H1,H2 net;
    class MU,SIG,G,A,PPO out;
```

---

#### Scelte Progettuali: Funzioni di Attivazione e Vincoli

Quando si utilizzano reti neurali per parametrizzare una distribuzione di probabilità, occorre adottare alcuni accorgimenti pratici (*tricks*) fondamentali sulle **funzioni di attivazione (activation functions)** delle due teste di uscita.

* **Scelta dell'attivazione per la media $\mu_\theta(s)$:**
  * **Perché evitare la ReLU:** Una funzione come la ReLU annullerebbe tutti i valori negativi e lascerebbe invariati i positivi, risultando inadatta a rappresentare una media libera di muoversi simmetricamente in positivo e in negativo.
  * **Perché preferire $\tanh$ alla Sigmoide:** Si usano tipicamente funzioni continue e limitate come la sigmoide o la tangente iperbolica ($\tanh$). La scelta standard è la **tangente iperbolica ($\tanh$)** perché il suo codominio è $[-1, 1]$ ed è **centrata in $0$** (così come la sua derivata), mentre la sigmoide vive in $[0, 1]$ ed è centrata in $0.5$. Dovendo stimare una media, partire da un valore centrato sullo zero evita *bias* iniziali e permette all'agente di spostare la propria stima in modo **simmetrico** in entrambe le direzioni fin dai primi passi di apprendimento.
  * **Gestione dei limiti fisici (Clipping):** Anche in uno spazio continuo (che teoricamente ammette infinite azioni, come sterzare un volante tra $-180^\circ$ e $+180^\circ$), nella realtà esistono quasi sempre un valore minimo e un valore massimo ammissibili. Se la media appresa o l'azione campionata esce dai limiti fisici consentiti, si applica il **taglio ai bordi (clipping)** riportando l'azione entro l'intervallo valido $[\text{min}, \text{max}]$.

> **Concetto Chiave — Vincolo di positività per la deviazione standard ($\sigma > 0$):**
> Mentre la media $\mu$ può assumere liberamente valori sia positivi che negativi, la deviazione standard $\sigma$ **deve essere strettamente positiva** ($\sigma > 0$): una deviazione standard negativa non ha alcun senso matematico né fisico.
> Per garantire questo vincolo indipendentemente dal numero reale $z_\sigma \in \mathbb{R}$ prodotto dall'ultimo strato della rete neurale, si applica sulla testa dedicata alla varianza la **funzione esponenziale**:
> $$\sigma_\theta(s) = \exp(z_\sigma) > 0$$
> In questo modo qualsiasi output della rete (positivo o negativo) viene trasformato in un valore strettamente positivo.

* **Alternativa semplificata per $\sigma$:**
  In alcuni casi, per ridurre ulteriormente la complessità, si sceglie di far stimare alla rete **solo la media**, fissando la deviazione standard a una costante (ad esempio $\sigma = 0.2$) oppure riducendola manualmente nel tempo. Tuttavia, in generale è preferibile lasciar apprendere anche $\sigma$ alla rete neurale, così da permettere all'agente di adattare autonomamente il livello di esplorazione man mano che l'apprendimento progredisce.

---

#### Estensione a Spazi d'Azione Multidimensionali

L'esempio dello sterzo di un volante riguarda una singola azione continua scalare (1 media e 1 deviazione standard). Cosa succede però in problemi più complessi, come il controllo di un **braccio robotico a 7 giunti**?

* Non basta più una singola coppia $(\mu, \sigma)$, perché l'azione $\mathbf{a}_t$ è un vettore in uno spazio $7$-dimensionale.
* La policy diventa una **distribuzione Gaussiana congiunta (Multivariate Gaussian)** su $\mathbb{R}^7$.
* Assumendo di modellare la distribuzione tramite un vettore di medie e deviazioni standard per ciascuna componente (covarianza diagonale), la rete neurale dovrà produrre in uscita **7 medie e 7 deviazioni standard**, una coppia per ciascun giunto del robot.

---

### Combinazione della Policy Gaussiana con PPO (Proximal Policy Optimization)

Una volta definita la policy Gaussiana tramite rete neurale, il passo successivo verso gli algoritmi *state-of-the-art* usati nella pratica consiste nel combinarla con **PPO (Proximal Policy Optimization)**.

#### Richiamo sui Vantaggi di PPO e Riutilizzo dei Dati (Data Reuse)

Negli approcci *policy-based*, uno dei problemi principali è gestire dati altamente correlati, il campionamento *on-policy* e l'alta varianza. PPO risolve questi limiti consentendo il **riutilizzo dei dati (data reuse)**: dopo aver raccolto un lotto (*batch*) di esperienze con la policy corrente, è possibile eseguire più **epoche (epochs)** di aggiornamento sui medesimi dati, anche mentre la policy stessa sta cambiando.

Questo meccanismo è reso possibile da un concetto ispirato all'*Importance Sampling*, basato sul **rapporto di probabilità (probability ratio)** tra la nuova policy che stiamo ottimizzando e la vecchia policy con cui i dati sono stati raccolti:
$$r_t(\theta) = \frac{\pi_\theta(a_t | s_t)}{\pi_{\theta_{\text{old}}}(a_t | s_t)}$$

* Finché le due policy rimangono vicine tra loro (ovvero $r_t(\theta) \approx 1$), l'approssimazione resta valida e possiamo continuare a imparare in sicurezza dai dati recenti.
* Grazie al **clipping** tipico di PPO, se la nuova policy si allontana troppo da quella vecchia, l'aggiornamento viene limitato o bloccato per evitare passi distruttivi.

---

#### PPO nello Spazio delle Azioni Continue

> **Concetto Chiave — Continuità del framework PPO:**
> Il passaggio dalle azioni discrete alle azioni continue **non cambia la struttura fondamentale di PPO**. L'unica differenza risiede nel fatto che le due versioni della policy confrontate nel rapporto ($\pi_\theta$ e $\pi_{\theta_{\text{old}}}$) non sono più distribuzioni discrete sulle preferenze delle azioni, ma **due versioni della policy Gaussiana**.

Nello specifico:
1. L'agente campiona le azioni da una versione della policy Gaussiana parametrica $\pi_{\theta_{\text{old}}}(a|s) = \mathcal{N}(\mu_{\theta_{\text{old}}}(s), \sigma_{\theta_{\text{old}}}(s)^2)$ e raccoglie i dati.
2. Durante le epoche di aggiornamento, i nuovi parametri $\theta$ generano una seconda versione della distribuzione Gaussiana $\pi_\theta(a|s)$.
3. Il rapporto $r_t(\theta) = \frac{\pi_\theta(a_t | s_t)}{\pi_{\theta_{\text{old}}}(a_t | s_t)}$ viene semplicemente valutato usando le **densità di probabilità Gaussiane** delle due versioni per l'azione continua $a_t$ campionata.
4. Tutto il resto dell'algoritmo (funzione obiettivo *clipped*, riutilizzo dei dati recenti finché le due distribuzioni restano simili, gestione della varianza) rimane invariato.

*(Nota didattica: il docente segnala che lo pseudocodice completo dell'algoritmo risultante è piuttosto articolato ma concettualmente identico a quello di PPO già visto in precedenza, e lo lascia come riferimento opzionale di approfondimento).*

---

### Dal limite di PPO al riutilizzo dei dati: verso il Deep Deterministic Policy Gradient (DDPG)

#### Il limite del riutilizzo dei dati in PPO rispetto a DQN
Con **Proximal Policy Optimization (PPO)** riusciamo a riutilizzare i dati storici finché la nuova policy rimane "vicina" a quella che ha generato i campioni nello spazio delle policy. Tuttavia, se durante l'addestramento la policy si sposta molto — ad esempio perché l'azione migliore si trova in tutt'altra regione — il rapporto tra le probabilità si allontana da $1$ e il meccanismo di **clipping** ci impedisce di sfruttare quei vecchi dati. Di fatto, è come se stessimo buttando via l'esperienza passata.

Questo rappresenta un limite importante rispetto a quanto visto in **Deep Q-Network (DQN)**, che gode invece di una proprietà molto vantaggiosa: grazie alla memoria di esperienza (**Experience Replay**), i dati raccolti vengono salvati in un buffer (**Replay Buffer**) e campionati a blocchi (**mini-batch**) in momenti successivi per continuare ad apprendere. Quando raccogliere nuovi dati dal mondo reale è molto costoso, poter "spremere" il massimo dell'informazione dai dati già raccolti diventa fondamentale.

#### Il problema della massimizzazione negli spazi d'azione continui
Se volessimo mantenere la struttura di DQN per sfruttare il Replay Buffer anche con **azioni continue**, incontreremmo subito due ostacoli già anticipati:
1. **Esplorazione**: con infinite scelte possibili, non possiamo semplicemente applicare una strategia $\epsilon$-greedy scegliendo un'azione casuale in modo uniforme su un insieme discreto finito.
2. **Massimizzazione ad ogni passo**: in DQN, per scegliere l'azione migliore, dobbiamo valutare $\max_a Q(s, a)$. Se le azioni sono discrete e contenute in un array, basta scorrerle tutte e prendere il massimo. Ma se lo spazio delle azioni è continuo (infinite azioni possibili), trovare il massimo richiederebbe di risolvere un vero e proprio problema di ottimizzazione ogni singola volta che l'agente deve agire.

---

### L'idea dell'Attore Deterministico (Deterministic Actor) e il ruolo del gradiente

#### Seguire la pendenza nello spazio delle azioni
Per risolvere il problema del $\max_a Q(s,a)$ senza dover esplorare manualmente tutte le infinite azioni, l'idea è introdurre un **Attore Deterministico (Deterministic Actor)**: una funzione, indicata con $\mu_\theta(s)$, che dato uno stato $s$ restituisce direttamente in modo deterministico l'azione migliore stimata.

Ma come fa l'attore a capire in che direzione modificare l'azione per migliorarla?
Immaginiamo di dover sterzare un volante: magari l'azione ottimale è $20^\circ$, e per continuità valori vicini come $19^\circ$ o $21^\circ$ danno risultati simili. Se rappresentiamo la funzione valore-azione $Q(s, a)$ in funzione dell'azione continua $a$ (fissato lo stato $s$), possiamo guardare la **pendenza** della curva.

Invece di cercare il massimo per tentativi su tutte le azioni, calcoliamo la **derivata di $Q$ rispetto all'azione $a$**:
$$\nabla_a Q(s, a)$$
Se questa derivata ci dice che aumentando $a$ il valore di $Q$ cresce (otteniamo un ritorno atteso più alto), sposteremo la nostra scelta in quella direzione; se invece indica che diminuendo $a$ si sale, ci sposteremo dal lato opposto.

> **Concetto Chiave — Differenza rispetto alle derivate viste in precedenza:**
> In passato abbiamo già usato le derivate per addestrare gli approssimatori di funzione, ma calcolavamo il gradiente **rispetto ai pesi $w$** della rete (per far sì che la stima di $Q$ si avvicinasse ai dati reali). Qui, invece, stiamo calcolando una derivata **rispetto allo spazio delle azioni $a$** per capire quale azione massimizzi il valore stimato dal critico.

Certo, in uno spazio continuo complesso la funzione $Q(s, a)$ può avere diversi picchi e avvallamenti, quindi seguendo la pendenza rischiamo di rimanere bloccati in un ottimo locale (un po' come accade normalmente con i minimi locali nel Deep Learning). Nonostante ciò, nella pratica questo approccio funziona molto bene.

#### Accoppiamento tra Attore e Critico nella retropropagazione
In questa architettura abbiamo ancora una struttura **Actor-Critic**:
* Il **Critico (Critic)** stima la funzione $Q(s, a)$ e ci dice quanto è buona un'azione in un dato stato.
* L'**Attore (Actor)** è una funzione $\mu_\theta(s)$ (parametrizzata da $\theta$) che, partendo inizialmente da stime casuali o scadenti, si aggiorna nel tempo seguendo le indicazioni del critico.

Proprio come già visto per il **Soft Actor-Critic (SAC)**, il ruolo del critico è cruciale: se il critico sbaglia le sue stime (e idealmente dovrebbe apprendere più velocemente dell'attore per fornire stime affidabili), l'attore verrà spinto nella direzione sbagliata e prenderà pessime decisioni di controllo.

> **Concetto Chiave — Interdipendenza dei gradienti (Regola della Catena):**
> Negli approcci Actor-Critic visti finora, l'aggiornamento dell'attore e quello del critico erano sostanzialmente separati. Qui, invece, i due gradienti sono **accoppiati**: per aggiornare i parametri $\theta$ dell'attore utilizzando i dati reali, l'informazione deve passare attraverso il critico tramite la **retropropagazione (backpropagation)**. 
> 
> In termini di derivate (applicando la regola della catena), il gradiente che guida l'aggiornamento di $\theta$ dipende sia da come cambia il valore del critico rispetto all'azione ($\nabla_a Q$), sia da come cambia l'azione prodotta dall'attore rispetto ai suoi parametri ($\nabla_\theta \mu_\theta(s)$):
> $$\nabla_\theta J \propto \nabla_\theta \mu_\theta(s) \, \nabla_a Q(s, a)\big|_{a = \mu_\theta(s)}$$

Il flusso informativo e di aggiornamento dei gradienti può essere schematizzato come segue:

```mermaid
flowchart LR
    S["Stato $s$"] --> A["Attore $\mu_\theta(s)$"]
    A -->|"Azione $a = \mu_\theta(s)$"| C["Critico $Q(s, a)$"]
    S --> C
    C -->|"Gradiente rispetto all'azione: $\nabla_a Q(s, a)$"| A
    A -->|"Aggiornamento parametri $\theta$ tramite $\nabla_\theta \mu_\theta(s) \nabla_a Q$"| A

    style S fill:#f4f4f9,stroke:#555555,stroke-width:2px
    style A fill:#d9eaf7,stroke:#2b6cb0,stroke-width:2px
    style C fill:#d9f7e8,stroke:#2f855a,stroke-width:2px
```

---

### Gestione del Replay Buffer e differenze con lo Stochastic Policy Gradient

#### Riutilizzo off-policy senza Campionamento d'Importanza (Importance Sampling)
C'è un aspetto per cui questo approccio risulta persino più semplice rispetto allo **Stochastic Policy Gradient** con buffer di esperienza visto nelle lezioni precedenti.
* Nello Stochastic Policy Gradient, quando pescavamo vecchie transizioni dal buffer, dovevamo correggere la distribuzione usando l'**Importance Sampling (Campionamento d'Importanza)**, perché quelle azioni erano state campionate da una vecchia policy probabilistica diversa da quella attuale.
* Qui, invece, quando campioniamo i dati storici dal buffer, usiamo soltanto lo stato e la transizione, ignorando quale fosse la vecchia policy che aveva scelto l'azione all'epoca. L'attore ricalcola direttamente la propria azione sullo stato storico campionato, e il gradiente agisce direttamente nello spazio delle azioni (spostando la scelta dell'azione nella direzione indicata dal critico). Non abbiamo quindi bisogno di correzioni legate alla vecchia policy.

#### Cenni su DDPG e dettagli implementativi
L'algoritmo che implementa questa idea è molto celebre e utilizzato nella pratica, e prende il nome di **Deep Deterministic Policy Gradient (DDPG)**.

In sintesi, la sua struttura prevede:
* La raccolta delle transizioni in una memoria (**Replay Buffer**) e il campionamento di **mini-batch**, in modo analogo a quanto avviene negli schemi off-policy.
* Un **Critico** che viene addestrato risolvendo un problema di minimizzazione dell'errore sulla funzione $Q$ (dipendente anche dallo spazio delle azioni).
* Un **Attore** deterministico che si aggiorna seguendo il gradiente del critico.

*Nota didattica:* Durante la lettura dello pseudocodice di DDPG, sono presenti alcuni dettagli tecnici opzionali — come l'uso del **clipping** anche in questo contesto — utili se si vuole implementare l'algoritmo in un progetto reale, ma non indispensabili per la comprensione concettuale di base. Inoltre, per quanto riguarda la prima riga relativa al campionamento dell'azione mostrata nelle slide, resta da verificare se tale formulazione richieda l'uso del **Reparameterization Trick** (lo stesso utilizzato nei *Variational Autoencoder*) o faccia già riferimento a un'estensione di DDPG: questo dettaglio verrà chiarito nella prossima lezione di riepilogo.

---

### Sintesi: orientarsi nella scelta dell'algoritmo

Nella pratica, la scelta tra gli algoritmi visti nel corso può essere riassunta seguendo alcune linee guida fondamentali legate alla natura del problema:

* **Azioni discrete, spazio ad alta dimensione e policy deterministica**: si può utilizzare tranquillamente **DQN**.
* **Necessità di una policy probabilistica (stocastica)**: è il motivo principale per cui si ricorre agli approcci **Policy-Based**.
* **Azioni continue e costo della raccolta dati**:
  * Se disponiamo di un simulatore economico (**cheap simulator**) in cui generare nuovi dati costa poco, algoritmi come **PPO** vanno benissimo (anche se riutilizzano i dati solo in misura limitata attorno alla policy corrente).
  * Se invece i dati sono molto costosi o preziosi da raccogliere, conviene orientarsi verso approcci **batch / off-policy** con Replay Buffer come **DDPG**, che riescono a sfruttare a lungo i dati storici senza scartarli quando la policy evolve.

---

> [!NOTE]
> ### Note per l'Esame e Avvisi del Docente
> - **Argomenti d'esame e programma:** La lezione odierna conclude il materiale che sarà oggetto d'esame per il secondo parziale e per i futuri appelli. Gli argomenti avanzati presentati nelle lezioni successive (es. Meta RL, Inverse Constraint, Multi-agent) non faranno parte dell'esame, ma serviranno come spunti per eventuali tesi.
> - **Lezione di ripasso:** Lunedì della settimana successiva si terrà una lezione di ripasso. Il docente richiede agli studenti di inviare via e-mail le proprie domande o argomenti da chiarire entro venerdì sera.
> - **Date e regole per il secondo parziale:**
>   - Il secondo parziale si svolgerà venerdì della settimana successiva. Gli studenti intenzionati a sostenerlo devono iscriversi ufficialmente.
>   - Esclusivamente chi presenta giustificati motivi o sovrapposizioni accademiche/personali non modificabili (e non per mera comodità) potrà sostenere la prova relativa alla seconda parte del corso in coincidenza con la data del primo appello d'esame (con una prova differente).
> - **Argomenti / Dettagli ESCLUSI dall'esame:**
>   - Lo pseudocodice e i dettagli di implementazione relativi a PPO per spazi d'azione continui e al DDPG (Deep Deterministic Policy Gradient) sono opzionali e il docente ha specificato espressamente che non ne chiederà lo pseudocodice all'esame.