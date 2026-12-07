# Deep Reinforcement Learning: Continuous Action Spaces and Actor-Critic Architectures

## Didactic Overview

In this lesson, the fundamental transition from reinforcement learning with discrete actions to control in **Continuous Action Spaces** is addressed. The structural limitations of action-value-based methods (*value-based methods*), such as **Deep Q-Networks (DQN)**, whose direct application proves inefficient in domains with infinite or high-dimensional action choices (for example, the steering angle of a vehicle or the joint control of a robotic arm with $7$ degrees of freedom), are analyzed due to the impossibility of easily computing the maximum operator $\max_a Q(s,a)$.

To overcome these critical issues, the lesson reviews and expands upon the **One-Step Actor-Critic** architecture, structured around two differentiable and complementary components:
*   The **Actor**, responsible for the control problem, which parameterizes and updates the policy $\pi_\theta(a|s)$.
*   The **Critic**, responsible for the prediction problem, which estimates the value function $V_w(s)$ to guide the Actor's learning.

Finally, the balancing of step sizes (*step-size* or *learning rate*) is discussed, formalizing the fundamental rule according to which the Critic must learn faster than the Actor to prevent control decisions from being conditioned by inaccurate value estimates.

---

### Introduction and Overview of Deep Reinforcement Learning

This lesson concludes the coverage of Deep Reinforcement Learning, completing the topics from Chapter 13 of the textbook and introducing fundamental modern techniques to tackle more complex real-world scenarios.

In the context of Deep Learning architectures applied to control, we have two main families of approaches available, which we will revisit and adapt throughout the lesson:
* **Value-Based Methods:** such as deep Q-networks, known as Deep Q-Networks (DQN), where the action-value function $Q$ is estimated to then derive the choice strategy.
* **Policy-Based Methods:** where the agent's behavior policy is directly parameterized, as in Actor-Critic algorithms.

---

### Recall of the One-Step Actor-Critic Architecture

Before introducing the new scenario, let us recall how the One-Step Actor-Critic algorithm works, which will form the basis for subsequent developments. The architecture relies on the cooperation between two distinct components:

* **Actor:** solves the **Control** problem, choosing which actions to take. It is parameterized by a vector $\theta$ that defines the policy $\pi(a \mid s, \theta)$.
* **Critic:** solves the **Prediction** problem, evaluating how good the state (or state-action pair) in which the agent finds itself is. In the version based on the state-value function $V$, it is parameterized by a vector $w$ to approximate $\hat{v}(s, w)$ (alternatively, it can estimate $Q$).

In principle, both the Actor and the Critic can be implemented as Linear Approximators or as Neural Networks. The essential requirement is that both functions be **Differentiable** with respect to their parameters ($\theta$ and $w$), so that gradients can be computed and their respective update rules applied.

In addition to the Discount Factor $\gamma \in [0, 1)$, the algorithm uses two separate hyperparameters for step sizes (Step Size): one for updating $\theta$ and one for updating $w$.

> **Key Concept — Learning Rate between Critic and Actor:**
> As a general design rule, it is fundamental that the **Critic learns faster than the Actor**. The reason is intuitive: the Actor modifies its policy by following the suggestions and evaluations provided by the Critic. If the Critic's estimate is still very inaccurate, the Actor will receive misleading guidance and drive the policy in undesirable directions.

```mermaid
flowchart LR
    accTitle: One-Step Actor-Critic Architecture
    accDescr: Flowchart illustrating the interaction between state, Critic for value estimation, and Actor for action selection
    S["State $S_t$"] --> C["Critic: estimate $\hat{v}(S_t, w)$ (fast learning)"]
    S --> A["Actor: policy $\pi(a \mid S_t, \theta)$ (slower learning)"]
    C -->|"Suggestion / Evaluation"| A
    A -->|"Action $A_t$"| E["Environment"]

    classDef actor fill:#e3f2fd,stroke:#1565c0,stroke-width:2px;
    classDef critic fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
    class A actor;
    class C critic;
```

---

### The Problem of Continuous Actions

Up to this point, when we talked about extending to the continuous case, we focused primarily on continuous **State Space**, addressing it for example through Tile Coding or neural networks:
* In the classic *CartPole* problem, position and velocity are continuous quantities, but the actions remain discrete and binary (pushing left or right).
* In *Atari* games with DQN, the input is a high-dimensional image (similar to a continuous or at least very large state space), but the output still selects a finite number of commands.

