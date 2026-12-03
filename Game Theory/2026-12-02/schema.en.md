# Lecture: Bayesian Games, Dynamics, and Uncertainty

## Course Overview
The lecture begins with announcements about the upcoming student representative elections and outlines the final course schedule, including asynchronous online lectures, exercise sessions, project submission deadlines, and the pre-examination scheduled for December 21.

From a theoretical perspective, the instructor discusses the transition to **games with incomplete information**, focusing on **Bayesian games** and their interaction with sequential decision-making. Harsanyi's interpretation of mixed strategies is recalled: uncertainty about an opponent's behavior can be modeled by introducing different player types. The ability to conceal one's intended action is essential to strategic effectiveness. The lecture contrasts choosing a mixed strategy with uncertainty arising from different player types in a Bayesian setting.

---

### Dynamic Bayesian Games and the Limitations of Subgame Perfect Equilibrium (SPE)

#### Introduction to Dynamic Games with Incomplete Information
Introducing incomplete information into dynamic games combines Bayesian uncertainty, represented by types drawn from a probability distribution, with a sequential game structure. This makes the analysis more complex than in static games.

Although all Bayesian games may seem inherently dynamic because Nature moves first to assign player types, the literature distinguishes between:
1. **Static Bayesian games**: Nature moves first, but the players' subsequent moves are simultaneous, or equivalent to mixed strategies under Harsanyi's interpretation.
2. **Dynamic Bayesian games**: Moves occur sequentially, and past actions influence beliefs and future choices.

In static Bayesian games, the relevant concept is **Bayesian Nash Equilibrium (BNE)**, the natural extension of Nash equilibrium. In dynamic games, however, ordinary Nash equilibrium can permit **irrational behavior off the equilibrium path**, including non-credible threats. In games with perfect information, **Subgame Perfect Equilibrium (SPE)** addresses this problem. The central question is whether SPE can still be used in dynamic Bayesian games. It can be applied, but SPE alone is not sufficient in general.

---

#### The Limitations of SPE: The Entry Game with Incomplete Information

To understand the limitation, consider the classic **entry game**: Player 1 decides whether to enter ($E$) or stay out ($O$). If Player 1 enters, Player 2 decides whether to accommodate ($A$) or fight ($F$).

In the standard game, SPE eliminates non-credible threats, such as Player 2 threatening to fight despite receiving a worse payoff from fighting than from accommodating.

What happens when **types** are introduced? Suppose Player 2 can be one of two types:
* **Normal**: Prefers to accommodate entry, or at least suffers a smaller loss than from fighting.
* **Crazy**: Enjoys fighting, so the payoff from fighting is strictly higher than from accommodating.

Uncertainty is modeled by assigning prior probability $P$ to Player 2 being normal and $1-P$ to being crazy; for example, $P = \frac{2}{3}$.

```mermaid
flowchart TD
    N["Nature chooses Player 2's type"] -->|"Normal with probability P; crazy with probability 1-P"| P1["Player 1: does not observe the type"]
    P1 -->|"Stay out (O)"| Out["Payoff: (0, 2)"]
    P1 -->|"Enter (E)"| P2["Player 2: knows their own type"]
    P2 -->|"Normal type"| A["Prefers to accommodate (A)"]
    P2 -->|"Crazy type"| F["Prefers to fight (F)"]
```

By converting the game to normal form and computing expected payoffs using the type probabilities, we can identify its Nash equilibria. In this setting, SPE still helps eliminate strategies based on non-credible threats, such as Player 2 threatening to fight even when normal. In this first scenario, the subgame approach still works reasonably well. The example is often described as a **screening game**, where a player would like to discover the opponent's type before it is too late, as in the familiar scene from *The Wizard of Oz*.

---

#### When Proper Subgames Disappear: An Entrant with Multiple Types

The situation becomes more complicated when the player with multiple types is the **entrant**, Player 1, rather than Player 2.

Suppose Player 1 may be **competitive** or **weak**. Player 2, the incumbent firm, observes the entrant's action but does not know for certain whether the entrant is strong or weak.

