# Lezione RL: Introduzione al State of the Art e PPO (Proximal Policy Optimization)

## Overview Didattica
In questa introduzione, il docente delinea la fase finale del corso di Reinforcement Learning (RL), incentrata sull'esplorazione dello stato dell'arte ($state\ of\ the\ art$). L'obiettivo principale della lezione è l'introduzione del PPO (*Proximal Policy Optimization*), uno degli algoritmi più famosi e utilizzati nelle applicazioni reali e nella ricerca scientifica di RL. La lezione fa da ponte, riutilizzando i concetti stratificati nelle lezioni precedenti. Vengono inoltre fornite importanti comunicazioni logistiche sulla programmazione delle lezioni rimanenti fino alla fine dell'anno, sulle modalità di recupero per il secondo parziale e sulle linee guida per lo svolgimento di tesi di laurea, sia di tipo di ricerca accademica che orientate alle aziende partner.

---

### Logistica, Tesi e Chiarimenti sul Corso

Siamo arrivati alla fase del corso in cui introduciamo lo stato dell'arte (state-of-the-art) del Reinforcement Learning. La lezione odierna culminerà nella presentazione del PPO (Proximal Policy Optimization), l'approccio più famoso e utilizzato nelle applicazioni reali e nella letteratura scientifica moderna.

#### Piano delle lezioni e scadenze
* Le lezioni di oggi e quella di lunedì prossimo saranno gli ultimi argomenti inseriti nel programma d'esame (sia per i parziali che per gli appelli regolari).
* Successivamente ci sarà una lezione di riepilogo (recap), strutturata sulla base delle richieste degli studenti. È necessario inviare le proprie richieste via email entro l'**11 dicembre** per consentire una corretta preparazione.
* Le ultime tre lezioni del corso tratteranno argomenti avanzati (Inverse RL, Meta RL, Multi-Agent RL, Constrained RL, Unsupervised RL e topic per tesi), utili per chi intende approfondire la ricerca o sviluppare una tesi avanzata.

