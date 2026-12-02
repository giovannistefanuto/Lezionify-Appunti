# Game Theory: Technical Announcements, Bayesian Games, and Mixed Strategies

## Didactic Overview
In this introductory lecture, the instructor provides important organizational announcements regarding the schedule of the remaining lectures, the delivery modes (online and in-person for exercise sessions), and the deadlines related to the projects and the exam. Subsequently, the lecture moves on to theoretical content, addressing the complexity of games with incomplete information, known as **Bayesian games**. The conceptual relationship between Bayesian games and game dynamics is analyzed, highlighting how Harsanyi's interpretation of **mixed strategies** can be seen as a form of uncertainty comparable to Bayesian types, in which the calculation of expected utilities plays a fundamental role in both static and dynamic contexts.

---

### Organizational Announcements and Course Logistics

Before getting into the core of the lecture, some important organizational announcements are shared:
- **Student representative elections:** Students are encouraged to vote, remembering that expressing one's opinion is fundamental.
- **Lecture schedule and delivery modes:** Today's lecture is the last one in person. For next week, due to travel, Monday's lecture will be held online on Zoom. The following lecture (Monday the 14th) will be dedicated to exercises: there will be a dual option, namely attending the lecture in person in the classroom of the second section (where a colleague will solve the exercises while the instructor will still be present to interact) or following via recorded video material uploaded online.
- **Seminar and Exams:** Prof. Marrioro's seminar will be held on Friday, December 2 at 8:30 (a time constrained by the online section schedule). The pre-exam session is set for **December 21**. Those taking the exam in December will still have to submit the project by January for grade recording; alternatively, it is possible to take the exam in February, always submitting the project beforehand. For managing project groups and titles, minor delays in communicating preferences (via email to Emanuele) are tolerated, provided that submitting identical projects is avoided.
- **Teaching materials:** In addition to the official slides, all videos from past lectures on dynamic Bayesian games will be made available. Today's version will be more direct and practical, useful as a synthesis, while the past videos offer a more extensive treatment.

---

### Limits of Subgame Perfect Equilibrium in Dynamic Bayesian Games

#### Introduction to Dynamic Games with Incomplete Information
When dealing with games that combine the dynamic component (sequential moves) and the Bayesian component (incomplete information modeled through the intervention of a "Nature" player who chooses the types), complexity increases.

In a static Bayesian game, the reference solution concept is the **Bayesian Nash Equilibrium (BNE)**, which extends the standard Nash equilibrium by taking into account beliefs and utility expectations based on the probability distributions of types.
In the same way that mathematics extends its number sets (from integers to fractions, up to real numbers) preserving general rules while introducing consistent extensions and definitions, game theory extends the concept of strategy (initially understood as a simple action, then extended to mixed strategies and type/node-dependent strategies) and, consequently, redefines the concept of equilibrium.

However, when extending static games to dynamic games, a fundamental limitation arises: the standard Nash equilibrium allows irrational behaviors *off-the-path*, leaving room for non-credible threats. To solve this problem in dynamic games with perfect/imperfect information, the **Subgame Perfect Equilibrium (SPE)** is used, which requires the strategy to be a Nash equilibrium in every single subgame.

The central question is: **can we directly use the Subgame Perfect Equilibrium even when we extend Bayesian games to dynamic contexts?** The answer is **no**, or rather, SPE alone is no longer sufficient to eliminate all anomalies.

---

#### The Classic Entry Game and the Problem of Non-Credible Threats
To understand the limitation, let us start with the simplest possible dynamic game: the **Entry Game**.

- **Structure:** Player 1 decides whether to **Enter (E)** or **Stay out (O)**. If they enter, Player 2 can decide whether to **Fight (F)** or **Accommodate (A)**.
- **Payoffs:**
  - If Player 1 stays out ($O$), the standard outcome is $(0, 2)$ (Player 2 enjoys the entire "treasure" worth 2 alone).
  - If Player 1 enters ($E$) and Player 2 accommodates ($A$), they share the points (e.g. $(1, 1)$).
  - If Player 1 enters ($E$) and Player 2 fights ($F$), both receive a negative payoff $(-1, -1)$.

Analyzing the subgames, the only rational choice for Player 2 in the subgame following entry is to **Accommodate ($A$)**, since fighting would give them a worse payoff. Consequently, the only Subgame Perfect Equilibrium is $(E, A)$.