Applying SPE encounters a structural obstacle: **we cannot isolate proper subgames that cut through information sets**.

* **Why does SPE fail to refine the equilibrium here?**
  A subgame must begin at a node belonging to a singleton information set and contain all its successors without cutting through any information set. In dynamic Bayesian games, decision nodes are often grouped into information sets because the responding player does not know the opponent's type.

  In this particular example, the only valid subgame is **the entire game itself**. This is not a property of all dynamic Bayesian games.

When the entire tree is the only subgame, **subgame perfect equilibria coincide with Nash equilibria**.

#### Equilibria Based on Non-Credible Threats

Consider an equilibrium strategy profile in which:
* Player 1, the entrant, always stays out ($OO$), regardless of type.
* Player 2 threatens to fight ($F$).

This profile is technically a Nash equilibrium. Under the reasoning above, it is also labeled an SPE because there are no proper subgames in which to impose further requirements.

Nevertheless, this equilibrium relies on **irrational behavior off the path**:
1. Player 2 threatens to fight off the equilibrium path, even though fighting would be suboptimal if the entrant actually entered, particularly if the entrant were competitive.
2. Player 1 stays out because of an unjustified fear of the opponent's non-credible threat.

In games with perfect information, SPE resolves this problem by requiring equilibrium behavior in *every* subgame, including those off the equilibrium path. Here, however, the information sets arising from incomplete information prevent us from **isolating subgames** containing the relevant off-path decisions: uncertainty links the decision nodes together.

Stronger concepts, such as **Perfect Bayesian Equilibrium**, are therefore needed to impose sequential rationality and appropriate beliefs even at information sets that are not reached in equilibrium.

---

### Perfect Bayesian Equilibrium (PBE) and Belief Systems

#### From Sequential Rationality to Bayesian Games
In complex decision trees, we encounter apparently irrational choices, such as action $F$ in certain branches. To explain rigorously why an action should not be chosen, we cannot simply ignore parts of the game tree on the grounds that a player might not be there. At each information set, we must assign a probability distribution over its nodes. Some nodes may have probability zero, but the probabilities must sum to one.

This leads to **Perfect Bayesian Equilibrium (PBE)**, which extends the usual Nash equilibrium framework by introducing a fundamental additional component: a **belief system**.

#### Belief Systems and Bayes' Rule
A belief system, usually denoted by $\mu$, assigns probabilities to the decision nodes within a non-singleton information set, where a player does not know exactly which node has been reached.

- **A valid distribution:** The probabilities assigned to nodes in the same information set must sum to one. For example, for two nodes $X_1$ and $X_2$:
  $$
  \mu(X_1) + \mu(X_2) = 1
  $$

  It is often convenient to write $\mu(X_1) = \mu$ and $\mu(X_2) = 1 - \mu$.
- **On- and off-equilibrium paths:**
  - A node is **on the equilibrium path** if it is reached with positive probability ($P > 0$). At information sets reached with positive probability, beliefs **must be updated using Bayes' rule**, as required by the Bayesian framework.
  - A node is **off the equilibrium path** if it is reached with probability zero ($P = 0$).

#### Example: Competitive Entry
Consider a game in which an entrant may be *strong* or *weak*. Let $Q_C$ be the probability that a competitive firm enters and $Q_W$ the probability that a weak firm enters.

After entry is observed, the belief that the competitive node $X_1$ has been reached is obtained using Bayes' rule:

$$
\mu(X_1) = \frac{P \cdot Q_C}{P \cdot Q_C + (1 - P) \cdot Q_W}
$$

Here, $P$ is the prior probability of the competitive type, and $X_1$ is the competitive node following entry. This formula follows from these definitions and Bayes' rule; the literal transcription of the spoken formula is uncertain.

*Note:* If the conditioning event has probability zero, Bayes' rule yields $0/0$ and does not determine beliefs at that off-path information set. Beliefs must nevertheless be valid probability distributions, and actions must be best responses given those beliefs. Not every belief automatically makes the same action suboptimal.

