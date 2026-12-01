# Nash Equilibrium and Strategies in Bayesian Games

## Teaching Overview

In this lesson, the concept of Nash Equilibrium is extended to the context of Bayesian Games, analyzing in particular the transition from static and dynamic games to Static Bayesian Games. Although in principle every Bayesian game is a Dynamic Game — since it involves an initial move by Nature followed by the choices of the participants — we speak of a static Bayesian game when players act simultaneously after the assignment of their respective roles.

To formalize this model, three new fundamental ingredients are added to the three basic elements of the classic static game (players, action spaces, and payoffs):

* **Types:** each player can assume different internal characteristics, which requires defining an action for each possible type according to the so-called Meta-Agent Representation (or Type-Agent Representation).
* **Type-dependent Payoffs:** utility functions vary based on the assigned type, justifying different strategic choices depending on one's nature.
* **Beliefs:** represent the way in which players estimate others' types starting from a joint probability distribution known as Common Knowledge, using Bayes' Rule to calculate the conditional probability relative to their own type (often simplified by assuming statistical independence between types).

On an operational level, the lesson redefines the concept of Strategy in perfect analogy with the Extensive Form of dynamic games: instead of associating an action with every game history or Information Set, a Pure Strategy becomes a mapping $T \to A$ from the set of types $T$ to the set of actions $A$. Similarly to the distinction between Mixed Strategies and Behavioral Strategies, the strategy must be planned *ex-ante* before Nature reveals the actual type, specifying a complete behavior for every eventuality, even for types that the player will not assume at the time of the game.

---

### From Static and Dynamic Contexts to Bayesian Games

In previous lessons, we saw how the meaning of **strategy** changes when moving from static games to dynamic games, and how this affects the concept of Nash Equilibrium. Now we take the next step toward Bayesian Games.

In principle, a Bayesian game is **always a dynamic game**: before players make any decision, there is always a preliminary move made by Nature, which assigns private information to the participants. However, if after this initial move by Nature the players choose their actions simultaneously, we can legitimately speak of a **Static Bayesian Game**.

---

### The Six Ingredients of a Static Bayesian Game

In a classic static game, we only needed three fundamental ingredients:
* the **players**;
* the **action spaces**;
* the **payoffs** (utility functions).

To move to a static Bayesian game, we must add **three new ingredients**:

1. **Types:** players do not merely choose an action, but can belong to different categories, called precisely *types* ($T_i$ for player $i$). Consequently, we must define an action for each possible type. This approach is often called *meta-agent representation* or *type-agent representation*.
2. **Type-dependent payoffs:** utility functions must incorporate players' types, since different types derive different utilities from the same actions (and this is precisely why they will play differently).
3. **Beliefs:** it is necessary to specify how each player forms their expectations regarding opponents' types.

#### How beliefs are formed

In the most common structure, all players know the joint prior probability distribution (*prior*) of all types: this information is part of Common Knowledge, meaning everyone knows it, knows that the others know it, and so on.

Once Nature reveals to player $i$ their own type $t_i$, the latter updates their beliefs about the other players' types ($t_{-i}$) by applying Bayes' Rule, calculating the conditional probability:

$$p(t_{-i} \mid t_i)$$

* **Standard case (independent types):** it is often assumed that Nature draws the types independently for each player. In this case, the mathematics simplifies considerably, since knowing one's own type does not change the probability distribution of the others' types: $p(t_{-i} \mid t_i) = p(t_{-i})$.
* **General case (correlated types):** in reality, types can be dependent. Just think of a Bayesian variant of the *Odds and Evens* game, in which one player wins if the sum is even and the other if it is odd: although the players do not initially know which role they will get, the moment one discovers they are the "Odd" player, they know with certainty ($100\%$) that the other is the "Even" player, and will never assign a probability of $50/50$. To maintain maximum generality, we will therefore keep the conditioning $p(t_{-i} \mid t_i)$ in the formulas.

```mermaid
flowchart LR
    accTitle: Timeline of a static Bayesian game
    accDescr: Flowchart showing Nature's move, private observation of one's own type, belief updating, and simultaneous choice of actions.
    N["1. Nature's move: drawing of types"] --> O["2. Each player i observes only their own type ti"]
    O --> B["3. Belief updating about others' types p(t-i | ti)"]
    B --> A["4. Simultaneous choice of action ai = si(ti)"]
    A --> P["5. Payoffs depending on actions and types ui(a, t)"]
    classDef step fill:#f4f7fb,stroke:#2b5797,stroke-width:2px;
    class N,O,B,A,P step;
```

---

### The concept of strategy in Bayesian games

Since a Bayesian game can always be represented in its Extensive Form, the definition of strategy follows the same logic seen in dynamic games: an action must be specified for each Information Set, that is, for each node (or group of indistinguishable nodes) where the player is called upon to decide.

In the case of a static Bayesian game, there is no past history made of other players' moves: the only thing that happened before the simultaneous choice is Nature's move. Consequently, **the player's type replaces the history of the game**.

* **Pure Strategy:** it is a function (a mapping) from the set of a player's types to the set of their actions:
  $$s_i : T_i \to A_i$$
  In other words, $s_i$ is a $n$-tuple of actions, one for each possible type of $i$ (even choosing the same action for all types is a perfectly valid strategy).
* **Mixed Strategy:** it is simply a probabilistic version of the pure strategy, in which for each type the player can randomize among the available actions.

Just as with Behavioral Strategies and mixed strategies in dynamic games, the fundamental theoretical perspective is **to plan everything in advance**: even before Nature draws the types, the player constructs a complete plan of action covering every possible type they might find themselves in.

> **Key Concept: Why define an action even for types that will not occur?**
> At first glance it might seem redundant: in the end, player $i$ will have only one actual type, so why plan what to do in the other scenarios as well? The answer is that **it is not for yourself, it is for the other players**.
> 
> Nash Equilibrium is based on the fact that each player adopts a Best Response with respect to their beliefs about what the opponents will do. For a coherent system to emerge (a sort of "self-fulfilling prophecy"), the other players' beliefs must be correct. Since the opponents do not know your true type, in order to compute their own best response they must know — or coherently hypothesize — which action you would play under *each* of your possible types.

---

### Definition of Bayesian Nash Equilibrium

Once we have clarified what a strategy is in this context, the definition of Bayesian Nash Equilibrium (BNE) follows directly: it is a situation in which each player chooses a strategy that maximizes their expected utility and **has no regrets** (no incentive to deviate), given the strategies of the others.

To formally write the equilibrium condition, we must keep in mind two fundamental aspects regarding the expected utility of player $i$:
1. Player $i$ **knows their own type $t_i$**, so they do not need to compute any average over their own possible types.
2. Player $i$ **does not know the types of the other players $t_{-i}$**, so they apply the law of total probability by summing over all possible type vectors $t_{-i} \in T_{-i}$, weighted by the conditional belief $p(t_{-i} \mid t_i)$.

#### Mathematical Formulation