There is, however, a "stable" but paradoxical Nash equilibrium: the strategy pair $(O, F)$.
Why is $(O, F)$ a Nash equilibrium?
- If Player 2 plays $F$ (threatening to fight), Player 1 prefers to stay out ($O$) to avoid the payoff $(-1, -1)$.
- In turn, if Player 1 stays out, Player 2 does not care what to do in the subgame (they can equally well play $A$ or $F$), so the choice of $F$ does not give rise to a profitable unilateral deviation.

**The problem:** $(O, F)$ rests on a **non-credible threat**. Player 2 threatens: *"If you enter, I will fight you"*, but this is an empty threat because, if the opponent actually entered, fighting would no longer be worthwhile for Player 2.

---

#### Introducing Types (The Screening Game)
Now suppose that Player 2 is not a single predetermined type, but can belong to two categories with a certain *prior* probability:
1. **Normal Type:** A standard player who prefers to accommodate rather than fight (or suffer damage).
2. **"Crazy" Type:** A player who actually enjoys fighting, so their payoff from fighting is higher than that from accommodating.

Modeling this kind of uncertainty turns the game into a **screening game** (or a conceptual application similar to the "Wizard of Oz", where the entrant must decide whether to go beyond the screen/curtain knowing that they might face a real danger or a bluff).

If we define $P$ as the probability that Player 2 is Normal (e.g. $P = 2/3$) and $1-P$ as the probability that they are "Crazy" ($1-P = 1/3$), we can calculate the expected utility for each combination of choices.

```mermaid
flowchart TD
    classDef start fill:#f9f,stroke:#333,stroke-width:2px;
    classDef player fill:#bbf,stroke:#333,stroke-width:2px;
    classDef outcome fill:#bfb,stroke:#333,stroke-width:2px;

    N["Nature (Chooses P2's type)"]:::start -->|"$P = 2/3$"| P2_Normal["Player 2: Normal"]:::player
    N -->|"$1-P = 1/3$"| P2_Crazy["Player 2: Crazy"]:::player
    
    P2_Normal --> P1_Node["Player 1: Enter (E) or Stay out (O)"]:::player
    P2_Crazy --> P1_Node
```

By constructing the matrix of the extended normal forms, we can calculate the Nash equilibria of the extended game. Here too, strategies based on non-credible threats appear (where the normal player threatens to fight even though it is not in their interest), but the analysis becomes subtler depending on the numerical value of $P$ (the prior probability). If $P$ is high (e.g. $2/3$), entry is worthwhile because it is highly likely that the entrant will encounter the "normal" type who will accommodate; if $P$ is very low (e.g. $0.1$), the risk of encountering the "crazy" type is too high and staying out is preferable.

---

#### The Failure of SPE in Games with Information Sets
Consider a slightly more complex variant in which the **Entrant (Player 1)** has two types (e.g. *Competitive* or *Weak*), while the Incumbent (Player 2) must decide whether to fight or accommodate without knowing the entrant's exact type with certainty, because an **information set** connects the decision nodes.

```mermaid
flowchart TD
    classDef infoSet fill:#ff9,stroke:#333,stroke-width:2px;
    classDef player fill:#bbf,stroke:#333,stroke-width:2px;

    P1["Player 1 (Competitive or Weak)"]:::player -->|Enter if Competitive| Node1["Node 1"]
    P1 -->|Enter if Weak| Node2["Node 2"]
    
    subgraph "P2 Information Set"
        Node1 --- Node2
    end
    
    Node1 --> P2["Player 2: Fight (F) or Accommodate (A)"]:::player
    Node2 --> P2
```

In this kind of dynamic game with imperfect information (represented by information sets):
1. **Inability to Apply Backward Induction:** There is no isolated "last node" from which to work backward, since the nodes are connected by information sets that "cut across" the subgames.
2. **The technical problem with SPE:** If we convert the extensive form into normal form, we can identify multiple Nash equilibria. Some of these appear irrational and based on non-credible threats (such as the equilibrium in which the Incumbent threatens always to fight, inducing the entrant always to stay out through fear).

However, strictly applying the definition of **Subgame Perfect Equilibrium**:
- A subgame must start at a single node that constitutes a singleton information set and include all successors of that node.
- Because information sets connect different branches of the tree, **the only subgame of the entire tree is often the whole game itself**.