---

### When Should Each Equilibrium Concept Be Used?

The instructor uses a mathematical analogy, such as adding integers rather than real numbers, to explain which analytical tool to use:

1. **Static games with complete information:** Ordinary **Nash equilibrium** is sufficient. More elaborate concepts such as SPE or PBE collapse to the same result in this setting.
2. **Dynamic games:** **Subgame Perfect Equilibrium (SPE)** requires equilibrium behavior in every subgame. With perfect information, it eliminates non-credible threats. With non-singleton information sets, it may not be sufficient, as in the example discussed.
3. **Screening and signaling games:** When there is asymmetric information about player types, such as whether an entrant is strong or weak, **belief systems** and **PBE** become essential tools for analyzing the interaction.

---

### Signaling Games

**Signaling games** are a fundamental class of dynamic Bayesian games. They are important in economics and in engineering applications such as **networking** and **cybersecurity**, for example when signals or encrypted packets help distinguish legitimate nodes from malicious ones.

#### General Structure of a Signaling Game
A signaling game typically involves two players and Nature:
1. **Player 1 has a private type**, such as strong, weak, or malicious.
2. **Nature** moves first, choosing Player 1's type according to prior probabilities $v$ and $1 - v$.
3. **Player 1** observes their own type and chooses an action. This action serves as a **signal** to Player 2.
4. **Player 2**, who has no private type in the model considered and does not know Player 1's exact type, observes the signal, updates beliefs from the prior to a posterior, and chooses an action.

```mermaid
flowchart TD
    classDef nature fill:#f9f,stroke:#333,stroke-width:2px;
    classDef p1 fill:#bbf,stroke:#333,stroke-width:2px;
    classDef p2 fill:#bfb,stroke:#333,stroke-width:2px;

    N["Nature chooses the type"]:::nature -->|"$v$"| T1["Player 1 (Type A)"]:::p1
    N -->|"$1 - v$"| T2["Player 1 (Type B)"]:::p1

    T1 -->|Move A1| S1["Player 2's Information Set"]:::p2
    T2 -->|Move A2| S1

    S1 -->|Response X| Pay1["Final payoffs"]
    S1 -->|Response Y| Pay2["Final payoffs"]

    accTitle: General structure of a signaling game
    accDescr: Butterfly-shaped decision tree showing Nature's move, Player 1's choices, and Player 2's belief update.
```

#### Types of Equilibria in Signaling Games
Depending on how Player 1's signal affects Player 2's beliefs and responses, three broad categories are distinguished:

1. **Separating equilibria:**
   - Player 1 chooses different actions for different types; for example, type A always chooses $A$ and type B always chooses $B$.
   - **Beliefs:** Extreme, such as $\mu = 1$ or $\mu = 0$.
   - **Result:** Observing the signal reveals Player 1's type with certainty. The signal is fully *revealing*.

2. **Pooling equilibria:**
   - Player 1 chooses the same action regardless of type; for example, both type A and type B choose $A$.
   - **Beliefs:** Remain equal to the initial prior ($\mu = \text{prior}$), because the signal provides no information that distinguishes the types.
   - **Result:** Player 2 learns nothing further about the type from the action.

3. **Partially pooling / semi-separating equilibria:**
   - Intermediate cases in which some types choose the same actions while others behave differently, or players use mixed strategies.

---

### Advanced Case Study: The Jealousy Signaling Game

To understand the complexity of signaling games beyond abstract theory, consider an original case study. This example is not taken from the textbook and is particularly instructive because it goes beyond the simple separating or pooling equilibria often presented in standard examples.

#### The Story and Player Types
The game models an interaction between a couple, **Ann** and **Brian**.
* **Context:** Brian has a new colleague, Zoe, who has invited him for coffee. Brian tells his girlfriend Ann about the invitation.
* **Ann's types:** Nature determines Ann's type at the beginning:
  * **Jealous**, with probability $0.8$.
  * **Easygoing**, with probability $0.2$.