A strategy profile $s^* = (s_1^*, \dots, s_n^*)$ is a **Bayesian Nash Equilibrium** if, for every player $i$, for every possible type $t_i \in T_i$ of theirs, and for every other admissible strategy $s_i$, the following condition holds:

$$\sum_{t_{-i} \in T_{-i}} p(t_{-i} \mid t_i)\, u_i\big(s_i^*(t_i), s_{-i}^*(t_{-i});\, t_i, t_{-i}\big) \ge \sum_{t_{-i} \in T_{-i}} p(t_{-i} \mid t_i)\, u_i\big(s_i(t_i), s_{-i}^*(t_{-i});\, t_i, t_{-i}\big)$$

In compact form, using the expected value operator $\mathbb{E}$, we can equivalently express it as finding the maximum with respect to $s_i$:

$$\mathbb{E}_{t_{-i}}\big[\, u_i\big(s_i^*(t_i), s_{-i}^*(t_{-i});\, t_i, t_{-i}\big) \mid t_i \,\big] \ge \mathbb{E}_{t_{-i}}\big[\, u_i\big(s_i(t_i), s_{-i}^*(t_{-i});\, t_i, t_{-i}\big) \mid t_i \,\big] \quad \forall s_i, \; \forall t_i \in T_i$$

Note how in the formula the opponents' strategies $s_{-i}^*(t_{-i})$ appear explicitly as a function of their respective types $t_{-i}$: this further confirms why it is essential to specify each player's entire strategy-type mapping.

#### A First Conceptual Extension

It is important to note that, up to this point, the concept of Bayesian Nash Equilibrium does not introduce a radical theoretical revolution, but rather represents a natural transposition (a "lazy" extension, so to speak) of the classic Nash Equilibrium: we have simply adapted the definition of strategy to the new context and replaced the deterministic payoff with the expected payoff relative to the beliefs.

Just as standard Nash Equilibrium was not sufficient in dynamic games and we had to introduce more restrictive concepts — such as Subgame Perfect Equilibrium — for Bayesian games as well we will later see further refinements and practical examples to test this definition.

---

### From Theory to Examples: The Power of Bayesian Nash Equilibrium

The **Bayesian Nash Equilibrium** is, in essence, the extension of the Nash Equilibrium concept to a context with incomplete information. Its true power emerges in practical examples: in a classic static game (single-turn, *one-shot*), a player can limit themselves to choosing their best action, or at most a probabilistic combination via mixed strategies. 

In a Bayesian context, however, even if the game remains static, it is possible to plan **much more sophisticated and elaborate strategies**. Since each player possesses private information, a strategy is no longer a single action, but rather a contingent plan specifying **an action for each possible type** of the player.

---

### The Chicken Game in a Bayesian Context

A classic example, inspired by famous movie scenes, is the **Chicken Game**. Imagine two teenagers driving very expensive cars down a narrow road, heading in opposite directions toward each other. Each can choose between two actions:
* **Swerve / chicken out ($C$, *Chicken*)**: avoid the impact.
* **Drive straight ($D$, *Drive*)**: maintain the collision trajectory to demonstrate courage and earn the respect of the friend group.

#### Payoff Structure and Role of Parents

The game's payoffs depend on the respect gained from friends and the consequences of a potential crash:
* **If you swerve ($C$)**: you save your skin but look like a coward and gain no respect. Your payoff is always $0$, regardless of what the other player does.
* **If you drive straight ($D$) and the other swerves ($C$)**: you gain full respect from friends, which we model with a reference value equal to $+8$.
* **If both drive straight ($D, D$)**: a collision occurs. The two teenagers share the respect (getting only $+4$ each instead of $+8$), but they destroy the car bought by their parents and suffer a punishment $P$.

The punishment $P$ depends on the character of the parents, who can be of two types:
1. **Strict parents ($H$, *Hard*)**: old-fashioned, they ground their child, no gifts or parties. The punishment has a negative impact of $-16$. The net payoff in case of a crash is:
   $$4 - 16 = -12$$
2. **Lenient parents ($L$, *Lenient*)**: they believe in dialogue, give a long and heartfelt scolding but apply no real punishments. The impact of the scolding is mild ($-4$), so the net payoff in case of a crash is:
   $$4 - 4 = 0$$

#### Probability, Independence, and Common Knowledge

To complete the description of the Bayesian game, we fix the probabilistic assumptions:
* Each player's parents are of type $L$ or $H$ with probability $50\%$ and $50\%$ ($\frac{1}{2}$ each). *(Note: this symmetric distribution serves only to simplify the calculations; in more realistic engineering or project models, a generic probability $p$ for type $L$ and $1-p$ for type $H$ can be used).*
* The probability distribution is **Common Knowledge** among the players.
* Each teenager knows the type of their **own** parents, but does not know the type of the opponent's parents.
* The parent types of the two teenagers are **statistically independent** (unless the two are siblings belonging to the same family, which we rule out).

> **Key Concept — What does the "type" ($Type$) really represent?**
> A very common question concerns how to identify a player's "type" when modeling a game (for instance, in a project). People often tend to restrict the concept of type to the intrinsic nature of the player or their device (e.g., *"I am connected via Wi-Fi or cellular network"*).
> 
> In reality, in this example **the two teenagers have exactly the same character**: they are both reckless and want to show courage. Yet they belong to different types! The reason is that the type **is simply a reflection of the final payoffs** that a player receives. It can stem from different personal preferences, or — as here — from an **externality** (the parents) that modifies the final utility. Therefore, the types in this game are: *"teenager with lenient parents ($L$)"* and *"teenager with strict parents ($H$)"*.

---

### Extensive Form Representation

To represent this simultaneous game with incomplete information in **Extensive Form**, we introduce at the beginning the move by **Nature**, which draws the pair of types $(t_1, t_2)$, where the first letter indicates Player 1's parents and the second letter Player 2's parents.

We have $4$ possible states of the world: $LL, LH, HL, HH$. Since the types are independent with probability $\frac{1}{2}$, each combination occurs with probability:
$$\frac{1}{2} \times \frac{1}{2} = \frac{1}{4}$$
*(In the general case with probability $p$ for $L$ and $1-p$ for $H$, the probabilities would be $p^2$ for $LL$, $p(1-p)$ for $LH$ and $HL$, and $(1-p)^2$ for $HH$).*

The structure of information and **Information Sets** follows this logic:
1. **Player 1's Choice**: Player 1 knows their own parents, but not Player 2's (the second letter). They cannot therefore distinguish individual nodes within the pairs $\{LL, LH\}$ and $\{HL, HH\}$: they thus have **two information sets** (one for $L$, one for $H$), each composed of $2$ nodes.
2. **Player 2's Choice**: after Player 1's dichotomous choice ($C$ or $D$), the tree branches into $4 \times 2 = 8$ nodes. Since the game is simultaneous (as seen in the *Battle of the Sexes*), Player 2 does not observe the move just made by Player 1, nor do they know Player 1's parents (first letter). They only know their own type (second letter). Consequently, the $8$ nodes are grouped into **two large information sets of $4$ nodes each**: one for when Player 2 is of type $L$ (combining the branches of $LL$ and $HL$) and one for when Player 2 is of type $H$ (combining $LH$ and $HH$).

