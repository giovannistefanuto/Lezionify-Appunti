# Actor-Critic Methods and Policy Gradient Review

## Educational Overview

This lecture introduces **Actor-Critic Methods**, an evolution of **Reinforcement Learning** algorithms that combines the principles of **value-based approaches** and **policy-based approaches** to operate effectively in large-scale real-world problems.

The lecture opens with a review of the motivations that make policy-based methods advantageous compared to merely estimating **value functions** $V$ and $Q$:
* **Simplicity of modeling:** in several scenarios it is much more direct to represent the policy rather than approximating the complexity of the functions $V$ or $Q$.
* **Learning stochastic policies:** acting *greedily* with respect to $Q$ leads exclusively to **deterministic policies**, even in stochastic environments. Policy-based methods instead allow deriving optimal **stochastic policies**, which are indispensable in **partially observable settings** or when the use of **features** and complex models (such as *deep learning*) to scale the problem causes a loss of information about the true state, effectively making the problem partially observable and causing theoretical convergence guarantees to break down.

The operational framework of **function approximation** is also revisited: similarly to updating weights $w$ for estimating $V$ or $Q$, in policy-based methods a **parameterized policy** depending on parameters $\theta$ is modeled, updating them via **gradient ascent** on a cost function to be maximized, according to a **step size** fixed as a hyperparameter.

* **Key Concept — Policy Gradient Theorem:** constitutes the fundamental theoretical result on which both the **REINFORCE** algorithm (a **Monte Carlo** approach that uses the return $G_t$ collected at the end of the episode) and the various formulations of Actor-Critic methods are based. Its importance lies in its ability to transform a purely theoretical equation into an update rule that can be computed directly from empirical data collected from the environment.
* **Policy structure and requirements:** a probabilistic policy (such as the **Softmax** function, analogous to the one seen in *gradient bandit ascent*) must assign to each action a probability between $0$ and $1$ summing to one, but the fundamental requirement for applying these optimization methods is that the policy function must be **differentiable** with respect to the parameters $\theta$.

---

### Review of Policy-Based Methods and Motivations

*Actor-Critic* methods represent a natural evolution of *Policy-Based Methods* and make it possible to combine in a single framework everything seen in both the *Value-Based* and *Policy-Based* settings. In general, when tackling large-scale real-world problems, we use *Function Approximation* techniques, in which we seek to approximate value functions ($V$ or $Q$) or directly the *Policy* ($\pi$).

#### Why choose Policy-Based over Value-Based approaches?

Before introducing Actor-Critic, it is useful to recall the main reasons why it is advantageous to rely on *Policy-Based* methods:

* **Simplicity of representation:** In some scenarios, directly writing and parameterizing the policy $\pi$ is much simpler than managing the complexity associated with estimating $V(s)$ or $Q(s,a)$.
* **Need for Stochastic Policies:** In *Value-Based* methods, the action is typically chosen *greedily* with respect to $Q$: this leads to obtaining a **deterministic** optimal policy (even when the environment is stochastic). *Policy-Based* methods, on the other hand, can converge to a **stochastic optimal policy**, which is indispensable in certain contexts.
* **Partial Observability and Aliased Features:** There are inherently *Partially Observable* problems — such as Texas Hold'em — in which a stochastic policy is necessary. However, this also happens when we start from a *Fully Observable* scenario: to scale to complex problems, we represent the state through *features* (for example, with Deep Learning). Through the "lens of features" we may lose part of the original information, effectively transforming the problem into a partially observable one and losing the classical convergence guarantees. Under these conditions, a stochastic policy is much more reasonable and effective.

---

#### Policy Parameterization and the Policy Gradient Theorem

The operational setting is analogous to the one seen for value function approximation, but with dedicated notation to distinguish the two objects:
* In the approximation of $V$ or $Q$, the parameters are denoted by $w$.
* In *Policy-Based* methods, the policy is directly parameterized by a parameter vector $\theta$, denoted as $\pi(a \mid s, \theta)$.