* **Actions:**
  1. Ann moves first and sends a signal: she can remain **silent ($S$)** or **criticize/insult Zoe ($T$, trash)** in a passive-aggressive manner.
  2. Brian observes Ann's reaction and decides whether to **go ($C$, accept/cooperate)** for coffee with Zoe or **decline ($D$)** the invitation.

The payoffs reflect the players' preferences:
* A jealous Ann suffers a large loss if Brian accepts.
* An easygoing Ann also suffers a loss if Brian accepts, but it is much smaller.
* Ann prefers to avoid the effort of insulting Zoe ($S$ is preferred to $T$), unless doing so is necessary to make the message clear to the rather unsophisticated Brian.
* Brian would like to go out with Zoe, whom he finds attractive, but only if Ann is comfortable with it; otherwise, he knows he should decline.

#### Normal-Form Representation ($4 \times 4$ Matrix)
Because of the structure of the signaling game, each player has four strategies:
* **Ann's four strategies** specify an action for each of her two types. For example, $ST$ means *remain silent if jealous and insult Zoe if easygoing*.
* **Brian's four strategies** specify a response to each possible signal, $S$ or $T$. For example, $CD$ means *accept if Ann is silent and decline if Ann insults Zoe*.

The normal-form matrix is constructed by averaging payoffs using the type probabilities. The analysis first identifies all **1. Nash equilibria** and then checks **2. belief systems** to determine which profiles can form a **Perfect Bayesian Equilibrium (PBE)**.

---

### Nash Equilibria and Belief Systems

A strategy profile is not a PBE unless it is supported by appropriate beliefs, updated using Bayes' rule wherever possible. Write:
* $\mu_S$: Brian's belief that Ann is jealous **after observing signal $S$**, silence.
* $\mu_T$: Brian's belief that Ann is jealous **after observing signal $T$**, an insult directed at Zoe.

The case study has **five Nash equilibrium configurations**, three in pure strategies and two involving mixed strategies, providing a richer example than the usual elementary cases:

#### 1. First Nash Equilibrium (Pure Strategies: $SS, DD$)
* **Profile:** Ann always chooses $S$, regardless of type, and Brian chooses $DD$, always declining regardless of Ann's signal.
* **Interpretation:** This is the equilibrium of a harmonious couple: Ann says nothing, and Brian immediately understands that he should avoid Zoe.
* **Beliefs:**
  * Since both types always send $S$, the posterior following $S$ equals the prior:
    $$
    \mu_S = 0.8
    $$

  * Signal $T$ is never observed on the equilibrium path. Nevertheless, a value must be assigned to $\mu_T$ to ensure Brian's rationality even in circumstances that do not occur. For $D$ to be optimal following $T$, Brian's perceived risk must be sufficiently high. Requiring the payoff from $D$, which is $0$, to be at least as good as the expected payoff from $C$ gives:
    $$
    \mu_T \ge 0.4
    $$

#### 2. Second Nash Equilibrium (Pure Strategies: $SS, DC$)
* **Profile:** Ann chooses $SS$, and Brian chooses $DC$: decline following $S$, accept following $T$.
* **Beliefs:** This is the counterpart of the previous case. Because $T$ is never played, Brian may believe that Ann would not be very jealous if she sent $T$. For sufficiently low beliefs:
    $$
    \mu_T \leq 0.4
    $$

  The strict inequality $\mu_T < 0.4$ mentioned in the lecture makes $C$ strictly preferable. At $\mu_T = 0.4$, Brian is indifferent between $C$ and $D$, so $C$ is also a best response.
  Brian chooses to take the risk and accept the invitation, although Ann never actually chooses $T$, so that off-path response is never activated.

#### 3. Third Nash Equilibrium (Pure Strategies: $TT, CD$)
* **Profile:** Ann always chooses $T$, so both types insult Zoe. Brian chooses $CD$: accept following $S$ and decline following $T$.
* **Beliefs:** Since Ann pools on $T$, the posterior following $T$ equals the prior:
  $$
  \mu_T = 0.8
  $$

  The belief following the unobserved silent signal $S$ must support Brian choosing $C$. With the payoffs discussed, this requires $\mu_S \leq 0.4$.