```mermaid
flowchart LR
    accTitle: Information structure of the Bayesian Chicken Game
    accDescr: Flowchart showing Nature's draw of parent types, the partial knowledge of both players, and the simultaneity of the decision up to the payoff calculation.

    N["Nature draws types with prob. 1/4 each: LL, LH, HL, HH"] --> G1["Player 1 knows their own type t1"]
    N --> G2["Player 2 knows their own type t2"]
    G1 -->|"Does not know t2"| A1["Chooses C or D simultaneously"]
    G2 -->|"Does not know t1 and does not observe P1's choice"| A2["Chooses C or D simultaneously"]
    A1 --> E["Outcome and Payoffs determined by actions and actual types"]
    A2 --> E

    style N fill:#f4f4f4,stroke:#333333,stroke-width:2px
    style G1 fill:#e8f1fa,stroke:#2b6cb0,stroke-width:2px
    style G2 fill:#e8f1fa,stroke:#2b6cb0,stroke-width:2px
    style E fill:#edf7ed,stroke:#2f855a,stroke-width:2px
```

---

### Normal Form Representation and Expected Payoff Calculation

Since each player has two possible types ($L$ and $H$) and two possible actions ($C$ and $D$), a pure strategy is a pair of actions $(a_L, a_H)$: the first letter indicates what to do with lenient parents ($L$), the second what to do with strict parents ($H$). Each player therefore has **$4$ strategies**:
$$S_i = \{CC, \, CD, \, DC, \, DD\}$$

To construct the matrix $4 \times 4$ of the **Normal Form**, we must calculate the **Expected Payoff** for each strategy pair, weighting the payoffs of the $4$ states of nature ($LL, LH, HL, HH$) by their respective probability of $\frac{1}{4}$.

Let's look in detail at the calculations performed in class for some representative profiles:

* **Profile $(CC, CC)$**: both players always swerve, regardless of parent type. The payoff is obviously $(0, 0)$.

* **Profile $(CD, CC)$**: Player 2 always swerves (guaranteed $0$), while Player 1 swerves if they have $L$ parents ($50\%$ of cases $\to 0$) and drives straight if they have $H$ parents ($50\%$ of cases $\to +8$, being the only one not to swerve). Player 1's expected payoff is:
  $$u_1(CD, CC) = \frac{1}{2}(0) + \frac{1}{2}(8) = 4$$
  The overall result in the cell is $(4, 0)$.

* **Profile $(CD, CD)$**: both swerve if they have lenient parents ($L$) and drive straight if they have strict parents ($H$) — a strategy that makes little sense, but is nevertheless available. Let's analyze the $4$ equally likely cases (weight $\frac{1}{4}$) for Player 1 (by symmetry the same will hold for Player 2):
  * State $LL$: both play $C \implies 0$. Contribution: $\frac{1}{4}(0) = 0$.
  * State $LH$: P1 plays $C$, P2 plays $D \implies$ P1 gets $0$. Contribution: $\frac{1}{4}(0) = 0$.
  * State $HL$: P1 plays $D$, P2 plays $C \implies$ P1 gets $+8$. Contribution: $\frac{1}{4}(8) = +2$.
  * State $HH$: both play $D$ (crash with strict parents) $\implies$ P1 gets $4 - 16 = -12$. Contribution: $\frac{1}{4}(-12) = -3$.
  
  Summing the contributions: $u_1(CD, CD) = 0 + 0 + 2 - 3 = -1$. By symmetry, the payoff of the profile is $(-1, -1)$.

* **Profile $(CD, DC)$**: P1 does $C$ if $L$ and $D$ if $H$; P2 does the opposite ($D$ if $L$ and $C$ if $H$). Let's examine the $4$ states with weight $\frac{1}{4}$:
  * State $LL$: $(C, D) \implies$ is played P1 gets $0$, P2 gets $+8$. Contribution: $(0, +2)$.
  * State $LH$: $(C, C) \implies$ is played both get $0$. Contribution: $(0, 0)$.
  * State $HL$: $(D, D)$ is played, with P1 of type $H$ (punishment $-16$) and P2 of type $L$ (punishment $-4$). P1 gets $4 - 16 = -12$, while P2 gets $4 - 4 = 0$. Contribution: $(-3, 0)$.
  * State $HH$: $(D, C) \implies$ is played P1 gets $+8$, P2 gets $0$. Contribution: $(+2, 0)$.
  
  Summing the contributions: $u_1 = 0 + 0 - 3 + 2 = -1$ and $u_2 = 2 + 0 + 0 + 0 = +2$. The profile therefore yields $(-1, 2)$.

Applying exactly the same weighted sum method to all remaining combinations, we obtain the complete matrix of the game in normal form *(Note: Step integrated for pedagogical clarity — all remaining values in the table have been completed by applying the same expected value formula with weights $\frac{1}{4}$)*:

| Player 1 \ Player 2 | $CC$ | $CD$ | $DC$ | $DD$ |
| :--- | :---: | :---: | :---: | :---: |
| **$CC$** | $(0, 0)$ | $(0, 4)$ | $(0, 4)$ | $(0, 8)$ |
| **$CD$** | $(4, 0)$ | $(-1, -1)$ | $(-1, 2)$ | $(-6, 1)$ |
| **$DC$** | $(4, 0)$ | $(2, -1)$ | **$(2, 2)$** | $(0, 1)$ |
| **$DD$** | $(8, 0)$ | $(1, -6)$ | $(1, 0)$ | $(-6, -6)$ |

---

### Equilibrium Analysis and the Quantitative Role of Utility

Once the matrix in normal form is constructed, we can identify the best responses (*best responses*) and draw several important conclusions:

* **The intuitive equilibrium $(DC, DC)$**: by checking the best responses in the matrix, we see that **$(DC, DC)$ is a Bayesian Nash Equilibrium**, with expected payoff $(2, 2)$. The result is mathematically consistent and highly intuitive: the best strategy for both boys is to dare ($D$) when having lenient parents ($L$) and to back down ($C$) when having strict parents ($H$).
* **Comparison with Social Welfare (*Social Welfare*)**: $(DC, DC)$ yields a total payoff of $2 + 2 = 4$, but there are better profiles in terms of the sum of payoffs. For example, **$(DD, CC)$** yields $(8, 0)$, with a total social welfare equal to $8$. Naturally, such an outcome is not liked by the player who gets $0$, but it still represents a much more efficient option at the aggregate level. Conversely, outcomes like $(DD, DD)$ are terrible for everyone, leading to $(-6, -6)$.