The learning process is based on *Gradient Ascent* with respect to an objective function $J(\theta)$ to be maximized: we collect experience from the environment, estimate the gradient of $J(\theta)$, and update the parameters $\theta$ in that direction using a *Step Size* $\alpha$, which remains a hyperparameter to be tuned.

> **Key Concept — Policy Gradient Theorem:**
> This fundamental theorem allows us to move from a theoretical equation (difficult to compute directly because it depends on the unknown dynamics of the environment) to an expression that directly leverages data collected from real experience (the returns $G_t$ and the known policy $\pi$). All *Policy-Based* and *Actor-Critic* algorithms are based on different manipulations of this theorem, whose operational formula exploits the derivative of the logarithm of the policy, $\nabla_\theta \ln \pi(A_t \mid S_t, \theta)$.

For this entire mathematical mechanism to work, the policy function $\pi(a \mid s, \theta)$ must satisfy two conditions:
1. **Be a valid probability distribution:** for every state and action, $0 \le \pi(a \mid s, \theta) \le 1$ and $\sum_a \pi(a \mid s, \theta) = 1$.
2. **Key Concept — Differentiability:** The policy $\pi$ *must* be differentiable with respect to $\theta$. If we were unable to compute $\nabla_\theta \ln \pi(a \mid s, \theta)$, the entire update apparatus could not work.

In practice, many parameterizations exist (for example, the *Gaussian Policy*, widely used for continuous actions), but for the purposes of this course we will use the **Softmax Policy** (already encountered in *Gradient Bandit Ascent* methods), which is simple and effective for discrete actions.

---

#### The Short Corridor Example

To analyze the behavior of these algorithms, the instructor uses a recurring example: a linear corridor composed of $4$ states:
* An initial state (state 1), two intermediate states (state 2 and state 3), and a goal state (*Goal*).
* Every step incurs a reward of $-1$ (we want to reach the goal in the fewest possible steps).
* **The peculiarity of state 2:** the actions are reversed by the environment. If you are in state 2 and choose *Right*, the environment pushes *Left* (returning to state 1); if you choose *Left*, the environment pushes *Right* (advancing toward state 3).
* The agent does not directly observe the state identifier, but uses local *features* that make the states indistinguishable with respect to action selection.

In this scenario, a **deterministic policy always fails**:
* If it always chooses *Right*, it oscillates indefinitely between state 1 and state 2 without ever reaching the goal.
* If it always chooses *Left*, it gets stuck against the initial wall in state 1.

A **stochastic policy** is therefore needed that allows, with a certain probability, moving forward despite the action reversal (in simulations, one typically starts from an initial parameterization that assigns a very low probability to going right).

---

### The REINFORCE Algorithm

#### Monte Carlo Structure and Update Rule

**REINFORCE** is the classic *Monte Carlo Policy Gradient* algorithm. Given a hyperparameter $\alpha > 0$ and a differentiable parameterization $\pi(a \mid s, \theta)$, the algorithm proceeds episode by episode:

1. **Episode generation:** Run an entire episode following the current policy $\pi(\cdot \mid \cdot, \theta)$, collecting the sequence $S_0, A_0, R_1, \dots, S_{T-1}, A_{T-1}, R_T$.
2. **Loop over time steps:** Only at the end of the episode, for each step $t = 0, 1, \dots, T-1$:
   * Compute the *Return* $G_t$ obtained from step $t$ until the end of the episode.
   * Update the policy parameters via gradient ascent:

$$\theta \leftarrow \theta + \alpha \gamma^t G_t \nabla_\theta \ln \pi(A_t \mid S_t, \theta)$$