However, many real-world problems present a **Continuous Action Space**, i.e., infinite possible choices at each instant:
* **Autonomous driving:** the steering angle of the steering wheel is a continuous value (e.g., steering by exactly $19^\circ$, $12.1^\circ$, or $120^\circ$).
* **Robotics:** a robotic arm can have $7$ joints, each controllable via a continuous position or torque value.

#### Why the Approaches Seen So Far Are Not Enough

The policy techniques seen so far do not cover this scenario. One might think that a **Softmax Policy** is already "continuous", but we must pay attention to a fundamental distinction:
* The Softmax policy is indeed continuous in the **parameter space $\theta$** (we can continuously vary the weights $\theta$, for example choosing $14.19$, $17.3$, etc.).
* However, the output of Softmax is a probability distribution over a **finite and enumerable set of discrete actions** (e.g., *forward*, *backward*, *stop*). It is not structured to return a continuous numerical value such as a steering angle.

---

### Limitations of DQN and Discretization in Continuous Action Spaces

Since *value-based* methods like DQN work very well with complex states, it is natural to ask why DQN cannot be directly applied even when actions are continuous, or why we cannot bypass the problem by discretizing actions. Both paths present critical obstacles.

#### Application Limitations of Deep Q-Network (DQN)

DQN operates similarly to Q-Learning, using a neural network to estimate the value $Q(s, a)$ of actions. Directly applying this scheme to continuous actions creates two main problems:

1. **Complexity of the maximum operation:** at each step, DQN needs to calculate the maximum value over all possible actions ($\max_a Q(s, a)$). With discrete actions, the network returns a vector of values and one simply reads the largest element. With continuous actions, however, evaluating the maximum means having to solve a **continuous optimization problem** at every single time step just to identify the best action.
2. **Impossibility of $\varepsilon$-greedy exploration ($\varepsilon$-greedy Exploration):** the $\varepsilon$-greedy strategy dictates that, with probability $\varepsilon$, the agent chooses a random action uniformly distributed among all available alternatives. However, if the cardinality of the action space is infinite (continuous actions), choosing an action uniformly among infinite options becomes impractical and inefficient. *(Note: during the oral explanation, the instructor mistakenly mentions the cardinality of the "state space", clearly referring to the infinite cardinality of the action space just introduced).*

#### Why Discretization Is Not a Scalable Solution

A first attempt at simplification consists of the **Discretization** of the continuous action space: dividing the continuous interval into a finite number of choices or *clusters*. However, this approach shows two severe limitations:

* **Inevitable suboptimality:** by discretizing, the ability to choose the exact value is lost. If the optimal maneuver requires steering by $12.1^\circ$, but the available discrete values are only $10^\circ$ or $15^\circ$, the agent will be forced into sub-optimal performance.
* **Combinatorial explosion in multidimensional spaces:** if controlling a single continuous variable (such as the angle of a steering wheel) and dividing it into $10$ intervals, the problem remains tractable despite being suboptimal. However, if controlling a robotic arm with $7$ independent joints and discretizing each joint into $10$ possible choices, the total number of action combinations explodes to $10^7$ distinct discrete actions, making the approach computationally intractable.

> **Key Concept — Need for New Methods:**
> Due to the problem of continuous maximization in DQN and the combinatorial explosion of discretization in the presence of multiple degrees of freedom, effectively handling continuous actions requires adopting strategies different from those seen so far.

---

### Gaussian Policy in the Linear Case

Up to now we have considered contexts in which the *Action Space* was discrete and finite (e.g., moving right, left, up, down). However, in many real applications — such as robotics — control requires continuous actions (e.g., applying a torque to a joint, steering by a certain angle, varying a voltage).

To manage a *Continuous Action Space*, we abandon structures such as the Softmax function and introduce a parameterized **Gaussian Policy**.

---

### Mathematical Definition and Derivation

In a one-dimensional Gaussian policy, the action $a \in \mathbb{R}$ is sampled from a normal distribution characterized by a mean $\mu(s)$ and a standard deviation $\sigma(s)$:

$$a \sim \mathcal{N}\left(\mu(s, \theta_\mu), \sigma^2(s, \theta_\sigma)\right)$$

The probability density of the policy is expressed as:

$$\pi(a | s, \theta) = \frac{1}{\sigma(s, \theta_\sigma) \sqrt{2\pi}} \exp \left( -\frac{\left(a - \mu(s, \theta_\mu)\right)^2}{2\sigma(s, \theta_\sigma)^2} \right)$$

To apply policy gradient algorithms (such as *REINFORCE* or *Actor-Critic*), it is necessary to compute the **Score Function**, that is, the gradient of the logarithm of the policy with respect to the parameters $\theta$: $\nabla_\theta \ln \pi(a | s, \theta)$.

#### Derivation of the Policy Logarithm

Using the properties of logarithms, we decompose $\ln \pi(a | s, \theta)$ into three distinct terms:

$$\ln \pi(a | s, \theta) = \ln \left( \frac{1}{\sqrt{2\pi}} \right) - \ln \left( \sigma(s, \theta_\sigma) \right) - \frac{\left(a - \mu(s, \theta_\mu)\right)^2}{2\sigma(s, \theta_\sigma)^2}$$

*(Note: Step included for pedagogical clarity)*.

Now consider the linear parameterization of the state features $x(s) \in \mathbb{R}^d$:
1. **Parameterized mean:** $\mu(s) = \theta_\mu^T x(s)$
2. **Parameterized standard deviation:** $\sigma(s) = \exp(\theta_\sigma^T x(s))$ (the exponential ensures that $\sigma(s) > 0$).

#### Computation of Gradients

We differentiate the logarithm with respect to the two sets of model parameters:

1. **Gradient with respect to the mean parameters ($\theta_\mu$):**
   $$\nabla_{\theta_\mu} \ln \pi(a | s, \theta) = \frac{a - \mu(s, \theta_\mu)}{\sigma(s, \theta_\sigma)^2} x(s)$$

2. **Gradient with respect to the standard deviation parameters ($\theta_\sigma$):**
   $$\nabla_{\theta_\sigma} \ln \pi(a | s, \theta) = \left( \frac{\left(a - \mu(s, \theta_\mu)\right)^2}{\sigma(s, \theta_\sigma)^2} - 1 \right) x(s)$$

These two analytical formulations constitute the update rules for the Actor in the linear case.

---

### Update Dynamics and Intuitive Examples

To understand the practical effect of these updates, let us analyze how the policy distribution $\pi(a|s)$ varies given a single sampled action $a$ and the corresponding *Temporal Difference Error (TD Error)* $\delta_t$.

Let us assume a single state, with an initial policy centered at $\mu = 0$ and with standard deviation $\sigma = 1$.

```mermaid
flowchart TD
    A["Sampled Action $a$"] --> B{"TD Error Evaluation ($\delta$)"}
    
    B -->|"$\delta > 0$ (Unexpected reward)<br/>Far Action"| C["Shift of mean $\mu \to a$<br/>Increase in uncertainty $\sigma \uparrow$"]
    B -->|"$\delta > 0$ (Unexpected reward)<br/>Close Action"| D["Small shift of $\mu$<br/>Reduction in uncertainty $\sigma \downarrow$"]
    B -->|"$\delta < 0$ (Unexpected punishment)<br/>Far Action"| E["Shift of mean away from $a$<br/>Reduction in uncertainty $\sigma \downarrow$"]

    style A fill:#f9f9f9,stroke:#333,stroke-width:1px
    style B fill:#e1f5fe,stroke:#0288d1,stroke-width:2px
    style C fill:#e8f5e9,stroke:#388e3c,stroke-width:1px
    style D fill:#e8f5e9,stroke:#388e3c,stroke-width:1px
    style E fill:#ffebee,stroke:#d32f2f,stroke-width:1px
```

#### Analysis of Case Studies:

1. **Case 1: Unlikely and positive action ($a = 1.5$, $\delta = +1$)**
   * **Context:** The agent tries an action far from the current mean ($\mu=0$), obtaining a positive outcome ($\delta > 0$).
   * **Effect on $\mu$:** The mean shifts toward $1.5$ to make this action more likely in the future.
   * **Effect on $\sigma$:** The standard deviation **increases**. The agent has discovered that an action it considered unlikely yielded great results: its "certainty" decreases and exploration is broadened to check whether there are even better actions nearby.