Consequently, **any Nash equilibrium of the whole game is technically also a Subgame Perfect Equilibrium**, since there are no internal proper subgames on which to test the optimality condition.

This demonstrates the failure and insufficiency of the Subgame Perfect Equilibrium concept when applied directly to dynamic games with incomplete/asymmetric information: SPE fails to eliminate equilibria based on non-credible threats because the structure of the information sets prevents decomposition into meaningful subgames. Overcoming this limitation will require more advanced refinement concepts based on belief updating (such as *Perfect Bayesian Equilibria*).

---

### Introduction to Perfect Bayesian Equilibrium (PBE) and the System of Beliefs

In complex dynamic games, eliminating non-perfect equilibria (Subgame Perfect Equilibria, SPE) encounters a fundamental technical limitation: **off the equilibrium path**, choices are never activated. Consequently, the model cannot verify whether an unchosen move is actually "foolish" or not.

To overcome this limitation and formalize sequential rationality even where actions are not observed, an extension of Bayesian Equilibrium is introduced: **Perfect Bayesian Equilibrium (PBE)**.

#### The System of Beliefs ($\mu$)
In Bayesian games, we cannot simply assume that we are on one particular branch of the decision tree while discarding the other. We must assign a nonzero probability of being at each node of a non-singleton information set (an information set containing several indistinguishable nodes).

*   **Definition**: The **system of beliefs**, denoted by $\mu$, is a valid probability distribution assigning to each node in an information set the probability of being at that particular point.
*   The probabilities assigned to the nodes of the same information set must sum to 1 (e.g. $\mu_{X_1} + \mu_{X_2} = 1$).
*   **Status on the equilibrium path**: A node is *on the equilibrium path* if it is reached with probability greater than zero ($\mathbb{P} > 0$). It is *off the equilibrium path* if it is reached with probability zero ($\mathbb{P} = 0$).

#### Applying Bayes' Rule
For nodes on the equilibrium path, beliefs must be rigorously updated using **Bayes' Rule**.

Suppose Player 1 enters using a mixed strategy in which they play *Enter* with probability $Q_C$ (if competitive) and $Q_W$ (if weak). The belief of being at node $X_1$ (i.e. that the player is weak, given that they have entered) is calculated as:

$$\mu(X_1) = \frac{\mathbb{P}(\text{Entrata} \mid \text{Debole}) \cdot \mathbb{P}(\text{Debole})}{\mathbb{P}(\text{Entrata})}$$

Expanding the terms gives:

$$\mu_{X_1} = \frac{P \cdot Q_C}{P \cdot Q_C + (1 - P) \cdot Q_W}$$

If applying Bayes' rule produces an indeterminate form such as $\frac{0}{0}$ (typical of nodes *off the equilibrium path*), belief values become formally arbitrary, but equilibrium still requires at least one irrational choice to be ruled out by any consistent system of beliefs.

---

### Signaling Games

**Signaling games** are a fascinating and fundamental category of dynamic Bayesian games, with extensive applications in cryptography, cybersecurity, and distributed communication systems.

```mermaid
flowchart TD
    N["Nature"] -->|"Chooses the type (v, 1-v)"| P1["Player 1 (Sends the Signal: A or B)"]
    P1 -->|"Observes the signal"| P2["Player 2 (Updates beliefs with μ)"]
    P2 -->|"Final choice: X or Y"| PAY["Final Payoffs"]

    style N fill:#e1f5fe,stroke:#01579b,stroke-width:2px;
    style P1 fill:#fff9c4,stroke:#fbc02d,stroke-width:2px;
    style P2 fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
    style PAY fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px;
```