> **Key Concept — Execution Order in Monte Carlo:**
> Because REINFORCE uses the complete return $G_t$, we are in a **Monte Carlo** setting. The outer loop must *first* generate the entire episode up to the terminal state $T$, and *only afterward* can the returns $G_t$ be computed and the parameters $\theta$ updated. Performing updates before the end of the episode in a Monte Carlo algorithm is a serious conceptual error. Moreover, a single episode generates as many data points as the number of steps $t$ taken (in the *every-visit* version), allowing multiple updates per episode.

---

#### The Normalization Factor $\gamma^t$

In the update rule just written, the term $\gamma^t$ appears in front of $G_t$. What is its function?

The action $A_t$ chosen at time $t$ does not influence the rewards obtained before $t$, but only impacts the future portion of the return from that instant onward. In the exact calculation of the discounted objective starting from $t=0$, the effect of the action $A_t$ is weighted by the discount factor $\gamma^t$.

* Without $\gamma^t$, the effect of the action is not properly normalized with respect to the time at which it is executed (*Credit Assignment*).
* In some implementations or pseudocode in the literature, the factor $\gamma^t$ is omitted and the algorithm empirically continues to work; however, the mathematically rigorous formulation derived from the gradient theorem requires including $\gamma^t$.

---

### The Variance Problem and the Use of the Baseline

#### Why Monte Carlo Suffers from High Variance

Like all Monte Carlo methods, REINFORCE suffers from **high variance**: the return $G_t$ is the sum of many random rewards collected throughout the entire episode, which accumulates noise from one step to the next.

In the corridor example, consider a policy that chooses *Right* with $50\%$ probability and *Left* with $50\%$:
* The expected value in the initial state is $v_\pi(s_1) = -12$.
* By simulating $20.000$ episodes, we observe an enormous dispersion in the actually sampled returns: in very lucky episodes the agent reaches the goal in the minimum possible number of steps ($G_0 = -3$, i.e., right, then left in state 2 where it is pushed right, then right toward the goal), whereas in unlucky episodes it can take up to $60$ steps ($G_0 = -60$).

Using $G_t$ directly to update $\theta$ therefore introduces very strong variability in the gradient estimates.

---

#### REINFORCE with Baseline

To drastically reduce variance without introducing bias into the expected gradient direction, a **Baseline** $b(S_t)$ is introduced, typically chosen as an estimate of the state-value function $\hat{v}(S_t, w)$.

The intuitive idea is simple: instead of updating the policy based on the absolute value of $G_t$, we evaluate the difference between what was obtained and what we expected to obtain in that state, namely $G_t - \hat{v}(S_t, w)$:
* If $G_t > \hat{v}(S_t, w)$ (we obtained *more* than expected), we move the parameters in the direction of the gradient to exploit that action more.
* If $G_t < \hat{v}(S_t, w)$ (we obtained *less* than expected), we push the parameters in the opposite direction.

This greatly reduces the variance of the estimator: for the same algorithm, REINFORCE with baseline achieves the same optimality as standard REINFORCE using about one tenth ($1/10$) of the episodes.

However, this effectiveness comes at a cost in terms of algorithmic complexity. In pure *Policy-Based* methods, the function $V$ does not exist; to use it as a baseline we must add a parametric estimator $\hat{v}(s, w)$ (differentiable with respect to $w$) and a second learning step size $\alpha^w$ alongside $\alpha^\theta$:

1. We generate the entire episode following $\pi(\cdot \mid \cdot, \theta)$.
2. For each step $t = 0, \dots, T-1$:
   * We compute the return $G_t$ and the error $\delta = G_t - \hat{v}(S_t, w)$.
   * We update the baseline parameters (estimate of $V$):
     $$w \leftarrow w + \alpha^w \delta \nabla_w \hat{v}(S_t, w)$$
   * We update the policy parameters:
     $$\theta \leftarrow \theta + \alpha^\theta \gamma^t \delta \nabla_\theta \ln \pi(A_t \mid S_t, \theta)$$