> **Key Concept — Data Dependency and Quantitative Nature of Payoffs**
> This example, however simple, demonstrates a fundamental property of Bayesian games: **the equilibrium depends strictly on the numbers inserted into the model**.
> * If we modified the magnitude of the punishments — for example, imposing strict punishments even on "lenient" parents (going from $-4$ and $-16$ to $-15$ and $-16$) — we would dampen the boys' enthusiasm and $(DC, DC)$ would no longer be the equilibrium, even without changing the set of available strategies.
> * In Bayesian games, utility matters in a **strictly quantitative (cardinal)** sense and not just an ordinal one. The reason is that we calculate **expected values**: in probability-weighted sums, a punishment equal to $-16$ produces a completely different equilibrium compared to a punishment equal to $-1.000.000.000$.

---

### Committee Voting (*Committee Voting*)

Another highly significant example of a static game — and an excellent starting point for simple yet rich two-player models — is **committee voting (*Committee Voting*)**, which formalizes what happens within juries in criminal trials.

#### The Base Model: Sealed Vote Without Signaling

Imagine a trial with a defendant and a jury composed of only **two jurors** (*jurors*). Each juror can choose between two actions:
* **Acquit (*Acquit*, $A$)**: declare the defendant innocent.
* **Convict (*Convict*, $C$)**: declare the defendant guilty.

To remain within the realm of a **static game (*static game*)**, we assume that the jurors express a **sealed vote (*sealed vote*)**: each writes their decision in a sealed envelope without knowing the other's choice. The envelopes are opened only after both have made their move.

We also adopt a decision rule that is strongly **defendant-protective (*guarantist*)**:
* The defendant is convicted **only if both** independent jurors vote for guilt (outcome $(C, C)$).
* In all other cases — that is, if both vote $A$, or in the case of a split vote $(A, C)$ or $(C, A)$ — the defendant is acquitted.

The uncertainty of the problem concerns the true state of the defendant, who may indeed be **Guilty (*Guilty*, $G$)** or **Innocent (*Innocent*, $I$)**. The jurors do not know the truth of the facts, but they know the **prior probability (*prior probability*)** that the defendant committed the crime, denoted by $Q$:
$$Q = \Pr(G) > \frac{1}{2}$$
This probability is **common knowledge (*common knowledge*)**: everyone knows that $Q > \frac{1}{2}$ (the defendant, being on trial, is considered more likely guilty than innocent).

##### Payoffs and Strategic Analysis of the Base Game

Assume that the jurors are honest and sincere: their objective is to make the right decision. Their *payoff* is equal to $1$ if they convict a guilty defendant or acquit an innocent one, and it is equal to $0$ if they make an error (convicting an innocent defendant or acquitting a guilty one).

The expected payoffs therefore depend on $Q$:
* If the overall outcome is **acquittal** — profiles $(A, A)$, $(A, C)$, and $(C, A)$ — the decision is correct only when the defendant is indeed innocent, an event that occurs with probability $1 - Q$. Both jurors thus obtain an expected payoff of $1 - Q$.
* If the overall outcome is **conviction** — profile $(C, C)$ — the decision is correct only when the defendant is indeed guilty, which occurs with probability $Q$. Both obtain an expected payoff of $Q$.

Summarizing in the payoff matrix:

| Juror 1 \ Juror 2 | $A$ (Acquit) | $C$ (Convict) |
| :--- | :---: | :---: |
| **$A$ (Acquit)** | $(1 - Q,\; 1 - Q)$ | $(1 - Q,\; 1 - Q)$ |
| **$C$ (Convict)** | $(1 - Q,\; 1 - Q)$ | $(Q,\; Q)$ |

Since $Q > \frac{1}{2}$, it holds that $Q > 1 - Q$. Looking at the matrix, we see that playing $C$ is a **weakly dominant** strategy: it is not strictly dominant because, if the other juror chooses $A$, playing $A$ or $C$ yields the same payoff of $1 - Q$; however, if the other juror chooses $C$, playing $C$ guarantees $Q > 1 - Q$. Consequently, $(C, C)$ emerges as the natural equilibrium of the game (in undominated strategies), reflecting the fact that both jurors follow the initial bias toward guilt.

*(Precision note: in a purely formal sense, $(A, A)$ also satisfies the definition of Nash Equilibrium since a unilateral deviation toward $C$ leaves the payoff unchanged at $1-Q$; however, as highlighted by the instructor, $(A, A)$ relies on weakly dominated strategies and is therefore strategically weak compared to $(C, C)$.)*

> **Key Concept:** As we have just formulated it, this game **is not yet a Bayesian game**! One might think that a "type" exists related to whether the defendant is guilty or innocent, but the defendant is not a player. The two jurors have only one type (they share the same nature as honest jurors and the same payoff structure).

---

#### Introduction of Signaling (*Signaling*) and Analogy with Telecommunications

To transform the problem into a true Bayesian game, we introduce **signaling (*signaling*)**. In a real trial, jurors do not vote blindly based only on $Q$: they examine evidence, hear witnesses and lawyers' closing arguments, forming their own personal conviction on the case.

This mechanism creates a direct bridge between Game Theory and **Information Theory (*Information Theory*)** and **Telecommunications**:
* We can model the trial as a **noisy communication channel**: "Nature" transmits the true state of the defendant (a binary bit: $G$ or $I$, equivalent to $1$ or $0$).
* Due to channel noise (ambiguous evidence, persuasive lawyers, inaccurate testimony), the signal reaching the individual juror may be distorted.
* The receiver (each juror) observes the private signal received and must decide how to act (as in *MAP* or *Maximum Likelihood, ML* decision criteria).

In our Bayesian model, the received signal defines the private **type (*type*)** of the juror, i.e., the inner impression or conviction that the juror has formed after seeing the evidence:
* Type $T_G$: the juror is convinced that the defendant is guilty.
* Type $T_I$: the juror is convinced that the defendant is innocent.

> **Key Concept:** Type $T_G$ or $T_I$ does not describe the disposition or morality of the juror (it is not the juror who is guilty or innocent), but represents the private information that the juror possesses about the case.

We model the link between the true state and the received signal via a **Binary Symmetric Channel (*Binary Symmetric Channel, BSC*)** characterized by a probability $P$ (also *common knowledge*) of receiving the correct signal:
$$\Pr(T_G \mid G) = \Pr(T_I \mid I) = P > \frac{1}{2}$$

Consequently, the error probability — that is, forming a wrong idea by receiving the signal opposite to reality — is less than $\frac{1}{2}$:
$$\Pr(T_I \mid G) = \Pr(T_G \mid I) = 1 - P < \frac{1}{2}$$

*(Note: what if the probability of receiving the correct signal were $P < \frac{1}{2}$, i.e., with an error rate higher than $\frac{1}{2}$? Since $P$ is common knowledge, jurors would know they are systematically deceived, and it would suffice for them to invert the interpretation of the received signal, considering guilty whoever appears innocent and vice versa.)*

