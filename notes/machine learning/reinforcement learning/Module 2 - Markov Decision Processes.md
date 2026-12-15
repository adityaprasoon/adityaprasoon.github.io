---
status: completed
ai_involvement: ai-summarized
---

A Markov decision process (MDP) is the formal description of the full reinforcement learning problem, in which an agent's actions change the situation it faces next and, through it, the rewards available later. The module starts from the agent–environment interface and the model dynamics, the single probability function that completely specifies how an environment responds to the agent's actions, and then shows how real problems such as video games, traffic signals, and a recycling robot are expressed as states, actions, rewards, and transitions. The agent's goal is then made precise: rewards express what is wanted, and the agent maximizes the expected return, a discounted sum of future rewards. Policies describe how the agent behaves, and value functions measure the expected return that a policy earns from each state or state–action pair. The Bellman equation ties each state's value to the values of its successors, which is what makes values computable. Optimal value functions satisfy a similar equation in which the policy's average over actions is replaced by a choice of the best action, and an optimal policy can be read directly from them. Value iteration computes these optimal values by applying the optimality equation repeatedly from an initial guess, after which the optimal policy is extracted by a one-step lookahead.

## The Agent–Environment Interface and Model Dynamics

A bandit presents the same situation again and again, and a contextual bandit adds a context that the agent's action does not influence. In the full reinforcement learning problem, an action changes the environment, and that change constrains or opens up what the agent can do later. A chess move is a typical case: one bad move can be impossible to recover from ten moves later, and one good move can set up a benefit many moves ahead.

An MDP is the formalism for this full problem. It is the idealized way of specifying a reinforcement learning problem: if every element of the MDP can be specified, the problem can, in principle, be solved optimally.

### The Agent–Environment Interface

Every reinforcement learning problem has two parties:

- **Agent:** the learner and decision maker.
- **Environment:** everything outside the agent.

```mermaid
flowchart LR
    A[Agent] -- "action A_t" --> E[Environment]
    E -- "next state S_t+1" --> A
    E -- "reward R_t+1" --> A
```

The agent performs an action; the environment responds by presenting a new situation (a change in state) and a numerical reward. Interaction happens in discrete time steps and produces a trajectory:

$$
S_0, A_0, R_1, S_1, A_1, R_2, S_2, A_2, R_3, \dots
$$

The reward that follows action $A_t$ is written $R_{t+1}$, because the next reward and the next state are produced together as the environment's response to that action. The objective of the interaction is to maximize the **return**, the cumulative reward over time, rather than the next reward alone.

### Grid World Example

A robot lives in a 4×3 maze-like grid. Cell $(2,2)$ is a wall that blocks movement, cell $(4,3)$ gives $+1$, and cell $(4,2)$ gives $-1$.

![Grid world with noisy robot movement](./attachments/drl-grid-world-noisy-movement.png)

*Grid world: the robot at $(3,1)$ intends to move North (large arrow) but may slip West or East (small arrows).*

- **Noisy movement:** the action North takes the robot North 80% of the time, West 10% of the time, and East 10% of the time. The robot's actuators are imperfect, so actions do not always go as planned.
- **Walls:** if a wall lies in the direction the robot would be taken, it stays put.
- **Rewards:** $-0.1$ per step for battery drain, $+1$ for arriving at $(4,3)$, and $-1$ for arriving at $(4,2)$.
- **Goal:** maximize accumulated reward.

:::tip[Think It Through]

**Prompt:** Assume each action slips to the two perpendicular directions with probability 0.1 each, and a blocked move leaves the robot where it is. The robot at $(3,1)$ chooses North. What are the possible next cells and their probabilities?

**Answer:** $(3,2)$ with probability 0.8, $(2,1)$ with probability 0.1 (slip West), and $(4,1)$ with probability 0.1 (slip East).

:::

:::tip[Think It Through]

**Prompt:** With the same assumptions, the robot at START $(1,1)$ chooses West. What are the possible next cells and their probabilities?

**Answer:** The intended West move hits the boundary (0.8) and the South slip also hits the boundary (0.1), so the robot stays at $(1,1)$ with probability $0.8 + 0.1 = 0.9$. The North slip takes it to $(1,2)$ with probability 0.1. Different physical outcomes that lead to the same next state add their probabilities, and the probabilities of all outcomes of one state–action pair sum to 1.

:::

### Defining an MDP

An MDP is defined by:

1. **A set of states:** in the grid world, the cell the robot occupies.
2. **A set of actions:** North, South, East, and West.
3. **State-transition probabilities:** the probability of arriving at $s'$ after performing $a$ in $s$. These are also called the **model dynamics**.
4. **A reward function:** the utility gained from arriving at $s'$ after performing $a$ in $s$. Sometimes the reward depends on fewer of these elements.
5. **A start state**, and possibly **a terminal state**.

Once all of these are pinned down, the states, what can be done in them, how the world behaves, and what is rewarded are all known.

### Model Dynamics

The model dynamics specify completely how the world responds to the agent's actions:

$$
p(s', r \mid s, a) = \Pr\{S_t = s',\, R_t = r \mid S_{t-1} = s,\, A_{t-1} = a\}
$$

For a state $s$ and an action $a$ taken in it, this gives the probability of landing in next state $s'$ **and** receiving reward $r$. For each fixed $(s, a)$, these probabilities over all $(s', r)$ pairs sum to 1, because one of the outcomes must occur.

⚠️ **Emphasized by instructor:** the model-dynamics expression appears repeatedly throughout the course and should be understood and internalized; understanding it also makes later expressions easier to read correctly.

**Markov property:** the probability of each next state and reward depends only on the immediately preceding state and action, not on the earlier history. This is a requirement on the state: the state must include every aspect of the past interaction that makes a difference for the future.

Every other description of the environment can be computed from $p(s', r \mid s, a)$:

- **State-transition probability:** sum out the reward to get only where the agent lands.

$$
p(s' \mid s, a) = \sum_{r} p(s', r \mid s, a)
$$

- **Expected reward for a state–action–next-state triple:** the average reward, given that the agent actually landed in $s'$.

$$
r(s, a, s') = \sum_{r} r\,\frac{p(s', r \mid s, a)}{p(s' \mid s, a)}
$$

- **Expected reward for a state–action pair:** the average immediate reward over all outcomes, before knowing where the agent lands.

$$
r(s, a) = \sum_{r} r \sum_{s'} p(s', r \mid s, a)
$$

#### How Do the Three Derived Quantities Differ?

The grid world makes the difference concrete. Assume entering $(4,3)$ gives $+1$, entering $(4,2)$ gives $-1$, and every other move gives $-0.1$.

**Robot at $(3,3)$ choosing East:**

| Physical outcome | $s'$ | $r$ | $p(s', r \mid s, a)$ |
| --- | --- | --- | --- |
| Moves East as intended | $(4,3)$ | $+1$ | 0.8 |
| Slips North into the boundary and stays | $(3,3)$ | $-0.1$ | 0.1 |
| Slips South | $(3,2)$ | $-0.1$ | 0.1 |

Each next cell has only one possible reward, so summing out $r$ changes nothing: $p((4,3) \mid s, E) = 0.8$ and the other two cells have 0.1 each. Likewise $r(s, E, (4,3)) = +1$ and $r(s, E, (3,2)) = -0.1$. The expected immediate reward of choosing East is

$$
r(s, E) = 0.8(1) + 0.1(-0.1) + 0.1(-0.1) = 0.78
$$

**Robot at START $(1,1)$ choosing West, with an illustrative extra rule:** bumping directly into a wall costs $-0.5$, while a blocked slip costs the normal $-0.1$.

| Physical outcome | $s'$ | $r$ | $p(s', r \mid s, a)$ |
| --- | --- | --- | --- |
| West blocked by the wall; stays | $(1,1)$ | $-0.5$ | 0.8 |
| Slips South, blocked; stays | $(1,1)$ | $-0.1$ | 0.1 |
| Slips North | $(1,2)$ | $-0.1$ | 0.1 |

Now the same next state, $(1,1)$, can come with two different rewards, and the three quantities separate:

- **Where will the robot end up?** Sum out the reward: $p((1,1) \mid s, W) = 0.8 + 0.1 = 0.9$ and $p((1,2) \mid s, W) = 0.1$.
- **Given that it ended up in $(1,1)$, what reward did it get on average?** Average only over the outcomes that land there:

$$
r(s, W, (1,1)) = \frac{0.8(-0.5) + 0.1(-0.1)}{0.9} = \frac{-0.41}{0.9} \approx -0.456
$$

- **Before acting, what immediate reward should it expect from West?** Average over all outcomes:

$$
r(s, W) = 0.8(-0.5) + 0.1(-0.1) + 0.1(-0.1) = -0.42
$$

The pair reward is also the triple reward averaged over where the robot lands:

$$
r(s, a) = \sum_{s'} p(s' \mid s, a)\, r(s, a, s') = 0.9(-0.456) + 0.1(-0.1) \approx -0.42
$$

| Quantity | Question it answers | Typical use |
| --- | --- | --- |
| $p(s' \mid s, a)$ | Where will the agent end up? | When only the next state matters, such as whether a car stops |
| $r(s, a, s')$ | Given that the agent landed in $s'$, what reward did it get on average? | When the next state is already known |
| $r(s, a)$ | What immediate reward should the agent expect from this action? | Comparing actions before acting |

##### Is r(s, a) Just the Probability-Weighted Sum of Every Outcome's Reward?

Yes. Multiplying each outcome's reward by its probability $p(s', r \mid s, a)$ and adding them, $0.8(-0.5) + 0.1(-0.1) + 0.1(-0.1) = -0.42$, is the direct application of the definition of $r(s, a)$. Computing through $r(s, a, s')$ gives the same result; it only groups the outcomes by next state first.

### Braking Example

A driver in state $s$ (driving, with a need to stop) has two actions: the service brake (SB) and the parking brake (PB). The driver's behaviour picks the parking brake with probability 0.9 and the service brake with probability 0.1. Each brake has uncertain outcomes:

- **Parking brake:** the car halts with probability 0.95 (reward $+5$) or skids with probability 0.05 (reward $-10$).
- **Service brake:** the car halts quickly with probability 0.4 (reward $+5$), halts after a delay with probability 0.1 (reward $+1$), or skids with probability 0.5 (reward $-10$). The skid probability is the remainder, since the outcomes must sum to 1.

```mermaid
flowchart TD
    S((s: driving, must stop)) -- "π = 0.9" --> PB[Parking brake]
    S -- "π = 0.1" --> SB[Service brake]
    PB -- "0.95, r = +5" --> H1[Halt]
    PB -- "0.05, r = -10" --> K1[Skid]
    SB -- "0.4, r = +5, quick stop" --> H2[Halt]
    SB -- "0.1, r = +1, slow stop" --> H3[Halt]
    SB -- "0.5, r = -10" --> K2[Skid]
```

The tree has two layers with different owners:

- **Top layer, 0.9 and 0.1:** the agent's choice, which is the **policy** $\pi(a \mid s)$. It is not part of the model dynamics.
- **Bottom layer:** the environment's response, which is the model dynamics $p(s', r \mid s, a)$.

When only whether the car stops matters, not how quickly, the reward is summed out: $p(\text{halt} \mid s, SB) = 0.4 + 0.1 = 0.5$. The expected reward given that the car halted is

$$
r(s, SB, \text{halt}) = \frac{0.4(5) + 0.1(1)}{0.5} = 4.2, \qquad r(s, PB, \text{halt}) = \frac{0.95(5)}{0.95} = 5
$$

The model can be made as granular as needed, for example by modelling braking intensity or the driver's alertness. The right level of detail is the one that helps solve the problem at hand. An action, however, is always taken in a state: there is no standalone probability of choosing the parking brake, only $\pi(PB \mid s)$.

:::tip[Think It Through]

**Prompt:** In the braking tree, using $-10$ for a skid, compute the expected immediate rewards $r(s, SB)$ and $r(s, PB)$.

**Answer:** Every branch contributes probability × reward, including the positive halting branches: $r(s, SB) = 0.4(5) + 0.1(1) + 0.5(-10) = -2.9$ and $r(s, PB) = 0.95(5) + 0.05(-10) = 4.25$.

:::

:::tip[Think It Through]

**Prompt:** Using only $r(s, SB)$ and $r(s, PB)$, which brake looks better from $s$? Does that make the policy's 0.9/0.1 split correct?

**Answer:** The parking brake looks better ($4.25 > -2.9$), because it halts 95% of the time while the service brake skids half the time. The 0.9/0.1 split is the agent's policy, not part of the environment, and comparing expected rewards is how that choice can be judged; here, favouring the parking brake is the sensible behaviour. Immediate expected reward looks only one step ahead, however. Judging a policy fully requires the return that follows, which is what value functions capture.

:::

<details className="alert alert--success">
<summary>From Previous Question Papers</summary>

**Questions**

1. Given a table of the model dynamics $p(s', r \mid s, a)$ for a state and its actions, compute the state-transition probabilities $p(s' \mid s, a)$ and the expected rewards $r(s, a)$. *(Jun-2026 Mid-sem Makeup Set 1 Q5(a); Jun-2026 Mid-sem Makeup Set 2 Q5(a)–(b))*
2. A wristband chooses one of several power/accuracy modes each hour. In Case 1, the user's activity is independent of the modes chosen, so choosing a mode does not affect future rewards. In Case 2, sampling in a power-hungry mode for too long raises the battery temperature and reduces future rewards for power-hungry modes. Classify each case as a multi-armed bandit or a finite MDP, and justify. *(Dec-2025 Mid-sem Q1(b); 2025-26 Mid-sem Makeup Q1(b))*

**Answers**

1. For each next state, add the probabilities of all its reward outcomes: $p(s' \mid s, a) = \sum_r p(s', r \mid s, a)$. For each action, multiply every outcome's reward by its probability and add: $r(s, a) = \sum_r r \sum_{s'} p(s', r \mid s, a)$. As a check, the state-transition probabilities for each $(s, a)$ sum to 1.
2. Case 1 is a multi-armed bandit: an action affects only the current reward, and nothing carries over between steps. Case 2 is a finite MDP: an action changes a future state and future rewards. That dependency is what changes the problem class.

</details>

<details className="alert alert--info">
<summary>Test Your Understanding</summary>

**Questions**

1. For state $s$ and action $a$, the dynamics give $(s_1, r{=}0)$ with probability 0.3, $(s_1, r{=}2)$ with 0.2, $(s_2, r{=}1)$ with 0.1, and $(s_2, r{=}4)$ with 0.4. Compute $p(s_1 \mid s, a)$, $p(s_2 \mid s, a)$, $r(s, a)$, and $r(s, a, s_2)$.
2. In the grid world, suppose the state is only the robot's cell, but the battery level also changes how reliably the robot moves. Does the cell-only state have the Markov property? What should change?

**Answers**

1. $p(s_1 \mid s, a) = 0.3 + 0.2 = 0.5$; $p(s_2 \mid s, a) = 0.1 + 0.4 = 0.5$; $r(s, a) = 0(0.3) + 2(0.2) + 1(0.1) + 4(0.4) = 2.1$; $r(s, a, s_2) = \dfrac{0.1(1) + 0.4(4)}{0.5} = 3.4$. Both branches into $s_2$ count, each weighted by its share of the 0.5.
2. No. How the robot reached a cell, and therefore how much battery remains, changes the future transition probabilities, so the cell alone does not contain all the relevant past information. Including the battery level in the state, so that the state is (cell, battery level), restores the Markov property.

</details>

## Modelling Problems as MDPs

The MDP template of states, actions, rewards, and transitions is deliberately general. Modelling a problem means choosing what counts as the agent, what it observes, what it may decide, and what it is rewarded for, at a level of detail that helps solve the problem. Video games, traffic signals, and a recycling robot show the same template applied in very different settings.

### Flexibility of the MDP Framework

The framework is abstract and flexible, so it applies at many levels of granularity:

- **Time steps:** they need not be fixed intervals of real time. A traffic controller could treat each second as a step, or treat each signal change as a step.
- **Actions:** they can be low-level controls, such as the voltages applied to a robot arm's motors or pressing the accelerator and steering, or high-level decisions, such as whether to go to graduate school or which city to drive to next on a Bangalore-to-Trivandrum trip. Actions can even be purely mental or computational, such as what to focus attention on.
- **States:** they can be low-level sensations, such as direct sensor readings, or high-level and abstract, such as a symbolic description of objects in a room or of a project's situation ("the client's expectations are unreasonable and the team is under pressure").

The same organization can be modelled at a high level, with hiring and strategy decisions, or at a low level, with the day-to-day staffing of one project; both are valid MDPs.

### The Agent–Environment Boundary

A warehouse robot that picks boxes from a counter and places them on racks shows where the agent ends. The agent is the part that decides, for example "pick the box gently". The arms, actuators, gripper, and sensors carry out that decision, and things can go wrong along the way; the agent cannot control them absolutely, so they are part of the environment.

> **The boundary represents the limit of the agent's absolute control, not of its knowledge.**

- **Reward is always external to the agent.** The agent may know exactly how rewards are computed, but it cannot set them. Knowing how an examination is marked is legitimate; awarding your own marks would make learning and evaluation meaningless.
- **Knowing everything does not make a problem easy.** An agent can know exactly how its environment works and still face a hard task, just as knowing how a Rubik's cube works does not mean being able to solve it.
- **Boundaries can be placed differently for different purposes.** In a complicated robot, a high-level agent's decisions can form part of the state faced by a lower-level agent that implements them.

:::tip[Think It Through]

**Prompt:** In the warehouse robot, the decision module sends "lift gently", but the gripper sometimes slips. Is the gripper part of the agent? The robot also knows exactly how its reward is computed. Does that put the reward inside the agent?

**Answer:** No to both. The agent consists only of what it controls absolutely; the gripper and actuators are not under its complete control, so they belong to the environment. The reward also stays outside the agent: knowing how it is computed is different from being able to change it.

:::

### Three Signals

The MDP framework is a considerable abstraction of goal-directed learning from interaction. Whatever the sensory, memory, and control apparatus, and whatever the objective, any problem of learning goal-directed behaviour reduces to three signals passing between the agent and its environment:

- **Actions:** represent the choices made by the agent.
- **States:** represent the basis on which the choices are made.
- **Rewards:** define the agent's goal.

### Video Games as an MDP

In an Atari-style game such as a paddle-and-ball game, the agent sees the screen and moves a controller to raise the score.

| MDP element | Video game |
| --- | --- |
| State | Raw pixels of the screen |
| Actions | Game controls, such as moving left or right |
| Reward | Change in score |
| Transitions | Determined by the stochastic evolution of the game, for example where the ball goes after it is hit |

The transition probabilities are not written down as an expression covering every possibility; they must be learned from the way the game evolves. The game is a finite MDP in principle, because screen configurations and controls are finite, but the state space is extremely large. This is what motivates function approximation and deep reinforcement learning.

### Traffic Signal Control as an MDP

A traffic signal controller at an intersection decides which movements to allow at each moment, with the aim of reducing delay.

![Traffic signal phases at an intersection](./attachments/drl-traffic-signal-phases.png)

*Traffic-signal control: the eight phases $\phi_1$ to $\phi_8$ each allow a particular set of turning or through movements, and the agent chooses among signal assignments.*

| MDP element | Traffic signal control |
| --- | --- |
| State | The current signal assignment (green, yellow, or red for each phase) and, for each lane, the number of approaching vehicles, accumulated waiting time, number of stopped vehicles, and average speed of approaching vehicles |
| Actions | The signal assignment, i.e. which phases to open |
| Reward | Reduction in traffic delay |
| Transitions | Determined by the stochasticity of approaching traffic demand |

The per-lane measurements could come from a vision system observing each lane: how quickly a lane is building up and how long its vehicles have waited. Writing the full transition probabilities on paper would be very difficult for such a problem, so some of the dynamics must be learned; in other problems, the transition probabilities can be specified in advance. Continuous measurements may also be discretized to keep the MDP finite.

:::tip[Think It Through]

**Prompt:** In the traffic MDP, suppose the state held only the current signal assignment and dropped all the per-lane measurements. What would go wrong, in terms of the Markov property?

**Answer:** The agent could not choose the best action for the actual traffic condition, so its actions would not serve the goal of reducing delay. In Markov terms, the next state, such as which queues build up, depends on information the signal assignment alone does not capture, such as how many vehicles are already waiting in each lane. Two situations with the same signal assignment can have very different futures, so $p(s', r \mid s, a)$ cannot be predicted from that state, and the state is not Markov. Including the per-lane measurements restores the relevant history.

:::

### Recycling Robot

A mobile robot collects empty cans. It has sensors for detecting cans, an arm and gripper that pick up a can and place it in an onboard bin, and a rechargeable battery. Its control system already has components for interpreting sensory information, navigating, and controlling the arm and gripper. The reinforcement learning agent sits above these and makes only **high-level decisions about how to search for cans, based on the current charge level of the battery**.

- **States:** only two charge levels can be distinguished, so $S = \{\text{high}, \text{low}\}$.
- **Actions depend on the state:** $A(\text{high}) = \{\text{search}, \text{wait}\}$ and $A(\text{low}) = \{\text{search}, \text{wait}, \text{recharge}\}$. Recharging is not an available action when the battery is high.
- **Rewards:** zero most of the time, except when a can is secured. Cans are secured both by actively searching and by waiting for someone to bring one, with $r_{\text{search}} > r_{\text{wait}}$. At this high level, the reward is attached to the search or wait decision.

The dynamics can be written as a transition table or drawn as a transition graph.

![Recycling robot transition table](./attachments/drl-recycling-robot-transition-table.png)

*Transition table: each row is one $(s, a, s')$ combination with its probability and expected reward.*

![Recycling robot transition graph](./attachments/drl-recycling-robot-transition-graph.png)

*Transition graph: large circles are states, small solid dots are actions, and each arc from an action dot is labelled with its probability and reward. The arcs leaving one action dot sum to 1.*

- **High, wait:** one outcome. The battery stays high with probability 1, and the reward is $r_{\text{wait}}$.
- **High, search:** searching uses battery. The battery stays high with probability $\alpha$ or becomes low with probability $1 - \alpha$; either way the reward is $r_{\text{search}}$.
- **Low, wait:** the battery stays low with probability 1, and the reward is $r_{\text{wait}}$.
- **Low, search:** a risky choice. The battery stays low with probability $\beta$ and reward $r_{\text{search}}$. With probability $1 - \beta$ the battery is completely depleted; someone has to rescue the robot and recharge it, so it ends up **high**, but with a penalty of $-3$ that discourages repeating the behaviour.
- **Low, recharge:** the battery becomes high with probability 1, and the reward is 0.

The low-to-high arc under *search* is part of the model's definition: it represents depletion followed by an external rescue, which is different from the robot deliberately choosing to recharge. A different design could model the robot differently. The rows of the transition table also do not follow one another: each row defines the behaviour for one $(s, a, s')$ combination, and the table lists every valid combination, including those with probability 0, so that the dynamics are completely specified.

The example shows that the same action can have different consequences in different states: searching when the battery is high is usually desirable, while searching when it is low risks depletion.

:::tip[Think It Through]

**Prompt:** Write the expected immediate reward $r(\text{low}, \text{search})$ in terms of $\beta$ and $r_{\text{search}}$.

**Answer:** Each outcome contributes probability × reward: $r(\text{low}, \text{search}) = \beta\, r_{\text{search}} + (1 - \beta)(-3) = \beta\, r_{\text{search}} + 3\beta - 3$.

:::

:::tip[Think It Through]

**Prompt:** Since $r_{\text{search}} > r_{\text{wait}}$, why would a sensible robot ever wait when its battery is low? Give a condition under which waiting looks better for the immediate reward.

**Answer:** Waiting at low gives $r_{\text{wait}}$ for certain, while searching gives $\beta\, r_{\text{search}} - 3(1 - \beta)$ on average. Waiting looks better when $\beta\, r_{\text{search}} - 3(1 - \beta) < r_{\text{wait}}$, which happens when $\beta$, the chance of not depleting the battery, is small. With illustrative values $r_{\text{search}} = 2$ and $r_{\text{wait}} = 1$: at $\beta = 0.5$, searching gives $-0.5$, so waiting is better; at $\beta = 0.9$, searching gives $1.5$, so searching is better. This comparison covers only the immediate reward. Recharging earns 0 now but moves the robot to the high state, where searching is safe; that future benefit is not visible in $r(s, a)$ and is what value functions capture.

:::

#### How Is the Exact Value of β Known?

In the recycling robot example, $\alpha$ and $\beta$ are deliberately left as parameters so that the structure of the dynamics is clear; they could be values such as 0.5 and 0.5 or 0.7 and 0.3, provided each action's outcomes sum to 1.

- **When the model is given:** in a fully specified MDP, the values are supplied by whoever knows the system, and numerical problems state them directly or give the full $p(s', r \mid s, a)$ table. The solution methods in this module assume this case.
- **When the model is not known:** as in the video-game and traffic examples, the dynamics are not written down, so the agent must learn from sampled interaction, for example by acting repeatedly and observing how often searching on a low battery ends in depletion. Solving problems whose model dynamics are unavailable or incomplete is taken up later in the course.

Without a known $\beta$, the condition $\beta\, r_{\text{search}} - 3(1 - \beta) < r_{\text{wait}}$ still shows which values of $\beta$ would make waiting the better immediate choice.

<details className="alert alert--success">
<summary>From Previous Question Papers</summary>

**Questions**

1. An intelligent traffic controller manages a four-way intersection. It observes the traffic density on each incoming road (Low, Medium, or High) and whether a pedestrian crossing button is pressed, and at each step chooses to allow North–South traffic, allow East–West traffic, or allow pedestrians to cross, aiming to minimize vehicle waiting time and ensure pedestrian safety. A related question asks for an MDP formulation of traffic signals at a zebra crossing, controlled through pedestrian waiting (red) and crossing (green) times. Model the system as an MDP, giving reasons for each choice. *(Jun-2025 Mid-sem Q3(a); Jul-2023 Mid-sem Q1(a))*

**Answers**

1. Follow the same structure as the traffic signal MDP and justify every element. For the four-way controller: state $= \langle$North, South, East, West density $\in \{\text{Low}, \text{Medium}, \text{High}\}$, pedestrian button $\in \{\text{Pressed}, \text{Not pressed}\}\rangle$, which must cover every possible situation; actions $= \{$allow North–South, allow East–West, allow pedestrians$\}$; reward $=$ minus the total vehicle waiting time, plus a term rewarding safe pedestrian crossing; transitions shown with sample probabilities, such as one density configuration moving to another with probability 0.6. The zebra-crossing version follows the same structure. Marks go to covering every state and explaining each design choice.

</details>

<details className="alert alert--info">
<summary>Test Your Understanding</summary>

**Questions**

1. In the recycling robot, why does the low-to-high transition under *search* carry a reward of $-3$ instead of $r_{\text{search}}$? What behaviour is it meant to discourage?
2. Take $\alpha = 0.7$ and $r_{\text{search}} = 2$. Compute $p(\text{low} \mid \text{high}, \text{search})$ and $r(\text{high}, \text{search})$.
3. In the video-game formulation, the transition probabilities are not written down in advance. What does that mean for how the agent deals with the dynamics, and why is the state space a problem for a table-based approach?

**Answers**

1. Searching on a low battery can deplete it completely; the robot must then be rescued and recharged, which is how it ends up high. The $-3$ penalizes this outcome and discourages searching on a low battery when depletion is likely.
2. $p(\text{low} \mid \text{high}, \text{search}) = 1 - \alpha = 0.3$, and $r(\text{high}, \text{search}) = 0.7(2) + 0.3(2) = 2$. Because both outcomes pay $r_{\text{search}}$, $r(\text{high}, \text{search}) = r_{\text{search}}$ regardless of $\alpha$.
3. The agent must learn the dynamics from repeated interaction with the game. Although the number of states is finite, it is extremely large, so storing a value for every state in a table is unmanageable; this motivates function approximation.

</details>

## Reward Hypothesis, Returns, and Discounting

The reward signal is how a designer tells the agent what to achieve, and the return turns a stream of rewards into a single quantity to maximize. Designing rewards well, deciding whether a task ends, and choosing how much future rewards count together define the agent's objective precisely. Discounting is what keeps that objective finite and comparable when interaction never ends.

### The Reward Hypothesis

> All of what we mean by goals and purposes can be well thought of as the maximization of the expected value of the cumulative sum of a received scalar signal (called reward).

- **Maximization of the expected value:** the actual future sum cannot be guaranteed. A driver taking an important passenger from one place to another chooses each turn expecting it to lead to a smooth, on-time ride, without knowing what lies after the next signal. The agent can therefore only maximize the expected cumulative reward.
- **Cumulative sum:** what matters is the total of all future rewards, not the next reward alone.
- **Scalar signal:** each reward is a single number.

⚠️ **Emphasized by instructor:** the reward hypothesis should be read carefully, digested, and internalized, regardless of whether it is asked in an examination.

The rewards must truly indicate **what** is to be accomplished; they are not the place to give the agent prior knowledge about **how** to accomplish it. An agent always learns to maximize its reward, so a reward for a subgoal can be maximized without achieving the real goal.

- **Chess-playing agent:** rewarding the capture of opponent pieces leads the agent to capture mindlessly, even at the cost of its own critical pieces, and to fall into the opponent's traps. Rewarding only the outcome, such as $+1$ for a win, $-1$ for a loss, and 0 for a draw and every other move, leaves reaching a winning state as the only way to maximize the return.
- **Vacuum-cleaner agent:** rewarding each unit of dirt sucked up allows the agent to deposit dirt and suck it up again repeatedly, sitting in a corner and collecting reward forever.
- **Cobra effect:** as the story is told, a bounty on dead cobras during the British Raj led people to breed cobras for the payout, and when the bounty was withdrawn, the bred cobras were released. The story illustrates how rewarding the wrong thing produces the wrong behaviour.

:::tip[Think It Through]

**Prompt:** For a robot escaping a maze, a reward of $-1$ for every step before escape is a sensible design, yet for chess, $-1$ per move is a very bad design. Why is the same design good in one case and bad in the other?

**Answer:** A reward of $-1$ per step makes ending the episode quickly the way to maximize the return. In a maze, ending quickly means escaping, so the reward agrees with the goal of getting out without meandering. In chess, the goal is to win, and a winning strategy can take many moves; the quickest way to end a game is to lose, so the agent would rush to be checkmated just to stop the negative rewards accumulating.

:::

:::tip[Think It Through]

**Prompt:** Suggest a reward for the vacuum-cleaner agent that avoids the deposit-and-suck loop, and say what it communicates.

**Answer:** Rewarding the amount of dust sucked in over time is essentially the original flawed reward, because dumping dust and sucking it back still increases it. The reward should express the desired outcome rather than the activity, for example rewarding the floor being clean (such as the clean area at each step) or penalizing dirt that remains. Dumping dirt then lowers the reward instead of raising it.

:::

### Returns and Episodes

The agent's goal is to maximize the **expected return**, where the return $G_t$ is some specific function of the reward sequence that follows time $t$. Tasks fall into two kinds:

- **Episodic tasks:** the interaction breaks naturally into episodes, each ending in a **terminal state**, after which the next episode starts independently of how the previous one ended. Playing a game and trips through a maze are examples; each chess game ends, even though games against different opponents take different numbers of moves. The episode length $T$ varies from episode to episode. The return can be the plain sum:

$$
G_t = R_{t+1} + R_{t+2} + R_{t+3} + \dots + R_T
$$

- **Continuing tasks:** the interaction is not expected to reach a terminal state. An agent that continuously monitors and controls the parameters of an atomic power plant that is never shut down, or whose shutdown time is unknown, faces a continuing task, so $T = \infty$.

### Discounted Return

In a continuing task, a plain sum can be infinite: an agent receiving $+1$ at every step accumulates an unbounded total. Two behaviours could then both have infinite return, and there would be no way to tell which is better. The **discounted return** weights each future reward by a power of the discount rate $\gamma$:

$$
G_t = R_{t+1} + \gamma R_{t+2} + \gamma^2 R_{t+3} + \dots = \sum_{k=0}^{\infty} \gamma^k R_{t+k+1}, \qquad 0 \le \gamma \le 1
$$

The discount rate determines the **present value** of future rewards: a reward $k$ steps ahead is worth $\gamma^k$ times what it would be worth now. If rewards of 3, 1, and 10 arrive over the next three steps with $\gamma = 0.9$, the 10 that is two steps beyond the first reward is worth $0.9^2 \times 10 = 8.1$ today. The idea resembles inflation: ₹1000 received a year from now is worth less than ₹1000 received today.

- **$\gamma = 0$:** the agent is completely **myopic** and considers only the immediate reward.
- **$\gamma = 1$:** there is no discounting; a reward today, next year, or decades from now counts the same.

Factoring one $\gamma$ out of every term after the first gives a recursive form:

$$
G_t = R_{t+1} + \gamma\,(R_{t+2} + \gamma R_{t+3} + \dots) = R_{t+1} + \gamma\, G_{t+1}
$$

The return is the immediate reward plus the discounted return from the next step onward. Defining $G_T = 0$ at termination, returns can be computed backwards from the end of an episode.

Although the discounted return sums infinitely many terms, it is finite when $\gamma < 1$ and the rewards are bounded. If every reward is $+1$:

$$
G_t = \sum_{k=0}^{\infty} \gamma^k = \frac{1}{1 - \gamma}, \qquad \gamma = 0.9 \;\Rightarrow\; G_t = 10
$$

In this formula, every reward has been set to 1 as a simplifying assumption, which is why no $R$ appears. From here on, the discounted return is used for both episodic and continuing tasks; discounting does not change which states are relatively better.

#### How Does Discounting Weigh Future Rewards?

The weight $\gamma^k$ shrinks with distance, and how fast depends on $\gamma$:

| Steps ahead, $k$ | 0 | 1 | 2 | 3 | 5 | 10 |
| --- | --- | --- | --- | --- | --- | --- |
| $\gamma = 0.9$ | 1 | 0.9 | 0.81 | 0.729 | 0.59 | 0.35 |
| $\gamma = 0.5$ | 1 | 0.5 | 0.25 | 0.125 | 0.03 | ≈0.001 |
| $\gamma = 0$ | 1 | 0 | 0 | 0 | 0 | 0 |
| $\gamma = 1$ | 1 | 1 | 1 | 1 | 1 | 1 |

With $\gamma = 0.5$, rewards beyond about five steps barely count, so the agent effectively looks only a few steps ahead; with $\gamma = 0.9$, rewards ten steps away keep about a third of their worth, so the agent is far-sighted.

The choice of $\gamma$ can change which behaviour is better. Compare a patient sequence A (0, 0, 0, 10) with a steady sequence B (2, 2, 2, 2):

| | $G$ with $\gamma = 0.9$ | $G$ with $\gamma = 0.5$ |
| --- | --- | --- |
| A | $0.9^3 \times 10 = 7.29$ | $0.5^3 \times 10 = 1.25$ |
| B | $2(1 + 0.9 + 0.81 + 0.729) = 6.88$ | $2(1 + 0.5 + 0.25 + 0.125) = 3.75$ |

With $\gamma = 0.9$, waiting for the large reward is better; with $\gamma = 0.5$, the steady small rewards are better. Choosing $\gamma$ is part of the problem design: it encodes how much the future matters, just as the reward encodes what matters.

#### How Can the Agent Know the Future Rewards in Gₜ?

It cannot. $G_t$ is defined by rewards that have not yet happened, so when the agent acts at time $t$, its return is unknown. The return is also random, because noisy action outcomes and random action choices mean that different futures can follow the same state.

- **In hindsight:** after an episode ends, the actual rewards are known, and $G_t$ can be computed exactly by working backwards from $G_T = 0$ using $G_t = R_{t+1} + \gamma G_{t+1}$.
- **At decision time:** the agent can only act to maximize the **expected** return, which is why the reward hypothesis speaks of expected value. The expected return from a state is what a value function represents.

The expected return can be obtained in two ways. If the model $p(s', r \mid s, a)$ is known, the recursion lets the expected return be written as the expected immediate reward plus $\gamma$ times the expected return from wherever the agent lands next, turning the unknown future into the value of the next state. If the model is not known, the expectation must be estimated from experience.

#### Does This Happen at Learning Time or at Inference Time?

Three layers need to be separated:

```mermaid
flowchart LR
    D["Task definition<br/>(states, actions, rewards, p, γ, Gₜ)"] --> L["Learning / planning<br/>estimate expected returns, improve policy"]
    L --> A["Acting<br/>use the policy in each state"]
    A -- "experience (if model unknown)" --> L
```

- **Task definition:** states, actions, rewards, the dynamics $p(s', r \mid s, a)$, $\gamma$, and the definition of $G_t$ describe the task; none of them is computed by the agent. The dynamics belong to the environment: a brake skids with some probability whether or not anyone writes that probability down. A designer can specify $p$ only when it is known. The reward and $\gamma$ are design choices made so that maximizing the return achieves what is wanted, and $G_t$ is the definition of the objective.
- **Learning or planning:** the agent builds estimates of expected return and improves its policy from them; the purpose of learning is to improve the agent's policy with its experience. If the model is known, the expectations can be calculated without acting at all, extending one-step calculations such as $r(s, a)$ over all future steps; this is offline optimization. If the model is unknown, the agent acts, observes the rewards that actually arrive, and averages them; this is online learning. The bandit's sample-average estimate $Q_n$ in Module 1 is an example: it started knowing nothing and improved with every pull. Initially the agent does not know what to expect; its estimates start arbitrary, such as zeros, and become accurate through computation or repeated experience.
- **Acting:** once good values or a good policy exist, acting is cheap: in each state the agent looks up the policy or compares action values and chooses the best.

Unlike supervised learning, where training on a fixed dataset is followed by deployment, reinforcement learning collects its data on the go by interacting. Training therefore involves acting, with exploration mixed in. After training, the policy can be frozen and used, or, if the world keeps changing, learning can continue indefinitely.

### Finite Horizons and Bounded Returns

When a task could last forever, there are two ways to avoid infinite returns:

- **Finite horizon:** terminate episodes after a fixed $T$ steps, similar to a depth-limited search. This gives **non-stationary policies**, because the best action depends on the time left.
- **Discounting:** use $0 < \gamma < 1$. A smaller $\gamma$ means a smaller effective horizon and a shorter-term focus.

With rewards bounded by $R_{\max}$, the geometric series bounds the discounted return:

$$
|G_t| \le \sum_{k=0}^{\infty} \gamma^k R_{\max} = \frac{R_{\max}}{1 - \gamma}
$$

Two endless reward sequences $\tau_1 = (1, 1, 1, \dots)$ and $\tau_2 = (2, 2, 2, \dots)$ both have infinite undiscounted returns, so they cannot be compared. Discounted, their returns are $1/(1 - \gamma)$ and $2/(1 - \gamma)$, so $\tau_2$ is better.

The value of a reward decays exponentially with delay: worth 1 now, $\gamma$ one step later, and $\gamma^2$ two steps later. Discounting is reasonable because sooner rewards plausibly have higher utility than later ones, and it also helps algorithms converge. With $\gamma = 0.5$:

$$
G([1,2,3]) = 1 + 0.5(2) + 0.25(3) = 2.75 \;<\; G([3,2,1]) = 3 + 0.5(2) + 0.25(1) = 4.25
$$

The same rewards are worth more when they arrive earlier.

### Pole Balancing

A cart moves along a track, and the agent applies forces to the cart to keep a pole hinged to it from falling over. A failure occurs if the pole falls past a given angle from vertical or the cart runs off the track.

![Cart with a hinged pole to balance](./attachments/drl-cart-pole-balancing.png)

*Pole balancing: forces applied to the cart keep the hinged pole upright.*

The task can be modelled in two ways:

- **Episodic:** each attempt to balance ends when the pole falls. A reward of $+1$ for every step without failure makes the return equal to the number of steps before failure. If the agent learns to balance forever, however, the return becomes infinite, which makes this choice of reward challenging.
- **Continuing, with discounting:** a reward of 0 on every balanced step and $-1$ on failure gives a return of $-\gamma^K$ when failure occurs after $K$ steps. As $K$ grows, the return approaches 0, so longer balancing gives a higher return.

In both formulations, the return is maximized by keeping the pole balanced as long as possible; the reward assignment depends on how the task is modelled.

### Discounting and the Exit Grid

A five-cell corridor shows how $\gamma$ changes the best behaviour.

![Five-cell exit grid with rewards 10 and 1](./attachments/drl-discounting-exit-grid-quiz.png)

*Exit grid: exiting from a pays 10 and exiting from e pays 1.*

| a | b | c | d | e |
| --- | --- | --- | --- | --- |
| exit: **10** | | | | exit: **1** |

- **Actions:** East, West, and Exit; Exit is available only in a and e.
- **Rewards:** given only after an Exit action.
- **Transitions:** deterministic. Each action takes one time step, and the reward of the first action is undiscounted, so from d the path West, West, West, Exit earns $\gamma^3 \times 10$.

:::tip[Think It Through]

**Prompt:** In the exit grid, what is the best action in each of a–e when $\gamma = 1$, and when $\gamma = 0.1$?

**Answer:** With $\gamma = 1$, extra steps cost nothing, so from every state the agent heads to a and exits for 10: Exit at a, and West at b, c, d, and e. With $\gamma = 0.1$, comparing the two directions from each state gives:

| State | West, then Exit at a | East, then Exit at e | Best |
| --- | --- | --- | --- |
| a | Exit now: 10 | – | Exit |
| b | $\gamma \cdot 10 = 1$ | $\gamma^3 \cdot 1 = 0.001$ | West |
| c | $\gamma^2 \cdot 10 = 0.1$ | $\gamma^2 \cdot 1 = 0.01$ | West |
| d | $\gamma^3 \cdot 10 = 0.01$ | $\gamma \cdot 1 = 0.1$ | East |
| e | $\gamma^3 \cdot 10 = 0.01$ | Exit now: 1 | Exit |

With a small $\gamma$, the agent at d prefers the nearby small reward to the distant large one.

:::

:::tip[Think It Through]

**Prompt:** For what $\gamma$ are West and East equally good from state d?

**Answer:** West earns $\gamma^3 \cdot 10$ and East earns $\gamma \cdot 1$. Setting them equal gives $\gamma^2 = 1/10$, so $\gamma = 1/\sqrt{10} \approx 0.316$. Above this value West is better from d; below it, East is better.

:::

<details className="alert alert--success">
<summary>From Previous Question Papers</summary>

**Questions**

1. A treatment-recommending agent receives $+1$ when the patient's condition improves and $-1$ when it deteriorates. What is the impact if a reward of 0 is used instead of $-1$ for deterioration? *(2022-23 Mid-sem Makeup Q4(c); Jun-2026 Mid-sem Regular Set 1 Q2(c), with $-5$ changed to 0)*
2. A robot is designed to run a maze, with a reward of $+1$ for escaping and 0 at all other times. Treated as an episodic task that maximizes the expected total reward, the agent shows no improvement in escaping after running for a while. What is going wrong, and how can it be fixed? *(Jul-2024 Mid-sem Q4(b))*
3. With $\gamma = 0.8$, an episodic task with $T = 6$ receives $R_1 = 3$, $R_2 = -1$, $R_3 = 5$, $R_4 = 2$, $R_5 = 4$, $R_6 = 1$. Compute $G_0$ to $G_6$. *(Jun-2026 Mid-sem Regular Set 1 Q5(a))*
4. With $\gamma = 0.8$, find $G_0$ and $G_1$ for (i) an episodic task with $T = 5$ and rewards $R_1 = 1$, $R_2 = 2$, $R_3 = 6$, $R_4 = 3$, $R_5 = 2$; (ii) a continuing task with $R_1 = 2$ followed by an infinite sequence of 0s. *(Jan-2024 Mid-sem Q3(b))*
5. With $\gamma = 0.7$, a continuing task receives $R_1 = 4$ and $R_2 = R_3 = \dots = 3$. Compute $G_1$ and $G_0$. *(Jun-2026 Mid-sem Regular Set 2 Q5(b))*

**Answers**

1. With 0, the agent is no longer penalized when its recommendation worsens the patient's condition, which is dangerous in a medical setting; the reward no longer communicates what is wanted.
2. With no discounting, every escape gives the same return of 1, whether it takes 10 steps or 10,000, so nothing rewards escaping faster. Discounting with $\gamma < 1$ makes earlier escapes worth more; alternatively, a reward of $-1$ per step encourages escaping as quickly as possible.
3. Working backwards from $G_6 = 0$: $G_5 = 1$, $G_4 = 4 + 0.8(1) = 4.8$, $G_3 = 2 + 0.8(4.8) = 5.84$, $G_2 = 5 + 0.8(5.84) = 9.672$, $G_1 = -1 + 0.8(9.672) = 6.738$, $G_0 = 3 + 0.8(6.738) = 8.390$.
4. (i) Working backwards from $G_5 = 0$: $G_4 = 2$, $G_3 = 4.6$, $G_2 = 9.68$, $G_1 = 2 + 0.8(9.68) = 9.744$, $G_0 = 1 + 0.8(9.744) = 8.795$. (ii) $G_0 = 2$ and $G_1 = 0$.
5. $G_1 = 3/(1 - 0.7) = 10$, and $G_0 = 4 + 0.7(10) = 11$.

</details>

<details className="alert alert--info">
<summary>Test Your Understanding</summary>

**Questions**

1. An episode has rewards $R_1 = 2$, $R_2 = 0$, $R_3 = -1$, $R_4 = 5$ (so $T = 4$), and $\gamma = 0.5$. Use the recursion to compute $G_3$, $G_2$, $G_1$, and $G_0$.
2. A continuing task pays $R = 4$ at every step forever, with $\gamma = 0.8$. What is $G_0$, and what goes wrong if $\gamma = 1$?
3. Pole balancing is modelled as a continuing task with 0 per balanced step and $-1$ on failure, so the return is $-\gamma^K$ for failure after $K$ steps. With $\gamma = 0.9$, compare $K = 10$ and $K = 20$. Which is better, and why does the reward design work?

**Answers**

1. $G_3 = 5$, $G_2 = -1 + 0.5(5) = 1.5$, $G_1 = 0 + 0.5(1.5) = 0.75$, $G_0 = 2 + 0.5(0.75) = 2.375$.
2. $G_0 = 4/(1 - 0.8) = 20$. With $\gamma = 1$, the return is an infinite sum of 4s, so it becomes infinite.
3. $-0.9^{10} \approx -0.349$ and $-0.9^{20} \approx -0.122$, so $K = 20$ is better because its return is closer to 0. Pushing failure further into the future lets $\gamma$ shrink the penalty, so the only way to raise the return is to keep the pole balanced for longer.

</details>

## Policies and Value Functions

The agent cannot know its future return, so it works with the return it can expect. That expectation depends on how the agent will behave, which is described by its policy. Value functions attach this expected return to each state, or to each state–action pair, and they are the central quantities of value-based reinforcement learning.

### Policy

A policy is a mapping from states to probabilities of selecting each possible action:

$$
\pi(a \mid s) = \Pr\{A_t = a \mid S_t = s\}
$$

In the braking example, $\pi(\text{PB} \mid s) = 0.9$ and $\pi(\text{SB} \mid s) = 0.1$. For each state, the probabilities over its actions sum to 1. In a grid, a policy is often drawn as an arrow in each cell showing the action the policy prefers there. The purpose of learning is to improve the agent's policy with its experience: the initial policy may be poor, and interaction should make it better.

### State-Value Function

The state-value function measures how good it is to be in state $s$ when behaving according to policy $\pi$ from then on:

$$
v_\pi(s) = \mathbb{E}_\pi[G_t \mid S_t = s] = \mathbb{E}_\pi\!\left[\sum_{k=0}^{\infty} \gamma^k R_{t+k+1} \,\middle|\, S_t = s\right]
$$

It is the expected discounted return from $s$ under $\pi$. The subscript $\pi$ is essential, because a state's value depends on the behaviour that follows it. Consider a grid in which entering the goal cell gives $+10$ and every step gives $-1$, and a cell two steps from the goal:

- **Sensible behaviour:** one step up and one step right reaches the goal quickly, so the cell has high value.
- **Poor behaviour:** a policy that goes down with probability 0.7 and in each other direction with probability 0.1 wanders toward the bottom edge before eventually reaching the goal, so the same cell has lower value.

Under such poor behaviour, a cell that common sense judges to be better placed, being closer to the goal, can end up with a lower value than a cell farther away. Being nominated as a team lead is a desirable position, but poor leadership behaviour can make that position worse than a less senior one held by someone who behaves well.

### Action-Value Function

The action-value function measures how good it is to take action $a$ in state $s$ and then follow $\pi$:

$$
q_\pi(s, a) = \mathbb{E}_\pi[G_t \mid S_t = s, A_t = a] = \mathbb{E}_\pi\!\left[\sum_{k=0}^{\infty} \gamma^k R_{t+k+1} \,\middle|\, S_t = s, A_t = a\right]
$$

The first action is already committed, and only the behaviour after it comes from $\pi$. A grid cell with four actions therefore has four action values but one state value. $q_\pi(s, a)$ is like a colleague saying "I have already done this; what do you think?": the assessment combines what that committed choice brings immediately with what follows if the colleague continues to behave as usual. $v_\pi(s)$ instead asks how good the current situation is, given the usual behaviour.

:::tip[Think It Through]

**Prompt:** In the braking example, what do $q_\pi(s, \text{SB})$ and $v_\pi(s)$ each measure? Which of the two depends on the 0.9/0.1 split at state $s$ itself, and why?

**Answer:** $q_\pi(s, \text{SB})$ is the expected return given that the service brake is applied in the driving state: the immediate reward of halting or skidding plus $\gamma$ times the expected return from wherever the car ends up, following $\pi$ afterwards. $v_\pi(s)$ is how good the driving state is in terms of the return expected from it under $\pi$. Only $v_\pi(s)$ depends on the 0.9/0.1 split at $s$, because $q_\pi(s, \text{SB})$ fixes the first action; $q_\pi$ still depends on $\pi$ in the states that follow.

:::

:::tip[Think It Through]

**Prompt:** Two agents start in the same grid cell, one with a sensible policy and one with a policy that goes mostly down. Can the cell's state value differ between them? Can $q(s, \text{up})$ differ, even though both take "up" first?

**Answer:** Yes to both. Both values depend on the policy followed after the current point: the state value from the cell onward, and the action value after the first action "up". Since the two agents behave differently after that point, they have different state values and different action values for "up".

:::

### Relating State Values and Action Values

Two relations connect the value functions, one for each source of randomness in a step: the agent's choice of action and the environment's response.

**State value from action values**, averaging over the agent's choice:

$$
v_\pi(s) = \sum_{a} \pi(a \mid s)\, q_\pi(s, a)
$$

**Action value from state values**, averaging over the environment's response:

$$
q_\pi(s, a) = \sum_{s', r} p(s', r \mid s, a)\,\big[r + \gamma\, v_\pi(s')\big]
$$

Committing to $a$ produces each possible outcome $(s', r)$ with probability $p(s', r \mid s, a)$, and each outcome is worth its immediate reward plus the discounted value of the state it leads to. This is the recursion $G_t = R_{t+1} + \gamma G_{t+1}$ with expectations taken. The two relations match the two layers of the braking tree: the top layer of action choices is the policy, and the bottom layer of outcomes is the model dynamics.

#### How Is a State's Value Built From Its Action Values?

In $v_\pi(s) = \sum_a \pi(a \mid s)\, q_\pi(s, a)$, each piece has a role:

| Piece | Meaning |
| --- | --- |
| $v_\pi(s)$ | How good it is to be in state $s$, behaving according to $\pi$ |
| $\sum_a$ | Go through every action available in $s$ |
| $\pi(a \mid s)$ | How often the agent picks action $a$ in $s$ |
| $q_\pi(s, a)$ | How good it is if the agent picks $a$ and follows $\pi$ afterwards |

Standing in $s$, the agent has not yet acted; its policy will pick one of the actions at random with probabilities $\pi(a \mid s)$, and whichever it picks, the expected return from then on is that action's value. The value of being in $s$ is therefore the average of the action values, weighted by how likely each action is to be chosen. It is an expectation, like $r(s, a)$, except that the probabilities are the agent's action choices rather than the environment's outcomes.

```mermaid
flowchart TD
    S((state s)) -- "π(a₁|s)" --> A1["action a₁<br/>worth q(s,a₁)"]
    S -- "π(a₂|s)" --> A2["action a₂<br/>worth q(s,a₂)"]
    S -- "π(a₃|s)" --> A3["action a₃<br/>worth q(s,a₃)"]
```

For a grid cell with action values left 17, up 18, right 18, and down 15:

| Policy at $s$ | $v_\pi(s)$ |
| --- | --- |
| Equiprobable, 0.25 each | $0.25(17) + 0.25(18) + 0.25(18) + 0.25(15) = 17$ |
| Up 0.7, others 0.1 each | $0.1(17) + 0.7(18) + 0.1(18) + 0.1(15) = 17.6$ |
| Always up | $1 \times 18 = 18$ |

Putting more weight on a good action raises the state's value, and with a deterministic policy the state's value equals the value of the one action taken. This is why $v_\pi(s)$ depends on the policy's split at $s$ while $q_\pi(s, a)$ does not.

:::tip[Think It Through]

**Prompt:** For the recycling robot, write $q_\pi(\text{low}, \text{search})$ in terms of $\beta$, $r_{\text{search}}$, $\gamma$, $v_\pi(\text{low})$, and $v_\pi(\text{high})$.

**Answer:** Each outcome contributes its probability times its reward plus the discounted value of its next state, including the depleted branch:

$$
q_\pi(\text{low}, \text{search}) = \beta\,[r_{\text{search}} + \gamma\, v_\pi(\text{low})] + (1 - \beta)\,[-3 + \gamma\, v_\pi(\text{high})]
$$

:::

:::tip[Think It Through]

**Prompt:** In the braking example, treat Halt and Skid as terminal, so their values are 0. Find $q_\pi(s, \text{SB})$ and $q_\pi(s, \text{PB})$, and then $v_\pi(s)$ under the 0.9/0.1 policy.

**Answer:** With terminal successors, each action value equals the expected immediate reward: $q_\pi(s, \text{SB}) = 0.4(5) + 0.1(1) + 0.5(-10) = -2.9$ and $q_\pi(s, \text{PB}) = 4.25$. Then $v_\pi(s) = 0.9(4.25) + 0.1(-2.9) = 3.825 - 0.29 = 3.535$.

:::

### Choosing Actions With State Values or Action Values

With only state values, choosing an action requires looking one step ahead for each action. Suppose the neighbouring cells of a state have values up 14, left 11, down 12, and right 14.

- **Deterministic moves:** going up or right reaches a state worth 14, so either is a good choice.
- **Noisy moves:** if "up" goes up with probability 0.7 and left, right, or down with probability 0.1 each, the expected value of choosing up is $0.7(14) + 0.1(11) + 0.1(14) + 0.1(12) = 13.5$, and a similar calculation is needed for every other action. With random rewards as well, the calculation grows further, and all of it requires the model dynamics.
- **With action values:** if the values of the actions are already known, for example left 17, up 18, right 18, and down 15, choosing reduces to comparing four numbers and taking the largest.

For selecting actions, $q_\pi$ is therefore generally more convenient than $v_\pi$, because the information about each action's consequences is already captured in it. $v_\pi$ remains useful in many problems for judging how good the current state is.

<details className="alert alert--success">
<summary>From Previous Question Papers</summary>

**Questions**

1. In a model-free MDP, explain why estimating only the state value is insufficient for selecting actions during control, even if $v_\pi$ is estimated perfectly. *(Dec-2025 Mid-sem Q4(a))*
2. For the recycling robot, write down the expression for $q_\pi(\text{high}, \text{search})$. *(Jul-2024 Mid-sem Q4(a), first part)*

**Answers**

1. $v_\pi(s)$ gives the expected return of a state under the current policy but does not distinguish which action produced that return. In a model-free setting, the transition probabilities and rewards are unknown, so $q_\pi$ cannot be derived from $v_\pi$. Improving a policy requires comparing actions, which state values alone cannot do.
2. $q_\pi(\text{high}, \text{search}) = \alpha\,[r_{\text{search}} + \gamma\, v_\pi(\text{high})] + (1 - \alpha)\,[r_{\text{search}} + \gamma\, v_\pi(\text{low})]$.

</details>

<details className="alert alert--info">
<summary>Test Your Understanding</summary>

**Questions**

1. State $s$ has two actions with $q_\pi(s, a_1) = 6$ and $q_\pi(s, a_2) = 2$, and $\pi(a_1 \mid s) = 0.25$. Compute $v_\pi(s)$. Which split of probabilities at $s$ makes $v$ largest, and what is $v$ then?
2. With $\gamma = 0.9$, action $a$ from $s$ leads to $s'$ with reward 2, where $v_\pi(s') = 10$. Compute $q_\pi(s, a)$. Then suppose $a$ leads to $s'$ (reward 2) with probability 0.5 and to $s''$ (reward 0, $v_\pi(s'') = 4$) with probability 0.5. What is $q_\pi(s, a)$ now?
3. Why is $q_\pi$ generally preferred to $v_\pi$ for selecting actions?

**Answers**

1. $v_\pi(s) = 0.25(6) + 0.75(2) = 3$. Putting all the probability on $a_1$ gives the largest value, $v = 6$.
2. $q_\pi(s, a) = 2 + 0.9(10) = 11$. With two outcomes, $q_\pi(s, a) = 0.5(11) + 0.5(0 + 0.9 \times 4) = 7.3$.
3. With only $v_\pi$, choosing an action requires a one-step lookahead for every action, using the model dynamics to average over possible next states and rewards, which becomes heavy when outcomes are noisy. $q_\pi$ already holds the expected return of each action, so the agent simply compares the action values in its state and picks the largest, without lookahead or a model at decision time.

</details>

## The Bellman Equation and the Gridworld

The two relations between state values and action values combine into a single equation that defines a state's value through the values of the states that can follow it. This Bellman equation is the self-consistency condition that every value function must satisfy, and it is the foundation for computing values. A gridworld with special teleporting states shows the equation holding for an actual value function.

### The Bellman Equation for vπ

Substituting $q_\pi(s, a) = \sum_{s', r} p(s', r \mid s, a)\,[r + \gamma v_\pi(s')]$ into $v_\pi(s) = \sum_a \pi(a \mid s)\, q_\pi(s, a)$ gives the **Bellman equation for $v_\pi$**:

$$
v_\pi(s) = \sum_{a} \pi(a \mid s) \sum_{s', r} p(s', r \mid s, a)\,\big[r + \gamma\, v_\pi(s')\big]
$$

It expresses the value of a state in terms of the values of its successor states, and it is the recursion $G_t = R_{t+1} + \gamma G_{t+1}$ written with expectations. Reading from the outside in:

1. **$\sum_a \pi(a \mid s)$:** for each action the policy might choose, weighted by how likely it is.
2. **$\sum_{s', r} p(s', r \mid s, a)$:** for each outcome the environment might produce, weighted by its probability.
3. **$[r + \gamma\, v_\pi(s')]$:** that outcome is worth its reward plus the discounted value of the state it leads to.

The value of the start state must equal the discounted value of the expected next state, plus the reward expected along the way.

![Bellman equation for v-pi and its backup diagram](./attachments/drl-bellman-v-pi-backup-diagram.png)

*Bellman equation for $v_\pi$ and its backup diagram: open circles are states, solid dots are actions; the top branching follows the policy and the lower branching follows the dynamics.*

In the **backup diagram**, the root state branches into the actions the policy may choose, and each action branches into the possible next states, each with its reward. Value information is carried back up from the successor states to the root, which is why such diagrams are called backup diagrams. A node does not have to be a distinct state: a state can be its own successor. The value function $v_\pi$ is the unique solution to its Bellman equation.

⚠️ **Emphasized by instructor:** the Bellman equation must be understood completely, including its relevance and how to solve it; it is used repeatedly throughout the course, and understanding deepens with each use.

**A deterministic grid cell.** Suppose each action moves the agent exactly where intended with a single reward. The policy chooses up and right with probability 0.4 each and the other two actions with 0.1 each, the four rewards are $+2$, $+3$, $+4$, and $+5$, every neighbouring state has value 10, and $\gamma = 0.9$, so $\gamma\, v(s') = 9$ in every branch:

$$
v_\pi(s) = 0.4(2 + 9) + 0.4(3 + 9) + 0.1(4 + 9) + 0.1(5 + 9) = 11.9
$$

With deterministic outcomes, each inner sum has a single term with $p = 1$. If moves were noisy, for example with "up" going up with probability 0.9 and the opposite way with 0.1, the inner sums would gain terms weighted by the model dynamics. The equation is general; the skill lies in recognizing which situation it is being applied to and applying it sensibly.

🎯 **Exam hint:** grid calculations like these are the kind of problem expected in examinations. Always write the full Bellman equation first and then simplify it.

**The Bellman equation for $q_\pi$.** Substituting the relations the other way round gives the corresponding equation for action values, whose backup diagram starts at an action node:

$$
q_\pi(s, a) = \sum_{s', r} p(s', r \mid s, a)\Big[r + \gamma \sum_{a'} \pi(a' \mid s')\, q_\pi(s', a')\Big]
$$

The value of a state–action pair depends not only on the immediate reward but also on the values of the next state–action pairs under $\pi$.

:::tip[Think It Through]

**Prompt:** From state $s$ with $\gamma = 0.9$, the policy chooses up and right with probability 0.5 each. Up gives reward 1 and lands in a state worth 10; right gives reward 0 and lands in a state worth 5. (a) With deterministic moves, compute $v_\pi(s)$. (b) If "up" goes up with probability 0.8 but slips right with probability 0.2 (reward 0, landing in the state worth 5), what is $v_\pi(s)$?

**Answer:** (a) Each action has one outcome with $p = 1$: $v_\pi(s) = 0.5[1 + 0.9(10)] + 0.5[0 + 0.9(5)] = 0.5(10) + 0.5(4.5) = 7.25$. The bracketed terms are $q_\pi(s, \text{up}) = 10$ and $q_\pi(s, \text{right}) = 4.5$. (b) Only the inner sum for up changes: $q_\pi(s, \text{up}) = 0.8[1 + 0.9(10)] + 0.2[0 + 0.9(5)] = 8 + 0.9 = 8.9$, so $v_\pi(s) = 0.5(8.9) + 0.5(4.5) = 6.7$. The noise lowers the value because up now sometimes ends somewhere worse; the outer sum is the policy and the inner sum is the model dynamics.

:::

:::tip[Think It Through]

**Prompt:** The Bellman equation defines $v_\pi(s)$ using the values $v_\pi(s')$, which are also unknown. Is this circular, and how can actual numbers be obtained for every state?

**Answer:** It is not circular. There is one Bellman equation per state, so $n$ states give $n$ equations in $n$ unknowns; once $\pi$ and $p$ are known, these are ordinary linear equations with a unique solution, $v_\pi$. The values can be obtained by solving the system directly, or iteratively: start every value at a guess such as 0, apply the Bellman equation to every state using the current guesses for the neighbours, and repeat until the values stop changing. For a single state that returns to itself with reward 1 and $\gamma = 0.9$, the equation $v = 1 + 0.9v$ solves directly to $v = 10$, while iterating gives $0, 1, 1.9, 2.71, 3.44, \dots$, approaching the same value.

:::

### Gridworld Under a Random Policy

The gridworld is a 5×5 grid in which every cell is a state and the actions north, south, east, and west move the agent deterministically.

- **Edges:** an action that would take the agent off the grid gives reward $-1$ and leaves the agent in place.
- **Special state A** (top row, column 2): every action gives $+10$ and moves the agent to **A′** (bottom row, column 2).
- **Special state B** (top row, column 4): every action gives $+5$ and moves the agent to **B′** (middle row, column 4).
- **Other moves:** reward 0.
- **Policy:** the equiprobable random policy, choosing each action with probability 0.25, with $\gamma = 0.9$.

![Gridworld dynamics and random-policy state values](./attachments/drl-gridworld-random-policy-values.png)

*Gridworld: the exceptional reward dynamics of A and B, and the state-value function of the equiprobable random policy with $\gamma = 0.9$.*

| | col 1 | col 2 | col 3 | col 4 | col 5 |
| --- | --- | --- | --- | --- | --- |
| row 1 | 3.3 | **8.8** (A) | 4.4 | **5.3** (B) | 1.5 |
| row 2 | 1.5 | 3.0 | 2.3 | 1.9 | 0.5 |
| row 3 | 0.1 | 0.7 | 0.7 | 0.4 (B′) | −0.4 |
| row 4 | −1.0 | −0.4 | −0.4 | −0.6 | −1.2 |
| row 5 | −1.9 | −1.3 (A′) | −1.2 | −1.4 | −2.0 |

- **Which special state is worth aiming for:** A, because its reward of $+10$ exceeds B's $+5$. Even from a cell near B, heading for A can be worthwhile, although returning to A from A′ takes several zero-reward steps whose later rewards are discounted.
- **A is the best state but is worth less than 10:** from A the agent lands at A′ near the bottom edge, where random moves often hit the boundary; $10 + 0.9(-1.3) = 8.83 \approx 8.8$.
- **B is worth more than 5:** B′ has a positive value, because from B′ the chance of stumbling into A or B outweighs the edge penalties; $5 + 0.9(0.4) = 5.36 \approx 5.3$.
- **Values decrease in rings** around A and B and become **negative near the bottom edge**, where the random policy has a high chance of hitting the boundary.
- **Acting from the values:** from any cell, looking at the neighbouring values and moving toward the highest reproduces the intuitive behaviour of heading for A.

**Verifying a value.** The centre cell, valued at 0.7, has neighbours up 2.3, right 0.4, down $-0.4$, and left 0.7, and all four moves give reward 0:

$$
v_\pi(\text{centre}) = 0.25[0 + 0.9(2.3)] + 0.25[0 + 0.9(0.4)] + 0.25[0 + 0.9(-0.4)] + 0.25[0 + 0.9(0.7)]
$$

$$
= 0.25 \times 0.9 \times (2.3 + 0.4 - 0.4 + 0.7) = 0.675 \approx 0.7
$$

Because the displayed values are rounded to one decimal place, such checks match only approximately.

:::tip[Think It Through]

**Prompt:** Verify the value of the top-left corner (3.3) with the Bellman equation. What happens on the two moves that go off the grid, and what reward does the move into A give?

**Answer:** North and west go off the grid: each gives $-1$ and leaves the agent in the corner, so each branch is worth $-1 + 0.9(3.3) = 1.97$. East moves into A with reward 0, because the $+10$ is earned by leaving A, not by entering it: $0 + 0.9(8.8) = 7.92$. South is an ordinary move to the cell worth 1.5: $0 + 0.9(1.5) = 1.35$. Then $v_\pi(\text{corner}) = 0.25(1.97 + 1.97 + 7.92 + 1.35) = 0.25 \times 13.21 = 3.30$. The corner is its own successor in two branches, and it is valuable because it sits next to A, whose value already includes the $+10$ to come.

:::

### Adding a Constant to Every Reward

Suppose a constant $c$, such as 10, is added to every reward in the gridworld, so that going off the grid gives $+9$, leaving A gives $+20$, and ordinary moves give $+10$.

:::tip[Think It Through]

**Prompt:** After adding $c = 10$ to every reward in the gridworld, what happens to each state's value, and does the best way to behave change?

**Answer:** The gridworld is a continuing task, so every reward in the return grows by $c$:

$$
G'_t = \sum_{k=0}^{\infty} \gamma^k (R_{t+k+1} + c) = G_t + \frac{c}{1 - \gamma}
$$

Every state's value, under every policy, increases by the same constant $v_c = c/(1 - \gamma) = 10/0.1 = 100$, so A becomes 108.8 and the centre 100.7. Relative values are unchanged, so comparing neighbouring values or action values selects exactly the same actions, and the behaviour does not change. In a continuing task, only the intervals between rewards matter, not their signs. In an episodic task the situation differs: the shift equals $c$ times the discounted number of steps until the episode ends, which varies between states and paths, so behaviour can change. For example, adding $c = 2$ to a maze with $-1$ per step makes every step worth $+1$, and the agent then prefers to wander rather than escape.

:::

<details className="alert alert--success">
<summary>From Previous Question Papers</summary>

**Questions**

1. Write the recursive form of $Q_\pi(s, a)$ and explain the role of recursion. *(Jun-2025 Mid-sem Q5(b); Jul-2024 Mid-sem Makeup Q4(b); Jun-2026 Mid-sem Regular Set 2 Q5(c))*
2. In the gridworld example, rewards are positive for goals, negative for running into the edge of the world, and zero the rest of the time. Are the signs of these rewards important, or only the intervals between them? *(Jul-2024 Mid-sem Makeup Q3(a))*
3. An agent continuously inspects a closed environment. One proposal rewards bumping against a wall with $-20$ and safe exploring with $+20$; another subtracts 10 from both, giving $-30$ and $+10$. Explain mathematically the difference between the proposals, and whether there is a difference if the task is episodic with $\gamma = 1$. *(Apr-2024 End-sem Makeup Q2(a))*
4. What happens if all the rewards of an MDP are multiplied by 10? *(Jul-2023 Mid-sem Q1(d))*

**Answers**

1. $q_\pi(s, a) = \sum_{s', r} p(s', r \mid s, a)\big[r + \gamma \sum_{a'} \pi(a' \mid s')\, q_\pi(s', a')\big]$, equivalently $q_\pi(s, a) = \mathbb{E}_\pi[R_{t+1} + \gamma\, q_\pi(S_{t+1}, A_{t+1}) \mid S_t = s, A_t = a]$. The recursion makes the value of taking $a$ in $s$ depend not only on the immediate reward but also on the value of the next state–action pair under $\pi$, so values can be computed or updated from other current estimates without waiting for complete episodes.
2. Only the intervals matter. Adding a constant $c$ to every reward adds $c/(1 - \gamma)$ to the value of every state under every policy, so the relative values of states, and therefore the preferred actions, are unchanged.
3. In the continuing task, subtracting 10 from every reward shifts every value by $-10/(1 - \gamma)$, leaving relative values and behaviour unchanged. In an episodic task with $\gamma = 1$, the shift is $-10$ times the number of remaining steps, so longer episodes are penalized more and behaviour can change.
4. Every return, and therefore every value, is multiplied by 10. The ordering of actions is preserved, so the optimal policy is unchanged.

</details>

<details className="alert alert--info">
<summary>Test Your Understanding</summary>

**Questions**

1. Verify the value of B′ (row 3, column 4, value 0.4) using the Bellman equation. Its neighbours are up 1.9, down $-0.6$, left 0.7, and right $-0.4$; all moves give reward 0, the policy is equiprobable, and $\gamma = 0.9$.
2. A state has a single action that always returns to the same state with reward 2, and $\gamma = 0.8$. Write its Bellman equation and solve it.
3. In the backup diagram for $v_\pi$, which branching comes from $\pi$ and which from $p$? Why is it called a backup diagram?

**Answers**

1. $v_\pi(B') = 0.25[0.9(1.9) + 0.9(-0.6) + 0.9(0.7) + 0.9(-0.4)] = 0.225 \times 1.6 = 0.36 \approx 0.4$, matching to one decimal place.
2. $v = 2 + 0.8\,v$, so $0.2\,v = 2$ and $v = 10$, the same as $2/(1 - 0.8)$.
3. The branching from the state to the actions comes from $\pi$, the agent's choice; the branching from each action to next states and rewards comes from $p$, the environment's response. It is called a backup diagram because it shows how value information is transferred back to a state from its successor states, which is the basis of the update, or backup, operations in reinforcement learning methods.

</details>

## Optimal Policies and Bellman Optimality Equations

Evaluating a given policy tells how good it is; the next question is which policy is best. Under a random policy, a state's value averages all actions, including bad ones, while an agent that behaves optimally works out what each action is worth and commits to the best. Optimal value functions capture this best achievable return, and they satisfy Bellman optimality equations in which the policy's average over actions becomes a maximum.

### Comparing Policies

One policy is better than or equal to another if it is at least as good in every state:

$$
\pi \ge \pi' \iff v_\pi(s) \ge v_{\pi'}(s) \text{ for all } s \in S
$$

- **Optimal policy:** there is always at least one policy that is better than or equal to all other policies; it is denoted $\pi_*$.
- **More than one optimal policy:** several policies can be optimal, and they all share the same optimal values.

:::tip[Think It Through]

**Prompt:** "$\pi \ge \pi'$" requires $v_\pi \ge v_{\pi'}$ in every state. Can two policies be such that neither is better than or equal to the other? If so, why does that not contradict the claim that an optimal policy always exists?

**Answer:** Yes. One policy can be better in some states and the other better in other states, so the relation only partially orders policies. This does not prevent an optimal policy from existing, because the best action can be chosen separately in each state: choosing well in one state never forces a worse choice in another, so a single policy can take the best action everywhere at once and be at least as good as every other policy in every state. The existence of an optimal policy rests on this state-by-state choice, not on how a policy changes during learning.

:::

#### Why Does an Optimal Policy Exist When Some Policies Cannot Be Compared?

Consider two states, X and Y, each with actions L and R, where every action gives a reward and ends the episode, so a state's value is the reward of the action chosen there.

| State | L gives | R gives |
| --- | --- | --- |
| X | 5 | 1 |
| Y | 2 | 8 |

The four deterministic policies are:

| Policy | Action in X | Action in Y | $v(X)$ | $v(Y)$ |
| --- | --- | --- | --- | --- |
| P1 | L | L | 5 | 2 |
| P2 | R | R | 1 | 8 |
| P3 | R | L | 1 | 2 |
| P\* | L | R | 5 | 8 |

- **Incomparable policies:** P1 is better in X ($5 > 1$) and P2 is better in Y ($8 > 2$), so neither is at least as good in every state.
- **An optimal policy anyway:** P\* takes the best action separately in each state and achieves the best value in both: it is at least as good as P1 ($5 \ge 5$, $8 \ge 2$), P2 ($5 \ge 1$, $8 \ge 8$), and P3 ($5 \ge 1$, $8 \ge 2$). Choosing L in X does not prevent choosing R in Y.

When states are connected, the same argument works by deciding the later state first. Suppose L in X instead gives 0 and moves to Y (with $\gamma = 1$), while R in X gives 3 and ends the episode. Y's best action is R, worth 8; then L in X is worth $0 + 8 = 8$, which beats 3. The policy choosing L in X and R in Y is best in both states. The Bellman optimality equation expresses exactly this: in each state it picks the best action assuming optimal behaviour afterwards.

### Optimal Value Functions

$$
v_*(s) = \max_{\pi} v_\pi(s), \qquad q_*(s, a) = \max_{\pi} q_\pi(s, a)
$$

$v_*(s)$ is the best expected return achievable from $s$ by any policy, and $q_*(s, a)$ is the best expected return after taking $a$ in $s$ and behaving optimally afterwards. One step of lookahead links them:

$$
q_*(s, a) = \mathbb{E}\big[R_{t+1} + \gamma\, v_*(S_{t+1}) \mid S_t = s,\, A_t = a\big]
$$

### Bellman Optimality Equation for v*

> The value of a state under an optimal policy must equal the expected return for the best action from that state.

$$
\begin{aligned}
v_*(s) &= \max_{a} q_{\pi_*}(s, a) \\
&= \max_a \mathbb{E}_{\pi_*}[G_t \mid S_t = s, A_t = a] \\
&= \max_a \mathbb{E}_{\pi_*}[R_{t+1} + \gamma G_{t+1} \mid S_t = s, A_t = a] \\
&= \max_a \mathbb{E}[R_{t+1} + \gamma\, v_*(S_{t+1}) \mid S_t = s, A_t = a] \\
&= \max_a \sum_{s', r} p(s', r \mid s, a)\big[r + \gamma\, v_*(s')\big]
\end{aligned}
$$

1. An optimal agent in $s$ takes the best action, so $v_*(s)$ is the largest action value.
2. The action value is an expected return.
3. The return splits into the immediate reward plus the discounted later return.
4. Behaving optimally from the next state onward is worth $v_*$ of that state.
5. The expectation is written out with the model dynamics.

The last form is the one to remember, because it lines up with the Bellman equation for $v_\pi$:

$$
v_\pi(s) = \sum_a \pi(a \mid s) \sum_{s', r} p(s', r \mid s, a)\,[r + \gamma v_\pi(s')] \quad\longrightarrow\quad v_*(s) = \max_a \sum_{s', r} p(s', r \mid s, a)\,[r + \gamma v_*(s')]
$$

The only change is that the policy's average over actions, $\sum_a \pi(a \mid s)$, becomes the choice of the best action, $\max_a$. The average over the model dynamics stays, because the agent chooses its action but not the outcome.

:::tip[Think It Through]

**Prompt:** In the exit grid with $\gamma = 0.1$ (East and West move one cell with reward 0; Exit gives 10 at a and 1 at e), $v_*(e) = 1$ and $v_*(c) = 0.1$. Write the Bellman optimality equation for $v_*(d)$, where the actions are West (to c) and East (to e), and compute it.

**Answer:** With deterministic moves, each action has a single outcome: $v_*(d) = \max\big(0 + 0.1\, v_*(c),\; 0 + 0.1\, v_*(e)\big) = \max(0.01, 0.1) = 0.1$, achieved by East.

:::

### Bellman Optimality Equation for q*

For action values, the first action is fixed, so there is no maximum at the start; the maximum appears at the next state, where the agent chooses optimally:

$$
q_*(s, a) = \mathbb{E}\Big[R_{t+1} + \gamma \max_{a'} q_*(S_{t+1}, a') \,\Big|\, S_t = s, A_t = a\Big] = \sum_{s', r} p(s', r \mid s, a)\Big[r + \gamma \max_{a'} q_*(s', a')\Big]
$$

For example, suppose taking up from $s$ deterministically gives reward $+10$ and lands in $s'$, where the four actions have optimal values 10, 11, 12, and 13. With $\gamma = 1$, $q_*(s, \text{up}) = 10 + \max(10, 11, 12, 13) = 23$. If up were noisy, for example going up with probability 0.9 and down with 0.1, the same calculation would be done for each outcome and averaged with those probabilities. Understanding this structure matters more than memorizing the different equivalent ways of writing it.

![Backup diagrams for the Bellman optimality equations](./attachments/drl-bellman-optimality-backup-diagrams.png)

*Backup diagrams for $v_*$ and $q_*$: the arcs labelled "max" mark the agent's choice points, where the best branch is taken instead of a policy-weighted average.*

- **$v_*$:** starting from state $s$, take the maximum over actions, then average over the outcomes of the chosen action.
- **$q_*$:** starting from the action node $(s, a)$, average over outcomes, then take the maximum over the next actions $a'$.

:::tip[Think It Through]

**Prompt:** Write $q_*(\text{low}, \text{search})$ for the recycling robot.

**Answer:** Searching from low has two outcomes, each followed by the best action in the state it leads to. Staying low (probability $\beta$) earns $r_{\text{search}}$, with the maximum over low's three actions; depletion and rescue (probability $1 - \beta$) earns $-3$ and leads to high, with the maximum over high's two actions:

$$
q_*(\text{low}, \text{search}) = \beta\Big[r_{\text{search}} + \gamma \max_{a' \in \{\text{search, wait, recharge}\}} q_*(\text{low}, a')\Big] + (1 - \beta)\Big[-3 + \gamma \max_{a' \in \{\text{search, wait}\}} q_*(\text{high}, a')\Big]
$$

:::

### From Optimal Values to an Optimal Policy

For each state, one or more actions achieve the maximum in the Bellman optimality equation, and any policy that assigns nonzero probability only to those actions is optimal.

- **From $v_*$:** a one-step lookahead, which requires the model dynamics, finds the best action: $\pi_*(s) = \arg\max_a \sum_{s', r} p(s', r \mid s, a)\,[r + \gamma v_*(s')]$. Any policy that is greedy with respect to $v_*$ is optimal. Greedy choices are usually short-sighted, but here they are safe because $v_*$ already accounts for all long-term consequences.
- **From $q_*$:** simply $\pi_*(s) = \arg\max_a q_*(s, a)$, with no lookahead and no knowledge of the dynamics needed.

### The Gridworld Solved Optimally

In the same 5×5 gridworld, with A leading to A′ with $+10$, B leading to B′ with $+5$, $-1$ for moving off the grid, and $\gamma = 0.9$, the optimal values are:

| | col 1 | col 2 | col 3 | col 4 | col 5 |
| --- | --- | --- | --- | --- | --- |
| row 1 | 22.0 | **24.4** (A) | 22.0 | **19.4** (B) | 17.5 |
| row 2 | 19.8 | 22.0 | 19.8 | 17.8 | 16.0 |
| row 3 | 17.8 | 19.8 | 17.8 | 16.0 (B′) | 14.4 |
| row 4 | 16.0 | 17.8 | 16.0 | 14.4 | 13.0 |
| row 5 | 14.4 | 16.0 (A′) | 14.4 | 13.0 | 11.7 |

![Gridworld optimal values and optimal policies](./attachments/drl-gridworld-optimal-values-policy.png)

*Optimal solution of the gridworld: the optimal state values and the optimal policies; where a cell shows several arrows, all of those actions are optimal.*

- **Higher values everywhere:** compared with the random policy (8.8 at A), the optimal values are much larger (24.4 at A), because the agent no longer bumps into walls at random and instead heads for A repeatedly.
- **Several optimal policies:** many cells have two arrows because both actions achieve the maximum, so more than one optimal policy exists.

The Bellman optimality equations form one equation per state, but the maximum makes them non-linear. For small finite MDPs they can, in principle, be solved exactly; in realistic problems such as video games, traffic networks, and robotics, the state space is too large to store and solve exactly, and the goal shifts from exact optimality to useful approximation.

:::tip[Think It Through]

**Prompt:** In the optimal gridworld, verify A = 24.4 given A′ = 16.0, and explain why the cell to the left of A has value 22.0.

**Answer:** Every action from A gives $+10$ and moves to A′, so $v_*(A) = 10 + 0.9(16.0) = 24.4$. The cell to the left of A is the top-left corner; comparing its actions:

| Action | Result | $r + \gamma v_*(s')$ |
| --- | --- | --- |
| North | Off the grid, $-1$, stays | $-1 + 0.9(22.0) = 18.8$ |
| West | Off the grid, $-1$, stays | $18.8$ |
| East | Into A, reward 0 | $0 + 0.9(24.4) = 21.96 \approx 22.0$ |
| South | To the cell worth 19.8 | $0 + 0.9(19.8) = 17.82$ |

East achieves the maximum, so the corner's value is A's value discounted once. The same pattern runs down column 2, where each value is 0.9 times the one above: 24.4, 22.0, 19.8, 17.8, 16.0.

:::

<details className="alert alert--success">
<summary>From Previous Question Papers</summary>

**Questions**

1. For the recycling robot transition diagram, write down the expression for $q_*(\text{high}, \text{search})$. *(Jul-2024 Mid-sem Q4(a), second part)*
2. Write the Bellman optimality equation for the given scenario, for example for every non-terminal state of a hospital-triage MDP, for a treatment-recommendation MDP, or for any cell $(i, j)$ of a deterministic grid world used for value iteration. *(Jun-2026 Mid-sem Regular Set 1 Q2(b); 2022-23 Mid-sem Makeup Q4(b); Jun-2025 Mid-sem Q2(a))*

**Answers**

1. $q_*(\text{high}, \text{search}) = \alpha\big[r_{\text{search}} + \gamma \max_{a'} q_*(\text{high}, a')\big] + (1 - \alpha)\big[r_{\text{search}} + \gamma \max_{a'} q_*(\text{low}, a')\big]$.
2. Start from $v_*(s) = \max_a \sum_{s', r} p(s', r \mid s, a)\,[r + \gamma v_*(s')]$ and adapt it to the scenario: name the actual actions inside the maximum, write each action's outcomes with their probabilities and rewards, and explain each term. For a deterministic grid, $V(i, j) = \max_a\,[r(i, j, a) + \gamma V(\text{next cell})]$. Expressions copied without adapting them to the scenario receive no credit, and using a sum where the maximum belongs loses marks.

</details>

<details className="alert alert--info">
<summary>Test Your Understanding</summary>

**Questions**

1. State $s$ has two actions and $\gamma = 0.9$. Action $a_1$ goes deterministically to $s_1$ with reward 2, where $v_*(s_1) = 10$. Action $a_2$ goes to $s_2$ with probability 0.5 (reward 0, $v_*(s_2) = 20$) or to $s_3$ with probability 0.5 (reward 1, $v_*(s_3) = 0$). Compute $v_*(s)$ and give the optimal action.
2. In state $s$, $q_*(s, \text{left}) = 4$, $q_*(s, \text{right}) = 7$, and $q_*(s, \text{stay}) = 7$. What is $v_*(s)$, and which policies at $s$ are optimal?
3. What single change turns the Bellman equation for $v_\pi$ into the Bellman optimality equation for $v_*$, and why does the averaging over $p(s', r \mid s, a)$ remain?

**Answers**

1. $a_1$: $2 + 0.9(10) = 11$; $a_2$: $0.5[0 + 0.9(20)] + 0.5[1 + 0.9(0)] = 9.5$. So $v_*(s) = 11$ and the optimal action is $a_1$: $a_2$ can reach the more valuable state, but only half the time.
2. $v_*(s) = \max(4, 7, 7) = 7$. Any policy that places probability only on right and stay is optimal, such as always right, always stay, or any mix of the two; placing any probability on left is not optimal. This is how several optimal policies can share one optimal value function.
3. The policy average $\sum_a \pi(a \mid s)$ is replaced by $\max_a$. The agent controls which action it takes, so an optimal agent chooses the best one instead of averaging, but it does not control the outcome of that action, so the expectation over the model dynamics remains.

</details>

## Value Iteration and the Race Car

The Bellman optimality equations say what the optimal values must satisfy, but each state's value depends on the unknown values of other states, and the maximum makes the system non-linear. Value iteration sidesteps this by starting from guessed values and applying the optimality equation repeatedly until the values stop changing, then reading off the optimal policy. A race car whose engine can overheat makes the procedure concrete, and solving its equations exactly for a guessed policy confirms the result.

### The Objective: an Optimal Policy

The aim is to compute a policy $\pi: S \to A$, in particular an optimal policy $\pi_*$ with maximum expected reward. Choosing actions by the immediate expected reward alone is not enough:

$$
\pi_*(s) = \arg\max_a \sum_{s'} P(s' \mid s, a)\, R(s, a, s')
$$

The agent must also optimize over the future, which adds the best expected return from the next state, $v_*(s') = \mathbb{E}_{\pi_*}[G \mid s']$, where $G$ is the observed sum of rewards:

$$
\pi_*(s) = \arg\max_a \sum_{s'} P(s' \mid s, a)\big(R(s, a, s') + v_*(s')\big)
$$

With discounting and the four-argument dynamics, this is the one-step lookahead on $v_*$ from the optimality equations.

#### How Does One-Step Lookahead on v* Give the Optimal Action?

A one-step lookahead imagines each action only one step ahead: for each action, it considers the possible immediate rewards and landing states, scores each outcome as reward plus the discounted value of the landing state, and averages over the outcomes. The action with the best score is chosen:

$$
\pi_*(s) = \arg\max_a \underbrace{\sum_{s', r} p(s', r \mid s, a)\big[r + \gamma\, v_*(s')\big]}_{q_*(s, a)}
$$

One step is enough because $v_*(s')$ already summarizes the best possible future from $s'$, the expected return assuming optimal behaviour from there on. All the long-term planning is packed into that number, so looking one step ahead and trusting $v_*$ is equivalent to looking all the way ahead. Looking at the immediate reward alone fails:

| Situation | Immediate reward only | One-step lookahead on $v_*$ |
| --- | --- | --- |
| Exit grid, state d, $\gamma = 0.1$ | West 0, East 0: a tie | West $0 + 0.1(0.1) = 0.01$, East $0 + 0.1(1) = 0.1$: East |
| Optimal gridworld, top-left corner | North $-1$, West $-1$, East 0, South 0: East and South tie | East $0 + 0.9(24.4) = 21.96$, South $0 + 0.9(19.8) = 17.82$: East |

The lookahead uses $p(s', r \mid s, a)$, so it requires the model; with $q_*$, the lookahead is already done, and the agent simply picks $\arg\max_a q_*(s, a)$.

### The Race Car MDP

A robot car wants to travel far and quickly. Driving fast earns double the reward but heats the engine.

![Race car MDP with Cool, Warm, and Overheated states](./attachments/drl-race-car-mdp.png)

*Race car MDP: states Cool, Warm, and Overheated; each arrow is labelled with its probability and reward.*

| State | Action | Outcomes (probability, reward) |
| --- | --- | --- |
| Cool | Slow | Cool (1.0, $+1$) |
| Cool | Fast | Cool (0.5, $+2$); Warm (0.5, $+2$) |
| Warm | Slow | Cool (0.5, $+1$); Warm (0.5, $+1$) |
| Warm | Fast | Overheated (1.0, $-10$) |

- **Overheated is terminal:** no action leaves it, so its value is always 0.
- **The $-10$ belongs to the arrow entering Overheated:** it is counted when evaluating Fast from Warm, not as a value of the Overheated state.
- **Intuitive strategy:** drive fast while cool, slow down when warm until cool again, and repeat.

🎯 **Exam hint:** the same MDP can be given as a transition table or as a transition diagram; both representations must be read comfortably.

The optimal value of Cool is wanted, but its equation contains the optimal values of Cool and Warm themselves:

$$
v_*(\text{Cool}) = \max\big(1 + \gamma\, v_*(\text{Cool}),\; 2 + \gamma[0.5\, v_*(\text{Cool}) + 0.5\, v_*(\text{Warm})]\big)
$$

Value iteration applies the optimality equation repeatedly, using the values from step $k$ on the right-hand side to compute new values for step $k + 1$:

$$
v_{k+1}(s) = \max_a \sum_{s', r} p(s', r \mid s, a)\big[r + \gamma\, v_k(s')\big]
$$

Starting with every value at 0 and $\gamma = 0.9$, Cool's two actions give Slow $1.0[1 + 0.9(0)] = 1$ and Fast $0.5[2 + 0.9(0)] + 0.5[2 + 0.9(0)] = 2$, so $V_1(\text{Cool}) = 2$.

:::tip[Think It Through]

**Prompt:** Starting from $V_0 = 0$ everywhere with $\gamma = 0.9$, compute $V_1(\text{Warm})$ and $V_1(\text{Overheated})$.

**Answer:** For Warm, Slow gives $0.5[1 + 0] + 0.5[1 + 0] = 1$ and Fast gives $-10$, so $V_1(\text{Warm}) = \max(1, -10) = 1$. Overheated has no outgoing actions, so nothing is updated and its value stays 0.

:::

:::tip[Think It Through]

**Prompt:** Why can $V^*(\text{Cool})$ not be calculated in one go from its formula, especially if there is no discount?

**Answer:** The right-hand side is a probability-weighted average over the states the car can reach, Cool and Warm, whose optimal values are not yet known; the equations are circular, since Cool depends on itself and on Warm, which depends back on both, and the maximum makes the system non-linear. Without a discount, driving Slow from Cool forever earns $+1$ every step, so the sum grows without bound. The remedy is to discount with $\gamma < 1$ and to iterate from guessed values, or to solve the equations exactly for a guessed policy and verify it.

:::

#### Why Does the Maximum Make the System Non-Linear?

In a linear equation, the unknowns are only multiplied by fixed numbers and added. With a policy fixed, such as Fast in Cool and Slow in Warm, each value equation is linear and can be solved by substitution or elimination:

$$
V_C = 2 + 0.45\,V_C + 0.45\,V_W, \qquad V_W = 1 + 0.45\,V_C + 0.45\,V_W
$$

The optimality equation instead contains a maximum whose winning branch depends on the very values being sought:

$$
V_C = \max\big(\underbrace{1 + 0.9\,V_C}_{\text{Slow}},\; \underbrace{2 + 0.45\,V_C + 0.45\,V_W}_{\text{Fast}}\big)
$$

The maximum switches between linear formulas at a point that depends on the unknowns, like the function $\max(x, 3)$, which is a line that bends at $x = 3$. For example, solving $x = \max(1 + 0.5x,\; 3)$ requires testing the branches: assuming the first gives $x = 2$, but $\max(1 + 1, 3) = 3 \ne 2$, so that assumption is inconsistent; assuming the second gives $x = 3$, and $\max(1 + 1.5, 3) = 3$ confirms it. Such systems are therefore handled either by guessing which branch wins in each state (a policy), solving the resulting linear system, and verifying that every chosen action is really the maximum, or by iterating the maximum update from guessed values, which is value iteration.

### Writing Each State–Action Value

With current estimates $V_C$, $V_W$, and $V_O = 0$ and $\gamma = 0.9$, each state–action pair has its own expression:

| Pair | Expression | Note |
| --- | --- | --- |
| Warm, Fast | $1[-10 + 0.9\,V_O] = -10$ | Deterministic outcome, so the probability is 1 |
| Warm, Slow | $0.5[1 + 0.9V_C] + 0.5[1 + 0.9V_W] = 1 + 0.9(0.5V_C + 0.5V_W)$ | Two outcomes with the same reward |
| Cool, Slow | $1 + 0.9\,V_C$ | Deterministic self-loop |
| Cool, Fast | $2 + 0.9(0.5V_C + 0.5V_W)$ | Two outcomes, each $+2$ |

Then $V(\text{Cool}) = \max\big(q(\text{Cool}, \text{Slow}), q(\text{Cool}, \text{Fast})\big)$ and $V(\text{Warm}) = \max\big(q(\text{Warm}, \text{Slow}), q(\text{Warm}, \text{Fast})\big)$, which moves from action-value expressions to state-value expressions. A deterministic outcome can be written in one line; otherwise the full form should be written first and then simplified, since shortened forms are only rearrangements of it.

### Value Iteration

Repeating the update from all-zero values gives:

![Value iteration on the race car MDP](./attachments/drl-race-car-value-iteration.png)

*Value iteration on the race car with $\gamma = 0.9$: each row of values is computed from the previous one.*

| $k$ | $V_k(\text{Cool})$ | $V_k(\text{Warm})$ | $V_k(\text{Overheated})$ |
| --- | --- | --- | --- |
| 0 | 0 | 0 | 0 |
| 1 | 2 | 1 | 0 |
| 2 | 3.35 | 2.35 | 0 |

There are two ways to keep track of values within an iteration:

- **Synchronous (two arrays):** every new value in iteration $k + 1$ uses only the values of iteration $k$; the table above uses this approach.
- **In-place (one array):** once a state's value is updated, later states in the same sweep use the new value immediately.

Both approaches work, and examination answers may accept either when the question does not specify.

![Value iteration algorithm](./attachments/drl-value-iteration-algorithm.png)

*The value iteration algorithm: repeated Bellman optimality updates until the largest change falls below a threshold, followed by extraction of a deterministic policy.*

```text
Initialize V(s) arbitrarily for all s (e.g., 0); V(terminal) = 0
Loop:
    Δ ← 0
    For each state s:
        v ← V(s)
        V(s) ← max_a Σ_{s',r} p(s',r|s,a) [ r + γ V(s') ]
        Δ ← max(Δ, |v − V(s)|)
until Δ < θ
Output a deterministic policy:
    π(s) = argmax_a Σ_{s',r} p(s',r|s,a) [ r + γ V(s') ]
```

- **$\Delta$** records the largest change in any state's value during a sweep. In the race car, $\Delta = 2$ in iteration 1 (Cool changes from 0 to 2) and $\Delta = 1.35$ in iteration 2. The loop continues until $\Delta$ falls below a small threshold $\theta$, such as 0.1, at which point the values have converged.
- **The output is a deterministic policy:** one best action per state, found by a one-step lookahead on the converged values. Terminal states need no action.

🎯 **Exam hint:** examination questions usually ask for a fixed number of iterations. In that case $\Delta$ need not be tracked; show a value table for each iteration and then answer what is asked.

⚠️ **Emphasized by instructor:** the purpose is not only to compute values; once the values converge, they must be used to generate the optimal policy. Without this final step the solution is incomplete.

:::tip[Think It Through]

**Prompt:** Verify $V_2(\text{Cool}) = 3.35$ and $V_2(\text{Warm}) = 2.35$ from $V_1 = (2, 1, 0)$, showing both actions for each state.

**Answer:** Cool: Slow $1 + 0.9(2) = 2.8$; Fast $0.5[2 + 0.9(2)] + 0.5[2 + 0.9(1)] = 1.9 + 1.45 = 3.35$; so $V_2(\text{Cool}) = 3.35$. Warm: Slow $0.5[1 + 0.9(2)] + 0.5[1 + 0.9(1)] = 1.4 + 0.95 = 2.35$; Fast $-10 + 0.9(0) = -10$; so $V_2(\text{Warm}) = 2.35$.

:::

#### How Is the Optimal Action Obtained From the Values?

Policy extraction uses the same calculation as the value update; only what is kept differs:

| | Value update | Policy extraction |
| --- | --- | --- |
| Compute | Each action's score $\sum p\,[r + \gamma V(s')]$ | The same scores |
| Keep | The largest number (max) | The action that gave it (argmax) |

Extracting the greedy policy from the first two rows of the iteration table:

| Values used | Cool: Slow | Cool: Fast | Warm: Slow | Warm: Fast | Greedy policy |
| --- | --- | --- | --- | --- | --- |
| $V_0 = (0, 0, 0)$ | 1 | 2 | 1 | $-10$ | Fast in Cool, Slow in Warm |
| $V_1 = (2, 1, 0)$ | 2.8 | 3.35 | 2.35 | $-10$ | Fast in Cool, Slow in Warm |

The winning scores from $V_1$, 3.35 and 2.35, are exactly $V_2$: the update keeps the number and the policy step keeps the action label. In practice, the values are iterated until they converge (or for the requested number of iterations), and the scoring is then done once with the final values, writing one action per state. Here the greedy action is the same at every row, but in general early policies can differ from the final one.

:::tip[Think It Through]

**Prompt:** Extract the greedy policy from $V_2 = (3.35, 2.35, 0)$, computing both actions' scores for Cool and Warm.

**Answer:** Cool: Slow $1 + 0.9(3.35) = 4.015$; Fast $0.5[2 + 0.9(3.35)] + 0.5[2 + 0.9(2.35)] = 2.5075 + 2.0575 = 4.565$; so $\pi(\text{Cool}) = \text{Fast}$. Warm: Slow $0.5[1 + 0.9(3.35)] + 0.5[1 + 0.9(2.35)] = 2.0075 + 1.5575 = 3.565$; Fast $-10$; so $\pi(\text{Warm}) = \text{Slow}$. Overheated needs no action. The policy matches the intuition: speed up when cool, slow down when warm.

:::

### Solving the Optimality Equations Exactly

The optimality equations can also be solved exactly by guessing a policy, solving the resulting linear equations, and verifying the guess.

1. **Guess a policy:** Fast in Cool and Slow in Warm. With the actions fixed, the maximum disappears:

$$
V_C = 2 + 0.9(0.5V_C + 0.5V_W), \qquad V_W = 1 + 0.9(0.5V_C + 0.5V_W)
$$

2. **Solve:** subtracting the equations cancels the identical bracketed terms, giving $V_C - V_W = 1$. Rearranging gives $0.55V_C - 0.45V_W = 2$ and $-0.45V_C + 0.55V_W = 1$; adding them gives $0.10(V_C + V_W) = 3$, so $V_C + V_W = 30$. Therefore $V_C = 15.5$ and $V_W = 14.5$.

3. **Verify that every chosen action is the maximum:**

| Pair | Substitution | $q_*$ |
| --- | --- | --- |
| Cool, Slow | $1 + 0.9(15.5)$ | 14.95 |
| Cool, Fast | $2 + 0.9[0.5(15.5) + 0.5(14.5)]$ | **15.5** |
| Warm, Slow | $1 + 0.9[0.5(15.5) + 0.5(14.5)]$ | **14.5** |
| Warm, Fast | $-10 + 0.9(0)$ | $-10$ |

Since $15.5 > 14.95$ and $14.5 > -10$, the guessed actions win in both states, so the guess is consistent:

$$
v_*(\text{Cool}) = 15.5, \quad v_*(\text{Warm}) = 14.5, \quad v_*(\text{Overheated}) = 0, \qquad \pi_*(\text{Cool}) = \text{Fast}, \quad \pi_*(\text{Warm}) = \text{Slow}
$$

In Cool, speeding up is best because its expected future return exceeds that of driving slowly; in Warm, slowing down avoids certain overheating. The choice comes from comparing expected returns, not immediate rewards alone.

Value iteration reaches the same answer gradually: its values (0, 2, 3.35, … for Cool and 0, 1, 2.35, … for Warm) keep climbing toward 15.5 and 14.5. Value iteration needs no guessed policy but takes many sweeps, while the exact method needs a correct guess and a check. Value iteration's greedy policy was already Fast in Cool and Slow in Warm at iteration 2, while its values were still far from their limits: the policy can settle long before the values converge.

:::tip[Think It Through]

**Prompt:** For the same race car with $\gamma = 0.5$ and the candidate policy Fast in Cool and Slow in Warm, (a) write and solve the linear equations for $V_C$ and $V_W$, and (b) compute all four $q_*$ values and decide whether the same actions remain optimal.

**Answer:** (a) $V_C = 2 + 0.25V_C + 0.25V_W$ and $V_W = 1 + 0.25V_C + 0.25V_W$. Subtracting gives $V_C - V_W = 1$; rearranging gives $0.75V_C - 0.25V_W = 2$ and $-0.25V_C + 0.75V_W = 1$, and adding gives $V_C + V_W = 6$. So $V_C = 3.5$ and $V_W = 2.5$. (b) With $0.5V_C + 0.5V_W = 3$: Cool–Slow $1 + 0.5(3.5) = 2.75$, Cool–Fast $2 + 0.5(3) = 3.5$, Warm–Slow $1 + 0.5(3) = 2.5$, Warm–Fast $-10$. The same actions remain optimal. Lowering $\gamma$ shrinks the values sharply (15.5 to 3.5 and 14.5 to 2.5) because future rewards count much less, but here the optimal actions do not change.

:::

:::tip[Think It Through]

**Prompt:** Suppose that after solving for a guessed policy, the verification found $q_*(\text{Cool}, \text{Slow}) > V_C$. What does that say about the guessed policy, and what should be done next?

**Answer:** The guess is inconsistent: under its own values, an action it did not choose scores higher, so the guessed policy is not optimal and the solved values are that policy's values, not $v_*$. The next step is to switch Cool's action to the better one, solve the linear equations again for the new policy, and verify again, repeating until no chosen action is beaten. For example, guessing Slow in both states gives $V_C = 1 + 0.9V_C$, so $V_C = 10$, and $V_W = 1 + 0.45V_C + 0.45V_W$, so $V_W = 10$; the check finds $q(\text{Cool}, \text{Fast}) = 2 + 0.9(0.5 \times 10 + 0.5 \times 10) = 11 > 10$, so Cool switches to Fast, giving the consistent policy with values 15.5 and 14.5.

:::

<details className="alert alert--success">
<summary>From Previous Question Papers</summary>

**Questions**

1. A wristband chooses Mode A or Mode B each hour in states resting, moderate, and high activity, with $\gamma = 0.1$. The dynamics are: Resting–A: Resting (1.0, $+1$); Resting–B: Moderate (0.4, $+2$), Resting (0.6, $+1$); Moderate–A: Moderate (0.6, $+1$), Resting (0.4, $+2$); Moderate–B: Moderate (0.4, $+1$), High (0.6, $+2$); High–A: Moderate (0.5, $+1$), High (0.5, $+1$); High–B: High (1.0, $+1$). Calculate the values of the states using one iteration of synchronous value iteration. *(Dec-2025 Mid-sem Q1(c))*
2. A recycling robot has states High (H), Medium (M), and Low (L) with actions Search and Wait: H–Search: H (0.7, $+3$), M (0.3, $-2$); H–Wait: H (1.0, $+1$); M–Search: H (0.4, $+2$), L (0.6, $-2$); M–Wait: M (1.0, 0); L–Search: H (0.3, $+4$), L (0.7, $-3$); L–Wait: L (1.0, $-1$). Perform one iteration of synchronous value iteration from $V_0 = 0$ with $\gamma = 0.9$, and derive the policy after iteration 1. *(Jun-2026 Mid-sem Regular Set 1 Q3)*
3. Write the value iteration algorithm. *(2025-26 Mid-sem Makeup Q4(b))*

**Answers**

1. Using $\max_a \sum p\,[r + \gamma V_0(s')]$ with $V_0 = 0$: Resting $= \max(1,\; 0.4(2) + 0.6(1)) = 1.4$; Moderate $= \max(0.6(1) + 0.4(2),\; 0.4(1) + 0.6(2)) = 1.6$; High $= \max(0.5(1) + 0.5(1),\; 1) = 1.0$.
2. H: Search $0.7(3) + 0.3(-2) = 1.5$, Wait 1.0, so $V_1(H) = 1.5$; M: Search $0.4(2) + 0.6(-2) = -0.4$, Wait 0, so $V_1(M) = 0$; L: Search $0.3(4) + 0.7(-3) = -0.9$, Wait $-1.0$, so $V_1(L) = -0.9$. The policy after iteration 1 is Search in H, Wait in M, and Search in L.
3. Initialize $V(s)$ arbitrarily (for example, 0) with $V(\text{terminal}) = 0$; repeat sweeps in which, for each state, $V(s) \leftarrow \max_a \sum_{s', r} p(s', r \mid s, a)\,[r + \gamma V(s')]$ and $\Delta \leftarrow \max(\Delta, |v - V(s)|)$, until $\Delta < \theta$; then output the deterministic policy $\pi(s) = \arg\max_a \sum_{s', r} p(s', r \mid s, a)\,[r + \gamma V(s')]$. Marks are awarded for initialization, the update, and the deterministic policy update.

</details>

<details className="alert alert--info">
<summary>Test Your Understanding</summary>

**Questions**

1. For the race car with $\gamma = 0.5$, run synchronous value iteration from $V_0 = (0, 0, 0)$: compute $V_1$ and $V_2$ for Cool and Warm, and extract the greedy policy from $V_2$.
2. With $\gamma = 0.9$ and in-place updating, Cool is updated first in iteration 1 (from 0 to 2), and then Warm is updated using the new Cool value. What is $V_1(\text{Warm})$, and how does it compare with the synchronous result?
3. What is $\Delta$ used for in the value iteration algorithm, and when can it be ignored in an examination?

**Answers**

1. $V_1$: Cool $\max(1, 2) = 2$, Warm $\max(1, -10) = 1$, Overheated 0. $V_2$: Cool–Slow $1 + 0.5(2) = 2$, Cool–Fast $0.5[2 + 0.5(2)] + 0.5[2 + 0.5(1)] = 2.75$, so Cool is 2.75; Warm–Slow $0.5[1 + 0.5(2)] + 0.5[1 + 0.5(1)] = 1.75$, Warm–Fast $-10$, so Warm is 1.75. From $V_2 = (2.75, 1.75, 0)$: Cool–Slow $1 + 0.5(2.75) = 2.375$ and Cool–Fast $2 + 0.5(0.5 \times 2.75 + 0.5 \times 1.75) = 3.125$, so Fast; Warm–Slow $1 + 0.5(2.25) = 2.125$ and Warm–Fast $-10$, so Slow.
2. Warm–Slow $= 0.5[1 + 0.9(2)] + 0.5[1 + 0.9(0)] = 1.4 + 0.5 = 1.9$ and Warm–Fast $= -10$, so $V_1(\text{Warm}) = 1.9$, compared with 1 in the synchronous version. In-place updating uses Cool's new value within the same sweep, so information spreads faster.
3. $\Delta$ is the largest change in any state's value during a sweep, used as the stopping test: the values are considered converged once $\Delta$ falls below the threshold $\theta$. When an examination asks for a fixed number of iterations, $\Delta$ need not be tracked.

</details>

## Module Summary

An MDP formalizes the full reinforcement learning problem, in which actions change the next state and therefore the rewards available later. Once the problem is specified as an MDP, values and optimal behavior can be computed from its dynamics.

- **Specifying the problem:** states, actions, rewards, and the model dynamics $p(s', r \mid s, a)$ describe the environment completely; the state must be Markov.
- **Defining the goal:** rewards state what to achieve, not how, and the agent maximizes the expected discounted return $G_t = R_{t+1} + \gamma G_{t+1}$.
- **Measuring behavior:** $v_\pi$ and $q_\pi$ give expected returns under a policy, and the Bellman equation links each value to the values of its successors.
- **Finding the best behavior:** the Bellman optimality equation replaces the policy's average over actions with a maximum; value iteration applies it repeatedly, and the optimal policy is extracted by a one-step lookahead.

```mermaid
flowchart TD
	I["Agent–environment interface"] --> M["MDP<br/>states, actions, rewards, dynamics p"]
	M --> R["Reward design and<br/>discounted return"]
	R --> P["Policy π"]
	P --> V["Value functions vπ and qπ"]
	V --> B["Bellman equation<br/>average over actions"]
	B --> O["Bellman optimality equation<br/>max over actions"]
	O --> VI["Value iteration"]
	VI --> PE["Optimal policy<br/>one-step lookahead"]
```

*From specifying an MDP to computing an optimal policy.*

## Quick Reference

### Definitions and Keywords

| Term | Definition |
| --- | --- |
| Agent | The learner and decision maker. |
| Environment | Everything outside the agent; it responds to actions with a new state and a reward. |
| Agent–environment boundary | The limit of the agent's absolute control, not of its knowledge; actuators, sensors, and the reward computation lie outside the agent. |
| State $S_t$ | The information on which the agent bases its choice at time $t$. |
| Action $A_t$ | The choice the agent makes at time $t$; the available set $A(s)$ can depend on the state. |
| Reward $R_{t+1}$ | The scalar signal returned with the next state after action $A_t$, defining the agent's goal. |
| Trajectory | The sequence $S_0, A_0, R_1, S_1, A_1, R_2, \dots$ produced by the interaction. |
| Three signals | Actions (choices), states (basis of choices), and rewards (goal), to which any goal-directed learning problem reduces. |
| Markov decision process (MDP) | The formal description of the full RL problem: states, actions, model dynamics, reward function, a start state, and possibly a terminal state. |
| Finite MDP | An MDP whose sets of states, actions, and rewards are finite. |
| Model dynamics $p(s', r \mid s, a)$ | The probability of landing in $s'$ with reward $r$ after taking $a$ in $s$; it completely specifies the environment. |
| State-transition probability $p(s' \mid s, a)$ | The probability of reaching $s'$, obtained by summing the dynamics over rewards. |
| Expected reward $r(s, a)$ | The average immediate reward of taking $a$ in $s$, before knowing the outcome. |
| Expected reward $r(s, a, s')$ | The average immediate reward of taking $a$ in $s$, given that the agent landed in $s'$. |
| Markov property | The next state and reward depend only on the current state and action, so the state must contain all past information relevant to the future. |
| Transition graph | A diagram of an MDP with state nodes (large circles), action nodes (small dots), and arcs labelled with probability and reward. |
| Reward hypothesis | Goals and purposes can be expressed as maximizing the expected value of the cumulative sum of a received scalar reward. |
| Reward design | Rewards must say what is to be achieved, not how; rewarding subgoals or activities invites unintended behaviour. |
| Return $G_t$ | The (possibly discounted) sum of rewards received after time $t$. |
| Episodic task | A task whose interaction breaks into episodes, each ending in a terminal state. |
| Continuing task | A task with no terminal state, so interaction can go on without limit. |
| Discount rate $\gamma$ | A number in $[0, 1]$ giving the present value of future rewards: a reward $k$ steps ahead is weighted by $\gamma^k$. |
| Myopic agent | An agent with $\gamma = 0$ that considers only the immediate reward. |
| Finite horizon | Terminating episodes after a fixed number of steps; it makes the best action depend on the time left. |
| Policy $\pi(a \mid s)$ | The probability of selecting action $a$ in state $s$. |
| Equiprobable random policy | A policy that gives every available action the same probability. |
| State-value function $v_\pi(s)$ | The expected return from state $s$ when following policy $\pi$. |
| Action-value function $q_\pi(s, a)$ | The expected return after taking $a$ in $s$ and following $\pi$ afterwards. |
| Bellman equation | A self-consistency equation expressing a value in terms of the values of successor states or state–action pairs. |
| Backup diagram | A diagram showing how value is transferred back to a state or state–action pair from its successors. |
| Policy ordering | $\pi \ge \pi'$ when $v_\pi(s) \ge v_{\pi'}(s)$ in every state; some pairs of policies are not comparable. |
| Optimal policy $\pi_*$ | A policy at least as good as every other policy in every state; more than one can exist. |
| Optimal value functions $v_*$, $q_*$ | The largest expected returns achievable from each state or state–action pair by any policy. |
| Bellman optimality equation | The Bellman equation with the policy's average over actions replaced by a maximum over actions. |
| Greedy policy | A policy that chooses an action with the highest value; greedy with respect to $v_*$ or $q_*$, it is optimal. |
| One-step lookahead | Scoring each action by its expected reward plus discounted value of the next state, and choosing the best. |
| Value iteration | Applying the Bellman optimality update to all states repeatedly from initial guesses until the values converge, then extracting a deterministic policy. |
| Sweep | One pass of updates over all states. |
| Synchronous update | An update in which every new value uses only the previous iteration's values. |
| In-place update | An update in which a state's new value is used immediately by later updates in the same sweep. |
| $\Delta$ and $\theta$ | $\Delta$ is the largest value change in a sweep; iteration stops when $\Delta$ falls below the small threshold $\theta$. |
| Policy extraction | Choosing, for each state, the action that maximizes the one-step lookahead on the final values. |

### Exam Formulas

**Model dynamics and normalization**

$$
p(s', r \mid s, a) = \Pr\{S_t = s', R_t = r \mid S_{t-1} = s, A_{t-1} = a\}, \qquad \sum_{s'} \sum_{r} p(s', r \mid s, a) = 1
$$

**State-transition probability**

$$
p(s' \mid s, a) = \sum_{r} p(s', r \mid s, a)
$$

**Expected reward for a state–action pair**

$$
r(s, a) = \sum_{r} r \sum_{s'} p(s', r \mid s, a) = \sum_{s'} p(s' \mid s, a)\, r(s, a, s')
$$

**Expected reward for a state–action–next-state triple**

$$
r(s, a, s') = \sum_{r} r\, \frac{p(s', r \mid s, a)}{p(s' \mid s, a)}
$$

**Episodic return**

$$
G_t = R_{t+1} + R_{t+2} + \dots + R_T
$$

**Discounted return**

$$
G_t = \sum_{k=0}^{\infty} \gamma^k R_{t+k+1}, \qquad 0 \le \gamma \le 1
$$

**Recursive return (with $G_T = 0$)**

$$
G_t = R_{t+1} + \gamma\, G_{t+1}
$$

**Constant reward and bounded returns ($\gamma < 1$)**

$$
R = c \text{ every step} \;\Rightarrow\; G_t = \frac{c}{1 - \gamma}, \qquad |G_t| \le \frac{R_{\max}}{1 - \gamma}
$$

**Adding a constant $c$ to every reward in a continuing task**

$$
v'_\pi(s) = v_\pi(s) + \frac{c}{1 - \gamma}
$$

**Pole balancing as a continuing task (failure after $K$ steps)**

$$
G_t = -\gamma^K
$$

**State-value and action-value functions**

$$
v_\pi(s) = \mathbb{E}_\pi[G_t \mid S_t = s], \qquad q_\pi(s, a) = \mathbb{E}_\pi[G_t \mid S_t = s, A_t = a]
$$

**State value from action values**

$$
v_\pi(s) = \sum_{a} \pi(a \mid s)\, q_\pi(s, a)
$$

**Action value from state values**

$$
q_\pi(s, a) = \sum_{s', r} p(s', r \mid s, a)\,\big[r + \gamma\, v_\pi(s')\big]
$$

**Bellman equation for $v_\pi$**

$$
v_\pi(s) = \sum_{a} \pi(a \mid s) \sum_{s', r} p(s', r \mid s, a)\,\big[r + \gamma\, v_\pi(s')\big]
$$

**Bellman equation for $q_\pi$**

$$
q_\pi(s, a) = \sum_{s', r} p(s', r \mid s, a)\Big[r + \gamma \sum_{a'} \pi(a' \mid s')\, q_\pi(s', a')\Big]
$$

**Policy ordering**

$$
\pi \ge \pi' \iff v_\pi(s) \ge v_{\pi'}(s) \;\; \forall s \in S
$$

**Optimal value functions**

$$
v_*(s) = \max_{\pi} v_\pi(s), \qquad q_*(s, a) = \max_{\pi} q_\pi(s, a), \qquad v_*(s) = \max_a q_*(s, a)
$$

**Bellman optimality equation for $v_*$**

$$
v_*(s) = \max_{a} \sum_{s', r} p(s', r \mid s, a)\,\big[r + \gamma\, v_*(s')\big]
$$

**Bellman optimality equation for $q_*$**

$$
q_*(s, a) = \sum_{s', r} p(s', r \mid s, a)\Big[r + \gamma \max_{a'} q_*(s', a')\Big]
$$

**Optimal policy from optimal values**

$$
\pi_*(s) = \arg\max_{a} \sum_{s', r} p(s', r \mid s, a)\,\big[r + \gamma\, v_*(s')\big] = \arg\max_{a} q_*(s, a)
$$

**Value iteration update**

$$
v_{k+1}(s) = \max_{a} \sum_{s', r} p(s', r \mid s, a)\,\big[r + \gamma\, v_k(s')\big]
$$

**Value iteration stopping test**

$$
\Delta = \max_{s} \big|v_{k+1}(s) - v_k(s)\big|, \qquad \text{stop when } \Delta < \theta
$$