```mermaid
flowchart TD
    A["Episode Start with policy pi(a|s, theta)"] --> B["Complete episode generation up to T"]
    B --> C["Loop for each step t = 0, ..., T-1"]
    C --> D["Computation of Monte Carlo return G_t"]
    D --> E["Computation of difference with respect to Baseline: delta = G_t - v_hat(S_t, w)"]
    E --> F["Update Baseline parameters w using delta"]
    E --> G["Update Policy parameters theta using delta and gamma^t"]
    F --> H{"End of episode steps?"}
    G --> H
    H -- "No" --> C
    H -- "Yes" --> A

    accTitle: Operational flow of REINFORCE with Baseline
    accDescr: Flowchart showing the Monte Carlo structure of REINFORCE with Baseline, highlighting the complete generation of the episode before updating w and theta.

    style B fill:#fef3c7,stroke:#d97706,stroke-width:2px
    style D fill:#e0f2fe,stroke:#0284c7,stroke-width:2px
    style F fill:#dcfce7,stroke:#16a34a,stroke-width:2px
    style G fill:#dcfce7,stroke:#16a34a,stroke-width:2px
```

---

#### Is REINFORCE with Baseline an Actor-Critic Method?

Seeing a parameterization of the policy $\pi(\cdot \mid \cdot, \theta)$ and an estimate of the value function $\hat{v}(\cdot, w)$ working together, one might naturally think that REINFORCE with Baseline is already an *Actor-Critic* method.

> **Key Concept — Why REINFORCE with Baseline is NOT Actor-Critic:**
> The answer is **NO**: according to the reference literature, REINFORCE with Baseline remains a **purely Policy-Based (Monte Carlo)** method and is **not** an Actor-Critic method.
> The reason is that **there is no *Bootstrapping***: both the estimate $\hat{v}(S_t, w)$ and the policy update $\theta$ rely exclusively on the complete actual Monte Carlo return $G_t$, and not on an estimate built from another estimate (as happens instead in *Temporal Difference*, TD, methods). Only when we introduce *Bootstrapping* to update the policy will we properly speak of *Actor-Critic*.

---

#### Open Limitations and Transition toward TD(0)

Despite the remarkable improvement brought by the baseline, REINFORCE retains the structural flaws of the Monte Carlo approach:
* **Waiting for the end of the episode:** We must wait for the episode to terminate before we can use the experience collected step by step.
* **Episodic tasks only:** If it is necessary to wait until the end of the episode to compute $G_t$, the algorithm in principle works only for *Episodic Tasks* and does not natively apply to *Continuing Tasks* (unless tricks with the discount factor are used).
* **Residual variance:** Even with the baseline, the return $G_t$ remains a Monte Carlo quantity affected by variance.

How did we solve these limitations in *Value-Based* methods? By moving from Monte Carlo to **TD(0)** (that is, by introducing *Bootstrapping*). The next step will be to apply the exact same idea to the *Policy-Based* setting, giving rise to **Actor-Critic** methods.

---

### From Monte Carlo to a Single Step: The Actor-Critic Idea

So far, with methods like REINFORCE (with or without a baseline), we have worked from a Monte Carlo perspective: in order to update the policy parameters $\theta$, we had to wait for the end of the entire trajectory so that we would know the complete return $G_t$. However, along a complete trajectory, a great many random events can occur, especially when the policy is stochastic: this accumulation of uncertainty introduces high variance into the estimates.

The natural question is therefore: **can we learn something already from a single step (one-step), without having to wait for the end of the episode?**
If we take a single step and immediately try to extract learning information, we are not incorporating all the variability of the entire trajectory, but only a small portion of it. This is the exact same principle that guided the transition from Monte Carlo methods to **TD(0)** in estimating value functions, and it constitutes the fundamental idea of the **Actor-Critic** paradigm.

---

### The Two Components: Actor and Critic

