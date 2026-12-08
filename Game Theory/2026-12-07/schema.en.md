# Applications of Bayesian Games: Signaling Games and Strategic Choices

## Teaching Overview

This lesson explores the practical applications of **Bayesian Games** to classic economic and strategic scenarios, while also offering modeling insights adaptable to engineering contexts, such as telecommunications networks or distributed systems. 

The first part of the discussion focuses on the analysis of a classic **Signaling Game** applied to the world of higher education and the labor market: *is it worth earning a master's degree after a bachelor's degree, or is it just "a useless piece of paper" compared to entering the workforce immediately?*

Through this game-theoretic formulation, the fundamental concepts guiding the analysis are introduced:
* **Asymmetry and Private Information:** the candidate (Player 1) knows their own skill level perfectly — high ($H$, *highly skilled*) or low ($L$, *lowly skilled*) — whereas the employer (Player 2) only has a prior probability distribution (*prior*) $p$ over the candidate's type (thus overcoming the cognitive biases of personal evaluation).
* **Cost and payoff structure:** obtaining the degree entails an effort that varies depending on the type ($C_H = 2$ for the high profile, $C_L = 5$ for the low one, versus zero cost without the degree), while the employer assigns managerial positions (salary $10$) or operational ones (*blue collar*, salary $6$), obtaining a net profit that depends exclusively on the worker's actual abilities and the assigned role.
* **Key Concept — The degree as a signal:** despite the strong assumption that the degree adds no intrinsic productivity to the worker, the difference in attainment costs ($C_H < C_L$) allows the academic degree to be modeled as a **signal**. The objective of the analysis is to verify whether this mechanism can generate a **separating strategy**, enabling the employer to distinguish the more capable candidates and efficiently allocate managerial positions.

---

### 1. Introduction: The Master's Degree as a Signaling Game

In this section, we analyze a classic application of Bayesian game theory: the **Signaling Game** applied to higher education. Although the example concerns a very concrete economic and social scenario, the same logic can be transposed to any interaction in distributed systems or telecommunications networks in which a node must indirectly communicate its characteristics.

The starting dilemma is familiar to any student who has just completed a bachelor's degree: **is it worth enrolling in a master's degree, or is it better to enter the labor market immediately?**
It is often said that a degree is "just a piece of paper", useless for practical purposes, and that it is better to start working immediately to gain experience. To test whether this thesis holds up from a rational standpoint, we model the situation by assuming the most unfavorable hypothesis for the university: **we assume that studying for a master's degree does not increase the student's skills at all**, but serves solely as a potential signal sent to the labor market.

---

### 2. Modeling the Game: Players, Types, Costs, and Utilities

The game involves two subjects interacting in a context of asymmetric information.

#### Player 1: The Student and Private Information

**Player 1** is a student who has just graduated with a bachelor's degree. In a Bayesian setting, Nature assigns Player 1 a private **Type**, known to the student but hidden from the rest of the world:

* **Type $H$ (Highly skilled / brilliant):** a gifted and capable student, with a *prior* probability equal to $p$.
* **Type $L$ (Lowly skilled / less brilliant):** a student with lower academic abilities, with a *prior* probability equal to $1 - p$.

The student can choose between two actions:
* **$U$ (Undergraduate):** stop at the bachelor's degree, with zero cost ($C = 0$).
* **$D$ (Degree):** earn the master's degree.

The cost of the master's degree is not understood only in financial terms, but especially in terms of the effort and time needed to understand the subjects and pass the exams. Consequently, this cost depends on the student's type:
* For a brilliant student ($H$), graduating is easier: $C_H = 2$.
* For a less brilliant student ($L$), graduating is still possible, but requires a much greater effort: $C_L = 5$.

#### Player 2: The Employer and Payoffs

**Player 2** is an employer (Employer) who must hire the candidate and assign them a role, choosing between two options:
* **$M$ (Manager position):** a managerial position, with salary $w_M = 10$.
* **$B$ (Blue collar job):** a basic operational position, with salary $w_B = 6$.

The overall utility of Player 1 is given by the difference between the salary received and the cost incurred to study:
$$u_1 = w - C$$
Clearly, the ideal scenario for any student would be to obtain a managerial position without having to study ($u_1 = 10 - 0 = 10$), whereas the worst scenario occurs for the type $L$ student who bears the effort of the master's degree ($C_L = 5$) yet still ends up in an operational position ($u_1 = 6 - 5 = 1$).

As for **Player 2**, we directly compute their net profit. As anticipated, we assume that the academic degree *does not affect productivity*: the employer's utility depends exclusively on the worker's intrinsic abilities and the assigned role:

| Worker Type | Managerial Position ($M$) | Operational Position ($B$) |
| :--- | :---: | :---: |
| **Brilliant ($H$)** | $10$ | $5$ |
| **Less brilliant ($L$)** | $0$ | $3$ |

This matrix reflects a real-world dynamic: a capable worker always performs better, but assigning the managerial role is much riskier for the company. Entrusting an operational role to a less capable person still produces a small gain ($3$), whereas putting them in charge of managing the company wipes out profits ($0$).

#### Tree Structure and Information Sets

The game has a sequential dynamic structure. Nature chooses Player 1's type ($H$ or $L$). Player 1 knows their own type and sends a **Signal** by choosing $U$ or $D$. Player 2 cannot observe the student's type, but observes the chosen signal ($U$ or $D$): they are therefore faced with two **non-singleton information sets**, one corresponding to observing $U$ and one corresponding to observing $D$.