```mermaid
flowchart LR
    N["Real State (Nature)"] -->|Prob. Q| G["Guilty (G)"]
    N -->|Prob. 1-Q| I["Innocent (I)"]
    G -->|Prob. P| TG["Juror Type TG"]
    G -->|Prob. 1-P| TI["Juror Type TI"]
    I -->|Prob. 1-P| TG
    I -->|Prob. P| TI
    classDef state fill:#e3f2fd,stroke:#1565c0,stroke-width:2px;
    classDef type fill:#fff3e0,stroke:#ef6c00,stroke-width:2px;
    class G,I state;
    class TG,TI type;
    accTitle: Signaling model as a Binary Symmetric Channel
    accDescr: Diagram showing how the real state guilty G or innocent I generates the juror types TG and TI through a binary symmetric channel with probability P of correct transmission and 1-P of error.
```

##### Strategy Space in the Two-Juror Game

With the introduction of the two types ($T_G$ and $T_I$) and the two actions ($A$ and $C$), each juror now has $2^2 = 4$ possible **strategies**:
$$\{AA,\; AC,\; CA,\; CC\}$$
With the notation $XY$, we denote the strategy where the juror chooses action $X$ when their type is $T_G$, and chooses action $Y$ when their type is $T_I$. Even in this Bayesian version, the game remains a **coordination game (*coordination game*)**, because both jurors share the same objective and wish to coordinate on the correct decision.

---

#### Single Juror Analysis (*Single Juror Analysis*)

Before addressing the equilibrium with two jurors, let us analyze the single-juror case to understand how the signal alters their beliefs (*beliefs*) and final decision.

Without any signal (prior to the trial), the single juror relies solely on the prior probability $Q > \frac{1}{2}$ and thus votes for conviction ($C$). Let us see what happens when they instead receive the trial evidence.

##### 1. The juror receives the guilty signal ($T_G$)