2. **Case 2: Likely and positive action ($a = 0.3$, $\delta = +2$)**
   * **Context:** The agent tries an action very close to the current mean ($\mu=0$), obtaining a positive outcome.
   * **Effect on $\mu$:** The mean undergoes a slight adjustment toward $0.3$.
   * **Effect on $\sigma$:** The standard deviation **decreases**. The positive outcome confirms that the current estimate of the mean is correct; the agent consolidates its knowledge by reducing the variance to concentrate sampling around $\mu$.

3. **Case 3: Unlikely and negative action ($a = 1.5$, $\delta = -2$)**
   * **Context:** The agent tries an action far from the mean, but receives a punishment ($\delta < 0$).
   * **Effect on $\mu$:** The mean shifts in the opposite direction from $1.5$ (moving away from the penalized action).
   * **Effect on $\sigma$:** The standard deviation **decreases**. The agent confirms that moving away from the mean in that direction is a bad idea, reducing uncertainty and narrowing the distribution around the region considered safe.

---

### Actor-Critic Algorithm with Gaussian Policy (Linear Case)

Integrating the Gaussian policy within a *One-step Actor-Critic* architecture makes it possible to handle continuous problems efficiently.

#### Component Structure:
* **Critic:** Approximates the state-value function $V(s, w)$ via parameters $w$.
* **Actor:** Maintains two sets of parameters: $\theta_\mu$ (to learn the mean) and $\theta_\sigma$ (to learn the standard deviation).

#### Pseudocode of the Update Process:

1. **Sampling:** In each state $S_t$, compute $\mu(S_t)$ and $\sigma(S_t)$ and sample the continuous action $A_t \sim \mathcal{N}(\mu(S_t), \sigma^2(S_t))$.
2. **Execution and Observation:** Execute action $A_t$, observing the reward $R_{t+1}$ and the next state $S_{t+1}$.
3. **Calculation of the TD Error ($\delta_t$):**
   $$\delta_t = R_{t+1} + \gamma V(S_{t+1}, w) - V(S_t, w)$$
4. **Critic Update:**
   $$w \leftarrow w + \alpha_w \delta_t \nabla_w V(S_t, w)$$
5. **Actor Update (Mean and Standard Deviation):**
   $$\theta_\mu \leftarrow \theta_\mu + \alpha_\mu \delta_t \frac{A_t - \mu(S_t, \theta_\mu)}{\sigma(S_t, \theta_\sigma)^2} x(S_t)$$
   $$\theta_\sigma \leftarrow \theta_\sigma + \alpha_\sigma \delta_t \left( \frac{\left(A_t - \mu(S_t, \theta_\mu)\right)^2}{\sigma(S_t, \theta_\sigma)^2} - 1 \right) x(S_t)$$

---

### Key Concept: Autonomous Exploration/Exploitation Trade-off

> **KEY CONCEPT**
> 
> Unlike e-greedy strategies in discrete action spaces — where the exploration parameter $\epsilon$ must be manually decayed via a user-defined *decay schedule* — the **Gaussian Policy learns and adapts its exploration completely automatically**.
> 
> * **High Standard Deviation (high $\sigma$):** Equivalent to high **Exploration**, as actions distributed over a wide interval around the mean are sampled.
> * **Low Standard Deviation (reduced $\sigma$):** Equivalent to high **Exploitation**, since actions are strongly concentrated around the estimated mean value $\mu$.
> 
> The algorithm reduces the variance $\sigma$ in stationary contexts as certainty about action values increases, adjusting the trade-off between exploration and exploitation directly through the gradient of the objective function.

---

### Beyond the Linear Case: General Considerations on Continuity

In Reinforcement Learning, continuity can manifest in three distinct domains:

1. **Continuous State Space:** Managed via linear feature extraction $x(s)$ or non-linear function approximators such as Deep Neural Networks.
2. **Continuous Action Space:** Managed via parameterized distributions (such as the Gaussian policies described here).
3. **Continuous Time:** Although theoretically modelable via Stochastic Differential Equations, in engineering practice time is almost always discretized based on the sampling time of the computing system.

---

### Extension to Deep RL for Continuous Actions: Gaussian Policy with Neural Networks

So far, we have seen how to handle continuous action spaces via a Gaussian policy based on a linear representation of the state space. However, in modern *Deep Reinforcement Learning* practice, this approach is enhanced by replacing the linear model with a **Neural Network** to estimate the parameters of the Gaussian distribution.