#### General Structure
1. **Nature** moves first, choosing Player 1's **type** with a given probability (e.g. $v$ and $1-v$).
2. **Player 1** observes their own type and makes a move (action) that serves as a **signal** to Player 2.
3. **Player 2** observes the signal (but does not know Player 1's original type) and chooses their own action. To do so, Player 2 updates their estimates of Player 1's type, moving from the *prior* to the *posterior* through the system of beliefs $\mu$.

#### Types of Equilibrium in Signaling Games
The analysis of signaling games mainly seeks two standard equilibrium configurations:

*   **Separating Equilibrium**: Player 1 takes different actions depending on their type (e.g. choosing $A$ if type 1, and $B$ if type 2). In this way, the signal perfectly reveals the type: Player 2's system of beliefs assigns probability $100\%$ to one type and $0\%$ to the other.
*   **Pooling Equilibrium**: Player 1 takes exactly the same action regardless of their type (e.g. always choosing $A$). The signal provides no additional information, and Player 2's system of beliefs simply coincides with the *prior* distribution.
*   **Partially Pooling / Semi-Separating Equilibria**: Intermediate situations in which some types pool together and others separate, often involving mixed strategies.

---

### Case Study: The "Zoe" Signaling Game

To understand the computational complexity and conversion of a signaling game into normal form, let us analyze a practical example (inspired by relationship dynamics):

*   **Player 1 (Ann)**: Has a hidden type. She may be *Jealous* (with probability $0.8$) or *Calm/Easygoing* (with probability $0.2$).
*   **Ann's Signal**: She can remain silent ($S$) or criticize/insult Zoe ($T$).
*   **Player 2 (Brian)**: Receives the signal and decides whether to go out with Zoe ($C$) or decline the invitation ($D$).

#### Strategy Space
Since Player 1 has two types and two possible actions for each, and Player 2 must respond to two different reactions from Ann ($S$ or $T$), both players have an extended strategy space (**matrices of size $4 \times 4$**):

*   **Ann's Strategies**: Defined by specifying the action for each type (e.g. *remain silent if jealous, insult if easygoing* $\to ST$).
*   **Brian's Strategies**: Defined as pairs of responses conditional on the signal received (e.g. *Accept if silent, Decline if insulting* $\to CD$).

#### Calculating Payoffs in Normal Form
Calculating the payoffs in the normal-form matrix requires averaging the outcomes of the tree's branches, weighting them by the probabilities of Ann's types and Brian's strategic responses:

1.  **Simple Cases (e.g. Ann's $SS$ Strategy)**: Ann always chooses silence ($S$) regardless of her type. Consequently, the second branch of the tree (corresponding to $T$) is never traversed. The expected payoff is calculated by weighting only the outcomes associated with $S$ according to the type probability ($0.8$ for jealous, $0.2$ for easygoing):
    
    $$\text{Payoff atteso} = (-6 \cdot 0.8) + (-1 \cdot 0.2) = -5$$

2.  **Cases with Mixed/Conditional Strategies (e.g. $ST$ or $TS$)**: When Ann's choices depend strictly on her type (e.g. she plays $S$ if jealous, and $T$ if easygoing), the evaluation requires separately considering the corresponding subsets of branches in the decision tree, keeping track of Brian's corresponding response column ($CC, CD, DC, DD$).

---

### Analysis of the 5 Nash Equilibria and Beliefs

Returning to the previous example, the dynamics become considerably richer because no fewer than five **Nash Equilibria** emerge. Standard literature usually stops at one or two, but here the complexity is greater: we have three equilibria in *pure strategies* and two in *mixed strategies*.

**Key Concept**: *Be careful in the exam!* If you tell me that a certain profile is a *Perfect Bayesian Equilibrium* (PBE) solely because it is a Nash equilibrium, the answer is no. The fundamental check is missing: we must always specify and validate the **system of beliefs**. Without consistent beliefs, it cannot be a PBE.

To analyze beliefs in this game, we introduce two key variables for Brian's uncertainties:
- $\mu_S$: the probability that Anne is jealous given that she chooses to remain silent ($S$).
- $\mu_T$: the probability that Anne is jealous given that she chooses to play $T$.

#### 1. Pure-Strategy Equilibria and Pooling

Let us begin by evaluating the possible scenarios:
* **Separating Strategies**: In a separating equilibrium, Anne would play different actions depending on her type (e.g. $ST$). The beliefs would be immediate: $\mu_S = 1$ and $\mu_T = 0$. However, none of the five Nash equilibria in this game uses a purely separating strategy.

* **First Equilibrium ($SS \ DD$)**: This corresponds to the ideal equilibrium for an easygoing couple. Anne says nothing ($SS$) and Brian immediately understands, canceling his plans with Zoe ($DD$).
  - Since Anne chooses $S$ regardless of her type, observing $S$ provides no additional information. Brian must use the *prior* probability: $\mu_S = (0.8, 0.2)$.
  - As for $\mu_T$ (action $T$ is never played), we must still define it to ensure that Brian acts rationally even *off the equilibrium path*.
  - If Brian chooses $D$ when Anne plays $T$, his certain payoff is $0$. Choosing $C$ would give him $-3$ or $2$. For $D$ to be optimal, the probability of a violent reaction must be high enough to make coffee with Zoe undesirable. Mathematically, imposing the optimality condition:
    $$0 \geq -3\mu_T + 2(1 - \mu_T)$$
    From this we obtain that the system of beliefs must satisfy $\mu_T \geq 0.4$.

* **Second Equilibrium ($SS \ DC$)**: The mirror image of the previous one. In this case, if Anne were hypothetically to play $T$, Brian would still go for coffee ($C$). This is sustainable if Brian is optimistic (or reckless) and believes that the probability of her being jealous is low, namely $\mu_T < 0.4$.

* **Third Equilibrium ($TT \ CD$)**: A *pooling* equilibrium in which Anne always plays $T$ ($TT$).
  - The belief after observing $T$ is simply the prior, namely $\mu_T = 0.8$.
  - To support Brian's choice to play $C$ when Anne is silent (action $S$ , which is never observed), the beliefs $\mu_S$ must lead him to believe that, deep down, she is not so jealous.

#### 2. Mixed-Strategy Equilibria

In addition to pure strategies, the system supports fairly elaborate mixed configurations.

* **Mixed Equilibrium (PD4)**:
  - Anne always plays $T$ ($TT$).
  - Brian is indifferent between $CD$ and $DD$, mixing between them. This indifference requires the off-path belief to be $\mu_S = 0.4$.
  - In fact, there is an entire infinite class of equilibria in which Anne chooses $D$ and Brian responds with the prior and a mix of $CD$.

* **The "Best" Equilibrium (Full Mixing)**:
  The most realistic and complex case, in which both players mix their strategies:
  - Anne uses a mix of strategies $SS$ and $TS$ (the easygoing type always remains silent, while the jealous type sometimes "tears Zoe apart" to send a clear signal).
  - Brian mixes between $CD$ and $DD$.
  - Applying *Bayes' rule*:
    $$\mu_T = 1$$ (since the only case in which $T$ is played is when she is jealous).
    Whereas for $\mu_S$, requiring Brian to be indifferent between $C$ and $D$ (recalling the dynamics of the *Battle of the Sexes*), we obtain $\mu_S = 0.4$ and a mixing probability $q = 1/6$.

```mermaid
flowchart TD
    Start["Analysis of PBE in the Exercise"] --> Pure["Pure-Strategy / Pooling Equilibria"]
    Start --> Mixed["Mixed-Strategy Equilibria"]
    
    Pure --> P1["SS DD ($\mu_T \geq 0.4$)"]
    Pure --> P2["SS DC ($\mu_T < 0.4$)"]
    Pure --> P3["TT CD ($\mu_S$ consistent)"]
    
    Mixed --> M1["Pooling on T with Brian mixing ($CD / DD$)"]
    Mixed --> M2["Full Mixing: Anne ($SS / TS$) & Brian ($CD / DD$)"]
    
    style Start fill:#f9f,stroke:#333,stroke-width:2px
    style Pure fill:#bbf,stroke:#333,stroke-width:2px
    style Mixed fill:#bfb,stroke:#333,stroke-width:2px
```

---

> [!NOTE]
> ### Exam Notes and Instructor Announcements
> - **Pre-examination:** Scheduled for **December 21**. The instructor recalls that this is an additional option that does not preclude the regular February session. If students choose to take the exam in December, they must still submit the project, and the final grade will be recorded after the project is submitted in January (by the end of January). The same applies to those taking the exam in February.
> - **Projects:** Students who forgot to register for the project are told to write to Emanuele to resolve the situation (the deadline was not particularly strict, but it is important to provide an indication of the title/ideas and group members, avoiding identical projects).
> - **Subsequent lectures and catch-up exercises:** Next week there will be an online lecture on Monday, and another lecture on Monday the **14th** (an exercise session). On the 14th, students may attend in person (in the classroom and at the time indicated together with the other section) or follow recorded videos online, which the instructor will upload to cover the missing exercises.
> - **Seminar:** A seminar by Professor Marrioro is scheduled for Friday, **December 2** (at 8:30).