#### 4. Fourth Nash Equilibrium (Mixed Strategy)
There is an equilibrium in which Ann chooses $TT$ and Brian mixes between $CD$ and $DD$, with probability $1/2$ each in the example. Let $q = \Pr(CD)$. Brian therefore accepts following $S$ with probability $q$ and always declines following $T$.
* For this behavior to be supported, the off-path belief following silence must satisfy:
  $$
  \mu_S = 0.4
  $$

* Ann must also have no incentive to deviate. The family discussed requires $q \geq 1/2$, so a non-degenerate mixture has $1/2 \leq q < 1$. At $q=1$, the pure profile $TT,CD$ is recovered. On the equilibrium path, $\mu_T=0.8$.

#### 5. Fifth Nash Equilibrium (Both Players Use Mixed Strategies)
This is the richest case, in which **both players mix**:
* **Ann** mixes between the constant strategy $SS$ and strategy $TS$. The easygoing type always chooses $S$, while the jealous type sometimes chooses $T$ to make the message clear to Brian.
* **Brian** mixes between $CD$ and $DD$. When Ann insults Zoe, Brian gets the message and declines; when Ann remains silent, he sometimes takes his chances with Zoe.

**Computing beliefs using Bayes' rule:**
1. After observing $T$, the inference is immediate because only the jealous type sends $T$:
   $$
   \mu_T = 1
   $$

2. After observing $S$, Brian faces a situation analogous to the *Battle of the Sexes*. His indifference between $C$ and $D$ requires:
   $$
   \mu_S = 0.4
   $$

   Let $r=\Pr(S\mid J)$, where $J$ denotes the jealous type. The easygoing type always chooses $S$. Therefore:

   $$
   \mu_S=\frac{0.8r}{0.8r+0.2}=0.4
   \quad\Longrightarrow\quad r=\frac{1}{6}.
   $$

   Ann therefore chooses $SS$ with probability $1/6$ and $TS$ with probability $5/6$. The transcript gives Brian's probabilities as $CD$ with probability $2/9$ and $DD$ with probability $7/9$, obtained by also imposing Ann's indifference. Checking only one player's indifference is not sufficient. Signal $T$ reveals the jealous type, whereas $S$ does not fully reveal the type. The behavior is semi-separating, rather than fully mixed over all four strategies.

---

> [!NOTE]
> ### Exam Notes and Instructor Announcements
> - **Pre-examination on December 21:** This is an additional opportunity and does not replace the ordinary February examination session.
> - **Compulsory project and final grade:** Students taking the pre-examination must still submit the project. The grade is recorded after submission, which is expected by the end of January. Students choosing February must also submit the project; their examination grade then already takes the project into account.
> - **Project registration:** Anyone who has not registered should contact Emanuele, providing the project title or idea and the group members. The instructor allows a small amount of flexibility around the deadline but asks for sufficiently distinct projects rather than identical copies.
> - **Upcoming lectures:** The following Monday's online lecture is asynchronous, using a recorded video with no live Zoom meeting. The exercise session on Monday the 14th can be attended in person in the other section's classroom at 16:30. Recorded exercise materials will also be available.
> - **Revision materials:** Slides and videos are provided to review the topics. Some earlier videos may contain material no longer covered. The instructor also refers students to the materials for the classic example of a master's degree as a signal.
> - **Seminar:** The instructor announces a seminar by Professor Marrioro for Friday, December 2, at 8:30. This is the date spoken in the recording, rather than a verification of the current calendar.
> - **PBE in the examination:** Giving a Nash equilibrium is not sufficient. The belief system and sequential rationality must also be specified and verified.
> - **Advanced mixed equilibrium:** The instructor explicitly says that students are not expected to solve the entire complex case by hand during the examination. They should nevertheless understand the normal-form matrix, Bayes' rule, and the indifference conditions for both players.