```mermaid
flowchart TD
    accTitle: Signaling Game Tree for the Master's Degree
    accDescr: Extensive-form representation of the game between student and employer with its information sets and final payoffs.

    N(["Nature"]):::nature -->|"$p$ (Type $H$)"| P1H(["Player 1 ($H$)"]):::p1
    N -->|"$1-p$ (Type $L$)"| P1L(["Player 1 ($L$)"]):::p1

    P1H -->|"$U$ (cost $0$)"| P2HU(["$H, U$"]):::infoU
    P1H -->|"$D$ (cost $2$)"| P2HD(["$H, D$"]):::infoD
    P1L -->|"$U$ (cost $0$)"| P2LU(["$L, U$"]):::infoU
    P1L -->|"$D$ (cost $5$)"| P2LD(["$L, D$"]):::infoD

    subgraph InfoU ["Information set after U (beliefs: $\mu_U$, $1-\mu_U$)"]
        P2HU
        P2LU
    end

    subgraph InfoD ["Information set after D (beliefs: $\mu_D$, $1-\mu_D$)"]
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

### 3. Beliefs and Bayes's Rule

Since we are not looking for simple Nash Equilibria, but rather **Perfect Bayesian Equilibria (PBE)**, it is mandatory to specify Player 2's **Beliefs** at each of their two information sets:
* $\mu_U$: probability that Player 2 assigns to the student being of type $H$, having observed signal $U$ (consequently, they assign probability $1 - \mu_U$ to type $L$).
* $\mu_D$: probability that Player 2 assigns to type $H$, having observed signal $D$ (with probability $1 - \mu_D$ for type $L$).

#### General Formulation of Beliefs

In general, Player 2 can hypothesize that Player 1 adopts a mixed strategy, choosing action $U$ with probability $\sigma_H$ when of type $H$ and with probability $\sigma_L$ when of type $L$ (and thus choosing $D$ with probability $1 - \sigma_H$ and $1 - \sigma_L$). Applying **Bayes's rule**, beliefs are calculated as the ratio between the probability of being at the specific node $H$ and the total probability of entering that information set:

$$\mu_U = \frac{p \sigma_H}{p \sigma_H + (1 - p)\sigma_L}$$

$$\mu_D = \frac{p (1 - \sigma_H)}{p (1 - \sigma_H) + (1 - p)(1 - \sigma_L)}$$

#### The Problem of Off-Equilibrium Paths

> **Key Concept — Beliefs on Off-Equilibrium Paths:**
> Bayes's formulas include pure strategies ($\sigma_H, \sigma_L \in \{0, 1\}$) as special cases, but great care must be taken with the denominator. If, for example, no student ever earns the degree ($\sigma_H = \sigma_L = 1$), the information set corresponding to $U$ is always reached and the belief coincides with the *prior*: $\mu_U = p$.
> Conversely, the information set corresponding to $D$ is never reached and the formula for $\mu_D$ yields the indeterminate form $\frac{0}{0}$. When Bayes's rule is not applicable along an off-equilibrium path, the associated belief ($\mu_D$) becomes **arbitrary**: we must then verify for which interval of values of this arbitrary belief the strategy remains sequentially rational.

---

### 4. Normal Form Representation and Strategies

To identify the equilibria, we can construct the **Normal Form** representation of the game. However, we must be careful to correctly count the strategies of both players, which in both cases are $4$, though for different reasons:

1. **Player 1's strategies (Bayesian nature):** Player 1 knows their own type and must decide what to do in both eventualities (if they are $H$ and if they are $L$). Their $4$ possible strategies are ordered pairs $(\text{azione se } H, \text{azione se } L)$:
   * **$UU$** and **$DD$**: **Pooling strategies**, in which the student makes the same choice regardless of type (nobody graduates or everybody graduates).
   * **$UD$** and **$DU$**: **Separating strategies**, in which different types send different signals. In particular, $DU$ represents the intuitive scenario where only brilliant students earn the master's degree, while $UD$ represents the opposite scenario (only less brilliant students graduate).

2. **Player 2's strategies (dynamic nature):** Player 2 has no private type, but acts after observing P1's move. Their strategy is an ordered pair $(\text{azione dopo } U, \text{azione dopo } D)$, which gives rise to $4$ strategies: **$MM, MB, BM, BB$**.

Assigning a numerical value to the *prior*, for example $p = \frac{1}{4}$ (assuming that highly brilliant individuals are less frequent in the population than less gifted ones), and calculating the expected payoffs for the $4 \times 4$ matrix, two important preliminary aspects emerge:
* The strategy **$UD$** is **strictly dominated**: a scenario in which only less brilliant students bear the cost of the degree while the most brilliant ones forgo it is never rational.
* The game possesses two pure-strategy Nash Equilibria (in addition to a more complex mixed-strategy equilibrium, omitted here).

---

### 5. Analysis of Perfect Bayesian Equilibria (PBE)

Let us analyze the two pure-strategy equilibria in detail and verify the beliefs that sustain them as Perfect Bayesian Equilibria, examining their meaning in the context of higher education.

#### Separating Equilibrium: $(DU, BM)$

In this equilibrium, type $H$ students earn the master's degree ($D$), while type $L$ students stop at the bachelor's degree ($U$). The employer assigns an operational position ($B$) to those without a master's degree and a managerial position ($M$) to those who hold one.

* **Belief system:** since strategy $DU$ is separating, the signal reveals the candidate's type with certainty. Applying Bayes's rule yields:
  $$\mu_D = 1 \qquad \text{e} \qquad \mu_U = 0$$
* **Meaning:** even if the master's degree is "just a piece of paper" that does not increase skills, it functions perfectly as an **information filter**. The lower cost for brilliant students ($C_H = 2$) makes it worthwhile to graduate in order to access the managerial salary ($10 - 2 = 8 > 6$), whereas for less gifted students the cost is prohibitive compared to the marginal benefit ($10 - 5 = 5 < 6$). Students self-select and the employer is able to distinguish profiles without error.

#### Pooling Equilibrium: $(UU, BB)$

However, there is also a second equilibrium, much less desirable for society. In this case, no student earns the master's degree ($UU$) and the employer assigns everyone an operational position ($BB$), both upon observing $U$ and in the (off-equilibrium) event of observing $D$.

* **Belief system:**
  * Along the equilibrium path ($U$), since all types play $U$, observing this signal provides no new information. The belief remains equal to the *prior*:
    $$\mu_U = p = \frac{1}{4}$$
    *(Note: teaching check — with $\mu_U = 1/4$, after $U$ the employer obtains $3{,}5$ by choosing $B$ versus $2{,}5$ by choosing $M$, so $B$ is indeed optimal).*
  * Along the off-equilibrium path ($D$), Bayes's rule returns $\frac{0}{0}$: $\mu_D$ is therefore **arbitrary**.

> **Key Concept — Sequential Rationality Condition for the Pooling Equilibrium:**
> For the equilibrium $(UU, BB)$ to be a valid PBE, Player 2's choice to assign an operational position ($B$) even in the hypothetical case where someone graduates ($D$) must be rational with respect to their belief $\mu_D$.
> In particular, $\mu_D$ **cannot be equal to $1$**: if the employer were certain that the rare graduate is brilliant ($\mu_D = 1$), it would be in their interest to offer them the managerial role ($M$).
> For $B$ to be preferable to $M$ after observing $D$, the expected utility of $B$ must exceed that of $M$:
> $$\mu_D \cdot 5 + (1 - \mu_D) \cdot 3 > \mu_D \cdot 10 + (1 - \mu_D) \cdot 0$$
> Working out the algebra:
> $$3 + 2\mu_D > 10\mu_D \implies 8\mu_D < 3 \implies \mu_D < \frac{3}{8}$$
> Therefore, the equilibrium in which nobody graduates is sustainable if and only if the employer believes that, should someone present a master's degree, that person is actually brilliant in **fewer than $\frac{3}{8}$ of cases**.

#### Policy, Educational, and Engineering Considerations

The existence of these two multiple equilibria offers insights of great practical relevance:

1. **The selective role of the university:** if a university system lowers the bar too much and allows too many unqualified students to graduate, the belief $\mu_D$ drops below the critical threshold (here $\frac{3}{8}$). When the degree ceases to be a reliable signal of ability, society as a whole can slide toward the pooling equilibrium $(UU, BB)$: nobody invests in higher education anymore and everyone ends up performing low-skilled jobs. It is precisely to prevent this collapse that faculty must maintain rigorous grading standards.
2. **Policy direction and engineering choice:** when a system exhibits multiple Nash equilibria, which of the two the system polarizes toward depends on strategic direction. In the socio-economic sphere, this is an industrial and educational policy choice (aiming for high-tech sectors and selective universities versus economies based on basic jobs); in the engineering sphere, for instance in network protocol design, it represents a genuine **engineering choice** on how to structure signaling costs to steer the system toward the desired equilibrium.

---

### Introduction to Reputation Building: Cooperation in Finite Games

In this section, we analyze a second example of a Bayesian Game called **Reputation Building**, which represents a Bayesian version of the finitely repeated Prisoner's Dilemma. The goal is to understand whether and how collaboration can emerge among selfish, rational players without having to resort to the unrealistic assumption of an infinite game.

#### The Limit of Complete Rationality in Finite Games
In the classic Prisoner's Dilemma, both players prefer to defect rather than collaborate, even though they know that cooperating would benefit both. This negative dynamic does not change if we repeat the game a finite number of times $T$ under complete information:
* In the last round (suppose the world ends in three days), there is no reason to cooperate because there will be no future interactions.
* Since players are fully rational and forward-looking, they apply **backward induction**: anticipating that no one will cooperate in the last round, they will not cooperate in the second-to-last round either, and so on back to the first round.
* Consequently, the unique Subgame Perfect Equilibrium (SPE) prescribes the complete absence of cooperation.

To obtain cooperation in the standard case, one needed either multiple equilibria (to apply *carrot-and-stick* strategies) or an **infinitely repeated** horizon, where the discount factor $\delta$ reflects the probability of continuing to play tomorrow and the threat of eternal punishment (*Grim Trigger*) makes it worthwhile to cooperate forever.

> **Key Concept:** Assuming an infinite game is often utopian. However, it is possible to achieve cooperation even in a **finitely repeated** game by introducing a dose of **incomplete information**. Players do not collaborate because they like each other, but out of pure self-interest: they are afraid that the opponent might be "vindictive" and punish them in subsequent rounds.

---

### Formulation of the Bayesian Prisoner's Dilemma

Consider a repeated Prisoner's Dilemma in which the possible actions for each player are **Cooperate ($C$)** and **Defect ($D$)**.

*Note: Step integrated for pedagogical clarity.* To faithfully reconstruct all expected payoff calculations carried out in class, we write out the stage-game payoff matrix consistent with the numerical values used by the instructor:

$$
\begin{array}{c|cc}
A \backslash B & C & D \\
\hline
C & (1, 1) & (-1, 2) \\
D & (2, -1) & (0, 0)
\end{array}
$$

Let us verify that this is indeed a full-fledged Prisoner's Dilemma: for both players, the temptation to defect ($2$) exceeds the reward for cooperation ($1$), which in turn exceeds the punishment for mutual defection ($0$) and the sucker's payoff ($-1$). The unique Nash Equilibrium of the complete-information stage game is therefore $(D, D)$, with payoff $(0, 0)$.

#### Player Types
We introduce informational asymmetry by modifying the nature of player $A$:
* **Player $B$:** has only one type and is always a standard **Strategic** player (rational and selfish, maximizing the payoffs in the matrix above).
* **Player $A$:** can belong to two different types drawn by Nature before the start of the game:
  1. **Grim Trigger Type** (with prior probability $p$): does not act strategically/selfishly with respect to the standard matrix (formally, it is as if they have modified utilities). They always start by cooperating ($C$) in the first round and continue playing $C$ as long as both cooperate; however, if the opponent betrays them by playing $D$ even once, the Grim Trigger retaliates by playing $D$ for the entire remainder of the game.
  2. **Strategic Type** (with probability $1 - p$): is a classic rational player who maximizes their own payoffs.

Since $A$ has two possible "minds", it is as if we are analyzing a game with three agents: Grim Trigger $A$, Strategic $A$, and Strategic $B$.

#### The Trivial Case: Single-Shot Game ($T = 1$)
If the game is played only once, the Grim Trigger automatically plays $C$ (by its initial programming). However, for Strategic $A$ and for $B$, the dominant strategy in the single-shot game remains $D$: neither of the two strategic players has any interest in cooperating because there are no future rounds in which to suffer punishment.

---

### Analysis of the Two-Stage Repeated Game ($T = 2$)

When the game is repeated twice, a surprising result emerges. There exists a unique **Perfect Bayesian Equilibrium (PBE)** with the following characteristics:
* In **Round 2** (the final stage), both Strategic $A$ and $B$ always choose $D$. Indeed, the last round represents the "end of the world": since there are no subsequent rounds, the dominant strategy for any rational player is to defect. The Grim Trigger type, instead, follows its automatic rule: it plays $C$ if there was mutual cooperation $(C, C)$ in Round 1, or $D$ if someone defected.
* In **Round 1**, Strategic $A$ chooses $D$, whereas player $B$ (despite being purely strategic!) chooses to **cooperate ($C$)** if and only if $p > \frac{1}{2}$.

#### Proof of the Threshold $p > \frac{1}{2}$
In Round 1, $B$ does not know $A$'s type, so their **prior belief** that $A$ is Grim Trigger is equal to $p$. Knowing that in Round 2 they will definitely play $D$, let us compare $B$'s two options in Round 1:

1. **$B$ plays $C$ in Round 1 (overall strategy $(C, D)$):**
   * If $A$ is Grim Trigger (probability $p$): in Round 1 $(C, C)$ is played and $B$ gets $1$. Having cooperated, in Round 2 the Grim Trigger plays $C$ again, allowing $B$ to betray it at the last moment by playing $D$ and collecting $2$. The total payoff for $B$ is $1 + 2 = 3$.
   * If $A$ is Strategic (probability $1 - p$): in Round 1 Strategic $A$ plays $D$, so $B$ suffers defection and gets $-1$. In Round 2 both play $D$ and $B$ gets $0$. The total payoff for $B$ is $-1 + 0 = -1$.
   * The expected payoff for $B$ is therefore:
   $$E[u_B(C, D)] = 3p + (-1)(1 - p) = 4p - 1$$

2. **$B$ plays $D$ in Round 1 (overall strategy $(D, D)$):**
   * If $A$ is Grim Trigger (probability $p$): in Round 1 $B$ immediately betrays the Grim Trigger (which plays $C$), obtaining $2$. But starting in Round 2, the Grim Trigger punishes $B$ by playing $D$, leading to $(D, D)$ and thus $0$. Total: $2 + 0 = 2$.
   * If $A$ is Strategic (probability $1 - p$): $(D, D)$ is played in both rounds, obtaining $0 + 0 = 0$.
   * The expected payoff for $B$ is therefore:
   $$E[u_B(D, D)] = 2p + 0(1 - p) = 2p$$

Comparing the two alternatives, it is advantageous for $B$ to start by cooperating when:
$$4p - 1 > 2p \implies 2p > 1 \implies p > \frac{1}{2}$$

> **Key Concept:** When $p > \frac{1}{2}$, the strategic player $B$ cooperates in the first round not out of friendship toward $A$, but to exploit the potential trust of a Grim Trigger, avoiding its punishment in the second round and betraying it at the exact moment when it can no longer retaliate (the final round).

---

### Analysis of the Three-Stage Repeated Game ($T = 3$): Reputation Building

Let us still assume that $p > \frac{1}{2}$, but repeat the game for **three rounds**. In this case, in the unique existing PBE, **all players** — including Strategic $A$! — start the game by cooperating in Round 1.

Let us see why by analyzing both players at the first stage:
* **$B$'s choice in Round 1:** If $B$ were to play $D$, they would trigger retaliation from both the Grim Trigger and Strategic $A$, condemning the game to $(D, D)$ in rounds 2 and 3 (expected payoff $2p$). By cooperating, instead, they get $1$ immediately and enter the two-round subgame (expected payoff $1 + (4p - 1) = 4p > 2p$). Hence $B$ definitely plays $C$.
* **Strategic $A$'s choice in Round 1:** Here lies the heart of *Reputation Building*. Let $\mu_G$ denote $B$'s belief that $A$ is of the Grim Trigger type. At the beginning, $\mu_G = p > \frac{1}{2}$. Strategic $A$ has two paths:
  1. **Separating Strategy — $A$ plays $D$:** Since a Grim Trigger would never play $D$ in the first round, this move immediately reveals to $B$ that $A$ is Strategic ($\mu_G$ collapses to $0$). $A$ earns $2$ in the first round, but in rounds 2 and 3 $B$ will punish them by always playing $D$. It is a myopic deviation yielding a total payoff of $2 + 0 + 0 = 2$.
  2. **Pooling Strategy — $A$ plays $C$:** Strategic $A$ behaves exactly like the Grim Trigger. Upon observing $C$, $B$ acquires no new information about $A$'s type and retains the *prior* $\mu_G = p > \frac{1}{2}$. The remaining two rounds thus become identical to the $T = 2$ game analyzed above: in Round 2, $B$ plays $C$ hoping to exploit a Grim Trigger, while Strategic $A$ betrays them by playing $D$ (collecting $2$); in Round 3 both play $D$ ($0$). The total payoff for Strategic $A$ is $1 + 2 + 0 = 3$.

```mermaid
flowchart TD
    accTitle: Reputation choice of Strategic A in Round 1 for T = 3
    accDescr: Flowchart comparing the pooling strategy and the separating strategy for Strategic player A in the first round
    R1["Round 1: $B$ plays $C$ (since $p > 1/2$)"] --> Choice{"Choice of Strategic $A$"}
    Choice -->|"Plays $C$ (Pooling)"| BelKeep["$B$'s belief unchanged: $\mu_G = p > 1/2$"]
    Choice -->|"Plays $D$ (Separating)"| BelZero["$B$ discovers $A$'s type: $\mu_G = 0$"]
    BelKeep --> Sub2["Rounds 2-3 like $T=2$ game: $B$ plays $(C, D)$, $A$ plays $(D, D)$"]
    BelZero --> Punish["Rounds 2-3: mutual punishment $(D, D)$"]
    Sub2 --> PayPool["Total payoff $A$: $1 + 2 + 0 = 3$"]
    Punish --> PaySep["Total payoff $A$: $2 + 0 + 0 = 2$"]

    style PayPool fill:#e6f4ea,stroke:#1e8e3e,stroke-width:2px
    style PaySep fill:#fce8e6,stroke:#d93025,stroke-width:2px