The Actor-Critic architecture takes its name from the clear separation of roles between two distinct components, which collaborate to solve the reinforcement learning problem:

* **Actor**: represents the policy $\pi_\theta$, parameterized by the vector $\theta$. It is the component that solves the **control problem**: it interacts directly with the environment by selecting actions and tries to progressively improve its behavior to maximize the outcome.
* **Critic**: does not act on the environment (it "sits on the bench" observing). Instead, it solves the **prediction problem**: it observes what happens during the interaction, tries to understand whether the current policy is doing well or poorly, and provides feedback to the actor so that it can correct itself and improve over time.

To understand how good the current policy is, the critic must necessarily estimate a value function ($V$ or $Q$) through a **function approximator**, parameterized by a vector $w$. In other words, Actor-Critic reuses the entire *Value Function Approximation* apparatus seen previously, pairing it with policy optimization.

An intuitive metaphor is the sports analogy between **player** and **coach**: the actor is the player on the field who performs the actions, while the critic is the coach who watches the game, evaluates the plays, and suggests to the actor how to adjust their aim.

```mermaid
flowchart LR
    accTitle: Actor-Critic Architecture and Interaction Flow
    accDescr: Diagram illustrating the interaction cycle between Actor, Environment, and Critic, highlighting how both components are updated via the TD error.
    Env["Environment"]
    Actor["Actor (Policy with parameters theta)"]
    Critic["Critic (Value Function with parameters w)"]
    Delta["TD Error (delta)"]

    Actor -->|"Action"| Env
    Env -->|"New state and Reward"| Critic
    Env -->|"New state"| Actor
    Critic -->|"Computes"| Delta
    Delta -->|"Updates w (Prediction)"| Critic
    Delta -->|"Provides feedback for theta (Control)"| Actor

    style Actor fill:#dbeafe,stroke:#2563eb,stroke-width:2px
    style Critic fill:#dcfce7,stroke:#16a34a,stroke-width:2px
```

---

### The Role of Bootstrapping and Variance Reduction

#### Why REINFORCE with Baseline Is Not an Actor-Critic

Even in REINFORCE with baseline we have two components: the policy $\pi_\theta$ and an estimate of the value function $\hat{v}(S_t, w)$ used as a baseline. However, the literature **does not** classify REINFORCE with baseline as an Actor-Critic approach.

> **Key Concept — Bootstrapping as the Distinguishing Element**
> In REINFORCE with baseline, the policy update uses the actual return $G_t$ collected up to the end of the episode: the approximated value function $\hat{v}(S_t, w)$ serves only as a baseline to center the updates, but is not used to estimate future returns.
> In **Actor-Critic**, instead, we replace $G_t$ with the **TD(0) target**, namely our best estimate of the return $G_t$ available after a single step:
> $$R_{t+1} + \gamma \hat{v}(S_{t+1}, w)$$
> where $\gamma$ is the **discount factor**. The update is therefore based on the **TD error** $\delta_t$:
> $$\delta_t = R_{t+1} + \gamma \hat{v}(S_{t+1}, w) - \hat{v}(S_t, w)$$
> Since we update the current estimate $\hat{v}(S_t, w)$ using another estimate of the same quantity ($\hat{v}(S_{t+1}, w)$), we are performing **bootstrapping**. It is precisely the presence of bootstrapping that defines an Actor-Critic method.

Although in principle one could use a table for $V$, these approaches are designed for large-scale problems, which is why an approximated function $\hat{v}(s, w)$ is always used.

#### Impact on Variance and Update Frequency

Empirically comparing the updates on a simple problem such as the corridor:
* In the case of **Monte Carlo with baseline**, the signal used for the update ($G_t - \hat{v}(S_t, w)$) is shifted by the baseline around zero (for a fair comparison), but still exhibits a wide dispersion of values due to the accumulation of randomness along the entire trajectory.
* In the case of **TD(0) / Actor-Critic**, the signals collected step by step (also centered around zero after a few steps) show drastically lower variability.