#### Indicazioni sulle Tesi
* **Tesi in ambito di Ricerca:** Si consiglia di attendere le lezioni sugli argomenti avanzati. Per altri argomenti di AI (continual learning, explainability, tiny ML, fairness), il modo migliore per capire l'attività di un gruppo di ricerca è consultare le pagine Google Scholar dei professori negli ultimi due anni.
* **Tesi in Azienda:** È spesso più semplice trovare posizioni in Machine Learning industriale (predictive maintenance, anomaly detection, chatbot dedicati) piuttosto che in Reinforcement Learning puro, sebbene esistano collaborazioni attive con aziende specifiche.
* **Cosa inviare per la proposta di tesi:** Un CV sintetico (massimo una pagina, senza l'obbligo di indicare i voti degli esami, ma utile per capire quali corsi si sono seguiti come Deep Learning o NLP) e le proprie preferenze di tempistica (un preavviso di 3 o 4 mesi è ragionevole).

---

### Richiami e Correzioni sulle Lezioni Precedenti

#### 1. Il Fattore di Sconto ($\gamma$)
Nelle versioni preliminari di alcuni algoritmi visti in precedenza, il fattore di sconto $\gamma$ (discount factor) era stato omesso per semplicità didattica, come spesso accade anche nei libri di testo. Tuttavia, nei materiali e nei sei pseudocodici di riferimento forniti nel corso, $\gamma$ è ora rigorosamente incluso. Sebbene in alcune implementazioni pratiche si tenda a ignorarlo (ponendolo implicitamente pari a 1), dal punto di vista teorico e formale va sempre considerato.

#### 2. Il Ruolo della Baseline
Per comprendere perché si introduce una **baseline** (come la funzione di valore $V(s)$) negli approcci Actor-Critic o in Reinforce, consideriamo un problema di controllo con due sole azioni che generano ricompense medie molto vicine, ad esempio $10$ e $11$.

Senza una baseline:
* La discesa (o ascesa) del gradiente può essere pesantemente influenzata da una singola osservazione fortuita.
* Se la policy osserva per prima un reward molto alto generato dall'azione peggiore (es. un $+10$ inaspettato), l'aggiornamento spingerà fortemente la policy a preferire l'azione sub-ottimale.

Con l'utilizzo di una baseline:
* Si valuta l'informazione in termini relativi (differenza rispetto alla media attesa in quello stato).
* Questo smorza l'impatto delle fluttuazioni casuali, garantendo che l'algoritmo converga in modo più stabile verso l'azione effettivamente migliore ($11$), sebbene il processo di apprendimento possa risultare inizialmente più lento.

#### 3. Equivalenza tra Vantaggio e TD Target
La funzione di vantaggio (advantage function) è definita come la differenza tra la funzione di qualità e la funzione di valore sotto una certa policy $\pi$:
$$A^\pi(s, a) = Q^\pi(s, a) - V^\pi(s, a)$$
Negli schemi Actor-Critic, la quantità di vantaggio è strettamente correlata al Temporal Difference target (TD target). L'vantaggio ci dice se intraprendere un'azione specifica è migliore o peggiore rispetto al valore medio atteso in quello stato: un valore positivo indica un potenziale di miglioramento, mentre un valore negativo suggerisce di attenersi alla policy corrente.

---

### Actor-Critic con Eligibility Traces

Negli schemi **Actor-Critic**, abbiamo la suddivisione dei ruoli:
* **Critic (Critico):** Stima quanto sia buona una certa policy o un certo stato (funzione di valore).
* **Actor (Attore):** Aggiorna i parametri della policy (es. $\theta$) sfruttando il feedback fornito dal critico.
* **Bootstrap:** L'aggiornamento avviene passo dopo passo (tramite stime TD) anziché attendere la fine dell'episodio (Monte Carlo).

È possibile estendere la complessità degli algoritmi Actor-Critic introducendo le **tracce di eligibilità (eligibility traces)**, utilizzando ad esempio lo schema $\text{TD}(\lambda)$ sia per l'attore che per il critico.

#### Struttura dell'Algoritmo con Tracce
Nel caso in cui si utilizzino le eligibility traces, l'aggiornamento dei parametri terrà conto di una memoria degli stati visitati di recente, ponderata dal parametro $\lambda$:
* Vengono mantenute le tracce per il critic ($e_v$).
* Vengono mantenute le tracce per l'actor ($e_\theta$).

#### Linee Guida Pratiche dalla Letteratura
1. **Velocità di apprendimento del Critic:** Il critico deve apprendere "più velocemente" dell'attore. Di conseguenza, il learning rate del critico dovrebbe essere uguale o superiore a quello dell'attore. Se il critico non comprende ancora bene il problema (fornisce stime errate), i suoi feedback danneggeranno l'apprendimento dell'attore.
2. **Orizzonte temporale ($\lambda$):** Analogamente al punto precedente, si suggerisce spesso che il critico adotti un orizzonte temporale più ampio (es. un $\text{TD}(\lambda)$ con $\lambda$ più alto o una visione più estesa nel futuro) rispetto all'attore. Nella pratica reale, molti sistemi utilizzano persino $\text{TD}(0)$ per l'attore (nessuna traccia) e $\text{TD}(\lambda)$ per il critico, ottenendo un ottimo bilanciamento tra stabilità e performance.

---

### Deep Actor-Critic: l'integrazione con il Deep Learning

Nelle lezioni precedenti abbiamo analizzato il *Policy Gradient* e l'architettura *Actor-Critic* in modo del tutto generale, senza vincolarci a uno specifico tipo di approssimatore (lineare, non lineare, ecc.). Adesso facciamo il passo successivo: applichiamo questo framework direttamente all'interno di un'architettura di *Apprendimento Profondo (Deep Learning)*, concentrandoci per il momento su *Processi Decisionali di Markov (Markov Decision Processes, MDP)* discreti.

> **Nota metodologica:** Da questo punto in avanti la complessità degli algoritmi cresce notevolmente perché uniamo molti meccanismi diversi. L'obiettivo principale non è memorizzare uno pseudocodice rigido — che in questa parte risulta spesso generale e aperto a molte scelte implementative — bensì comprendere a fondo le motivazioni teoriche e pratiche che portano a progettare questi algoritmi.

#### Perché usare il Deep Learning nell'Actor-Critic
L'introduzione di reti neurali per approssimare sia l'attore sia il critico porta due vantaggi fondamentali:
* **Approssimazione non lineare:** permette di modellare funzioni di valore ($V$ o $Q$) e policy ($\pi$) molto più espressive, migliorando sensibilmente le prestazioni in scenari complessi.
* **Estrazione automatica delle caratteristiche (*Automatic Feature Extraction*):** non dobbiamo progettare manualmente le feature dello stato. Questo è decisivo quando lavoriamo con input ad alta dimensionalità e struttura complessa, come immagini o segnali audio, da cui la rete riesce a estrarre autonomamente le informazioni rilevanti.

#### Scelte architetturali e Backpropagation
Nell'implementare un *Deep Actor-Critic* abbiamo due opzioni architetturali equivalenti dal punto di vista del funzionamento teorico:
* **Due reti neurali separate:** una rete con parametri $\theta$ stima la policy dell'attore ($\pi_\theta$), mentre una seconda rete con parametri $w$ stima la funzione del critico (che può essere $V$, $Q$ oppure il vantaggio $A$).
* **Un'unica rete neurale a due "teste" (*Two-Headed Neural Network*):** una struttura condivisa estrae le caratteristiche comuni dall'input e si dirama poi in due uscite distinte, una dedicata all'attore e una al critico. È una soluzione molto diffusa nella pratica perché sfrutta in modo efficiente le capacità di rappresentazione della rete.

Poiché le reti neurali sono funzioni differenziabili, continuiamo a utilizzare gli aggiornamenti basati sul gradiente (ascesa o discesa a seconda del termine) sui parametri $\theta$ e $w$, appoggiandoci a singoli campioni o a *batch* di dati. Tuttavia, lavorando tramite *Retropropagazione (Backpropagation)*, non applichiamo più semplici regole di aggiornamento lineari: dobbiamo formulare il problema attraverso esplicite *Funzioni di Perdita (Loss Functions)*.

Nel caso di una rete unica a due teste (ma il ragionamento si estende facilmente anche a due reti separate), si costruisce spesso un'unica loss function composta da due termini:
1. Il termine legato alla *score function* per migliorare la policy dell'attore.
2. Il termine di errore per migliorare la stima del critico.

Come avviene nella regolarizzazione (ad esempio nella regressione *Lasso*), i due termini vengono pesati tramite un iperparametro aggiuntivo che stabilisce a quale componente dare maggiore priorità durante l'aggiornamento. Poiché dover tarare questo ulteriore iperparametro risulta scomodo nella pratica, non sempre si ricorre a questa formulazione congiunta, pur rappresentando l'estensione più diretta di quanto visto finora.

---

### Le tre sfide del Deep Actor-Critic e le soluzioni pratiche

Quando abbiamo introdotto il *Deep Q-Network (DQN)*, abbiamo visto che le reti neurali richiedono grandi quantità di dati e soffrono enormemente se i campioni non sono *Indipendenti e Identicamente Distribuiti (IID)*, come accade lungo una singola traiettoria temporale. Per questo si ricorre a *Experience Replay* e *mini-batch*.

Portando l'Actor-Critic nel Deep Learning, ci troviamo ad affrontare tre problemi critici che richiedono soluzioni specifiche:

```mermaid
flowchart LR
    accTitle: Sfide e soluzioni nel Deep Actor-Critic
    accDescr: Mappa che collega i tre problemi principali dell'Actor-Critic profondo alle rispettive soluzioni pratiche adottate negli algoritmi moderni.
    P1["1. Dati correlati lungo la traiettoria"] --> S1["Attori Paralleli e Batch di esperienze diverse"]
    P2["2. Alta varianza e outlier nei gradienti"] --> S2["Vantaggio Normalizzato e n-step return"]
    P3["3. Dati obsoleti dopo ogni update"] --> S3["Importance Sampling locale a singolo passo"]

    classDef problema fill:#fdecea,stroke:#c0392b,stroke-width:2px;
    classDef soluzione fill:#eafaf1,stroke:#27ae60,stroke-width:2px;
    class P1,P2,P3 problema;
    class S1,S2,S3 soluzione;
```

#### 1. Rompere la correlazione: Attori Paralleli (Parallel Actors)
Oltre all'uso dei batch, una tecnica molto efficace e diffusa in pratica consiste nell'eseguire **molti attori in parallelo** su ambienti, simulatori o sistemi fisici differenti (ad esempio più robot distinti). 
* Ogni attore parte con la stessa policy corrente e raccoglie la propria esperienza.
* Se non si dispone di più sistemi in parallelo, si può raccogliere una porzione di esperienza su un singolo sistema, attendere, raccoglierne un'altra e poi unire tutto in un unico batch.

Sebbene ogni singola traiettoria resti internamente correlata, mediare e mescolare esperienze provenienti da simulazioni o esecuzioni diverse introduce variabilità e permette di spezzare la correlazione temporale nei dati forniti alla rete.

#### 2. Gestire la varianza: Vantaggio Normalizzato e n-step return

> **Concetto Chiave — Pericolosità della varianza nel Deep Learning:**
> Le superfici di perdita (*loss surfaces*) delle reti neurali sono molto irregolari. Un singolo campione estremo (come i valori nella coda lunga della distribuzione, ad esempio $-60$ nell'esempio del corridoio) può dominare l'intero passo di aggiornamento del gradiente, spingendo i pesi nella direzione sbagliata e rendendo instabile o catastrofico l'apprendimento.

Per contrastare questo fenomeno, si interviene su due fronti:
* **Normalizzazione del Vantaggio (*Normalized Advantage*):** avevamo già introdotto la funzione di vantaggio $A$ (sottraendo una *baseline*) proprio per ridurre la varianza. Nelle implementazioni Deep Actor-Critic si compie un passo ulteriore, applicando una sorta di "baseline della baseline": si normalizza il vantaggio stesso (tipicamente usando una media e una varianza calcolate in modo incrementale man mano che arrivano i dati).
  * *Attenzione:* **non si normalizzano mai i dati grezzi** provenienti dall'ambiente (le ricompense reali del gioco o del sistema fisico non vanno alterate, perché rappresentano il feedback vero del mondo). Ciò che normalizziamo è *il modo in cui usiamo* questi dati all'interno dell'algoritmo di apprendimento. Questa stessa filosofia — non scartare i dati reali ma usarli con prudenza — è esattamente alla base di algoritmi come *Proximal Policy Optimization (PPO)*.
* **Utilizzo dell'$n$-step return al posto di $\text{TD}(\lambda)$:** sebbene $\text{TD}(\lambda)$ sia teoricamente molto valido, nelle implementazioni pratiche di questi algoritmi si preferisce spesso utilizzare il ritorno a $n$ passi (*$n$-step return*). Nonostante richieda di scegliere il parametro $n$, risulta molto più semplice da gestire in un codice che integra già molti elementi complessi.

---

### Riutilizzo dei dati e Importance Sampling a singolo passo

Ogni volta che aggiorniamo i parametri $\theta$ dell'attore, otteniamo di fatto una nuova policy $\pi$. Di conseguenza, tutti i dati raccolti in precedenza appartengono a una policy vecchia ($\pi_{\text{old}}$) e diventano immediatamente obsoleti per un aggiornamento puramente *on-policy*.

#### Il ritorno all'Importance Sampling
Se non vogliamo buttare via tutta l'esperienza passata dopo ogni singolo aggiornamento (e vogliamo poter riutilizzare i dati in un buffer o su più epoche di addestramento su un batch), ci troviamo a operare in un contesto *off-policy* e dobbiamo ricorrere all'*Importance Sampling (Campionamento per Importanza)*.

In questo scenario:
* La **Target Policy (Policy Obiettivo)** è la policy attuale $\pi$ che vogliamo migliorare.
* La **Behavior Policy (Policy Comportamentale)** è la policy precedente $\pi_{\text{old}}$ che ha effettivamente raccolto i dati.

#### Perché l'Importance Sampling classico fallisce sulle traiettorie lunghe
Nei metodi *value-based*, l'Importance Sampling corregge il valore atteso moltiplicando i ritorni per il rapporto $\rho$ calcolato lungo l'intera traiettoria (il prodotto dei rapporti di probabilità di tutte le azioni dalla partenza alla fine). 

In problemi complessi e su larga scala, le traiettorie possono essere molto lunghe e il prodotto di molti termini fa letteralmente **esplodere** il rapporto $\rho$. Ad esempio, se tra $\pi$ e $\pi_{\text{old}}$ c'è un rapporto modesto pari a $3$ per ciascun passo, dopo appena $10$ passi il rapporto complessivo diventa:

$$3^{10} \approx 60\,000$$

Moltiplicare una ricompensa anche unitaria per $60\,000$ distrugge completamente la stabilità dell'apprendimento.

#### La soluzione: Importance Sampling locale a singolo passo

> **Concetto Chiave — Dal taglio temporale al singolo passo:**
> Così come abbiamo superato l'alta varianza dei metodi Monte Carlo (basati sull'intera traiettoria) spezzando l'aggiornamento al singolo passo con $\text{TD}(0)$, applichiamo esattamente la stessa intuizione all'Importance Sampling: invece di correggere l'intera traiettoria, applichiamo una correzione locale su un singolo passo e una singola azione.

Inoltre, lavorando sull'attore, non stiamo più stimando $V$ o $Q$ come ritorni attesi completi, ma lavoriamo con la *score function* e il vantaggio. Manipolando la formulazione dell'aggiornamento, si definisce una nuova quantità $r_t(\theta)$ data dal rapporto tra le due policy valutate sulla singola coppia stato-azione $(s_t, a_t)$:

$$r_t(\theta) = \frac{\pi_\theta(a_t \mid s_t)}{\pi_{\text{old}}(a_t \mid s_t)}$$

Questa quantità non viene indicata con la classica lettera $\rho$ per due motivi fondamentali:
1. Per evidenziare che dipende esplicitamente dai parametri $\theta$ della rete neurale che stiamo ottimizzando.
2. Soprattutto, perché $r_t(\theta)$ riguarda **un solo passo** e **una sola azione**, e non è mai espresso come una produttoria su un'intera traiettoria.

Utilizzando questa normalizzazione locale a singolo passo, possiamo prelevare ripetutamente campioni dai batch storici raccolti da qualunque policy precedente $\pi_{\text{old}}$, riutilizzando i dati più volte senza incorrere nell'esplosione catastrofica dei pesi di Importance Sampling.

#### Nota sulla condizione di copertura (*Coverage*)
Anche in questo contesto vale in linea di principio la condizione di *coverage*: affinché il rapporto $r_t(\theta)$ sia ben definito, $\pi_{\text{old}}(a_t \mid s_t)$ deve essere diverso da zero ogni volta che $\pi_\theta(a_t \mid s_t) > 0$. Tuttavia, nella pratica del riutilizzo dei dati già raccolti in un buffer, qualsiasi coppia $(s_t, a_t)$ presente nel dataset è stata effettivamente generata da $\pi_{\text{old}}$: un'azione con probabilità esattamente nulla sotto $\pi_{\text{old}}$ non sarebbe mai stata sperimentata né salvata nei dati storici.

---

### Limiti dell'Approssimazione dei Parametri e Spazio delle Uscite

Finora abbiamo visto che l'utilizzo del campionamento importato (importance sampling) funziona solo se la vecchia politica ($\theta_{old}$) e la nuova politica ($\theta$) sono sufficientemente simili. Una prima intuizione potrebbe essere quella di imporre che i pesi (i parametri $\theta$) siano vicini tra loro. Tuttavia, questa strategia fallisce nella pratica.

Consideriamo ad esempio l'uso di una funzione di attivazione **Softmax**:
- Se abbiamo una politica quasi deterministica in cui la probabilità di scegliere un'azione è già molto alta (es. $0.99$), un piccolo incremento dei parametri ($\theta \leftarrow \theta + 1$) tramite gradient ascent cambierà la probabilità di una quantità impercettibile ($0.999$).
- Al contrario, se partiamo da una politica completamente casuale (probabilità $0.5$), lo stesso identico incremento nei parametri potrebbe spingere la probabilità al $0.73$, alterando drasticamente il comportamento della politica.

Concludiamo quindi che **la vicinanza nello spazio dei parametri non garantisce la vicinanza nello spazio delle uscite**. Per poter riutilizzare i dati storici in modo sicuro, dobbiamo misurare la distanza tra le distribuzioni di probabilità delle due politiche, non tra i loro pesi.

---

### Divergenza di Kullback-Leibler e TRPO (Trust Region Policy Optimization)

Per imporre che la nuova politica non si discosti troppo dalla vecchia, introduciamo una metrica standard della teoria dell'informazione: la **Divergenza di Kullback-Leibler (Kullback-Leibler divergence - KL divergence)**. 

Questa metrica ci permette di quantificare la distanza tra due distribuzioni di probabilità. Nasce così l'approccio noto come **TRPO (Trust Region Policy Optimization)**, in cui l'aggiornamento dei parametri viene formulato come un problema di massimizzazione vincolata:

$$\max_{\theta} \mathbb{E} \left[ \frac{\pi_\theta(a|s)}{\pi_{\theta_{old}}(a|s)} A^{\pi_{\theta_{old}}}(s,a) \right]$$

Soggetto al vincolo che la distanza tra le distribuzioni rimanga al di sotto di una certa soglia (una "regione di fiducia"):

$$D_{KL}(\pi_{\theta_{old}} || \pi_\theta) \le \delta$$

> **Concetto Chiave:** Risolvere direttamente questo problema di ottimizzazione vincolata è estremamente complesso dal punto di vista matematico (un vero e proprio "inferno", analogo ai problemi di regolarizzazione con vincoli geometrici come il Lasso). Anche la versione rilassata (**TRPO relaxed**), che sposta il vincolo nella funzione di costo tramite un iperparametro di penalizzazione $\beta$, risulta troppo onerosa per l'implementazione pratica su larga scala.

---

### PPO (Proximal Policy Optimization) e il Meccanismo di Clipping

Per superare la complessità computazionale di TRPO senza rinunciare ai suoi benefici di stabilità, è stato introdotto l'algoritmo **PPO (Proximal Policy Optimization)**, che rappresenta oggi lo standard industriale di riferimento nell'Apprendimento Rinforzato (Reinforcement Learning).

Invece di calcolare la complessa divergenza di KL, PPO utilizza un approccio ingegneristico noto come **saturazione dell'effetto** o **clipping**. L'obiettivo è mantenere il rapporto di probabilità tra la nuova politica e la vecchia all'interno di un intervallo di tolleranza (un "tubo") intorno a $1$:

$$r_t(\theta) = \frac{\pi_\theta(a_t|s_t)}{\pi_{\theta_{old}}(a_t|s_t)} \in [1-\epsilon, 1+\epsilon]$$

Tipicamente, i valori di tolleranza $\epsilon$ consentono fluttuazioni del $10\%$-$20\%$ (restando quindi nell'intervallo $[0.8, 1.2]$).

```mermaid
flowchart TD
    A["Nuova Esperienza / Azione"] --> B{"Vantaggio (Advantage) $A$"}
    B -- "Positivo ($A > 0$): Azione Buona" --> C["Massimizza il ritorno stimato"]
    B -- "Negativo ($A < 0$): Azione Scarsa" --> D["Penalizza la direzione"]
    C --> E["Applicazione Clipping: Satura l'aggiornamento se $r_t(\theta)$ esce da $[1-\epsilon, 1+\epsilon]$"]
    D --> E
    E --> F["Aggiornamento stabile dei parametri dell'attore (Actor)"]

    style A fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    style B fill:#fff9c4,stroke:#fbc02d,stroke-width:2px
    style E fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
    style F fill:#ede7f6,stroke:#512da8,stroke-width:2px
```

#### Funzione di Perdita (Loss) di PPO
La funzione di perdita di PPO utilizza un operatore di minimo per essere estremamente conservativa e pessimista nei confronti dei dati in ingresso, evitando aggiornamenti troppo aggressivi che farebbero collassare l'addestramento (fenomeni simili all' *exploding gradient* nel Deep Learning):

$$L^{CLIP}(\theta) = \hat{\mathbb{E}}_t \left[ \min(r_t(\theta) A_t, \text{clip}(r_t(\theta), 1-\epsilon, 1+\epsilon) A_t) \right]$$

#### Perché PPO è lo Standard di Fatto?
1. **Efficienza dei dati (Data-efficient):** Permette di riutilizzare i dati storici (tramite l'approccio di importance sampling) senza che una singola transizione anomala distrugga la superficie di apprendimento della rete neurale.
2. **Semplicità implementativa:** A differenza di TRPO, il clipping si traduce in poche righe di codice (calcoli di minimi e saturazioni numeriche), risultando facile da implementare anche in ambienti basilari.
3. **Stabilità:** Impedisce variazioni esplosive dei parametri $\theta$, garantendo che la politica si muova in modo coerente e graduale verso performance ottimali.

---

> [!NOTE]
> ### Note per l'Esame e Avvisi del Docente
> - **Fine del programma d'esame:** La lezione odierna e quella di lunedì prossimo (8 dicembre, che si svolgerà regolarmente nonostante la festività) costituiscono gli ultimi argomenti del programma d'esame, sia per le prove parziali che per gli appelli regolari. Le tre lezioni successive su temi avanzati non faranno parte del materiale d'esame.
> - **Lezione di riepilogo e secondo parziale:** Il lunedì della settimana della seconda prova parziale (due lunedì dopo la lezione odierna) si terrà una lezione di *recap* basata sugli argomenti richiesti dagli studenti; le richieste andranno inviate al docente entro l'11 dicembre (seguirà un avviso ufficiale).
> - **Esclusioni esplicite (pseudocodice ed esercizi numerici):** Per tutta la parte finale del corso introdotta da questa lezione in poi (approcci *policy-based* / *actor-critic* con deep learning, TRPO, PPO) e per la prossima lezione, **lo pseudocodice è completamente opzionale** e **non verrà mai chiesto** né al parziale né all'esame. Non verranno inoltre mai richiesti esercizi o esempi numerici su questi algoritmi.
> - **KL Divergence:** Non è necessario conoscere l'equazione della KL divergence mostrata nelle slide; all'esame può essere chiesto esclusivamente il concetto generale (ovvero che misura la distanza tra due distribuzioni e che tale distanza deve rimanere piccola per poter riutilizzare i dati ed effettuare l'aggiornamento).
> - **Argomenti fondamentali richiesti:** Di questa parte del corso (incluso PPO) saranno richiesti soltanto i concetti teorici fondamentali e le motivazioni alla base degli algoritmi (perché sono stati introdotti e quali problemi risolvono). In particolare, il docente ha evidenziato come importanti: il motivo per cui si riduce la varianza, il motivo per cui si vuole rompere la correlazione tra i dati e gli accorgimenti usati per gestire tali problemi in contesti di deep learning.