This transition involves a classic engineering trade-off:
* **On one hand**, the algorithm becomes more complex from an architectural and training standpoint.
* **On the other hand**, domain design becomes much simpler, as manually building state features (*hand-crafted features*) is no longer required. Complexity does not disappear; it is simply shifted from manual modeling to the neural network.

---

#### Two-Headed Neural Network Architecture

To parameterize a Gaussian policy $\pi_\theta(a|s) = \mathcal{N}(\mu_\theta(s), \sigma_\theta(s)^2)$ using *Deep Learning*, the most common solution is to use **a single shared neural network** ending with **two distinct heads**:
1. A head estimating the **mean** $\mu_\theta(s)$.
2. A head estimating the **standard deviation** $\sigma_\theta(s)$.

Sharing the same backbone network reflects the same logic whereby, in the linear case, it was preferred to use shared parameters or learning rates rather than managing entirely separate models.

A major advantage of this approach is that **we no longer need to analytically derive update formulas by hand** for $\mu$ and $\sigma$. Instead, we rely on the general *Policy Gradient* framework based on the *Score Function*:
$$\nabla_\theta \log \pi_\theta(a|s)$$
The loss function and the automatic backpropagation of the neural network will then calculate the gradients with respect to all weights $\theta$.

```mermaid
flowchart LR
    accTitle: Gaussian Policy Architecture with Neural Network and PPO
    accDescr: Flow from state to two-headed neural network for mean and standard deviation up to action sampling and PPO ratio comparison
    S["State $s_t$"] --> NN["Shared Neural Network"]
    NN --> H1["Mean Head: $\tanh$ activation"]
    NN --> H2["Std Dev Head: $\exp$ activation"]
    H1 --> MU["$\mu_\theta(s_t)$"]
    H2 --> SIG["$\sigma_\theta(s_t) > 0$"]
    MU --> G["Gaussian Policy $\pi_\theta(a|s_t) = \mathcal{N}(\mu_\theta, \sigma_\theta^2)$"]
    SIG --> G
    G --> A["Action sampling $a_t$"]
    G --> PPO["PPO Ratio: $\frac{\pi_\theta(a_t|s_t)}{\pi_{\theta_{\text{old}}}(a_t|s_t)}$"]
    classDef net fill:#e3f2fd,stroke:#1565c0,stroke-width:2px;
    classDef out fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
    class S,NN,H1,H2 net;
    class MU,SIG,G,A,PPO out;
```

---

#### Design Choices: Activation Functions and Constraints

When using neural networks to parameterize a probability distribution, it is necessary to adopt some fundamental practical *tricks* regarding the **activation functions** of the two output heads.

* **Choice of activation for the mean $\mu_\theta(s)$:**
  * **Why avoid ReLU:** A function like ReLU would zero out all negative values and leave positive ones unchanged, making it unsuitable for representing a mean free to move symmetrically in both positive and negative directions.
  * **Why prefer $\tanh$ over Sigmoid:** Continuous and bounded functions such as the sigmoid or hyperbolic tangent ($\tanh$) are typically used. The standard choice is the **hyperbolic tangent ($\tanh$)** because its codomain is $[-1, 1]$ and it is **centered at $0$** (as is its derivative), whereas the sigmoid lives in $[0, 1]$ and is centered at $0.5$. When estimating a mean, starting from a zero-centered value avoids initial *bias* and allows the agent to shift its estimate **symmetrically** in both directions from the very first learning steps.
  * **Handling physical limits (Clipping):** Even in a continuous space (which theoretically admits infinite actions, such as turning a steering wheel between $-180^\circ$ and $+180^\circ$), in reality there are almost always a minimum and a maximum admissible value. If the learned mean or the sampled action falls outside the allowed physical limits, **clipping** is applied, bringing the action back within the valid interval $[\text{min}, \text{max}]$.

> **Key Concept — Positivity constraint for the standard deviation ($\sigma > 0$):**
> While the mean $\mu$ can freely take on both positive and negative values, the standard deviation $\sigma$ **must be strictly positive** ($\sigma > 0$): a negative standard deviation makes no mathematical or physical sense.
> To guarantee this constraint regardless of the real number $z_\sigma \in \mathbb{R}$ produced by the last layer of the neural network, the **exponential function** is applied to the head dedicated to variance:
> $$\sigma_\theta(s) = \exp(z_\sigma) > 0$$
> In this way, any output from the network (positive or negative) is transformed into a strictly positive value.