It is important not to get confused about the number of updates performed: in an episode of length $T$, the total number of gradient updates on $\theta$ is still equal to $T$ in both methods. The difference is that Monte Carlo waits for the end of the episode to perform a loop of $T$ updates all at once, whereas Actor-Critic performs each of the $T$ updates **along the way**, immediately after every single step, benefiting from much lower variance.

---

### The One-Step Actor-Critic Algorithm

The basic version of this paradigm is called **One-Step Actor-Critic** (since it uses single-step updates; multi-step variants also exist).

#### Structure and Required Components
The algorithm maintains an implementation complexity similar to REINFORCE with baseline and requires:
* **Two differentiable function approximators**:
  * One for the policy $\pi(a \mid s, \theta)$ (for example, a softmax parameterization).
  * One for the value function $\hat{v}(s, w)$ (for example, a linear approximation or a neural network / deep learning).
* **Two decoupled step sizes (learning rates)**: $\alpha_\theta$ for the actor's update speed and $\alpha_w$ for the critic's.

#### Step-by-Step Update Logic
Unlike REINFORCE, the entire trajectory is not generated before learning. At each single time step $t$ in the environment (where from state $S_t$ action $A_t \sim \pi(\cdot \mid S_t, \theta)$ is chosen and reward $R_{t+1}$ and the new state $S_{t+1}$ are observed):

1. Compute the **TD error** $\delta_t$:
   $$\delta_t = R_{t+1} + \gamma \hat{v}(S_{t+1}, w) - \hat{v}(S_t, w)$$
2. **Critic Update (Prediction)**: update the parameters $w$ using $\delta_t$ via a **semi-gradient** step (so called because, as seen for TD(0) with function approximation, it does not correspond to the true gradient of the objective function).
3. **Actor Update (Control)**: update the parameters $\theta$ using the **same** $\delta_t$.

In this way, the actor does not rely solely on the immediate reward collected in that step, but leverages the full evaluation provided by the critic via $\delta_t$: it is as if the critic computed $\delta_t$ and passed it to the actor to guide its improvement.

---

### Learning Dynamics and Choice of Step Sizes ($\alpha_\theta$ and $\alpha_w$)

Since the actor depends on the critic's feedback, the quality of learning is strongly tied to how accurate the critic is. Recalling the sports analogy: if a coach does not understand the game and gives wrong suggestions, the player will not improve.

* If initially the critic has not learned anything yet (for instance, the estimates $\hat{v}(S_1), \hat{v}(S_2), \hat{v}(S_3)$ in the corridor all start from zero), the actor does not show major improvements until the critic starts forming a good estimate of state values.
* In practice, by using the same signal $\delta_t$, the critic and actor learn and improve together progressively.

> **Key Concept — Rule of thumb for tuning $\alpha_\theta$ and $\alpha_w$**
> When tuning the hyperparameters $\alpha_\theta$ and $\alpha_w$, one must prevent the actor from updating its parameters too quickly relative to the critic.
> If the actor is too fast ($\alpha_\theta$ too high relative to $\alpha_w$), the critic cannot keep up with it: the estimates of $\hat{v}$ become inadequate or outdated, the actor receives poor-quality feedback, and learning can become unstable to the point of no longer converging.
> **Guideline:** never make the critic slower than the actor (or, equivalently, ensure the actor is never faster than the critic). In practice, similar values are often chosen, while keeping the critic at least as fast as the actor.

---

### Practical Comparison and Theoretical Foundation

#### When to Use One-Step Actor-Critic Compared to REINFORCE
* **Short trajectories** (e.g., 3-state corridor): the performance of One-Step Actor-Critic and REINFORCE with baseline turns out to be quite similar.
* **Long trajectories** (e.g., 6-state corridor): One-Step Actor-Critic becomes significantly more effective, because it does not have to wait for signals far in the future to start correcting the policy.
* **Continuing tasks (episodes that do not terminate)**: the use of One-Step Actor-Critic becomes **mandatory**, since a Monte Carlo method like REINFORCE would require the end of the episode, which is never reached.