We calculate the posterior probability (*posterior probability*) that the defendant is actually guilty given signal $T_G$, applying the definition of conditional probability (Bayes' Theorem):
$$\Pr(G \mid T_G) = \frac{\Pr(G \cap T_G)}{\Pr(T_G)}$$

* The numerator is the probability that the defendant is guilty and the juror receives the correct signal: $\Pr(G \cap T_G) = Q P$.
* The denominator is the marginal probability of receiving $T_G$, the sum of the two possible cases (guilty with correct signal, or innocent with wrong signal): $\Pr(T_G) = Q P + (1 - Q)(1 - P)$.

We thus obtain:
$$\Pr(G \mid T_G) = \frac{QP}{QP + (1-Q)(1-P)}$$

Since $P > \frac{1}{2}$, it holds that $1 - P < P$ *(Note: step integrated for pedagogical clarity)*. We can therefore upper-bound the denominator by replacing $1 - P$ with $P$:
$$QP + (1-Q)(1-P) < QP + (1-Q)P = P(Q + 1 - Q) = P$$
Since the denominator is strictly less than $P$, the fraction is strictly greater than $\frac{QP}{P}$:
$$\Pr(G \mid T_G) > \frac{QP}{P} = Q$$

Signal $T_G$ **reinforces the initial bias**: the belief that the defendant is guilty grows beyond $Q$ (which was already greater than $\frac{1}{2}$), so the juror confirms conviction with even stronger reason ($C$).

##### 2. The juror receives the signal of innocence ($T_I$)

We apply the same reasoning if the juror receives the impression that the defendant is innocent ($T_I$):
$$\Pr(G \mid T_I) = \frac{\Pr(G \cap T_I)}{\Pr(T_I)} = \frac{Q(1-P)}{Q(1-P) + (1-Q)P}$$

In this case, since $P > 1 - P$, the denominator is strictly greater than $Q(1-P) + (1-Q)(1-P) = 1 - P$ *(Note: step integrated for educational clarity)*. Consequently:
$$\Pr(G \mid T_I) < \frac{Q(1-P)}{1-P} = Q$$

The signal $T_I$ **weakens the initial bias**, instilling a doubt in the juror's mind. However, the fact that $\Pr(G \mid T_I) < Q$ **does not automatically mean** that the juror chooses to acquit! For the juror to change their mind and vote $A$, their posterior belief about guilt must fall below the parity threshold $\frac{1}{2}$:
$$\Pr(G \mid T_I) < \frac{1}{2}$$

Substituting the expression found and solving the inequality *(Note: algebraic steps integrated for educational clarity)*:
$$\frac{Q(1-P)}{Q(1-P) + (1-Q)P} < \frac{1}{2}$$
$$2Q(1-P) < Q(1-P) + (1-Q)P$$
$$Q(1-P) < (1-Q)P \implies Q - QP < P - QP \implies Q < P$$

> **Key Concept:** When the individual juror receives the signal of innocence $T_I$, they choose to acquit ($A$) **if and only if $P > Q$**.
> * If $P > Q$, the reliability of the evidence collected at trial ($P$) is high enough to overcome the strength of the initial bias ($Q$), convincing the juror of innocence.
> * If $P < Q$, the initial bias is so strong (or the trial channel so unreliable) that, despite having some doubt, the juror continues to consider guilt more likely and votes $C$.

##### 3. Interpretation in Information Theory and limit case of the useless channel ($P = \frac{1}{2}$)

This result has an elegant interpretation in Information Theory:
* $Q$ measures the prior information about the case.
* $P$ determines the **mutual information (*mutual information*)** transferred by the channel. The closer $P$ is to $1$, the more reliable the signal is and the better able to guide the decision.

What happens in the extreme case where $P = \frac{1}{2}$? In Telecommunications, a binary symmetric channel with $P = \frac{1}{2}$ is known as a **useless channel (*useless channel*)**: the output is completely random and independent of the transmitted signal. Substituting $P = \frac{1}{2}$ into the posterior formula for $T_I$:
$$\Pr(G \mid T_I) = \frac{Q \cdot \frac{1}{2}}{Q \cdot \frac{1}{2} + (1-Q) \cdot \frac{1}{2}} = \frac{Q}{Q + 1 - Q} = Q$$
The posterior probability remains exactly identical to $Q$: the signal carries no useful information, cannot affect the initial bias in any way, and the juror always decides based exclusively on $Q$.

---

### Two-Player Committee Voting: Model and Probability Matrix

Let us now return to our Game Theory (*Game Theory*) problem by extending the analysis to the case of a joint decision made by **two players** (two jurors on a jury).

The decision rule assigned to the jury is as follows:
* The defendant is **convicted ($C$, *Convict*)** only if **both** jurors vote for conviction (unanimity rule for conviction).
* In all other cases (if at least one of the two votes $A$), the defendant is **acquitted ($A$, *Acquit*)**.

At first glance, this seems like a very defensive and protective rule in favor of the defendant. The fundamental question we ask ourselves is: **in this game, is "following the signal" a Bayesian Nash Equilibrium (*Bayesian Nash Equilibrium*)?**

By **following the signal (*following the signal*)** we mean the strategy $CA$, namely:
* vote $C$ if receiving the guilt signal/type $T_G$ (*Guilty*);
* vote $A$ if receiving the innocence signal/type $T_I$ (*Innocent*).

We therefore want to test whether the strategy profile $(CA, CA)$ constitutes a Bayesian Nash Equilibrium.

To do so, we must first construct the table with the **joint probabilities of each pair of types** $(T_1, T_2)$:
* $(T_G, T_G)$: both players receive the signal of guilt;
* $(T_I, T_G)$: player 1 receives $T_I$ and player 2 receives $T_G$;
* $(T_G, T_I)$: player 1 receives $T_G$ and player 2 receives $T_I$;
* $(T_I, T_I)$: both receive the signal of innocence.

*(Note: This table is not a bimatrix or a normal form of the game, just like in the chicken game example seen previously; it serves exclusively to represent the probabilistic weights of each combination of types in order to calculate expected utility.)*

Recall the starting assumptions (*Note: steps integrated for educational clarity starting from the definitions of the model*):
* There exists a prior probability (*prior probability*) that the defendant is guilty equal to $P(G) = q > \frac{1}{2}$ (and therefore of innocence $P(I) = 1 - q$).
* The two jurors receive independent signals (conditionally on the true state of the defendant) with reliability $p > \frac{1}{2}$, i.e., $P(T_i = T_G \mid G) = p$ and $P(T_i = T_I \mid I) = p$.

---

### The Concept of Pivotal Player

To understand whether $CA$ is indeed the best response (*Best Response*) to itself, there is no need to perform lengthy calculations over the entire matrix right away: we can use a very elegant line of reasoning based on the concept of **Pivotal Player (*Pivotal Player*)**.

> **Key Concept — Pivotal Player (*Pivotal Player*):**
> A player is **pivotal** when their choice has an effective influence on the final outcome of the game. If, given the actions of the other players, whatever decision you make does not change the final outcome, then **you are not pivotal**.

An immediate analogy is that of penalty kicks in the World Cup: if you are the last penalty taker for your team, but the score is already $4$ to $1$ for the opponents, your shot is irrelevant. Whether you score or miss, your team has already lost; you are not pivotal.

Let us apply this principle to our two-player committee from the perspective of **Player 1**:
* If Player 2 chooses $A$ (acquittal), the defendant is acquitted regardless of what Player 1 votes. In this scenario, Player 1 **is not pivotal** and any of their choices is trivially a best response.
* Player 1 becomes **pivotal** exclusively when Player 2 votes $C$ (conviction): only in that case does Player 1's vote decide whether the defendant will be convicted or acquitted.

Consequently, if Player 1 assumes that Player 2 is following the strategy $CA$:
* When $T_2 = T_I$, Player 2 votes $A$: Player 1 does not need to worry about what to do, because it is irrelevant.
* To verify whether $CA$ is indeed a best response to $CA$, Player 1 must focus their attention **only on the case in which they are pivotal**, namely the event $T_2 = T_G$ (when Player 2 votes $C$).

```mermaid
flowchart TD
    A["Player 2 plays CA"] --> B{"Type received by Player 2"}
    B -->|"T2 = TI (votes A)"| C["Defendant acquitted in any case"]
    C --> D["Player 1 is NOT pivotal: every vote is a best response"]
    B -->|"T2 = TG (votes C)"| E["Player 1 IS PIVOTAL"]
    E --> F["Player 1 must update their belief on G conditioned on T2 = TG"]

    style E fill:#ffe8cc,stroke:#d9480f,stroke-width:2px
    style D fill:#e9ecef,stroke:#495057,stroke-width:2px
```

---

### Verification of Bayesian Nash Equilibrium: Does $(CA, CA)$ Hold?

#### Analysis Conditioned on Being Pivotal ($T_2 = T_G$)

Let us see how the signals modify the prior probability $q$ into the posterior probability (*posterior probability*) that the defendant is actually guilty, under the assumption that Player 1 is pivotal ($T_2 = T_G$).

**Case 1: Player 1 receives signal $T_1 = T_G$ (both have $T_G$)**

The pair $(T_G, T_G)$ can occur in two ways: either the defendant is actually guilty and both receive the correct signal (probability $q p^2$), or the defendant is innocent and both receive the wrong signal (probability $(1-q)(1-p)^2$). Applying Bayes' rule:

$$P(G \mid T_1 = T_G, T_2 = T_G) = \frac{q p^2}{q p^2 + (1-q)(1-p)^2}$$

Since by assumption $p > \frac{1}{2}$, we have that $1 - p < p$, and therefore $(1-p)^2 < p^2$. It follows that the denominator is strictly less than $q p^2 + (1-q)p^2 = p^2$. Simplifying:

$$P(G \mid T_1 = T_G, T_2 = T_G) > \frac{q p^2}{p^2} = q > \frac{1}{2}$$

The posterior probability is even greater than $q$. Upon receiving $T_G$, Player 1 clearly wants to vote $C$.

**Case 2: Player 1 receives signal $T_1 = T_I$ (while $T_2 = T_G$)**

What happens when Player 1 receives the signal of innocence $T_I$? If they could also look at the case where both receive $T_I$, then $P(G \mid T_I, T_I)$ would be less than $q$. **But that case does not count**, because if $T_2 = T_I$, Player 2 votes $A$ anyway and Player 1's vote has no effect!

Player 1 must reason as follows: *“I received $T_I$. If the other received $T_I$, they will acquit anyway and my vote does not matter. The only case in which my vote counts is when the other received $T_G$. But if I have $T_I$ and they have $T_G$, how likely is it that the defendant is guilty?”*

Let us calculate the joint probability of the pair $(T_I, T_G)$ (*Note: steps integrated with the sum of the two cases in the denominator for pedagogical clarity*):
* The defendant is guilty, P1 makes a mistake and P2 guesses correctly: $q (1-p) p$.
* The defendant is innocent, P1 guesses correctly and P2 makes a mistake: $(1-q) p (1-p)$.

The total probability of observing $(T_I, T_G)$ is therefore:

$$P(T_1 = T_I, T_2 = T_G) = q p(1-p) + (1-q)p(1-p) = p(1-p)$$

The posterior probability that the defendant is guilty turns out to be exactly:

$$P(G \mid T_1 = T_I, T_2 = T_G) = \frac{q p (1-p)}{p (1-p)} = q$$

The two opposing signals cancel each other out perfectly, bringing the probability of guilt back to the initial value $q$.

#### The Best Response is $CC$ and the Equilibrium $(CC, CC)$

Since the whole problem arises from the initial hypothesis $q > \frac{1}{2}$, when pivotal ($T_2 = T_G$), Player 1 believes that the defendant is guilty with probability $q > \frac{1}{2}$ **even when receiving the innocence signal $T_I$**.

> **Key Concept — Breakdown of the $(CA, CA)$ Equilibrium:**
> If Player 2 plays $CA$, it is more beneficial for Player 1 to vote $C$ both when receiving $T_G$ and when receiving $T_I$.
> Therefore:
> * The best response to $CA$ is **not** $CA$, but rather **$CC$** (always convict, regardless of the signal).
> * Consequently, $(CA, CA)$ is **not** a Bayesian Nash Equilibrium.
> * It can be verified that the profile **$(CC, CC)$** is indeed a Bayesian Nash Equilibrium: if both play $CC$, each player is always pivotal with respect to the other, and by voting $C$ even with signal $T_I$ the player knows that if the other were truly convinced to acquit, they would have still had the opportunity to save them (in equilibrium $CC$ is a best response to itself, since convicting maximizes expected payoff given the initial bias $q > \frac{1}{2}$ and the fact that no individual signal alone brings the belief below $\frac{1}{2}$ when the other plays $C$ always).

---

### The Bias Paradox and Implications

This result highlights a true **paradox**:
1. The signal available to the jurors is **informative and valid** ($p > \frac{1}{2}$): we are not talking about a useless or random signal. And yet, the players **do not follow it at all**.
2. With **a single juror**, that single juror would evaluate their own signal (following it if sufficiently reliable relative to the bias). Conversely, adding a second juror with independent signals and adopting an apparently strongly guarantor rule (conviction only by unanimity), the lack of coordination and the conditioning on being pivotal end up **harming the defendant**, reinforcing the initial bias ($q > \frac{1}{2}$).

The instructor emphasizes how this mechanism manifests in various real-world domains:
* **Judicial system and cognitive bias:** when a person goes on trial, a psychological bias often kicks in, according to which *"if the police are investigating and they bring them to trial, then they must be guilty"* ($q > \frac{1}{2}$). Against an a priori bias of this kind, it is extremely difficult to assert one's innocence even if one is genuinely innocent (the instructor mentions, while firmly condemning such acts, the tragic cases of innocent people facing accusations who resort to extreme actions precisely because they are overwhelmed by the impossibility of overcoming collective bias).
* **Committees and online reputation:** if an initial bias is introduced regarding a product, a song, or a restaurant (e.g., preliminary reviews or recommendations), subsequent evaluations become distorted by that bias.
* **Telecommunications and signaling theory (*Signaling*):** if one wishes to transmit a message (expressed here as a *type*), any a priori bias on the expected message can compromise the correct reception and use of the transmitted information, leading the receiver to disregard the signal entirely.

---

### Interpretation of Mixed Strategies via Bayesian Games

To conclude the journey begun with the analysis of mixed strategies, let us return to the concept of **Beliefs**. When discussing mixed strategies, the term "beliefs" is often used as a sort of umbrella term covering two seemingly distinct ideas:
1. What a player believes regarding the **strategy** played by the opponent (because they do not know it in a simultaneous game).
2. What a player believes regarding the opponent's **type** in an incomplete information setting.

In reality, as demonstrated by John Harsanyi (the inventor of Bayesian games himself), these two meanings are two sides of the same coin: **a Mixed Nash Equilibrium of a classical static game can be interpreted as a pure-strategy Bayesian Nash Equilibrium of a very similar game with a small degree of uncertainty**.

> **Key Concept:** Mixed strategies do not necessarily require players to "flip a coin" to decide what to do. Instead, they can be seen as the deterministic outcome of pure strategies that depend on small pieces of private information (types) unknown to the opponent, as the uncertainty over this information becomes infinitesimal.

```mermaid
flowchart LR
    accTitle: Connection between Bayesian Game and Mixed Strategy
    accDescr: Diagram showing how a complete information game with mixed equilibrium can be interpreted as the limit of a Bayesian game with pure threshold strategies as uncertainty tends to zero
    A["Classical Static Game"] --> B["Addition of private noise in 0..X"]
    B --> C["Bayesian Game with Private Types"]
    C --> D["Bayesian Equilibrium in Pure Threshold Strategies"]
    D --> E["Limit as X tends to 0"]
    E --> F["Classical Mixed Nash Equilibrium"]

    classDef box fill:#f4f6f9,stroke:#3b5998,stroke-width:2px;
    class A,B,C,D,E,F box;
```

---

### Model: The Battle of the Sexes with Incomplete Information

To see concretely how this interpretation works, let us revisit the classic example of the **Battle of the Sexes** with our two players, Anne and Brian.

#### From the classic game to the perturbed game
In the standard static game with complete information, Anne and Brian must decide whether to go see a romantic movie ($R$) or a science fiction movie ($S$). Recall that there exist:
* Two pure-strategy Nash equilibria: $(R, R)$ (where both play $R$ with probability $1$, briefly denoted as $(1,1)$) and $(S, S)$ (denoted as $(0,0)$).
* One **Mixed Nash Equilibrium**: Anne chooses $R$ with probability $\frac{2}{3}$ (and $S$ with $\frac{1}{3}$), while Brian chooses $R$ with probability $\frac{1}{3}$ (and $S$ with $\frac{2}{3}$).

Let us now imagine transforming this scenario into a **Bayesian Game** by introducing a touch of **Incomplete Information**. Anne and Brian have been dating for a short time and do not yet know each other perfectly:
* Anne does not know exactly how much Brian likes science fiction movies;
* Brian does not know exactly how much Anne likes romantic movies.

We model this uncertainty by adding a small perturbation (noise) to the payoffs when the two coordinate on their preferred movie:
* If both go to see the romantic movie $(R,R)$, Anne's payoff becomes $2 + c$ (instead of $2$), while Brian's remains $1$.
* If both go to see the science fiction movie $(S,S)$, Brian's payoff becomes $2 + d$ (instead of $2$), while Anne's remains $1$.
* If they do not coordinate, i.e. in $(R,S)$ or $(S,R)$, both obtain $0$.

*Note: Step integrated with pedagogical clarity to make explicit the full payoff matrix of the perturbed game referenced by the instructor.*

$$
\begin{array}{c|cc}
\text{Anne} \setminus \text{Brian} & R & S \\
\hline
R & (2+c,\; 1) & (0,\; 0) \\
S & (0,\; 0) & (1,\; 2+d)
\end{array}
$$

To make calculations simple, we assume that $c$ and $d$ are two independent random variables uniformly distributed in the interval $[0, X]$, where $X > 0$ represents the maximum value of the perturbation. 
* The realized value $c$ is Anne's **Private Type**: she knows it (she knows how much she likes the romantic movie), but Brian does not.
* The realized value $d$ is Brian's **Private Type**: he knows it, but Anne does not.

We note that incomplete information is indeed minimal: out of $8$ values present in the payoff matrix, each player knows exactly $7$ of them and has uncertainty about only one.

---

### Analysis of the Bayesian Nash Equilibrium

Let us now try to identify a sensible pure-strategy profile for this Bayesian game and prove that it constitutes an equilibrium.

#### Threshold Strategies
Even before discovering the exact value of their own type ($c$ or $d$, assigned by "Nature"), each player can plan a **threshold strategy** based on very intuitive logic: *"I only choose my preferred movie if my extra interest exceeds a certain threshold; otherwise, I prefer to accommodate my partner"*.

Formally, we define two thresholds $C \in [0, X]$ for Anne and $D \in [0, X]$ for Brian:
* **Anne's Strategy:** plays $R$ if $c > C$, otherwise plays $S$.
* **Brian's Strategy:** plays $S$ if $d > D$, otherwise plays $R$.

We want to show that, for an appropriate choice of $C$ and $D$, this pair of strategies forms a **Bayesian Nash Equilibrium**, meaning that Anne's strategy is the **Best Response** to Brian's strategy and vice versa.

#### Verification of Anne's Best Response
Anne knows her own value $c$, but does not know $d$. To compare action $R$ and action $S$, she must calculate the **expected payoff** with respect to the probability distribution of $d \sim \mathcal{U}(0, X)$, assuming that Brian follows his threshold strategy $D$.

Since $d$ is uniformly distributed over $[0, X]$:
* Brian plays $R$ when $d \le D$, which occurs with probability:
  $$\mathbb{P}(\text{Brian gioca } R) = \frac{D}{X}$$
* Brian plays $S$ when $d > D$, which occurs with probability:
  $$\mathbb{P}(\text{Brian gioca } S) = 1 - \frac{D}{X}$$

Let us now calculate Anne's expected payoff for each of her two possible choices:
1. **If Anne chooses $R$:** she obtains $2 + c$ if Brian plays $R$, and $0$ if Brian plays $S$.
   $$E[u_A(R)] = (2 + c)\cdot \frac{D}{X} + 0 \cdot \left(1 - \frac{D}{X}\right) = (2 + c)\frac{D}{X}$$
2. **If Anne chooses $S$:** she obtains $0$ if Brian plays $R$, and $1$ if Brian plays $S$.
   $$E[u_A(S)] = 0 \cdot \frac{D}{X} + 1 \cdot \left(1 - \frac{D}{X}\right) = 1 - \frac{D}{X}$$

Anne will choose $R$ if and only if the expected payoff of $R$ exceeds that of $S$:
$$(2 + c)\frac{D}{X} > 1 - \frac{D}{X}$$

Rearranging terms to isolate $c$:
$$2\frac{D}{X} + c\frac{D}{X} > 1 - \frac{D}{X}$$
$$c\frac{D}{X} > 1 - 3\frac{D}{X}$$
Dividing both sides by $\frac{D}{X}$ (assumed positive):
$$c > \frac{X}{D} - 3$$

This result confirms exactly the threshold structure hypothesized for Anne! Her best response consists precisely in playing $R$ when $c > C$, provided that threshold $C$ satisfies the condition:
$$C = \frac{X}{D} - 3$$

#### Symmetry and threshold calculation
By perfect symmetry of the game, repeating the same reasoning from Brian's perspective yields the analogous condition for his threshold $D$:
$$D = \frac{X}{C} - 3$$

*Note: Step integrated for pedagogical clarity to complete the calculations of symmetry, the quadratic equation, and the limit via Taylor expansion shown by the lecturer on the slides.*

For both conditions to be satisfied simultaneously (consistency of the equilibrium), by symmetry we set $C = D$, obtaining a quadratic equation in $C$:
$$C = \frac{X}{C} - 3 \implies C^2 + 3C - X = 0$$

Solving for $C$ and selecting the positive root (since the threshold must belong to the interval $(0, X)$):
$$C = \frac{-3 + \sqrt{9 + 4X}}{2}$$

#### Limit process for $X \to 0$
Let us now ask with what probability (seen from the outside, before $c$ is drawn) Anne will choose to play $R$. Anne plays $R$ if $c > C$, hence:
$$\mathbb{P}(\text{Anne gioca } R) = 1 - \frac{C}{X} = 1 - \frac{-3 + \sqrt{9 + 4X}}{2X} = \frac{2X + 3 - \sqrt{9 + 4X}}{2X}$$

What happens when uncertainty disappears, that is, when $X \to 0^+$? To calculate the limit, we use the first-order Taylor expansion (asymptotic equivalent) of $\sqrt{9 + 4X} = 3\sqrt{1 + \frac{4X}{9}}$ around $X = 0$:
$$\sqrt{9 + 4X} = 3 \left(1 + \frac{1}{2}\cdot \frac{4X}{9} + o(X)\right) = 3 + \frac{2}{3}X + o(X)$$

Substituting into the expression for Anne's probability:
$$\mathbb{P}(\text{Anne gioca } R) = \frac{2X + 3 - \left(3 + \frac{2}{3}X + o(X)\right)}{2X} = \frac{\frac{4}{3}X + o(X)}{2X} \xrightarrow{X \to 0^+} \frac{4/3}{2} = \frac{2}{3}$$

Similarly, the probability that Brian plays $R$ (that is, $d \le D$) is $\frac{D}{X} = \frac{C}{X} = 1 - \mathbb{P}(\text{Anne gioca } R)$, which for $X \to 0^+$ converges to:
$$\mathbb{P}(\text{Brian gioca } R) \xrightarrow{X \to 0^+} 1 - \frac{2}{3} = \frac{1}{3}$$

> **Key Concept:** When the noise $X$ tends to zero, the Bayesian game converges to the classical static game. Beyond the certain pure equilibria $(0,0)$ and $(1,1)$, the balance point determined by the thresholds $C$ and $D$ converges exactly to the **Mixed Nash Equilibrium** $\left(\frac{2}{3}, \frac{1}{3}\right)$.

---

### Conceptual and Philosophical Meaning of Mixed Equilibrium

This mathematical result provides us with a fundamental key to resolving a very common doubt about the practical utility of mixed strategies: *"What sense does it make to say that in a single game a player chooses an action with probability $\frac{2}{3}$?"*.

* **It is not merely a coin toss nor a frequency over repeated games:** The mixed equilibrium should not necessarily be interpreted as a player artificially randomizing or repeating the game $N$ times choosing an action $\frac{2}{3}$ of the times.
* **Consequence of incomplete or imperfect information:** The mixed equilibrium emerges naturally from uncertainty about the opponent. In a simultaneous game with **Imperfect Information**, I do not know which move the other player will play; in a game with **Incomplete Information**, I do not perfectly know their type. As we have seen, in the limit $X \to 0$ the two views coincide.
* **Hiding one's type (Odds and Evens example):** In competitive and symmetric games like *Odds and Evens (Odd-Even game)*, playing 50/50 is not meant for "guessing", but for **not revealing one's type** to the opponent: if I became predictable by revealing my inclination, I would obtain a worse outcome.
* **Balancing internal forces (in the Battle of the Sexes):** In a single execution (*one-shot*) of the Battle of the Sexes, the weights $\frac{2}{3}$ and $\frac{1}{3}$ represent an internal tension between **selfishness** and **generosity/coordination**. Since the payoffs reward one's preferred movie more ($2$ versus $1$), each player's nature pushes them toward the selfish choice, but the need to coordinate with the partner restrains them. The value $\frac{2}{3}$ toward oneself and $\frac{1}{3}$ toward the partner measures exactly the equilibrium point between these two opposing forces.

---

> [!NOTE]
> ### Exam Notes and Lecturer's Notices
> - **Formal definition of strategy in Bayesian games:** It is essential to specify the strategy in every single detail, defining the corresponding action for **all possible types** of the player. The lecturer specifies that in the written exam, points will be lost if the complete definition for each type is not provided.