```

Since $3 > 2$, it is in Strategic $A$'s best interest to hide their selfish nature and pretend to be a reliable collaborator in Round 1.

> **Key Concept:** Unlike Friedman's result on infinite games (where players cooperate forever), here strategic players begin by collaborating even though they know full well that sooner or later they will "stab each other in the back" toward the end of the game. Moreover, the PBE is **unique**: collaborating at the start to build a reputation is the only smart move.

---

### Generalization to $T$ Stages: Kreps's Result and Engineering Meaning

What happens if we extend this game to a very large finite number of stages $T$?

A well-known theoretical result proved by **Kreps** establishes that the number of final rounds $M$ in which strategic players stop pretending and defect is a **constant that depends solely on $p$**, and **not** on the total length $T$ of the game.

* Suppose, for example, that for a given $p$, the number of final defection rounds is $M = 3$.
* If the game lasts $T = 10$ rounds: players cooperate in the first $7$ rounds and defect in the last $3$.
* If we increase the horizon to $T = 200$ rounds: players maintain cooperation for a full $197$ rounds, still defecting only in the last $3$.

As long as many rounds remain before the end, it pays to keep pretending to be a good collaborator because the cost of suffering punishment from a potential Grim Trigger is too high. Only in the last $M$ rounds is the end of the game close enough to make defection worthwhile.

> **Key Concept:** This result reconciles theory with engineering reality. If $p$ is sufficiently high and $T$ is very large, cooperation lasts for almost the entire time horizon (metaphorically, cooperating for "5 billion years" is equivalent to infinite cooperation from an engineering standpoint). Therefore, there is no need to assume a truly infinite game as in Friedman's theorem: a long finite horizon and a small amount of uncertainty about the opponent's possible vindictiveness are enough to sustain cooperation.

---

### The *Tough Negotiator* Game

In this final example of Bayesian game theory, we analyze the **Tough Negotiator** model, a game in which a player's type serves to represent the building of a **reputation** across multiple successive interactions.

The basic structure is a simplified version of the **Ultimatum Game** already seen in dynamic games:
* Player 1 (*Proposer*) must propose how to split a pie of total value equal to $3$. For simplicity, we consider only two possible offers:
  * **High Offer for oneself ($H$, *High share*)**: $2$ for P1 and $1$ for P2.
  * **Moderate Offer ($M$, *Moderate share*)**: $1$ for P1 and $2$ for P2 (generous offer).
* Player 2 (*Responder*) observes the offer and can either **Accept ($A$)** or **Refuse ($R$)**, bringing both to payoff $(0, 0)$.

#### Review of the Classic Case (Complete Information)
Without informational asymmetry, P2's strategy specifies the response to each of the two possible offers (for example, $AA$ means "accept $H$, accept $M$"). The game has three **Nash Equilibria (*NE*)**, but only one is a **Subgame Perfect Nash Equilibrium (*SPNE*)**:
* **$HAA$ (unique SPNE)**: P1 proposes the offer most favorable to themselves ($H$) and P2 accepts any offer, since $1 > 0$.
* **$HAR$ (non-subgame-perfect NE)**: along the equilibrium path it produces the same outcome as $HAA$, but it prescribes the irrational choice of P2 to refuse the generous offer $M$ (a branch that is in fact never reached).
* **$MRA$ (non-subgame-perfect NE)**: relies on a **non-credible threat**. P1 gets scared and offers $M$ fearing that P2 will refuse $H$; however, when faced with $H$, a rational P2 would not hurt themselves by refusing, because $1$ is still better than $0$.

---

### One-Round Bayesian Version: The *Screening Game*

In reality, people do not always behave according to pure monetary rationality: if they receive an offer perceived as offensive or unfair, they may refuse out of pride or spite, preferring to get nothing rather than accept crumbs.

To model this behavior, we introduce uncertainty over Player 2's **type**, chosen by Nature at the start of the game with *common knowledge* probabilities:
* **Stubborn / Grumpy Type (*Jerk*)**, with probability $P$: perceives offer $H$ as an insult. Their utility from accepting $H$ is not $+1$, but rather $-1$ (payoff $(2, -1)$). Since $0 > -1$, refusing $H$ becomes the **rational** choice for them.
* **Normal Type (*Normal*)**, with probability $1 - P$: a standard rational player (payoff $(2, 1)$ if they accept $H$).

> **Key Concept — Perceived Utility vs. Monetary Value**
> Payoffs in games do not necessarily represent the objective value of the resource (e.g., money), but rather the **perceived utility** of the player. By changing the *Jerk* type's payoff on $H$ from $+1$ to $-1$, refusing a low offer ceases to be irrational behavior and becomes the optimal response.

#### One-Round Structure and Equilibrium
In this one-round scenario, the game takes the form of a **Screening Game**, where P1 moves first without knowing who is "behind the screen":
* P1's **belief** at the single decision node coincides with the prior distribution: P2 is *Jerk* with probability $P$ and *Normal* with probability $1-P$.
* Offer **$M$** acts as a safe ("exit") strategy: it is accepted by both types and guarantees P1 a certain payoff equal to $1$.
* Offer **$H$** is riskier: it yields $2$ if P2 is *Normal*, but $0$ if P2 is *Jerk* (who refuses).

P1 compares the expected utility of the two actions:
$$u_1(H) = 2(1 - P) + 0 \cdot P = 2(1 - P), \qquad u_1(M) = 1$$

Therefore, the **Perfect Bayesian Equilibrium (*PBE*)** prescribes that:
* If $P < \frac{1}{2}$ (it is more likely to face a *Normal* player), P1 takes a chance and proposes **$H$**.
* If $P > \frac{1}{2}$, P1 avoids the risk and proposes **$M$**.
* P2 always accepts $M$; accepts $H$ if *Normal* and refuses $H$ if *Jerk*.

In this one-round version, formally introducing PBE does not add much compared to SPNE on the subgames following P1's move (which already eliminates non-credible threats). The situation becomes much richer, however, if we add a second round of bargaining.

---

### Two-Round Extension: Bargaining, Discounting, and Signaling

Suppose now that, if P2 refuses the first offer, the game does not end: P1 gets the chance to make a **second offer** (still choosing between $H$ and $M$), and P2 can again accept or refuse. If the second offer is also refused, the game ends with payoff $(0, 0)$. If instead P2 accepts in the first round, the game ends immediately.

Unlike alternating-offers bargaining, here it is **always P1** who makes the offers in both rounds. Moreover, we introduce a **discount factor** $\delta \in (0, 1)$ for all payoffs obtained in the second round (with $0 \cdot \delta = 0$ in the event of final refusal):
* Without $\delta$, a player would have no incentive to prefer immediate acceptance over receiving the same amount one round later. With $\delta < 1$, instead, reaching an agreement immediately is strictly preferable to reaching it later.

#### Complexity and Belief Updating
In full normal form, this game would be intractable by hand: to be fully rational in every possible contingency, P2 would have to specify a binary choice in $12$ possible situations (including responses in the second round after accepting in the first, which do not occur but must still be planned), generating $2^{12} = 4096$ strategies.

However, the crucial element of the second round is the **signaling** mechanism:
* In the first round, P1's belief coincides with the prior probability $P$.
* If P2 **refuses** the first offer, they send a **signal** to P1. In the second round, P1 therefore has new information and updates their beliefs:
  * $\mu_H$: probability that P2 is *Jerk* given that they refused $H$ in the first round.
  * $\mu_M$: probability that P2 is *Jerk* given that they refused $M$ in the first round.

#### The Intuition of Bluffing
Why is this two-round game so interesting?
* If **$P = 0$** (there are no *Jerk* players), in the second round we are in a standard *Ultimatum Game* where P2 will accept anything. P1 knows this and will always offer $H$ in both rounds ($HH$); P2 anticipates this and accepts $H$ already in the first round to avoid suffering the discount $\delta$.
* If **$P > 0$**, the opportunity to **bluff** arises: a *Normal* player can decide to **refuse $H$ in the first round**, pretending to be a *Jerk* (building a reputation as a tough negotiator), in the hope that P1 gets scared and raises the offer to $M$ in the second round.

---

### Simplification via Sequential Rationality and Equilibrium Analysis

To make the game tractable, we exploit **sequential rationality** by eliminating strictly irrational actions that could never appear in a PBE:
1. **Offer $M$ is always accepted**: in both the first and second rounds, neither type can achieve a better outcome than $M$ (which guarantees $2$ to P2 versus $0$ or $2\delta$). We therefore eliminate the refusal branches after $M$: whenever P1 offers $M$, the game ends instantaneously with acceptance. Consequently, the only active belief in the reduced tree becomes $\mu_H$.
2. **In the second round, P2's choices on $H$ are automatic**: being the final round, the *Normal* type always accepts $H$ ($\delta > 0$) and the *Jerk* type always refuses $H$ ($0 > -\delta$).

```mermaid
flowchart TD
    accTitle: Simplified tree of the two-round Tough Negotiator game
    accDescr: Reduced extensive-form representation after fixing automatic acceptance on M and automatic responses of P2 in the second round.
    N["Nature"] -->|"$P$ (Jerk)"| P1J["P1 (Round 1)"]
    N -->|"$1-P$ (Normal)"| P1N["P1 (Round 1)"]
    P1J -.->|"Information set"| P1N

    P1J -->|"$M$"| EndMJ["End: $(1, 2)$"]
    P1N -->|"$M$"| EndMN["End: $(1, 2)$"]

    P1J -->|"$H$"| J1["P2 Jerk (Round 1)"]
    P1N -->|"$H$"| N1["P2 Normal (Round 1)"]

    J1 -->|"$A$"| EndJA["End: $(2, -1)$"]
    N1 -->|"$A$"| EndNA["End: $(2, 1)$"]

    J1 -->|"$R$"| R2J["P1 (Round 2, $\mu_H$)"]
    N1 -->|"$R$"| R2N["P1 (Round 2, $1-\mu_H$)"]
    R2J -.->|"Information set"| R2N

    R2J -->|"$H$ (R2)"| EndJ2H["End: $(0, 0)$"]
    R2J -->|"$M$ (R2)"| EndJ2M["End: $(\delta, 2\delta)$"]
    R2N -->|"$H$ (R2)"| EndN2H["End: $(2\delta, \delta)$"]
    R2N -->|"$M$ (R2)"| EndN2M["End: $(\delta, 2\delta)$"]

    classDef nature fill:#f3e5f5,stroke:#6a1b9a,stroke-width:2px;
    classDef p1 fill:#e3f2fd,stroke:#1565c0,stroke-width:2px;
    classDef p2 fill:#fff3e0,stroke:#ef6c00,stroke-width:2px;
    classDef terminal fill:#eceff1,stroke:#455a64,stroke-width:2px;

    class N nature;
    class P1J,P1N,R2J,R2N p1;
    class J1,N1 p2;
    class EndMJ,EndMN,EndJA,EndNA,EndJ2H,EndJ2M,EndN2H,EndN2M terminal;