* **Simplified alternative for $\sigma$:**
  In some cases, to further reduce complexity, one chooses to have the network estimate **only the mean**, fixing the standard deviation to a constant (for example $\sigma = 0.2$) or decaying it manually over time. However, in general it is preferable to let the neural network learn $\sigma$ as well, so as to allow the agent to autonomously adapt the level of exploration as learning progresses.

---

#### Extension to Multidimensional Action Spaces

The example of turning a steering wheel concerns a single scalar continuous action (1 mean and 1 standard deviation). What happens, however, in more complex problems, such as controlling a **7-joint robotic arm**?

* A single pair $(\mu, \sigma)$ is no longer enough, because the action $\mathbf{a}_t$ is a vector in a $7$-dimensional space.
* The policy becomes a **joint Gaussian distribution (Multivariate Gaussian)** over $\mathbb{R}^7$.
* Assuming we model the distribution via a vector of means and standard deviations for each component (diagonal covariance), the neural network will need to output **7 means and 7 standard deviations**, one pair for each joint of the robot.

---

### Combining the Gaussian Policy with PPO (Proximal Policy Optimization)

Once the Gaussian policy has been defined via a neural network, the next step toward the *state-of-the-art* algorithms used in practice consists of combining it with **PPO (Proximal Policy Optimization)**.

#### Recap on the Advantages of PPO and Data Reuse

In *policy-based* approaches, one of the main problems is handling highly correlated data, *on-policy* sampling, and high variance. PPO solves these limitations by enabling **data reuse**: after collecting a *batch* of experiences with the current policy, it is possible to perform multiple **epochs** of updates on the same data, even while the policy itself is changing.

This mechanism is made possible by a concept inspired by *Importance Sampling*, based on the **probability ratio** between the new policy we are optimizing and the old policy with which the data were collected:
$$r_t(\theta) = \frac{\pi_\theta(a_t | s_t)}{\pi_{\theta_{\text{old}}}(a_t | s_t)}$$

* As long as the two policies remain close to each other (i.e., $r_t(\theta) \approx 1$), the approximation remains valid and we can safely continue learning from recent data.
* Thanks to PPO's typical **clipping**, if the new policy moves too far away from the old one, the update is limited or blocked to prevent destructive steps.

---

#### PPO in Continuous Action Spaces

> **Key Concept — Continuity of the PPO Framework:**
> The transition from discrete actions to continuous actions **does not change the fundamental structure of PPO**. The only difference lies in the fact that the two versions of the policy compared in the ratio ($\pi_\theta$ and $\pi_{\theta_{\text{old}}}$) are no longer discrete distributions over action preferences, but **two versions of the Gaussian policy**.

Specifically:
1. The agent samples actions from a version of the parametric Gaussian policy $\pi_{\theta_{\text{old}}}(a|s) = \mathcal{N}(\mu_{\theta_{\text{old}}}(s), \sigma_{\theta_{\text{old}}}(s)^2)$ and collects data.
2. During the update epochs, the new parameters $\theta$ generate a second version of the Gaussian distribution $\pi_\theta(a|s)$.
3. The ratio $r_t(\theta) = \frac{\pi_\theta(a_t | s_t)}{\pi_{\theta_{\text{old}}}(a_t | s_t)}$ is simply evaluated using the **Gaussian probability densities** of the two versions for the sampled continuous action $a_t$.
4. Everything else in the algorithm (*clipped* objective function, reuse of recent data as long as the two distributions remain similar, variance management) remains unchanged.

*(Teaching note: the instructor points out that the full pseudocode of the resulting algorithm is rather elaborate yet conceptually identical to the PPO pseudocode seen previously, and leaves it as an optional reference for further study.)*

---

### From PPO's Limitation to Data Reuse: Towards Deep Deterministic Policy Gradient (DDPG)

#### The Limitation of Data Reuse in PPO Compared to DQN
With **Proximal Policy Optimization (PPO)**, we can reuse historical data as long as the new policy remains "close" to the one that generated the samples in policy space. However, if during training the policy moves significantly—for example because the best action lies in an entirely different region—the probability ratio moves away from $1$ and the **clipping** mechanism prevents us from exploiting that old data. In effect, it is as if we were throwing away past experience.