#### The Theoretical Common Thread
Everything constructed so far rests on the **Policy Gradient Theorem**, whose goal is to update $\theta$ along a direction proportional to the gradient $\nabla J(\theta)$ of the cost/objective function associated with maximizing the expected return.
While initially the ambition of pure *policy-based* methods (such as base REINFORCE) was to completely avoid estimating a value function, the evolution toward REINFORCE with baseline and then toward **Actor-Critic** progressively reintroduced and fully leveraged the approximation mechanism of $V$ (or $Q$) to achieve more stable, frequent, and reduced-variance updates.

---

### Advanced Actor-Critic Approaches

Recapping the path taken so far, we started from updating the policy parameters based on returns $G$ (Monte Carlo style or with a baseline based on $V$) up to directly estimating value functions. We then ask ourselves: what happens if we try to directly use an estimate of the action-quality function, the Q-function ($Q$), instead of the state-value function ($V$)?

#### Actor-Critic with Q-Critic (Q-Actor-Critic)

In this second approach, which we call **Actor-Critic with Q-Critic**, we modify the structure so that the critic attempts to directly estimate $Q(s, a)$ instead of $V(s)$.

*   The **Actor (blue color)** continues to handle the control problem, updating the policy parameters $\theta$.
*   The **Critic (green color)** operates in a style similar to SARSA (State-Action-Reward-State-Action) or a control TD(0) (Temporal Difference), directly estimating $Q$.

Unlike the methods seen previously, in this scheme we commit to choosing the next action $A'$ before performing parameter updates (for both the critic weights $W$ and the actor weights $\theta$), just like in SARSA. 

Empirical observation: in practice, this approach with $Q$ does not show macroscopic performance differences compared to methods based on single-step (*one-step*) $V$, but it prompts us to consider introducing a baseline to reduce variance.

---

### The Advantage Function

In attempting to introduce a baseline based on $V$ for our critic based on $Q$, we run into an increase in computational complexity: we must simultaneously manage both an estimator for $Q$ and an estimator for $V$. However, this natural combination gives rise to a fundamental concept that we could have introduced even earlier in the course: the **Advantage Function**.

The advantage function, depending on the policy $\pi$, is defined as:
$$A^{\pi}(s, a) = Q^{\pi}(s, a) - V^{\pi}(s)(s)$$

**Intuitive interpretation:** 
While following a given policy $\pi$, the advantage function allows us to evaluate what would happen if we took a different action $a$ compared to the one normally suggested by the policy ($a = \pi(s)$). It essentially tells us whether deviating from the policy gives us an "advantage" or not.

*   **If the policy $\pi$ is optimal ($\pi = \star$):** The advantage function will be equal to zero for all optimal actions, and negative for suboptimal actions. There is no action that can offer an advantage over an already optimal choice.