```

#### Reduced Normal Form ($4 \times 4$) with $P = 0.1$ and $\delta = 0.9$
In this compressed version, each player has exactly $4$ strategies:
* **Player 1**: chooses what to offer in the first round and, in the event that $H$ is refused, what to offer in the second round: $\{HH, HM, MH, MM\}$.
* **Player 2**: decides how to respond to offer $H$ in the first round in the two cases of being *Jerk* or *Normal*: $\{AA, AR, RA, RR\}$ (remembering that the response to $M$ is always $A$).

Let us analyze the numerically most interesting case, where *Jerks* are rare ($P = 0.1$, i.e., $10\%$) and the future matters ($\delta = 0.9$). *(As an exercise, it is instructive to check what changes when $\delta$ is very low or $P$ is very high).*

*Note: Step integrated for pedagogical clarity — Let us compute the expected payoffs $(u_1, u_2)$ of the $4 \times 4$ matrix directly from the tree with $P=0.1$, $1-P=0.9$, and $\delta=0.9$:*
* If P1 plays $MH$ or $MM$, they offer $M$ in round 1 and P2 always accepts: payoff $(1, 2)$ in all four columns.
* If P1 offers $H$ in round 1:
  * $(HH, AA)$ and $(HM, AA)$: both accept $H$ in round 1 $\implies u_1 = 2$, $u_2 = 0.1(-1) + 0.9(1) = 0.8$.
  * $(HH, AR)$: the *Jerk* accepts in round 1 $(2,-1)$, the *Normal* refuses in round 1 and accepts $H$ in round 2 $(1.8, 0.9) \implies (1.82, 0.71)$.
  * $(HM, AR)$: the *Jerk* accepts in round 1 $(2,-1)$, the *Normal* refuses and accepts $M$ in round 2 $(0.9, 1.8) \implies (1.01, 1.52)$.
  * $(HH, RA)$: the *Jerk* refuses in both rounds $(0,0)$, the *Normal* accepts in round 1 $(2,1) \implies (1.8, 0.9)$.
  * $(HM, RA)$: the *Jerk* refuses and accepts $M$ in round 2 $(0.9, 1.8)$, the *Normal* accepts in round 1 $(2,1) \implies (1.89, 1.08)$.
  * $(HH, RR)$: both refuse in round 1, in round 2 the *Jerk* refuses $H$ $(0,0)$ and the *Normal* accepts $H$ $(1.8, 0.9) \implies (1.62, 0.81)$.
  * $(HM, RR)$: both refuse $H$ in round 1 and accept $M$ in round 2 $\implies (0.9, 1.8)$.

| P1 \ P2 | $AA$ | $AR$ | $RA$ | $RR$ |
| :--- | :---: | :---: | :---: | :---: |
| **$HH$** | $(2, \; 0.8)$ | $(1.82, \; 0.71)$ | $(1.8, \; 0.9)$ | $(1.62, \; 0.81)$ |
| **$HM$** | $(2, \; 0.8)$ | $(1.01, \; 1.52)$ | $(1.89, \; 1.08)$ | $(0.9, \; 1.8)$ |
| **$MH$** | $(1, \; 2)$ | $(1, \; 2)$ | $(1, \; 2)$ | $(1, \; 2)$ |
| **$MM$** | $(1, \; 2)$ | $(1, \; 2)$ | $(1, \; 2)$ | $(1, \; 2)$ |

#### Iterated Elimination and Equilibrium Calculation
We proceed by elimination of dominated strategies:
1. **Elimination of $MH$ and $MM$**: for P1, offering $M$ immediately in the first round is **strictly dominated** by $HH$ (which always guarantees a payoff $> 1$). Since *Jerks* are few and the discount factor is close to $1$, it is always in P1's interest to "probe" P2 by starting with $H$: if they accept, P1 gains immediately; otherwise P1 still has the second round to fall back on $M$.
2. **Elimination of $AA$ and $AR$**: after eliminating $MH$ and $MM$, for P2 the strategies $AA$ and $AR$ become **strictly dominated** by $RA$ and $RR$ respectively (a *Jerk* must never accept $H$ in round 1).

> **Key Concept — Pay Attention to the Order of Elimination**
> In the initial $4 \times 4$ matrix, $AA$ and $AR$ **cannot** be eliminated at the first step! Although it is intuitive that a *Jerk* should not accept $H$, against rows $MH$ and $MM$ all of P2's strategies yield the same payoff ($u_2 = 2$): therefore $AA$ and $AR$ are only *weakly* dominated in the initial table, and become *strictly* dominated only after eliminating $MH$ and $MM$.

This leaves a $2 \times 2$ submatrix between $\{HH, HM\}$ and $\{RA, RR\}$:
* There is no **pure-strategy Nash Equilibrium**, since the best responses chase each other cyclically ($HM$ beats $RA$, $RR$ beats $HM$, $HH$ beats $RR$, $RA$ beats $HH$).
* By Nash's Theorem, there then exists a unique **mixed-strategy Nash Equilibrium**, which turns out to be a **PBE** as well (since all information sets of the reduced form are reached with positive probability).

*Note: Step integrated for pedagogical clarity — Let us compute the equilibrium probabilities by making each player indifferent between their pure strategies:*
* Let $p$ be the probability that P1 plays $HH$ (and $1-p$ that they play $HM$). P2 is indifferent between $RA$ and $RR$ when:
  $$0.9 p + 1.08(1-p) = 0.81 p + 1.8(1-p) \implies 0.09 p = 0.72(1-p) \implies p = \frac{0.72}{0.81} = \frac{8}{9}$$
* Let $q$ be the probability that P2 plays $RA$ (and $1-q$ that they play $RR$). P1 is indifferent between $HH$ and $HM$ when:
  $$1.8 q + 1.62(1-q) = 1.89 q + 0.9(1-q) \implies 0.72(1-q) = 0.81 q \implies q = \frac{0.72}{0.81} = \frac{8}{9}$$

By a numerical coincidence due to the choice of parameters, both strategies end up being played with probability $\frac{8}{9}$ versus $\frac{1}{9}$:
* **P1** plays $HH$ with probability $\frac{8}{9}$ and $HM$ with probability $\frac{1}{9}$ (always offers $H$ in the first round; if refused, in the second round insists on $H$ in ${8/9}$ of cases and concedes by offering $M$ in ${1/9}$ of cases).
* **P2** plays $RA$ with probability $\frac{8}{9}$ and $RR$ with probability $\frac{1}{9}$ (the *Jerk* type always refuses $H$; the *Normal* type accepts $H$ in the first round with probability $\frac{8}{9}$, but **bluffs by refusing** with probability $\frac{1}{9}$).

---

### Characterization of the Semi-Separating PBE and Conclusions

Let us now compute P1's belief $\mu_H$ in the second round via Bayes's rule, observing that a refusal of $H$ in the first round occurs with probability $P \cdot 1 = 0.1$ by the *Jerk* and with probability $(1-P)(1-q) = 0.9 \cdot \frac{1}{9} = 0.1$ by the *Normal*:
$$\mu_H = \frac{0.1}{0.1 + 0.1} = 0.5$$

> **Key Concept — Mechanism of the *Semi-Separating PBE***
> Although the actual share of *Jerk* players in the population is only $10\%$, the *Normal* type calibrates their bluff to the exact level ($\frac{1}{9}$) that pushes P1's updated belief to $\mu_H = 0.5$ ($50\%$ *Jerk*, $50\%$ *Normal*). With a belief of $0.5$, in the second round P1 becomes perfectly **indifferent** between offering $H$ and offering $M$, which justifies their mixed strategy and allows the *Normal* player to occasionally obtain the generous offer $M$.

To formally complete the specification of the PBE on the original extensive-form game, two details must be recalled:
* In the second round, after $H$ or $M$, P2's responses remain the rational ones already described (and in the first round $M$ is always accepted).
* The belief $\mu_M$ (after a hypothetical refusal of $M$ in the first round) concerns a node off the equilibrium path and is therefore indeterminate under Bayes's rule; however, for the choices on $M$ to remain consistent and reasonable, this belief must stay within the interval $\mu_M \in [0, 0.5]$.

#### Why Specifically a Semi-Separating Equilibrium?
In this game, neither a *pooling* equilibrium nor a *fully separating* equilibrium would work:
* **If it were *pooling* on acceptance**: the *Jerk* would suffer an unacceptable loss by accepting $H$.
* **If it were *pooling* on refusal**: both types would always refuse $H$, P1 would gain no new information from the refusal, would use the prior belief $P = 0.1$, and in the second round would always offer $H$.
* **If it were *fully separating*** (the *Jerk* refuses and the *Normal* always accepts): every refusal would reveal the *Jerk* with certainty and P1 would always offer $H$ to the *Normal*.

By playing a **semi-separating** strategy instead, the *Normal* type partially mimics the *Jerk*: they do not always bluff (otherwise they would ruin their credibility), but just enough to convince the proposer that they might be facing a tough negotiator.

#### Engineering Implications
This model is one of the most complex yet also most expressive in the course: it shows how one can rationally build a reputation as a **tough negotiator**, refusing an initial offer even while knowing that one will ultimately accept anyway. In many engineering contexts — for example, in telecommunications networks or resource allocation (*Quality of Service*) — a user can simulate a high-quality demand by rejecting an initial basic allocation, so as to induce the provider to grant better service, provided the bluff is calibrated precisely so as not to make the agreement fall through.