This represents an important limitation compared to what we saw in **Deep Q-Network (DQN)**, which instead benefits from a very advantageous property: thanks to experience memory (**Experience Replay**), collected data are stored in a buffer (**Replay Buffer**) and sampled in blocks (**mini-batches**) at later times to continue learning. When collecting new data from the real world is very expensive, being able to "squeeze" the maximum amount of information from already collected data becomes essential.

#### The Maximization Problem in Continuous Action Spaces
If we wanted to preserve the structure of DQN to exploit the Replay Buffer with **continuous actions** as well, we would immediately encounter two obstacles already anticipated:
1. **Exploration**: with infinite possible choices, we cannot simply apply an $\epsilon$-greedy strategy by choosing a random action uniformly over a finite discrete set.
2. **Maximization at every step**: in DQN, to choose the best action, we must evaluate $\max_a Q(s, a)$. If the actions are discrete and stored in an array, we just scan through all of them and take the maximum. However, if the action space is continuous (infinite possible actions), finding the maximum would require solving a full-fledged optimization problem every single time the agent has to act.

---

### The Deterministic Actor Idea and the Role of the Gradient

#### Following the Slope in Action Space
To solve the $\max_a Q(s,a)$ problem without having to manually explore all infinite actions, the idea is to introduce a **Deterministic Actor**: a function, denoted by $\mu_\theta(s)$, which given a state $s$ directly and deterministically returns the estimated best action.

But how does the actor figure out in which direction to modify the action to improve it?
Imagine having to steer a steering wheel: perhaps the optimal action is $20^\circ$, and by continuity nearby values such as $19^\circ$ or $21^\circ$ yield similar results. If we plot the action-value function $Q(s, a)$ as a function of the continuous action $a$ (for a fixed state $s$), we can look at the **slope** of the curve.

Instead of searching for the maximum by trial and error over all actions, we compute the **derivative of $Q$ with respect to the action $a$**:
$$\nabla_a Q(s, a)$$
If this derivative tells us that by increasing $a$ the value of $Q$ grows (we obtain a higher expected return), we will shift our choice in that direction; if instead it indicates that decreasing $a$ goes up, we will move in the opposite direction.

> **Key Concept — Difference Compared to Previously Seen Derivatives:**
> In the past, we have already used derivatives to train function approximators, but we computed the gradient **with respect to the network weights $w$** (to make the estimate of $Q$ closer to the real data). Here, instead, we are computing a derivative **with respect to the action space $a$** to understand which action maximizes the value estimated by the critic.

Of course, in a complex continuous space the function $Q(s, a)$ can have several peaks and valleys, so by following the slope we risk getting stuck in a local optimum (much like what normally happens with local minima in Deep Learning). Despite this, in practice this approach works very well.

#### Coupling Between Actor and Critic in Backpropagation
In this architecture, we still have an **Actor-Critic** structure:
* The **Critic** estimates the function $Q(s, a)$ and tells us how good an action is in a given state.
* The **Actor** is a function $\mu_\theta(s)$ (parameterized by $\theta$) that, starting initially from random or poor estimates, updates over time by following the critic's guidance.

Just as already seen for **Soft Actor-Critic (SAC)**, the role of the critic is crucial: if the critic makes mistakes in its estimates (and ideally it should learn faster than the actor to provide reliable estimates), the actor will be pushed in the wrong direction and will make poor control decisions.

> **Key Concept — Gradient Interdependence (Chain Rule):**
> In the Actor-Critic approaches seen so far, the updates of the actor and the critic were essentially separate. Here, instead, the two gradients are **coupled**: to update the actor's parameters $\theta$ using real data, the information must pass through the critic via **backpropagation**. 
> 
> In terms of derivatives (applying the chain rule), the gradient driving the update of $\theta$ depends both on how the critic's value changes with respect to the action ($\nabla_a Q$) and on how the action produced by the actor changes with respect to its parameters ($\nabla_\theta \mu_\theta(s)$):
> $$\nabla_\theta J \propto \nabla_\theta \mu_\theta(s) \, \nabla_a Q(s, a)\big|_{a = \mu_\theta(s)}$$

The information and gradient update flow can be diagrammed as follows:

```mermaid
flowchart LR
    S["State $s$"] --> A["Actor $\\mu_\\theta(s)$"]
    A -->|"Action $a = \\mu_\\theta(s)$"| C["Critic $Q(s, a)$"]
    S --> C
    C -->|"Gradient with respect to action: $\\nabla_a Q(s, a)$"| A
    A -->|"Update parameters $\\theta$ via $\\nabla_\\theta \\mu_\\theta(s) \\nabla_a Q$"| A

    style S fill:#f4f4f9,stroke:#555555,stroke-width:2px
    style A fill:#d9eaf7,stroke:#2b6cb0,stroke-width:2px
    style C fill:#d9f7e8,stroke:#2f855a,stroke-width:2px
```

---

### Replay Buffer Management and Differences with Stochastic Policy Gradient

#### Off-Policy Reuse Without Importance Sampling
There is one aspect in which this approach is even simpler than the **Stochastic Policy Gradient** with an experience buffer seen in previous lectures.
* In Stochastic Policy Gradient, when we drew old transitions from the buffer, we had to correct the distribution using **Importance Sampling**, because those actions had been sampled from an old probabilistic policy different from the current one.
* Here, instead, when we sample historical data from the buffer, we only use the state and the transition, ignoring which old policy had chosen the action at that time. The actor directly recomputes its own action on the sampled historical state, and the gradient acts directly in the action space (moving the action choice in the direction indicated by the critic). We therefore do not need corrections tied to the old policy.

#### Notes on DDPG and Implementation Details
The algorithm that implements this idea is very famous and widely used in practice, and is called **Deep Deterministic Policy Gradient (DDPG)**.

In summary, its structure includes:
* Collecting transitions in a memory (**Replay Buffer**) and sampling **mini-batches**, in a manner analogous to off-policy schemes.
* A **Critic** that is trained by solving an error minimization problem on the function $Q$ (which also depends on the action space).
* A deterministic **Actor** that updates by following the critic's gradient.

*Didactic note:* While reading the DDPG pseudocode, there are a few optional technical details — such as using **clipping** in this context as well — that are useful if you want to implement the algorithm in a real project, though not essential for basic conceptual understanding. Furthermore, regarding the first line relating to action sampling shown in the slides, it remains to be verified whether that formulation requires using the **Reparameterization Trick** (the same one used in *Variational Autoencoders*) or already refers to an extension of DDPG: this detail will be clarified in the next review lecture.

---

### Summary: Orienting Yourself in Algorithm Selection

In practice, choosing among the algorithms covered in the course can be summarized by following a few key guidelines related to the nature of the problem:

* **Discrete actions, high-dimensional space, and deterministic policy**: you can safely use **DQN**.
* **Need for a probabilistic (stochastic) policy**: this is the main reason to resort to **Policy-Based** approaches.
* **Continuous actions and data collection cost**:
  * If we have a cheap simulator (**cheap simulator**) where generating new data costs little, algorithms like **PPO** work very well (even though they only reuse data to a limited extent around the current policy).
  * If, on the other hand, data is very expensive or precious to collect, it is better to lean toward **batch / off-policy** approaches with a Replay Buffer such as **DDPG**, which can exploit historical data for a long time without discarding it as the policy evolves.

---

> [!NOTE]
> ### Exam Notes and Instructor Announcements
> - **Exam Topics and Syllabus:** Today's lecture concludes the material that will be subject to examination for the second midterm and future exam sessions. Advanced topics presented in subsequent lectures (e.g., Meta RL, Inverse Constraint, Multi-agent) will not be part of the exam, but will serve as ideas for potential thesis projects.
> - **Review Lecture:** A review lecture will be held on Monday of next week. The instructor requests that students email their questions or topics needing clarification by Friday evening.
> - **Dates and Rules for the Second Midterm:**
>   - The second midterm will take place on Friday of next week. Students intending to take it must register officially.
>   - Only students with justified reasons or non-modifiable academic/personal overlaps (and not merely for convenience) will be allowed to take the exam for the second part of the course concurrently with the first official exam session date (with a different test).
> - **Topics / Details EXCLUDED from the exam:**
>   - The pseudocode and implementation details regarding PPO for continuous action spaces and DDPG (Deep Deterministic Policy Gradient) are optional, and the instructor specifically indicated that pseudocode for these will not be asked on the exam.