```mermaid
flowchart TD
    A["Current Policy pi"] --> B["State S"]
    B --> C["Q(s, a): Value of a specific action"]
    B --> D["V(s): Expected value of the state"]
    C --> E["Advantage Function A(s, a) = Q(s, a) - V(s)"]
    D --> E
    E --> F{"A(s, a) > 0?"}
    F -->|Yes| G["Action better than average"]
    F -->|No| H["Worse or equal action"]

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

### Why is a Baseline Needed? (The Optimization Perspective)

Although the use of a baseline is often motivated by variance reduction (typical of Monte Carlo methods), there is a deeper reason related to **Gradient Descent/Ascent**.

Imagine applying gradient descent in a deep learning problem: if you continuously receive positive rewards, the algorithm will keep pushing the parameters further and further in the same direction. However, accumulating updates in a single direction without corrections can lead astray. 
The baseline acts as a reference point to "turn the steering wheel": it tells us whether we are actually moving in the right direction or whether the gain obtained is simply due to randomness or a general trend, helping us correct the trajectory of our hyperparameters.

---

### Advantage Actor-Critic (A2C)

By directly using the composite advantage function ($Q$ and $V$ together), we end up having to manage three different approximators (one for the policy, one for $Q$, and one for $V$). To simplify, researchers exploited an important mathematical equivalence: the **Expected TD Error** ($\delta$) coincides precisely with the advantage function.

Recall the definition of the TD error ($\delta$):
$$\delta_t = R_{t+1} + \gamma V(S_{t+1}) - V(S_t)$$

Exploiting this equivalence, we can redefine the actor's update no longer based on $Q$, but rather directly on the TD error $\delta$:
$$\nabla_\theta J(\theta) \propto \mathbb{E} \left[ \nabla_\theta \ln \pi(A_t | S_t, \theta) \delta_t \right]$$

This leads us to the third and most efficient approach: **Advantage Actor-Critic (A2C)**. 
With this method:
1.  We use a **single approximator based on $V$** to estimate $\delta$.
2.  We no longer need to estimate $Q$, drastically reducing the computational complexity of the critic.
3.  Estimating $V$ is often much simpler and more stable than estimating $Q$.

#### Recap of the Three Actor-Critic Approaches Seen:
*   **First approach:** Based exclusively on the estimation of $V$ (One-step Actor-Critic).
*   **Second approach:** Based on the combined estimation of $Q$ and $V$ (Q-Actor-Critic with baseline).
*   **Third approach:** Based on the advantage function via the TD error and the estimation of $V$ alone (**Advantage Actor-Critic - A2C**).

---

### Speed Management and Next Steps

A crucial aspect of the dynamics between actor and critic concerns the learning speed: **the critic must be at least as fast as the actor, ideally faster**, to provide reliable evaluations.

Furthermore, just as we previously saw the use of intermediate approaches between Monte Carlo and TD(0) such as **$TD(\lambda)$** and *eligibility traces*, we can extend the Actor-Critic architecture by integrating $TD(\lambda)$ into both the actor and the critic. If this mechanism is thoroughly understood, the key concepts of the entire course have been understood.

*Note for upcoming lectures:* Up to now, we have covered the theoretical foundations and tabular algorithms or algorithms with linear approximation, which represent the foundations of state-of-the-art algorithms such as DQN (Deep Q-Network). Starting next lecture, we will officially make the leap toward **Deep Reinforcement Learning**, starting with discrete cases before moving on to continuous ones.

---

> [!NOTE]
> ### Exam Notes and Instructor Notices
> - **Second midterm exam (registration):** The Google Form to register for the second midterm exam is open; whoever intends to participate must register by the end of next week.
> - **Topics NOT required on the exam:** The instructor clarified that he will not ask on the exam about the various alternative formulations for defining a *policy function* (in the course, *softmax* will be used, unless you wish to experiment with something else in the project).
> - **Severe error in pseudocode (Monte Carlo vs TD(0)):** The instructor warned that confusing the order of operations in Monte Carlo—for instance, performing updates before the episode has been generated—represents a severe error both in the midterms and on the final exam. While not expecting 100% perfect pseudocode, he requires that the exam clearly reflect the distinction between when operations are performed in Monte Carlo and when in TD(0).
> - **Explicit question on REINFORCE with baseline:** The instructor indicated that, should he ask on the exam whether *REINFORCE with baseline* is an *actor-critic* method, one must answer **"no"**, explaining that *bootstrapping* is not present.
> - **Possible exercise on Actor-Critic:** The instructor noted that, in a highly simplified setting and with small numbers (having the correctly written pseudocode available), he might ask to write/perform one or two update steps of the *one-step actor-critic* algorithm.