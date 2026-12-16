---
status: work-in-progress
ai_involvement: ai-summarized
---

This module turns from describing a reinforcement learning problem as an MDP to solving it. The first approach is dynamic programming (DP), which assumes that the complete model of a finite MDP is known and computes value functions and optimal policies by repeatedly applying the Bellman equations as update rules. Every DP method is built from the same operation, a one-step backup that recomputes a state's value from the possible outcomes of its actions and the stored values of the successor states. The later approaches in the module keep this idea while relaxing DP's assumptions, such as knowing the model.

## Dynamic Programming and the Bellman Backup

Dynamic programming (DP) is a family of algorithms for finding optimal policies when a complete model of a finite MDP is given, that is, when $p(s', r \mid s, a)$ is known for every state and action. DP uses the recursive Bellman relationships between state values to organize the search for good policies, and classical DP performs **expected updates**: it averages over every possible outcome using the model, rather than learning from individual sampled transitions. Because it needs a perfect model and heavy computation, classical DP is of limited direct use, but it is the foundation of everything that follows: later methods try to achieve the same effect with less computation and without a perfect model, by relaxing one assumption at a time.

⚠️ **Emphasized by instructor:** understanding dynamic programming thoroughly matters more than any other single topic at this stage, because every later method is presented as a change to one of DP's assumptions, starting with the question "what if there is no MDP?".

### MDP and Return Recap

An MDP describes sequential decision making with states, actions, rewards, and transition probabilities:

| Symbol | Meaning |
| --- | --- |
| $\mathcal{S}$, $\mathcal{A}(s)$ | The states, and the actions available in state $s$ |
| $p(s', r \mid s, a)$ | Joint probability of the next state and reward, given the state and action |
| $\pi(a \mid s)$ | Probability that the policy chooses action $a$ in state $s$ |
| $\gamma$ | Discount factor, with $G_t = R_{t+1} + \gamma G_{t+1}$ |

- **Markov property:** given the current state and action, the distribution of the next state and reward does not depend on earlier history. The state must therefore capture enough detail to make decisions from that moment on.
- **Return:** $G_t = R_{t+1} + \gamma R_{t+2} + \gamma^2 R_{t+3} + \cdots$.
- **$\gamma = 0$:** only the next reward matters.
- **Bounded return:** if $0 \le \gamma < 1$ and $|R_t| \le R_{\max}$, then $|G_t| \le R_{\max}/(1 - \gamma)$.
- **Undiscounted episodic return ($\gamma = 1$):** appropriate when termination and finite expected returns are ensured.
- **Finite horizon:** the optimal decision can depend on the time remaining, so time should be included in the state if necessary.

### Discounting: the Exit Grid

Five cells lie in a row, labelled $a$ to $e$. Only the Exit action earns a reward: 10 at $a$ and 1 at $e$. Every other move earns 0, exit is compulsory upon arrival, and the agent starts at $d$.

![Exit grid exercise with rewards 10 at a and 1 at e](./attachments/drl-dp-exit-grid-exercise.png)

*Exit grid: the numbers mark the reward for exiting at $a$ and $e$, not the values of those cells.*

| Direction | Reward sequence from $d$ | Return |
| --- | --- | --- |
| West | $d \to c$ (0), $c \to b$ (0), $b \to a$ (0), Exit (10) | $10\gamma^3$ |
| East | $d \to e$ (0), Exit (1) | $\gamma$ |

- **$\gamma = 1$:** $10 > 1$, so West is better; walking further costs nothing without discounting.
- **$\gamma = 0.1$:** $10(0.1)^3 = 0.01 < 0.1$, so East is better; a smaller reward obtained earlier beats a larger one obtained later.
- **Indifference:** for $\gamma > 0$, $10\gamma^3 = \gamma$ gives $\gamma = 1/\sqrt{10} \approx 0.3162$.
- **$\gamma = 0$:** both directions are worth 0, since the immediate reward is zero either way.

#### Why Is the Exponent γ³ and Not γ²?

The reward is earned only when the Exit action is executed, like a bell that rings only when it is pressed. Arriving at $a$ takes three moves, and exiting is a fourth step, so the 10 is the fourth reward and is discounted by $\gamma^3$. If instead a problem states that the reward is received on entering a cell (a terminal state worth 10 on arrival), no extra step is needed and the exponent drops by one, to $\gamma^2$.

🎯 **Exam hint:** read carefully whether a reward is given on entry to a state or on executing an action there; this detail decides between exponents such as $\gamma^2$ and $\gamma^3$ and can make an entire numerical answer wrong.

### Why Dynamic Programming?

A state's value could, in principle, be computed by recursion: expand every action from the current state, every outcome of each action, every action from each outcome, and so on, down to a horizon. This has two problems:

- **Repeated work:** the expansion revisits the same states again and again.
- **Non-termination:** in a continuing problem with cycles, a recursive search without a horizon need not terminate.

DP replaces recursion with iteration. It stores one value per state and repeatedly applies the Bellman equation to that table instead of expanding the whole tree:

- **Finite-horizon problems:** solve backward from the final time step.
- **Infinite-horizon discounted problems:** use fixed-point iteration, starting from an assumed set of values and improving them until they stop changing.

The same answer can be reached in three ways: by writing the Bellman equations as a system of linear equations and solving them, by full recursion, or by iterative DP updates. Iterative DP is the most practical, because at every intermediate step it holds a reasonable estimate of every state's value.

#### Why Does Plain Recursion Never Terminate?

Consider a corridor of cells T, 2, 3, 4, G, where T and G are terminals, entering T gives $-1$, entering G gives $+1$, all other rewards are 0, and $\gamma = 1$. Under a policy that moves Right with probability 0.9 and Left with probability 0.1 (moves are deterministic), the Bellman equations are:

$$
\begin{aligned}
V(2) &= 0.9\,[0 + V(3)] + 0.1\,[-1 + 0]\\
V(3) &= 0.9\,[0 + V(4)] + 0.1\,[0 + V(2)]\\
V(4) &= 0.9\,[+1 + 0] + 0.1\,[0 + V(3)]
\end{aligned}
$$

Computing $V(3)$ by recursion calls $V(4)$ and $V(2)$, and each of those calls $V(3)$ again, which calls $V(4)$ and $V(2)$ again, without end. The agent can bounce between cells forever with nonzero probability, so the equations are circular: $V(3)$ depends on itself through its neighbours, and with no horizon the recursion never reaches a base case. Cutting the recursion at a horizon $H$ does not help much: with about two branches per call, the tree has up to about $2^H$ calls (roughly a million for $H = 20$), most of which recompute the same three states.

DP never builds the tree. It keeps a table of just three numbers and, in each sweep, plugs the previous sweep's numbers into the right-hand sides to produce new ones:

| | Recursion | DP |
| --- | --- | --- |
| $V(3)$ needing $V(3)$ | Calls itself forever | Uses the previous sweep's stored number |
| Work for 20 steps of lookahead | Up to about $2^{20}$ calls | 20 sweeps $\times$ 3 backups $= 60$ |
| Repeated states | Recomputed every time they appear | Computed once per sweep |

Each sweep pushes reward information one step further back, so after $k$ sweeps from zero values the table accounts for $k$ steps of the future. The circular equations can also be solved directly as simultaneous linear equations.

### Bellman Equations as the Starting Point

The Bellman expectation equations give the value of following a specified policy $\pi$, where $v_\pi(s) = \mathbb{E}_\pi[G_t \mid S_t = s]$:

$$
q_\pi(s, a) = \sum_{s', r} p(s', r \mid s, a)\,\big[r + \gamma\, v_\pi(s')\big], \qquad v_\pi(s) = \sum_a \pi(a \mid s)\, q_\pi(s, a)
$$

The expectation includes both the policy's action probabilities and the environment's outcome probabilities.

The Bellman optimality equations give the values under optimal behaviour:

$$
v_*(s) = \max_a \sum_{s', r} p(s', r \mid s, a)\,\big[r + \gamma\, v_*(s')\big], \qquad q_*(s, a) = \sum_{s', r} p(s', r \mid s, a)\,\Big[r + \gamma \max_{a'} q_*(s', a')\Big]
$$

with $v_*(s) = \max_a q_*(s, a)$ for nonterminal states. The agent maximizes over the actions it controls, but the environment's outcomes are still averaged according to their probabilities.

![Backup diagrams for the Bellman expectation and optimality equations](./attachments/drl-dp-expectation-optimality-backups.png)

*Backup diagrams: open circles are states and filled dots are actions. The expectation backup weights the actions by $\pi(a \mid s)$; the optimality backup takes the maximum over actions. In both, each action's outcomes are weighted by their transition probabilities $p$ and carry rewards $r$.*

### Expected Backups: Applying the Brake

A moving car $s$ applies the brake $a$, with $\gamma = 0.9$. With probability 0.7 it stops (reward $+2$, reaching a state of value 0); with probability 0.3 it is still moving (reward $-1$, reaching a state of value $-2$):

![Brake action backup with two outcomes](./attachments/drl-dp-brake-backup-two-outcomes.png)

*One action with two outcomes; each branch is labelled (probability, reward).*

$$
Q_V(s, a) = \sum_{s', r} p(s', r \mid s, a)\,\big[r + \gamma V(s')\big] = 0.7[2 + 0.9(0)] + 0.3[-1 + 0.9(-2)] = 1.4 - 0.84 = 0.56
$$

The same action can have more outcomes. Here braking can stop the car within 2 seconds, stop it in 2 to 4 seconds, make it skid, or fail; the stopping states are terminal, and the probabilities, rewards, and value estimates are illustrative:

![Brake action backup with four outcomes](./attachments/drl-dp-brake-backup-four-outcomes.png)

*One action with four outcomes, each labelled (probability, reward) with the current value estimate of the state it leads to.*

| Outcome | $p$ | $r$ | $V(s')$ | $p\,[r + 0.9\,V(s')]$ |
| --- | --- | --- | --- | --- |
| Stop within 2 s | 0.60 | $+2$ | 0 | 1.20 |
| Stop in 2–4 s | 0.25 | $+1$ | 0 | 0.25 |
| Skids | 0.10 | $-5$ | $-4$ | $-0.86$ |
| Brake failure | 0.05 | $-10$ | $-10$ | $-0.95$ |
| **Total** | 1.00 | | | $-0.36$ |

Each branch contributes its probability times the immediate reward plus the discounted value of the resulting state, and the branches are summed.

🎯 **Exam hint:** the dynamics may be given either as a table or as a diagram like these. Check that the outcome probabilities of each action sum to 1; the meaning of each next state does not matter for the calculation, only its probability, reward, and current value.

#### What Is a One-Step Backup?

A one-step backup recomputes the value of one state, or one state–action pair, by looking exactly one transition ahead. For each action, it takes every possible outcome $(s', r)$ with its probability, scores the outcome as $r + \gamma V(s')$ using the value currently stored for $s'$, and sums the scores weighted by their probabilities; this is the action value $Q_V(s, a)$, as in the braking calculation. The state's action values are then combined and the result is written back into the table as the new $V(s)$:

| Backup | How the action values are combined | Used for |
| --- | --- | --- |
| Expectation backup | $V(s) \leftarrow \sum_a \pi(a \mid s)\, Q_V(s, a)$ | Evaluating a given policy |
| Optimality backup | $V(s) \leftarrow \max_a Q_V(s, a)$ | Finding optimal values |

It is called **one-step** because it never expands beyond the successor states: the stored value $V(s')$ stands in for everything that happens after the first transition, which is exactly what avoids the deep recursion. It is called a **backup** because value information flows backward, from the successor states to the state being updated. In the braking example, if braking were the only action available in $s$, both backups would give $V(s) \leftarrow 0.56$ in the two-outcome case. Policy evaluation, policy iteration, and value iteration all repeat this operation; they differ only in which backup they use and in which order and how often they apply it.

<details className="alert alert--success">
<summary>From Previous Question Papers</summary>

**Questions**

1. What information do you need about an RL problem to find out the optimal value function? *(Jul 2024 Mid-sem Regular Q3(c))*
2. Explain the characteristics of reinforcement learning problems for which a dynamic programming solution is appropriate. Provide any two examples of problems. *(Jan 2024 Mid-sem Regular Q4(c))*

**Answers**

1. The complete model of the finite MDP: the states, the actions available in each state, and the dynamics $p(s', r \mid s, a)$, that is, the transition probabilities and rewards for every state and action, together with the discount factor $\gamma$. With these, the Bellman optimality equation can be applied as an update until the values converge to $v_*$.
2. DP is appropriate when the problem is a finite MDP, its complete model $p(s', r \mid s, a)$ is known, and the state–action space is small enough to store one value per state and to update every state repeatedly. Examples include a gridworld or maze in which the move probabilities and rewards are fully specified, and a warehouse robot planning in a static, fully known layout (or using a known simulator). DP is not appropriate when the model is unknown or the state space is too large for a table of values.

</details>

<details className="alert alert--info">
<summary>Test Your Understanding</summary>

**Questions**

1. In the exit grid, suppose the reward is received on entering $a$ (10) or $e$ (1), with no Exit action. Starting from $d$ with $\gamma = 0.5$, which direction is better, and by how much?
2. Why can $v_*(s)$ not simply be found by recursively expanding every action and outcome in a continuing task with cycles? What does DP do instead, and what must be known for DP to work?

**Answers**

1. West reaches $a$ on its third move, so its return is $0 + 0.5(0) + 0.5^2(10) = 2.5$; East enters $e$ on its first move, so its return is 1. West is better, by $1.5$ (2.5 times East's return).
2. The maximum over actions is not the obstacle, since a recursion could take the best action at every level. The obstacles are that the recursion revisits the same states repeatedly and, in a continuing task with cycles and no horizon, never terminates. DP instead stores one value per state and repeatedly applies the Bellman equation as an update to that table (fixed-point iteration), using the stored successor values rather than expanding further, until the values stop changing. DP requires the complete model $p(s', r \mid s, a)$ of a finite MDP.

</details>

## Policy Evaluation and Improvement; Iterative Policy Evaluation

Solving an MDP with DP involves two tasks. Policy evaluation asks how good a fixed policy is, by computing its value for every state; policy improvement uses those values to choose better actions. Evaluation is done by turning the Bellman expectation equation into an update and sweeping it over the states until the values settle, which is the one-step expectation backup applied over and over. A corridor and a small gridworld show how values spread backward from the rewards, how the same environment gives very different values under different policies, and how the evaluated values point to a better policy.

### Evaluation and Improvement

```mermaid
flowchart LR
    P["Policy π"] -- "Evaluation: V → v_π" --> V["Value function V"]
    V -- "Improvement: π → greedy(V)" --> P
```

*The two DP tasks: evaluation makes $V$ consistent with the current policy; improvement makes the policy greedy with respect to the current $V$.*

- **Policy evaluation:** the policy $\pi$ is held fixed, and $V$ is made consistent with it, giving $v_\pi$.
- **Policy improvement:** the policy is made greedy with respect to the current $V$, $\pi \leftarrow \text{greedy}(V)$.
- **Policy iteration:** evaluate a policy, then improve it, repeating until the policy is stable.
- **Value iteration:** combines the two in a single optimality update per state.
- Evaluation and improvement need not run to completion before the other begins.

A person with a fixed way of behaving at the office, or a fixed style of playing chess, can first assess what that behaviour earns from each situation (evaluation), then adjust the behaviour toward the better situations (improvement), then reassess the new behaviour, and so on; the two activities repeat in a cycle.

### Iterative Policy Evaluation

The policy is fixed and its state values are estimated by using the Bellman expectation equation as an update rule:

$$
V_{k+1}(s) = \sum_a \pi(a \mid s) \sum_{s', r} p(s', r \mid s, a)\,\big[r + \gamma V_k(s')\big]
$$

- **Start:** $V_0(s)$ is arbitrary, often all zeros; terminal states always have value 0.
- **One synchronous sweep:** every new value is computed from the preceding sweep's values.
- **Repeat:** until the values are sufficiently stable.

The true value $v_\pi$ is a fixed point of this update: substituting $v_\pi$ on the right-hand side returns $v_\pi$, because it satisfies the Bellman equation.

#### Is Convergence Guaranteed?

Iterative policy evaluation converges to $v_\pi$ from any starting values, provided that $\gamma < 1$ or the policy is guaranteed to eventually terminate from every state. Finiteness of the state set alone is not enough.

- **When $\gamma < 1$:** the only difference between the new value computed from $V_k$ and the one computed from $v_\pi$ comes from the term $\gamma V_k(s')$, averaged over outcomes, so every sweep shrinks the largest error by at least the factor $\gamma$:

$$
\max_s \big|V_{k+1}(s) - v_\pi(s)\big| \le \gamma \max_s \big|V_k(s) - v_\pi(s)\big|
$$

  After $k$ sweeps the error is at most $\gamma^k$ times the initial error, which tends to 0 whatever the starting values were.
- **When $\gamma = 1$:** the shrinking factor is lost, and convergence relies on the policy reaching a terminal state with probability 1, so that contributions from the far future vanish.
- **When neither holds:** a policy that never terminates and keeps collecting nonzero rewards has unbounded values. For example, in a gridworld with reward $-1$ per step and $\gamma = 1$, a policy that keeps bumping into a wall gives values $-1, -2, -3, \dots$ that never settle.

In a one-state example, a car that always drives slowly while its engine is cool earns $+1$ per step and stays cool, so with $\gamma = 0.9$ its update is $V \leftarrow 1 + 0.9V$ and its true value is 10:

| Start | Values over sweeps | Error |
| --- | --- | --- |
| $V_0 = 0$ | $0, 1, 1.9, 2.71, \dots$ | $10, 9, 8.1, 7.29, \dots$ |
| $V_0 = 100$ | $100, 91, 82.9, \dots$ | $90, 81, 72.9, \dots$ |

The error is multiplied by 0.9 each sweep from either start; the starting point affects only how long convergence takes.

### The Corridor: Two Deterministic Policies

A corridor has cells T, 2, 3, 4, G. T and G are terminals: entering T gives $-1$ and entering G gives $+1$; all other rewards are 0. Actions move deterministically, $\gamma = 1$, and $V_0(2) = V_0(3) = V_0(4) = 0$. Unlike the exit grid, the rewards here are received on entry to the terminal cells.

![Corridor with two deterministic policies, always right and always left](./attachments/drl-dp-corridor-two-policies.png)

*The corridor with two fixed policies: $\pi_R$ always moves right and $\pi_L$ always moves left.*

With a deterministic policy and deterministic moves, each update reduces to $V_{k+1}(s) = r + V_k(\text{next cell})$. For example, $V^R_1(4) = +1 + V_0(G) = 1$ and $V^R_3(2) = 0 + V^R_2(3) = +1$:

| Sweep | $\pi_R$: $V(2), V(3), V(4)$ | $\pi_L$: $V(2), V(3), V(4)$ |
| --- | --- | --- |
| 0 | $0, 0, 0$ | $0, 0, 0$ |
| 1 | $0, 0, +1$ | $-1, 0, 0$ |
| 2 | $0, +1, +1$ | $-1, -1, 0$ |
| 3 | $+1, +1, +1$ | $-1, -1, -1$ |

The same environment gives every state $+1$ under one policy and $-1$ under the other. A state's value is not a property of the state alone; it depends on the behaviour followed from it. Being in a good environment is worth little if the way of acting in it is bad.

:::tip[Think It Through]

**Prompt:** Under $\pi_R$, why does it take exactly three sweeps before $V^R(2)$ becomes $+1$? What is each sweep doing to the information about the $+1$ reward?

**Answer:** Each sweep moves the reward information one cell backward from the terminal: the $+1$ for entering G reaches state 4 in sweep 1, state 3 in sweep 2, and state 2 in sweep 3. Each update looks only one step ahead, so information can travel only one step per sweep.

:::

### The Corridor: Two Stochastic Policies

The moves remain deterministic, but the policies now randomize the choice of action: $\pi_R$ chooses Right with probability 0.9 and Left with 0.1, and $\pi_L$ chooses Left with 0.9 and Right with 0.1. Rewards and $\gamma = 1$ are unchanged, both policies reach a terminal with probability one, and all values start at zero.

:::tip[Think It Through]

**Prompt:** Starting from all zeros with $\gamma = 1$, compute sweep 1 for $\pi_R$: $V_1(2)$, $V_1(3)$, and $V_1(4)$.

**Answer:** $V_1(2) = 0.9[0 + 0] + 0.1[-1 + 0] = -0.1$; $V_1(3) = 0.9[0 + 0] + 0.1[0 + 0] = 0$; $V_1(4) = 0.9[1 + 0] + 0.1[0 + 0] = 0.9$.

:::

| Sweep | $\pi_R$: $V(2), V(3), V(4)$ | $\pi_L$: $V(2), V(3), V(4)$ |
| --- | --- | --- |
| 1 | $-0.1, 0, 0.9$ | $-0.9, 0, 0.1$ |
| 2 | $-0.1, 0.8, 0.9$ | $-0.9, -0.8, 0.1$ |
| 3 | $0.62, 0.8, 0.98$ | $-0.98, -0.8, -0.62$ |
| 4 | $0.62, 0.944, 0.98$ | $-0.98, -0.944, -0.62$ |
| Converged | $0.77805, 0.97561, 0.99756$ | $-0.99756, -0.97561, -0.77805$ |

For example, under $\pi_R$:

$$
V_2(3) = 0.9(0.9) + 0.1(-0.1) = 0.8, \qquad V_3(2) = 0.9(0.8) - 0.1 = 0.62, \qquad V_4(3) = 0.9(0.98) + 0.1(0.62) = 0.944
$$

$\pi_L$ mirrors $\pi_R$ exactly, with the signs reversed and the cells in reverse order.

#### Why Do the End and Middle Values Change on Alternate Sweeps?

A cell's new value changes only if a value it reads changed in the previous sweep. States 2 and 4 read only state 3 (besides a terminal), and state 3 reads only states 2 and 4. Sweep 1 changes the end cells, which are next to the terminals; sweep 2 changes the middle cell, because the ends have just changed; sweep 3 changes the ends again, because the middle has just changed. The changes therefore alternate between the ends and the middle. This is a feature of this small corridor, not a general property.

### Exact Values From the Linear Equations

With $p = \pi(R \mid s)$, the converged values satisfy three simultaneous linear equations:

$$
V(2) = -(1 - p) + p\,V(3), \qquad V(3) = (1 - p)\,V(2) + p\,V(4), \qquad V(4) = (1 - p)\,V(3) + p
$$

For $\pi_R$ ($p = 0.9$), substituting the first and third equations into the second gives $V(3) = 0.1(-0.1 + 0.9V(3)) + 0.9(0.9 + 0.1V(3)) = 0.8 + 0.18V(3)$, so $V(3) = 0.8/0.82 = 0.97561$, $V(2) = -0.1 + 0.9(0.97561) = 0.77805$, and $V(4) = 0.9 + 0.1(0.97561) = 0.99756$. The sweeps approach these values gradually; the linear system gives them directly.

![Converged values of the two stochastic corridor policies and their linear equations](./attachments/drl-dp-corridor-stochastic-converged.png)

*Converged values of the two stochastic corridor policies and the linear equations they satisfy.*

### Using Evaluated Values to Change the Policy

Evaluation is a means to an end: once a policy's values are known, they show which action is better in each state. Starting from the "almost always left" policy $\pi_L$, evaluated to convergence, a greedy agent compares the actions using one step of reward plus the old values.

:::tip[Think It Through]

**Prompt:** Using the converged values of $\pi_L$, $V(2) = -0.99756$, $V(3) = -0.97561$, $V(4) = -0.77805$, with $\gamma = 1$ and terminals worth 0, compare Left and Right for one step in each of states 2, 3, and 4 (then following the old values). Which action would a greedy agent pick in each state?

**Answer:** Right in every state:

| State | Left | Right | Greedy |
| --- | --- | --- | --- |
| 2 | $-1 + V(T) = -1 + 0 = -1$ | $0 + V(3) = -0.97561$ | Right, narrowly |
| 3 | $0 + V(2) = -0.99756$ | $0 + V(4) = -0.77805$ | Right |
| 4 | $0 + V(3) = -0.97561$ | $+1 + V(G) = +1$ | Right |

State 2 is the trap: going Left lands in T, whose value (0) is higher than $V(3)$, so comparing successor values alone would wrongly choose Left. The $-1$ reward for entering T makes Left worse. Actions must be compared by $r + \gamma V(s')$, never by $V(s')$ alone. One evaluation followed by a greedy step turns "almost always left" into "always right".

:::

### The 4×4 Episodic Gridworld

In a 4×4 grid, the top-left and bottom-right corners are terminal states (T), and the other cells are numbered 1 to 14. The policy being evaluated is the equiprobable random policy, which chooses each of the four actions (up, down, left, right) with probability $1/4$. Every transition earns $-1$ until termination, an off-grid action leaves the state unchanged, $\gamma = 1$, $V(T) = 0$, and $V_0(s) = 0$.

![The 4×4 episodic gridworld](./attachments/drl-dp-4x4-gridworld.png)

*The 4×4 episodic gridworld evaluated under the equiprobable random policy.*

- **Sweep 1:** every nonterminal state becomes $V_1(s) = -1$, since every action costs $-1$ and all successor values are 0.
- **Sweep 2, state 1:** left reaches the terminal ($-1 + 0$); up stays in state 1, and right and down reach states 2 and 5, each giving $-1 + (-1) = -2$:

$$
V_2(1) = \tfrac{1}{4}\big[(-1) + (-2) + (-2) + (-2)\big] = -1.75
$$

- **Sweep 2, state 5:** all four successors are nonterminal, so $V_2(5) = -2$. After sweep 2, the cells next to a terminal (1, 4, 11, 14) have $-1.75$ and all others have $-2$.

![Gridworld values after sweep 2 and after convergence](./attachments/drl-dp-4x4-gridworld-evaluation.png)

*Values after sweep 2 and after convergence. The random policy itself has not changed; evaluation only measures it.*

:::tip[Think It Through]

**Prompt:** Why is each converged value the negative of the expected number of steps until termination under the random policy? And why is corner state 3 worse ($-22$) than its neighbour state 2 ($-20$)?

**Answer:** With a reward of $-1$ per step and $\gamma = 1$ (no discounting), an episode's return is exactly the negative of the number of steps it took, so the expected return is the negative of the expected number of steps. The values are large because a random walker wastes many steps, not because of discounting: state 1 is one move from a terminal yet has value $-14$. State 3 is 3 moves from either terminal while state 2 is 2 moves from the top-left terminal, and from the corner two of the four actions (up and right) bump into walls and waste a step, so the random walker takes longer on average to finish and its value is more negative.

:::

<details className="alert alert--success">
<summary>From Previous Question Papers</summary>

**Questions**

1. Two states G and W are evaluated under a fixed policy with $\gamma = 0.9$, where the policy's dynamics give $V(G) = 3 + 0.9[0.8V(G) + 0.2V(W)]$ and $V(W) = 1 + 0.9[0.5V(G) + 0.5V(W)]$. Write the Bellman expectation equations and perform two sweeps of iterative policy evaluation from zero values. *(Jun 2026 Mid-sem Regular Set 2 Q2; question inferred from the answer key)*
2. A 3-state MDP with states A, B, C follows the policy "always go Right", with deterministic transitions A→B (reward $+2$), B→C (reward $+3$), and C→C (reward $+1$, absorbing), $\gamma = 0.9$, and zero initial values. (a) Perform one step of policy evaluation. (b) After convergence, what is the analytical value of $V(B)$? *(Sample 1 practice bank §8)*

**Answers**

1. The equations are as given. Sweep 1: $V_1(G) = 3 + 0.9[0] = 3.00$ and $V_1(W) = 1 + 0.9[0] = 1.00$. Sweep 2: $V_2(G) = 3 + 0.9[0.8(3) + 0.2(1)] = 5.34$ and $V_2(W) = 1 + 0.9[0.5(3) + 0.5(1)] = 2.80$.
2. (a) $V(C) = 1 + 0.9(0) = 1$, $V(B) = 3 + 0.9(0) = 3$, $V(A) = 2 + 0.9(0) = 2$. (b) The absorbing state satisfies $V(C) = 1 + 0.9V(C)$, so $V(C) = 1/(1 - 0.9) = 10$, and $V(B) = 3 + 0.9(10) = 12$.

</details>

<details className="alert alert--info">
<summary>Test Your Understanding</summary>

**Questions**

1. A five-cell line has terminals at cells 1 and 5; entering cell 1 gives $-1$, entering cell 5 gives $+1$, all other rewards are 0, and moves are deterministic with $\gamma = 1$. Under the policy $\pi(L) = 0.8$, $\pi(R) = 0.2$, starting from zero values, compute the first two sweeps for states 2, 3, and 4.
2. The corridor uses $\gamma = 1$. Why does iterative policy evaluation still converge for $\pi_R$ there, and when would it fail to converge with $\gamma = 1$?

**Answers**

1. Sweep 1: $V(2) = 0.8(-1) + 0.2(0) = -0.8$, $V(3) = 0$, $V(4) = 0.8(0) + 0.2(1) = 0.2$, giving $(-0.8, 0, 0.2)$. Sweep 2: $V(2) = 0.8(-1) + 0.2(0) = -0.8$, $V(3) = 0.8(-0.8) + 0.2(0.2) = -0.6$, $V(4) = 0.8(0) + 0.2(1) = 0.2$, giving $(-0.8, -0.6, 0.2)$. The values are negative near the bad terminal because the policy moves toward it more often.
2. With $\gamma = 1$ there is no shrinking factor, so convergence relies on the policy reaching a terminal with probability 1; $\pi_R$ does, since every step has a positive chance of moving toward an end and the agent cannot stay in the corridor forever. A finite number of states alone does not guarantee convergence. It fails when a policy can loop forever while collecting nonzero rewards: for example, a policy that moves Right from state 2 and Left from state 3 bounces between them forever. In this corridor the in-between rewards are 0, so that looping policy's values happen to stay at 0, but if every move cost $-1$, as in the 4×4 gridworld, its values would become $-1, -2, -3, \dots$ without limit.

</details>

## Race-Car Policy Evaluation, Linear Equations, and the Algorithm

Policy evaluation applies just as well when the environment's outcomes are random. On the race car, evaluating two fixed policies shows how a policy can be compared with another before anything is improved. Because a fixed policy removes the maximum from the Bellman equations, they become ordinary linear equations, which can be solved exactly by hand for small problems or written once as a matrix equation. The sweeps are the iterative alternative to that exact solution, and they become a complete algorithm once a stopping rule is added.

### Evaluating Two Fixed Policies on the Race Car

A robot car can be Cool, Warm, or Overheated, and chooses between driving Slow and Fast. Driving fast earns more but heats the engine; Overheated is terminal with $V(O) = 0$, and $\gamma = 0.9$.

| State | Action | Successor (probability) | Reward |
| --- | --- | --- | --- |
| Cool | Slow | Cool (1) | $+1$ |
| Cool | Fast | Cool (0.5), Warm (0.5) | $+2$ |
| Warm | Slow | Cool (0.5), Warm (0.5) | $+1$ |
| Warm | Fast | Overheated (1) | $-10$ |

Two deterministic policies are evaluated: $\pi_A$ chooses Slow in both states, and $\pi_B$ chooses Fast in Cool and Slow in Warm. The action choice is deterministic, but the environment is stochastic: Cool + Fast and Warm + Slow each have two outcomes with probability 0.5. Both value functions start at zero, and each sweep uses only the previous sweep's values.

Fixing the policy removes the maximum, so each state has exactly one update expression:

$$
\begin{aligned}
\pi_A:\quad & V^A_{k+1}(C) = 1 + 0.9\,V^A_k(C), && V^A_{k+1}(W) = 0.5[1 + 0.9V^A_k(C)] + 0.5[1 + 0.9V^A_k(W)]\\
\pi_B:\quad & V^B_{k+1}(C) = 0.5[2 + 0.9V^B_k(C)] + 0.5[2 + 0.9V^B_k(W)], && V^B_{k+1}(W) = 0.5[1 + 0.9V^B_k(C)] + 0.5[1 + 0.9V^B_k(W)]
\end{aligned}
$$

Warm + Fast ($-10$) appears in neither, because neither policy chooses it: evaluation computes only the actions that the policy actually takes. For example, sweep 2 for $\pi_B$ in Cool is $0.5[2 + 0.9(2)] + 0.5[2 + 0.9(1)] = 1.9 + 1.45 = 3.35$, and sweep 3 for $\pi_A$ in Cool is $1 + 0.9(1.9) = 2.71$.

![Race-car MDP with two fixed policies and their values over sweeps](./attachments/drl-dp-race-car-policy-evaluation.png)

*The race-car MDP, the two fixed policies, and their values over sweeps $k$; both converge, and policy B has the higher value in both states.*

Evaluation alone already allows two policies to be compared: $\pi_B$ has the higher value in both states (15.5 and 14.5 against 10 and 10).

:::tip[Think It Through]

**Prompt:** Under $\pi_A$, $V^A(C)$ and $V^A(W)$ are identical at every sweep (1, 1.9, 2.71, …), even though Warm can drift back to Cool and Cool cannot reach Warm. Why are they equal?

**Answer:** Under $\pi_A$, every step earns exactly $+1$ from either state: Slow from Cool always gives $+1$, and Slow from Warm gives $+1$ whichever outcome occurs. Neither state ever terminates, so both produce the identical reward stream $1, 1, 1, \dots$. In update terms, if $V_k(C) = V_k(W) = x$, both updates give $1 + 0.9x$; they start equal at 0 and therefore stay equal at every sweep, not only in the long run. (Warm need not reach Cool: it can stay in Warm with probability 0.5.)

:::

### Exact Values by Solving the Equations

Instead of sweeping indefinitely, the Bellman equations of a fixed policy can be solved directly. For $\pi_B$, with $C_B = v_B(\text{Cool})$ and $W_B = v_B(\text{Warm})$:

$$
C_B = 2 + 0.45(C_B + W_B), \qquad W_B = 1 + 0.45(C_B + W_B)
$$

Subtracting the equations gives $C_B - W_B = 1$. Adding them gives $C_B + W_B = 3 + 0.9(C_B + W_B)$, so $0.1(C_B + W_B) = 3$ and $C_B + W_B = 30$. Therefore $C_B = 15.5$ and $W_B = 14.5$, the limit that the sweeps approach.

:::tip[Think It Through]

**Prompt:** Solve $\pi_A$'s two Bellman equations exactly to obtain $v_A(\text{Cool})$ and $v_A(\text{Warm})$.

**Answer:** $C_A = 1 + 0.9C_A$ gives $0.1C_A = 1$, so $C_A = 10$. Then $W_A = 0.5[1 + 0.9(10)] + 0.5[1 + 0.9W_A] = 5.5 + 0.45W_A$, so $0.55W_A = 5.5$ and $W_A = 10$. Both equal $1/(1 - 0.9) = 10$, the value of a discounted stream of $+1$ rewards.

:::

### Policy Evaluation as a Linear System

For a finite discounted MDP and a fixed policy $\pi$, the Bellman equations of all states can be written at once as one matrix equation:

$$
v_\pi = r_\pi + \gamma P_\pi v_\pi \quad\Longrightarrow\quad (I - \gamma P_\pi)\, v_\pi = r_\pi, \qquad P_\pi(s, s') = \sum_a \pi(a \mid s)\, p(s' \mid s, a)
$$

where $r_\pi$ is the vector of expected immediate rewards under $\pi$. The system can be solved directly, where dense direct solvers typically take $O(n^3)$ operations for $n$ states, or by repeated Bellman expectation backups (the sweeps), which can exploit sparsity because each state usually has only a few successors. A system of linear equations is distinct from a linear programming formulation of optimal control.

#### How Do the Bellman Equations Become a Matrix Equation, and How Is It Solved?

1. **Start from the Bellman equation.** For a fixed policy, $v_\pi(s) = \sum_a \pi(a \mid s) \sum_{s', r} p(s', r \mid s, a)\,[r + \gamma v_\pi(s')]$. Read from right to left: $r + \gamma v_\pi(s')$ scores one outcome (the reward plus the discounted value of where the agent lands); the inner sum averages over the environment's outcomes for action $a$; the outer sum averages over the actions that the policy might pick.
2. **Write it for each state.** Under $\pi_B$ the policy is deterministic, so the outer sum has one term. Cool chooses Fast, with two outcomes of reward $+2$ (to Cool or Warm, 0.5 each); Warm chooses Slow, with two outcomes of reward $+1$ (to Cool or Warm, 0.5 each):

$$
v(C) = 0.5[2 + 0.9\,v(C)] + 0.5[2 + 0.9\,v(W)], \qquad v(W) = 0.5[1 + 0.9\,v(C)] + 0.5[1 + 0.9\,v(W)]
$$

3. **Split each equation into a reward part and a next-value part.** Multiplying out the brackets gives

$$
v(C) = \underbrace{0.5(2) + 0.5(2)}_{=\,2} + 0.9\,[0.5\,v(C) + 0.5\,v(W)], \qquad v(W) = \underbrace{0.5(1) + 0.5(1)}_{=\,1} + 0.9\,[0.5\,v(C) + 0.5\,v(W)]
$$

   Each now has the form $v(s) = r_\pi(s) + \gamma \sum_{s'} P_\pi(s, s')\, v(s')$, where $r_\pi(s)$ is the expected reward for one step from $s$ under $\pi$ (here $r(C) = 2$, $r(W) = 1$), and $P_\pi(s, s')$ is the probability of moving from $s$ to $s'$ in one step under $\pi$ (here all four entries are 0.5). With a deterministic policy, $P_\pi$ is simply the chosen action's transition probabilities. Terminal states can be left out because their value is 0, so their columns contribute nothing.
4. **Stack into vectors and a matrix.** In the order (Cool, Warm), with rows of $P$ for the current state and columns for the next state:

$$
v = \begin{bmatrix} v(C) \\ v(W) \end{bmatrix}, \qquad r_B = \begin{bmatrix} 2 \\ 1 \end{bmatrix}, \qquad P_B = \begin{bmatrix} 0.5 & 0.5 \\ 0.5 & 0.5 \end{bmatrix}, \qquad P_B v = \begin{bmatrix} 0.5\,v(C) + 0.5\,v(W) \\ 0.5\,v(C) + 0.5\,v(W) \end{bmatrix}
$$

   Each row of $P_B v$ is the expected next value from that state, so both equations together are $v = r_B + \gamma P_B v$.
5. **Rearrange.** Writing $v = Iv$, with $I$ the identity matrix, gives $(I - \gamma P_B)\,v = r_B$:

$$
I - 0.9P_B = \begin{bmatrix} 0.55 & -0.45 \\ -0.45 & 0.55 \end{bmatrix}, \qquad\text{that is,}\qquad 0.55\,v(C) - 0.45\,v(W) = 2, \quad -0.45\,v(C) + 0.55\,v(W) = 1
$$

6. **Solve.** By elimination, adding the equations gives $0.1[v(C) + v(W)] = 3$, so $v(C) + v(W) = 30$, and subtracting gives $v(C) - v(W) = 1$; hence $v(C) = 15.5$ and $v(W) = 14.5$. Equivalently, using the 2×2 inverse $\begin{bmatrix} a & b \\ c & d \end{bmatrix}^{-1} = \frac{1}{ad - bc}\begin{bmatrix} d & -b \\ -c & a \end{bmatrix}$ with $ad - bc = 0.55^2 - 0.45^2 = 0.1$:

$$
v = \frac{1}{0.1}\begin{bmatrix} 0.55 & 0.45 \\ 0.45 & 0.55 \end{bmatrix}\begin{bmatrix} 2 \\ 1 \end{bmatrix} = 10\begin{bmatrix} 1.55 \\ 1.45 \end{bmatrix} = \begin{bmatrix} 15.5 \\ 14.5 \end{bmatrix}
$$

   Checking in the Cool equation, $2 + 0.9[0.5(15.5) + 0.5(14.5)] = 2 + 0.9(15) = 15.5$.
7. **Why sweeps are still needed.** With $n$ states, this is $n$ equations in $n$ unknowns, and a dense solve takes roughly $n^3$ operations: trivial for 2 states, infeasible for millions. Sweeps never solve the system; they repeatedly apply the right-hand side, which is cheap when each state has few successors.

:::tip[Think It Through]

**Prompt:** For $\pi_A$ (Slow in Cool, Slow in Warm), write $r_A$ and $P_A$, form $I - 0.9P_A$, and confirm that the solution is $(10, 10)$.

**Answer:** Slow from Cool always returns to Cool, and Slow from Warm goes to Cool or Warm with 0.5 each, with reward $+1$ in every case:

$$
r_A = \begin{bmatrix} 1 \\ 1 \end{bmatrix}, \qquad P_A = \begin{bmatrix} 1 & 0 \\ 0.5 & 0.5 \end{bmatrix}, \qquad I - 0.9P_A = \begin{bmatrix} 0.1 & 0 \\ -0.45 & 0.55 \end{bmatrix}
$$

The first row gives $0.1\,v(C) = 1$, so $v(C) = 10$; the second gives $-0.45(10) + 0.55\,v(W) = 1$, so $v(W) = 5.5/0.55 = 10$.

:::

### Writing the Linear Equations for a Gridworld Policy

The same construction applies to a gridworld. A 3×4 grid has cells $v_{xy}$, where $x$ is the column (1 to 4, left to right) and $y$ is the row (1 to 3, bottom to top). Cell (2,2) is a wall, and the exits are (4,3) with $+1$ and (4,2) with $-1$, so $v_{43} = +1$ and $v_{42} = -1$. A fixed policy is drawn as arrows. Movement is noisy: the intended move succeeds with probability 0.8, and with probability 0.1 each the agent slips to one of the two perpendicular directions; bumping into the edge or the wall leaves it in place. Every move earns $-0.1$ and $\gamma = 0.95$.

![Fixed gridworld policy and its value equations](./attachments/drl-dp-gridworld-policy-linear-equations.png)

*A fixed gridworld policy and its value equations: one linear equation per cell.*

At (1,1) the policy is Up: Up succeeds to (1,2) with 0.8, slipping right reaches (2,1) with 0.1, and slipping left goes off the grid and stays at (1,1) with 0.1. At (1,2) the policy is also Up: Up reaches (1,3) with 0.8, while slipping left (edge) and slipping right (wall) both stay put, a combined 0.2:

$$
v_{11} = 0.8(-0.1 + 0.95v_{12}) + 0.1(-0.1 + 0.95v_{21}) + 0.1(-0.1 + 0.95v_{11}), \qquad v_{12} = 0.8(-0.1 + 0.95v_{13}) + 0.2(-0.1 + 0.95v_{12})
$$

One such equation for each of the 11 cells gives 11 linear equations in 11 unknowns, which can be stacked as $(I - 0.95P_\pi)\,v = r_\pi$ and solved. Because the policy is fixed, there is no maximum, so the system is linear and can be solved exactly; it is a system of linear equations, not a linear program.

:::tip[Think It Through]

**Prompt:** In this grid, the policy at cell (2,1) is Right. Write its equation $v_{21} = \dots$.

**Answer:** Right succeeds to (3,1) with 0.8; slipping up hits the wall at (2,2) and slipping down goes off the grid, so both slips stay at (2,1), a combined 0.2:

$$
v_{21} = 0.8(-0.1 + 0.95v_{31}) + 0.2(-0.1 + 0.95v_{21})
$$

:::

### The Iterative Policy Evaluation Algorithm

The sweeps become an algorithm once a stopping rule is added:

![Iterative policy evaluation algorithm](./attachments/drl-dp-iterative-policy-evaluation-algorithm.png)

*Iterative policy evaluation with a single, in-place value array.*

- **$\Delta$:** the largest change in any single state's value during a sweep. For $\pi_B$'s synchronous sweeps it is 2, then 1.35, then 1.215, and it keeps shrinking.
- **$\theta$:** a small positive threshold, such as 0.01. Once even the largest change falls below it, no state is changing meaningfully, and the values are treated as converged.
- **In-place updating:** the algorithm keeps one array, so a value updated earlier in a sweep is used immediately by states updated later in the same sweep. The hand-worked sweeps above keep a separate array of the previous sweep's values (synchronous updating). Both converge to the same $v_\pi$; only the intermediate numbers differ.

#### Is This the Same as the Value Iteration Algorithm?

The skeleton is the same, but the update line is different, and so is what the algorithm computes:

| | Iterative policy evaluation | Value iteration |
| --- | --- | --- |
| Input | A policy $\pi$ to evaluate | No policy, only the MDP |
| Update | $V(s) \leftarrow \sum_a \pi(a \mid s) \sum_{s', r} p(s', r \mid s, a)\,[r + \gamma V(s')]$ | $V(s) \leftarrow \max_a \sum_{s', r} p(s', r \mid s, a)\,[r + \gamma V(s')]$ |
| Backup | Expectation backup: average over the policy's actions | Optimality backup: the best action |
| Converges to | $v_\pi$, the value of the given policy | $v_*$, the optimal value |
| Output | $V \approx v_\pi$ only | $V \approx v_*$ and a deterministic policy $\pi(s) = \arg\max_a \sum_{s', r} p(s', r \mid s, a)[r + \gamma V(s')]$ |
| Question answered | How good is this policy? (prediction) | What is the best policy? (control) |
| Shared parts | One in-place array; $\Delta$ as the largest change in a sweep; stop when $\Delta < \theta$ | Same |

On the race car from zero values, policy evaluation under $\pi_A$ updates Cool using Slow only, giving 1, whereas value iteration scores both actions and keeps $\max(1, 2) = 2$ because it is free to choose Fast. Policy evaluation alone never changes the policy; finding a better policy needs either an improvement step after evaluation (policy iteration) or the maximum built into every update (value iteration).

<details className="alert alert--success">
<summary>From Previous Question Papers</summary>

**Questions**

1. A robot can be in states S1, S2, or Terminal. From S1 with action A1, it goes to S2 with probability 0.8 and reward $+2$, or stays in S1 with probability 0.2 and reward 0; $\gamma = 0.9$. (a) Write the Bellman equation for $V^\pi(S1)$, assuming $\pi$ always chooses A1. (b) If $V(S2) = 5$ and $V(S1)$ is unknown, solve for $V(S1)$. *(Sample 1 practice bank §5)*

**Answers**

1. (a) $V^\pi(S1) = 0.8[2 + 0.9V(S2)] + 0.2[0 + 0.9V^\pi(S1)]$. (b) Substituting $V(S2) = 5$ gives $V(S1) = 5.2 + 0.18V(S1)$, so $0.82V(S1) = 5.2$ and $V(S1) = 5.2/0.82 \approx 6.34$.

</details>

<details className="alert alert--info">
<summary>Test Your Understanding</summary>

**Questions**

1. Run $\pi_B$'s first sweep in place, updating Cool first and then Warm, from zero values. What are $V(C)$, $V(W)$, and $\Delta$ after the sweep, and how do they compare with the synchronous result $(2, 1)$?
2. For the corridor policy $\pi_R$ (Right 0.9, Left 0.1, $\gamma = 1$, $-1$ for entering T, $+1$ for entering G), write $r_{\pi_R}$ and $P_{\pi_R}$ for states 2, 3, and 4, and check the converged values against the resulting linear system.

**Answers**

1. Cool is updated first from zeros: $V(C) = 0.5[2 + 0.9(0)] + 0.5[2 + 0.9(0)] = 2$. Warm then uses the new $V(C) = 2$: $V(W) = 0.5[1 + 0.9(2)] + 0.5[1 + 0.9(0)] = 1.4 + 0.5 = 1.9$. The changes are 2 and 1.9, so $\Delta = 2$. Warm is 1.9 instead of the synchronous 1, because it already uses Cool's improved value; information spreads faster in place, but both versions converge to $(15.5, 14.5)$.
2. Expected rewards: from 2, Left enters T with probability 0.1, so $r(2) = 0.1(-1) = -0.1$; from 3, neither move reaches a terminal, so $r(3) = 0$; from 4, Right enters G with probability 0.9, so $r(4) = 0.9(1) = 0.9$. Transitions among nonterminal states (columns 2, 3, 4), omitting moves into terminals because their value is 0:

$$
r_{\pi_R} = \begin{bmatrix} -0.1 \\ 0 \\ 0.9 \end{bmatrix}, \qquad P_{\pi_R} = \begin{bmatrix} 0 & 0.9 & 0 \\ 0.1 & 0 & 0.9 \\ 0 & 0.1 & 0 \end{bmatrix}, \qquad (I - P_{\pi_R})\,v = r_{\pi_R}: \begin{bmatrix} 1 & -0.9 & 0 \\ -0.1 & 1 & -0.9 \\ 0 & -0.1 & 1 \end{bmatrix} v = \begin{bmatrix} -0.1 \\ 0 \\ 0.9 \end{bmatrix}
$$

Rows 2 and 4 sum to less than 1 because the omitted probability leads to a terminal. The converged values $(0.77805, 0.97561, 0.99756)$ satisfy the system: for example, row 1 gives $0.77805 - 0.9(0.97561) = -0.1$ and row 3 gives $-0.1(0.97561) + 0.99756 = 0.9$.

</details>

## Policy Improvement and Policy Iteration

Evaluation says how good a policy is; improvement uses that knowledge to build a better one. For each state, every action is tried once and the old policy is followed afterwards, and the best-scoring action is kept. The policy improvement theorem guarantees that this greedy change can never make the policy worse, and if it changes nothing, the policy is already optimal. Alternating full evaluation with greedy improvement until the policy stops changing is policy iteration, which must terminate because a finite MDP has only finitely many deterministic policies. Its cost is dominated by the repeated evaluation sweeps, which motivates cheaper variants.

### Policy Improvement

Given the value function $v_\pi$ of a policy, an alternative action $a$ in state $s$ is assessed by taking it once and then following $\pi$. Its score is the action value:

$$
q_\pi(s, a) = \sum_{s', r} p(s', r \mid s, a)\,\big[r + \gamma v_\pi(s')\big], \qquad \pi'(s) \in \arg\max_a q_\pi(s, a)
$$

A greedy policy selects a maximizing action in each state; if several actions tie, any maximizing action is acceptable. Improvement moves greedily toward successors with higher value, but the comparison must use $r + \gamma V(s')$, never $V(s')$ alone, because the reward for reaching a state can outweigh its value.

In the 4×4 gridworld, the random policy's converged values are $v_\pi(1) = -14$, $v_\pi(2) = -20$, $v_\pi(5) = -18$, and $v_\pi(T) = 0$, with $-1$ per move and $\gamma = 1$. In state 1, Left reaches the terminal, Right reaches state 2, Up hits the edge and stays in state 1, and Down reaches state 5:

![One-step lookahead in state 1 of the 4×4 gridworld](./attachments/drl-dp-4x4-one-step-lookahead.png)

*One-step lookahead in state 1 of the 4×4 gridworld, using the random policy's values.*

| Action | Lands in | $q_\pi(1, a)$ |
| --- | --- | --- |
| Left | T | $-1 + 0 = -1$ |
| Right | 2 | $-1 - 20 = -21$ |
| Up | 1 (stays) | $-1 - 14 = -15$ |
| Down | 5 | $-1 - 18 = -19$ |

The greedy action is Left. The old policy chose all four actions with probability $1/4$, so its value is their average, $\frac{1}{4}(-1 - 21 - 15 - 19) = -14$, and choosing the single best action can only beat that average.

:::tip[Think It Through]

**Prompt:** In the converged 4×4 grid, $v_\pi(1) = -14$, $v_\pi(4) = -14$, $v_\pi(6) = -20$, and $v_\pi(9) = -20$. State 5 lies below 1, right of 4, left of 6, and above 9. Compute $q_\pi(5, a)$ for all four actions. What does the greedy policy do in state 5?

**Answer:** Left $-1 + v(4) = -15$, Right $-1 + v(6) = -21$, Up $-1 + v(1) = -15$, Down $-1 + v(9) = -21$. Left and Up tie for the maximum. A deterministic greedy policy may pick either one, since any maximizing action is acceptable; splitting probability between the two tied actions is also greedy, because only maximizing actions receive probability. In the policy iteration algorithm, if the current action is one of the tied maximizers, it is kept.

:::

### The Policy Improvement Theorem

![The policy improvement theorem](./attachments/drl-dp-policy-improvement-theorem.png)

*The policy improvement theorem for deterministic policies in a finite discounted MDP.*

If, for deterministic policies $\pi$ and $\pi'$,

$$
q_\pi\big(s, \pi'(s)\big) \ge v_\pi(s) \text{ for every } s, \qquad\text{then}\qquad v_{\pi'}(s) \ge v_\pi(s) \text{ for every } s.
$$

If taking the new action once and then following the old policy is at least as good as following the old policy, in every state, then following the new policy all the time is at least as good everywhere. The argument applies the condition repeatedly:

1. In state $s$, switching to $\pi'(s)$ for one step does not lose value: $v_\pi(s) \le q_\pi(s, \pi'(s))$.
2. That step lands in some $s'$, where the old plan would continue with $\pi$; the same inequality holds at $s'$, so switching there for one more step also does not lose value.
3. Applying this at every later state shows that using $\pi'$ at every step is no worse: $v_\pi(s) \le v_{\pi'}(s)$.

A greedy policy satisfies the condition automatically, because its action has the highest $q_\pi$ in each state, while $v_\pi(s)$ is a policy-weighted average of the $q_\pi$ values (and equals the $q_\pi$ of $\pi$'s own action when $\pi$ is deterministic). Greedy improvement therefore never makes a policy worse.

If the greedy policy is no better than the old one, so that $v_{\pi'} = v_\pi$, then every state satisfies

$$
v_\pi(s) = \max_a \sum_{s', r} p(s', r \mid s, a)\,\big[r + \gamma v_\pi(s')\big],
$$

which is the Bellman optimality equation, so $\pi$ is already optimal.

:::tip[Think It Through]

**Prompt:** After one improvement step from the random policy, is the new greedy policy guaranteed to be optimal? What exactly does the theorem guarantee, and what should be done next?

**Answer:** It is not guaranteed to be optimal; the theorem guarantees only that it is at least as good as the old policy in every state. The improvement step already updates every state at once; what is out of date is the value function, which still belongs to the old policy. The next step is to evaluate the new policy, improve again, and repeat until the policy stops changing, which is policy iteration.

:::

### Policy Iteration

Policy iteration chooses an initial policy, evaluates it to obtain $v_\pi$, improves it by selecting greedy actions with respect to $v_\pi$, and repeats evaluation and improvement until the policy is stable:

$$
\pi_0 \xrightarrow{\;E\;} v_{\pi_0} \xrightarrow{\;I\;} \pi_1 \xrightarrow{\;E\;} v_{\pi_1} \xrightarrow{\;I\;} \pi_2 \xrightarrow{\;E\;} \cdots \xrightarrow{\;I\;} \pi_* \xrightarrow{\;E\;} v_*
$$

where E is a full evaluation and I is a greedy improvement. The value functions never decrease from one round to the next.

![Policy iteration: repeated evaluation and greedy improvement](./attachments/drl-dp-policy-iteration-lead-deck.png)

*Policy iteration: repeated evaluation of a fixed policy and greedy improvement, with values that never decrease between rounds.*

![Policy iteration cycle: policy, evaluator, and new arrows](./attachments/drl-dp-policy-iteration-cycle-cartoon.png)

*The policy (a grid of arrows) is handed to an evaluator, whose values are used to produce new arrows; the cycle repeats.*

![The policy iteration algorithm](./attachments/drl-dp-policy-iteration-algorithm.png)

*The policy iteration algorithm, using iterative policy evaluation.*

- **Initialization:** arbitrary values and an arbitrary deterministic policy, one action $\pi(s) \in \mathcal{A}(s)$ per state.
- **Policy evaluation:** iterative policy evaluation of the current policy until $\Delta < \theta$. The policy is deterministic, so the sum over actions collapses to the chosen action $\pi(s)$. The loop updates in place, and each evaluation starts from the previous policy's values.
- **Policy improvement:** for every state, the action is replaced by the greedy action with respect to $V$. A flag, `policy-stable`, starts as true and is set to false if any state changes its action.
- **Termination:** if no state changed, the algorithm stops and returns $V \approx v_*$ and $\pi \approx \pi_*$; otherwise it returns to evaluation.
- **Ties:** the current action is kept if it is maximizing. Otherwise, two tied actions could keep swapping and `policy-stable` would never become true.

### Policy Iteration on the Race Car

With $\gamma = 0.9$, policy iteration on the race car (Cool, Warm, terminal Overheated; Slow and Fast as described earlier) starts from $\pi_0 = (\text{Slow}, \text{Slow})$, whose exact evaluation gives $v_{\pi_0} = (10, 10)$.

:::tip[Think It Through]

**Prompt:** Perform the improvement step from $v_{\pi_0} = (10, 10)$, computing $q(\text{Cool}, \text{Slow})$, $q(\text{Cool}, \text{Fast})$, $q(\text{Warm}, \text{Slow})$, and $q(\text{Warm}, \text{Fast})$ with $\gamma = 0.9$ and $V(O) = 0$. What is $\pi_1$, and is `policy-stable` true or false?

**Answer:** Every action in every state is scored with one step of lookahead on the old values:

| Pair | Lookahead | $q_{\pi_0}$ |
| --- | --- | --- |
| Cool, Slow | $1 + 0.9(10)$ | 10 |
| Cool, Fast | $0.5[2 + 0.9(10)] + 0.5[2 + 0.9(10)]$ | 11 |
| Warm, Slow | $0.5[1 + 0.9(10)] + 0.5[1 + 0.9(10)]$ | 10 |
| Warm, Fast | $-10 + 0.9(0)$ | $-10$ |

In Cool, Fast (11) beats Slow (10), so the action changes; in Warm, Slow (10) remains best. Hence $\pi_1 = (\text{Fast}, \text{Slow})$, and because Cool changed, `policy-stable` is false and the algorithm returns to evaluation.

:::

Evaluating $\pi_1$ exactly gives $v_{\pi_1} = (15.5, 14.5)$. The second improvement step finds no change:

| Pair | Lookahead | $q_{\pi_1}$ |
| --- | --- | --- |
| Cool, Slow | $1 + 0.9(15.5)$ | 14.95 |
| Cool, Fast | $2 + 0.9[0.5(15.5) + 0.5(14.5)]$ | **15.5** |
| Warm, Slow | $1 + 0.9[0.5(15.5) + 0.5(14.5)]$ | **14.5** |
| Warm, Fast | $-10$ | $-10$ |

The policy is stable, so $\pi_* = (\text{Fast}, \text{Slow})$ and $v_* = (15.5, 14.5)$, after two evaluations and two improvements. The winning action values equal $v_{\pi_1}$ itself: the policy is greedy with respect to its own values, which is the Bellman optimality condition.

### Convergence of Policy Iteration

![Convergence of exact policy iteration and its assumptions](./attachments/drl-dp-policy-iteration-convergence.png)

*Why exact policy iteration terminates with an optimal policy, and the assumptions behind the guarantee.*

- Exact policy evaluation followed by greedy improvement produces a sequence of value functions that never decrease.
- If the policy changes strictly (with consistent tie handling), at least one state strictly improves, so an earlier policy can never be revisited.
- A finite MDP has finitely many deterministic policies, so exact policy iteration terminates after finitely many improvements. For example, a three-cell grid A, B, C in which A and C allow only Exit and B allows Left or Right has $1 \times 2 \times 1 = 2$ deterministic policies.
- When the policy is greedy with respect to its own value function, it satisfies the Bellman optimality equation and is optimal.
- The guarantee assumes bounded rewards and $0 \le \gamma < 1$. Numerical evaluation with a finite tolerance gives an approximation, so a stable approximate policy is not by itself a proof of exact optimality.

:::tip[Think It Through]

**Prompt:** How many deterministic policies does the race car have? What is the maximum number of improvement steps policy iteration could take on it?

**Answer:** Two nonterminal states with two actions each give $2 \times 2 = 4$ deterministic policies (Overheated has no actions). Each improvement step that changes the policy produces a strictly better one, so no policy can appear twice: at most 4 distinct policies, which allows at most 3 changes plus 1 final improvement step that finds no change and confirms stability. The maximum is therefore 4 improvement steps (with 4 evaluations); the actual run needed only 2, because the first improvement jumped straight to the optimal policy.

:::

### Policy Iteration in Practice

![Practical costs and shortcuts in policy iteration](./attachments/drl-dp-policy-iteration-in-practice.png)

*Practical costs and shortcuts in policy iteration.*

- An evaluation sweep for a deterministic policy considers only the chosen action, while an improvement sweep compares all actions.
- Evaluating a policy accurately can require many sweeps, especially when $\gamma$ is near 1.
- Evaluation can be warm-started from the preceding policy's values rather than from zero.
- Full evaluation may be unnecessary once the greedy action choices have become reliable; alternating a short evaluation with an improvement is still a valid approach.
- For dense dynamics with $n$ states and $m$ actions per state, an evaluation sweep costs roughly $O(n^2)$ and an improvement sweep roughly $O(mn^2)$. A full evaluation of $K$ sweeps costs roughly $O(Kn^2)$, and $K$ can be large.

#### How Much Does Policy Iteration Cost, and Why?

The unit of work is one term $p\,[r + \gamma V(s')]$, one outcome of one action, and the cost of a sweep is the number of such terms.

- **One evaluation sweep, about $n^2$:** each of the $n$ states is backed up once using only the policy's action, and with dense dynamics that action can lead to any of the $n$ states, giving $n \times 1 \times n = n^2$ terms.
- **One improvement sweep, about $mn^2$:** every state compares all $m$ actions, each with up to $n$ outcomes, giving $n \times m \times n = mn^2$ terms.

On the race car the dynamics are sparse, since each action reaches at most two states:

| Sweep | Terms computed | Count |
| --- | --- | --- |
| Evaluating $\pi_1$ (Fast in Cool, Slow in Warm) | Cool–Fast 2 outcomes; Warm–Slow 2 outcomes | 4 |
| Improvement | Cool–Slow 1, Cool–Fast 2, Warm–Slow 2, Warm–Fast 1 | 6 |

With dense dynamics over its three states, these would be $3 \times 3 = 9$ and $2 \times 9 = 18$ terms. For a dense MDP with $n = 1000$ and $m = 4$, one evaluation sweep costs $10^6$ terms, one improvement sweep $4 \times 10^6$, and a full evaluation of $K = 100$ sweeps $10^8$. The evaluation loop dominates, because the number of evaluation sweeps $K$ is usually much larger than the number of actions $m$.

$K$ is large when $\gamma$ is near 1 because each sweep shrinks the error by at least the factor $\gamma$. Reducing the error by a factor of 1000 requires $\gamma^K \le 1/1000$, that is, $K \ge \ln 1000 / \ln(1/\gamma)$:

| $\gamma$ | Sweeps needed |
| --- | --- |
| 0.9 | about 66 |
| 0.99 | about 687 |

The two shortcuts can be seen on the race car:

- **Warm start:** evaluating $\pi_1$ (true values $(15.5, 14.5)$) from $\pi_0$'s values $(10, 10)$ instead of zeros reduces the initial error from 15.5 to 5.5, so reaching an error below 0.01 takes about 60 sweeps instead of about 70.
- **Stopping evaluation early:** evaluating $\pi_0 = (\text{Slow}, \text{Slow})$ for a single sweep from zeros gives $V = (1, 1)$. Improving immediately gives Cool: Slow $1 + 0.9(1) = 1.9$ against Fast $2 + 0.9(1) = 2.9$, so Fast; Warm: Slow $1.9$ against Fast $-10$, so Slow. This is the same $\pi_1 = (\text{Fast}, \text{Slow})$ that a full evaluation (about 70 sweeps to approach $(10, 10)$) produced. The ranking of the actions settled long before the values did.

<details className="alert alert--success">
<summary>From Previous Question Papers</summary>

**Questions**

1. Write the pseudocode for policy iteration (a high-level algorithm using state or action values). *(2022-23 Mid-sem Makeup Q6(a); Jan 2024 Mid-sem Regular Q4(b); Jun 2026 Mid-sem Makeup Set 2 Q3(a); Sample 2 practice bank Q8(c))*
2. Comment on the convergence guarantee of policy iteration. *(2022-23 Mid-sem Makeup Q6(c); Sample 2 practice bank Q8(c))*
3. What do you perform in policy evaluation and policy improvement? How are they useful in estimating the optimal policy? *(Jan 2024 Mid-sem Regular Q4(a))*
4. A board game has states S1, S2, S3 with actions Roll and Wait. Wait is a self-loop with reward 0; Roll gives S1: rewards $+1$ or $-3$, S2: $+10$ or $-20$, S3: $+3$ or $-1$, each with probability 0.5. Starting from $\pi_0$ = all Wait, $V_0 = 0$, $\gamma = 0.5$, perform one step of policy iteration. *(Jun 2026 Mid-sem Makeup Set 2 Q3(b))*
5. States X and Y; initial policy $\pi_0$ always takes a1. From X: a1 → Y ($+1$), a2 → Y ($+4$); from Y: a1 → X ($+2$), a2 → X ($+1$); deterministic, $\gamma = 0.5$. (a) Evaluate $V^{\pi_0}(X)$ and $V^{\pi_0}(Y)$. (b) Perform one policy improvement step. Does the policy change? *(Sample 1 practice bank §9)*
6. A delivery drone has fuel states Full (F), Half (H), and Low (L), with actions Continue (C) and Return (R) and $\gamma = 0.9$: F+C → F (0.6, $+3$), H (0.4, $+3$); F+R → F (1.0, $-1$); H+C → H (0.5, $+3$), L (0.5, $+3$); H+R → F (1.0, $-2$); L+C → L (1.0, $-5$); L+R → H (1.0, $-4$). With $\pi_0$ = Continue at F and H, Return at L, and $V^0(F) = 8$, $V^0(H) = 4$, $V^0(L) = -8$, determine the improved policy at H by computing $Q^{\pi_0}(H, C)$ and $Q^{\pi_0}(H, R)$. *(Sample 2 practice bank Q2(b))*
7. A warehouse robot has battery states Low (L), Medium (M), and High (H), with actions Continue (C) and Recharge (R) and $\gamma = 0.9$: H+C → H (0.7, $+2$), M (0.3, $+2$); H+R → H (1.0, $-1$); M+C → M (0.6, $+1$), L (0.4, $+1$); M+R → H (1.0, $-2$); L+C → L (1.0, $-5$); L+R → M (1.0, $-3$). With $V_0(L) = -10$, $V_0(M) = 5$, $V_0(H) = 8$ and $\pi_0(C \mid M) = 1$, compute $Q^{\pi_0}(M, C)$ and $Q^{\pi_0}(M, R)$. Should the policy at M change? *(Endsem Regular, undated, Q2(b))*
8. A delivery drone has states Charged (C) and Low-Battery (L) with actions Deliver (D) and Return (R), $\gamma = 0.9$: C+D → C (0.7, $+5$), L (0.3, $+5$); C+R → C (1.0, $-1$); L+D → L (1.0, $-3$); L+R → C (1.0, $-2$). The initial policy is D at C and R at L. (a) Perform one full sweep of policy evaluation from zero values. (b) Using these values, compute all four Q-values, state $\pi_1$, and explain whether policy improvement guarantees $\pi_1 \ge \pi_0$. *(Sample 2 practice bank Q8(a)(b))*
9. A smart building has states Cold (C), Comfortable (Co), and Hot (H), with actions Heat (He) and Cool (Cl) and $\gamma = 0.9$: C+He → Co (0.9, $+3$), C (0.1, 0); C+Cl → C (1.0, $-2$); Co+He → H (0.4, $+1$), Co (0.6, $+2$); Co+Cl → C (0.3, $-1$), Co (0.7, $+4$); H+He → H (1.0, $-4$); H+Cl → Co (1.0, $+1$). The initial policy heats in C and Co and cools in H, with $V_0 = 0$. (a) Perform one step of policy evaluation. (b) Compute $Q_{\pi_0}(\text{Co}, \text{He})$ and $Q_{\pi_0}(\text{Co}, \text{Cl})$. Should the policy change at Co? *(Sample 3 practice bank Q4(a)(b))*
10. A smart grid has states Low-Demand (LD), Peak-Demand (PD), and Critical (CR), $\gamma = 0.8$, current estimates $V(LD) = 3$, $V(PD) = 5$, $V(CR) = -2$, and the current policy chooses Normal (N) at PD. With PD+N → PD (0.5, $+1$), CR (0.5, $-2$) and PD+Boost (B) → LD (0.6, $+4$), PD (0.4, $+2$), determine whether the policy should change at PD by computing $Q_\pi(PD, N)$ and $Q_\pi(PD, B)$. *(Sample 3 practice bank Q16(b))*
11. An autonomous taxi at location A can take a1 to B or a2 to C deterministically, each with immediate reward 5, with $V(B) = 10$, $V(C) = 4$, and $\gamma = 0.9$. Compute the action values of a1 and a2 and state which action the greedy rule chooses. *(Sep 2025 Compre Makeup Q2(c))*

**Answers**

1. Initialize $V(s)$ and a deterministic $\pi(s)$ arbitrarily. Policy evaluation: repeat sweeps of $V(s) \leftarrow \sum_{s', r} p(s', r \mid s, \pi(s))[r + \gamma V(s')]$, tracking $\Delta \leftarrow \max(\Delta, |v - V(s)|)$, until $\Delta < \theta$. Policy improvement: set policy-stable to true; for each $s$, store the old action, set $\pi(s) \leftarrow \arg\max_a \sum_{s', r} p(s', r \mid s, a)[r + \gamma V(s')]$, and set policy-stable to false if the action changed. If policy-stable, return $V \approx v_*$ and $\pi \approx \pi_*$; otherwise return to evaluation.
2. For any finite MDP, policy iteration converges to an optimal policy and the optimal value function in a finite number of iterations: each change strictly improves the policy, so no policy repeats, and there are only $|\mathcal{A}|^{|\mathcal{S}|}$ deterministic policies.
3. Policy evaluation computes $v_\pi$ for a fixed policy $\pi$ by repeated Bellman expectation backups. Policy improvement constructs $\pi'(s) = \arg\max_a q_\pi(s, a)$, which by the policy improvement theorem satisfies $v_{\pi'}(s) \ge v_\pi(s)$ for all $s$. Alternating them until the policy no longer changes yields a policy that satisfies the Bellman optimality equation, that is, an optimal policy.
4. Evaluating all-Wait gives 0 in every state. Improvement with these values: $Q(S1, \text{Roll}) = 0.5(1) + 0.5(-3) = -1$, $Q(S2, \text{Roll}) = 0.5(10) + 0.5(-20) = -5$, $Q(S3, \text{Roll}) = 0.5(3) + 0.5(-1) = 1$, against 0 for Wait. So $\pi_1 = (\text{Wait}, \text{Wait}, \text{Roll})$, and the policy is not yet stable.
5. (a) $V(X) = 1 + 0.5V(Y)$ and $V(Y) = 2 + 0.5V(X)$, so $V(X) = 8/3 \approx 2.67$ and $V(Y) = 10/3 \approx 3.33$. (b) $Q(X, a2) = 4 + 0.5(3.33) = 5.67 > Q(X, a1) = 2.67$, so X switches to a2; $Q(Y, a2) = 1 + 0.5(2.67) = 2.33 < Q(Y, a1) = 3.33$, so Y keeps a1. The policy changes.
6. $Q(H, C) = 0.5[3 + 0.9(4)] + 0.5[3 + 0.9(-8)] = 3.3 - 2.1 = 1.2$; $Q(H, R) = -2 + 0.9(8) = 5.2$. The policy changes at H to Return: $\pi_1(R \mid H) = 1$.
7. $Q(M, C) = 0.6[1 + 0.9(5)] + 0.4[1 + 0.9(-10)] = 3.3 - 3.2 = 0.1$; $Q(M, R) = -2 + 0.9(8) = 5.2$. The policy changes at M to Recharge: $\pi_1(R \mid M) = 1$.
8. (a) $V^1(C) = 0.7(5) + 0.3(5) = 5.0$ and $V^1(L) = -2.0$. (b) $Q(C, D) = 0.7[5 + 0.9(5)] + 0.3[5 + 0.9(-2)] = 7.61$, $Q(C, R) = -1 + 0.9(5) = 3.5$, $Q(L, D) = -3 + 0.9(-2) = -4.8$, $Q(L, R) = -2 + 0.9(5) = 2.5$, so $\pi_1 = \pi_0$ (Deliver at C, Return at L). Improvement guarantees $\pi_1 \ge \pi_0$ by the policy improvement theorem, since the greedy action is chosen in every state.
9. (a) $V_1(C) = 0.9(3) + 0.1(0) = 2.7$, $V_1(\text{Co}) = 0.4(1) + 0.6(2) = 1.6$, $V_1(H) = 1.0$. (b) $Q(\text{Co}, \text{He}) = 0.4[1 + 0.9(1.0)] + 0.6[2 + 0.9(1.6)] = 2.824$ and $Q(\text{Co}, \text{Cl}) = 0.3[-1 + 0.9(2.7)] + 0.7[4 + 0.9(1.6)] = 4.237$. The policy changes at Co to Cool.
10. $Q(PD, N) = 0.5[1 + 0.8(5)] + 0.5[-2 + 0.8(-2)] = 2.5 - 1.8 = 0.7$; $Q(PD, B) = 0.6[4 + 0.8(3)] + 0.4[2 + 0.8(5)] = 3.84 + 2.4 = 6.24$. The policy changes at PD to Boost.
11. $Q(A, a1) = 5 + 0.9(10) = 14$ and $Q(A, a2) = 5 + 0.9(4) = 8.6$, so the greedy rule chooses a1.

</details>

<details className="alert alert--info">
<summary>Test Your Understanding</summary>

**Questions**

1. Run full policy iteration on the race car with $\gamma = 0.5$, starting from $\pi_0 = (\text{Slow}, \text{Slow})$. Solve each evaluation exactly with the linear equations, improve, and stop when the policy is stable. Report each policy and its values.
2. A dense MDP has $n = 100$ states and $m = 5$ actions. Roughly how many terms do one evaluation sweep, one improvement sweep, and a full evaluation of 200 sweeps cost? Which part of policy iteration dominates?

**Answers**

1. Evaluate $\pi_0$: $C = 1 + 0.5C$ gives $C = 2$; $W = 0.5[1 + 0.5(2)] + 0.5[1 + 0.5W] = 1.5 + 0.25W$ gives $W = 2$, so $v_{\pi_0} = (2, 2)$. Improve: Cool–Slow $1 + 0.5(2) = 2$, Cool–Fast $2 + 0.5[0.5(2) + 0.5(2)] = 3$, Warm–Slow $1 + 0.5(2) = 2$, Warm–Fast $-10$, so $\pi_1 = (\text{Fast}, \text{Slow})$, not stable. Evaluate $\pi_1$: $C = 2 + 0.25(C + W)$ and $W = 1 + 0.25(C + W)$ give $C - W = 1$ and $C + W = 6$, so $v_{\pi_1} = (3.5, 2.5)$. Improve: Cool–Slow $1 + 0.5(3.5) = 2.75$, Cool–Fast $2 + 0.5(3) = 3.5$, Warm–Slow $1 + 0.5(3) = 2.5$, Warm–Fast $-10$; no change, so the policy is stable with $\pi_* = (\text{Fast}, \text{Slow})$ and $v_* = (3.5, 2.5)$.
2. One evaluation sweep costs about $n^2 = 10^4$ terms, one improvement sweep about $mn^2 = 5 \times 10^4$, and a full evaluation of 200 sweeps about $200 \times 10^4 = 2 \times 10^6$. Evaluation dominates: one full evaluation costs as much as 40 improvement sweeps.

</details>

## Value Iteration and Comparison With Policy Iteration

Policy iteration spends most of its effort evaluating each policy precisely, although the improvement step only needs to know which action is better. Reducing the evaluation to a single sweep before each improvement makes the two steps merge into one update, the Bellman optimality equation used as an assignment: this is value iteration. It converges because each sweep shrinks the distance to the optimal values by the factor $\gamma$, its accuracy can be bounded from the change produced by one more sweep, and its output is a deterministic policy extracted from the final values. Policy iteration and value iteration reach the same answer while distributing the work differently, and neither is uniformly faster.

### From Policy Iteration to Value Iteration

The amount of evaluation done before each improvement can be dialled down:

| Evaluation before each improvement | Algorithm |
| --- | --- |
| Until convergence | Policy iteration |
| A limited number of sweeps | Modified policy iteration |
| Exactly one sweep | Value iteration |

Modified policy iteration trades evaluation effort against how often the policy is improved. Value iteration takes the extreme: when one evaluation step follows each improvement, the improvement picks, in each state, the action with the best one-step score under the current values $V_k$, and the single evaluation step then backs up the state using that same action and the same $V_k$, which produces exactly the best score. The two steps merge into

$$
V_{k+1}(s) = \max_a \sum_{s', r} p(s', r \mid s, a)\,\big[r + \gamma V_k(s')\big]
$$

This is the Bellman optimality equation turned into an update rule, just as policy evaluation turns the Bellman expectation equation into one. Because the maximum assumes greedy behaviour from each state, the improvement step is folded into every backup and no separate policy is maintained.

- **Maximum over actions, average over outcomes:** for each action, the score is the expected immediate reward plus the discounted successor values, averaged over that action's outcomes. The maximum is taken over the action scores, not over the outcomes, because the agent chooses the action but the environment chooses the outcome.
- **Meaning of a sweep:** starting from zero values, $V_k(s)$ is the best expected return obtainable in $k$ steps. Each sweep adds one more step of lookahead.

### Value Iteration on the Race Car

![Race-car MDP with Cool, Warm, and Overheated states](./attachments/drl-race-car-mdp.png)

*The race-car MDP: states Cool, Warm, and Overheated (terminal); each arrow is labelled with its probability and reward.*

With $\gamma = 0.9$ and $V_0 = (0, 0)$, each sweep scores both actions in both states using the previous values and keeps the larger score. Fast from Cool and Slow from Warm each go to Cool or Warm with probability 0.5, so their discounted future term is $0.9[0.5V(C) + 0.5V(W)] = 0.45[V(C) + V(W)]$:

| Sweep | Cool: Slow | Cool: Fast | $V(C)$ | Warm: Slow | Warm: Fast | $V(W)$ |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | $1 + 0.9(0) = 1$ | $2 + 0.45(0 + 0) = 2$ | 2 | $1 + 0.45(0 + 0) = 1$ | $-10$ | 1 |
| 2 | $1 + 0.9(2) = 2.8$ | $2 + 0.45(2 + 1) = 3.35$ | 3.35 | $1 + 0.45(2 + 1) = 2.35$ | $-10$ | 2.35 |
| 3 | $1 + 0.9(3.35) = 4.015$ | $2 + 0.45(3.35 + 2.35) = 4.565$ | 4.565 | $1 + 0.45(5.7) = 3.565$ | $-10$ | 3.565 |

After sweep 1, each value is the best immediate reward (Fast in Cool, Slow in Warm); after sweep 2, the best two-step return; and so on. The values approach their limit slowly:

| Sweep | 1 | 2 | 3 | 10 | 50 | Limit |
| --- | --- | --- | --- | --- | --- | --- |
| $V(C)$ | 2 | 3.35 | 4.565 | 10.270 | 15.423 | 15.5 |
| $V(W)$ | 1 | 2.35 | 3.565 | 9.270 | 14.423 | 14.5 |

The winning actions, Fast in Cool and Slow in Warm, are the same from sweep 1 onward, while the values keep changing for dozens of sweeps.

:::tip[Think It Through]

**Prompt:** Value iteration's race-car values $(2, 1) \to (3.35, 2.35) \to (4.565, 3.565) \to \dots \to (15.5, 14.5)$ are identical to the values obtained by evaluating the fixed policy B (Fast in Cool, Slow in Warm), although value iteration never mentions policy B. Why do the numbers match at every sweep?

**Answer:** Both sequences start from $(0, 0)$, and in every sweep the maximum in value iteration happens to choose exactly B's actions: Fast wins in Cool ($2 > 1$, $3.35 > 2.8$, …) and Slow wins in Warm (Fast always gives $-10$). Value iteration's update therefore reduces, sweep by sweep, to B's evaluation update applied to the same numbers. That both end at the same limit follows from B being optimal ($v_B = v_*$); matching at every sweep requires, in addition, that the maximum picks B's actions from the very first sweep. Had it picked a different action early, the early numbers would differ even though the limit would be the same.

:::

:::tip[Think It Through]

**Prompt:** From $V_3 = (4.565, 3.565)$, compute $V_4(\text{Cool})$ and $V_4(\text{Warm})$, showing both actions for each state.

**Answer:**

| Pair | Working | Score |
| --- | --- | --- |
| Cool, Slow | $1 + 0.9(4.565)$ | 5.1085 |
| Cool, Fast | $0.5[2 + 0.9(4.565)] + 0.5[2 + 0.9(3.565)] = 2 + 0.45(8.13)$ | 5.6585 |
| Warm, Slow | $0.5[1 + 0.9(4.565)] + 0.5[1 + 0.9(3.565)] = 1 + 0.45(8.13)$ | 4.6585 |
| Warm, Fast | $-10 + 0.9(0)$ | $-10$ |

So $V_4 = (5.6585, 4.6585)$. Fast from Cool must average both outcomes; computing $2 + 0.9(4.565) = 6.1085$ wrongly treats Fast as always returning to Cool. The difference $V(C) - V(W)$ stays 1 at every sweep, the same relation $C - W = 1$ found when solving policy B's equations exactly.

:::

### Extracting the Policy and the Algorithm

When the sweeps stop, one more lookahead with the final values is performed and the winning action, not the winning number, is kept. With $V = (15.5, 14.5)$:

| State | Slow | Fast | Policy |
| --- | --- | --- | --- |
| Cool | $1 + 0.9(15.5) = 14.95$ | $2 + 0.45(15.5 + 14.5) = 15.5$ | Fast |
| Warm | $1 + 0.45(30) = 14.5$ | $-10$ | Slow |

When cool, speeding up is best, since the worst outcome is becoming warm; when warm, slowing down is essential, because Fast guarantees overheating.

⚠️ **Emphasized by instructor:** value iteration outputs a deterministic policy; a table of values alone is an incomplete answer.

🎯 **Exam hint:** questions come in two directions: iterate the values for the requested number of sweeps and then extract the policy with one more lookahead, or record the action scores $Q(s, a)$ in each sweep, after which the policy is read off by comparing the scores in each state, with no extra round of computation. Exams usually ask for three or four iterations rather than full convergence, so the question should be read for that limit.

The algorithm is the policy-evaluation loop with the backup replaced by the optimality backup, followed by extraction:

```text
Initialize V(s) arbitrarily; V(terminal) = 0
Loop:
    Δ ← 0
    For each s:
        v ← V(s)
        V(s) ← max_a Σ_{s',r} p(s',r|s,a) [ r + γ V(s') ]
        Δ ← max(Δ, |v − V(s)|)
until Δ < θ
Output a deterministic policy π(s) = argmax_a Σ_{s',r} p(s',r|s,a) [ r + γ V(s') ]
```

The algorithm updates values in place; the hand-worked sweeps above use a separate array of previous values (synchronous updating).

### Cost of Value Iteration

Counting the terms $p\,[r + \gamma V(s')]$ as for policy iteration, every state tries every action, and in general each action can lead to any of the $S$ states, so one sweep costs $O(S^2 A)$. This equals the cost of one improvement sweep of policy iteration, since every value-iteration sweep is an improvement sweep. Extracting the policy at the end costs another $O(S^2 A)$. With very large numbers of states and actions, even a single iteration is costly.

### Convergence and Accuracy

Let $T$ denote the right-hand side of the update, the Bellman optimality operator, so that $V_{k+1} = TV_k$. A maximum of averages cannot stretch differences, so one application of $T$ shrinks the largest difference between any two value tables by at least the factor $\gamma$:

$$
\|TV - TU\|_\infty \le \gamma\, \|V - U\|_\infty
$$

where $\|\cdot\|_\infty$ is the largest absolute difference over all states.

- **Unique answer:** for a finite discounted MDP, $T$ has exactly one fixed point, $v_*$, and $V_{k+1} = TV_k$ converges to it from any starting table.
- **Speed:** the error shrinks by the factor $\gamma$ per sweep, so a larger discount factor makes convergence slower. On the race car, the error in Cool, $15.5 - V_k(C)$, is $13.5, 12.15, 10.935, 9.8415, \dots$, shrinking by exactly 0.9 each sweep.

The Bellman residual $\|TV - V\|_\infty$ measures how far an estimate is from satisfying the optimality equation, by how much one more sweep would change it. It bounds the true error without knowing $v_*$:

$$
\|V - v_*\|_\infty \le \frac{\|TV - V\|_\infty}{1 - \gamma}
$$

The factor $1/(1 - \gamma)$ makes a small change between sweeps a practical stopping criterion rather than a guarantee that the values are exact.

:::tip[Think It Through]

**Prompt:** Treating $V_3 = (4.565, 3.565)$ as the current table, with $TV_3 = V_4 = (5.6585, 4.6585)$, compute the Bellman residual of $V_3$ and the error bound it guarantees, and compare the bound with the actual error, given $v_* = (15.5, 14.5)$.

**Answer:** The residual is $\max(|5.6585 - 4.565|, |4.6585 - 3.565|) = 1.0935$, so the bound is $1.0935/(1 - 0.9) = 10.935$. The actual error is $\max(15.5 - 4.565, 14.5 - 3.565) = 10.935$, so the bound is exactly tight here: on this MDP the error shrinks by exactly 0.9 per sweep, so each sweep removes exactly 10% of the remaining error, which is what the residual measures. In most MDPs the bound is looser. A change of about 1.09 in one sweep hides an error ten times larger, while the greedy policy is already correct.

:::

### Policy Iteration and Value Iteration Compared

Both methods compute the same optimal value function and an optimal policy, but distribute the work differently:

| | Policy iteration | Value iteration |
| --- | --- | --- |
| Policy | Explicit; fixed during evaluation | Implicit; greedy at every backup |
| Evaluation | Multiple sweeps or a direct linear solve | One optimality sweep |
| Comparison of actions | In the improvement step only | In every state backup |
| Stopping | Policy stability (with exact evaluation) | Small value change or residual |
| Practice | Fewer improvements, possibly costly evaluation | Simpler sweeps, possibly many iterations |

- Each value-iteration sweep costs about as much as one improvement sweep of policy iteration but achieves less, since it never completes an evaluation; each round of policy iteration costs a full evaluation but can make a large jump in policy quality.
- Neither method is uniformly faster. The cost of policy iteration's evaluation step is often not prohibitive in practice.
- There is no theoretical rule for choosing between them on a given problem; the choice is experimental, and results differ from problem to problem.

:::tip[Think It Through]

**Prompt:** For (a) an MDP with 10 states, few successors per state, and $\gamma = 0.5$, and (b) an MDP with a million states and $\gamma = 0.99$, which algorithm is preferable, and why?

**Answer:** (a) Policy iteration: evaluation is cheap, either by solving the 10 linear equations exactly or by a few sweeps, since the error halves each sweep with $\gamma = 0.5$, and exact evaluation followed by improvement usually reaches a stable policy in very few rounds, as on the race car (two rounds). Value iteration would also be fast. (b) Full policy iteration is unattractive: a direct solve of $10^6$ equations costs about $n^3$ operations, and iterative evaluation needs hundreds of sweeps per policy when $\gamma = 0.99$ (about 687 sweeps for a 1000-fold error reduction). Value iteration or modified policy iteration avoids completing each evaluation and allows stopping once the greedy policy stops changing. Value iteration also needs many sweeps when $\gamma$ is near 1, so neither is guaranteed to win, and the choice remains experimental.

:::

<details className="alert alert--success">
<summary>From Previous Question Papers</summary>

**Questions**

1. Explain in what conditions policy iteration is more efficient than value iteration. *(2022-23 Mid-sem Makeup Q6(b))*
2. Compare policy iteration and value iteration on two dimensions, convergence speed and computational cost per iteration, with a one-sentence justification for each. *(Jun 2026 Mid-sem Regular Set 1 Q5(c))*
3. Explain why value iteration typically needs many more sweeps than policy iteration to converge, even though each value-iteration sweep is computationally cheaper, and give one practical scenario where this makes value iteration the preferable choice. *(Sep 2026 Endsem Regular Q2(d); similar: Jun 2026 Mid-sem Regular Set 2 Q3(b); Sample 3 practice bank Q4(c); Sample 2 practice bank Q8(c))*
4. Define the Bellman optimality equation for $V_*(s)$. What property must be satisfied for $V_*$ to be unique? *(Sample 2 practice bank Q8(d))*
5. Write the value iteration algorithm. *(2025-26 Mid-sem Makeup Q4(b))*
6. A wristband chooses Mode A or Mode B each hour in states Resting, Moderate, and High activity, with $\gamma = 0.1$: Resting–A → Resting (1.0, $+1$); Resting–B → Moderate (0.4, $+2$), Resting (0.6, $+1$); Moderate–A → Moderate (0.6, $+1$), Resting (0.4, $+2$); Moderate–B → Moderate (0.4, $+1$), High (0.6, $+2$); High–A → Moderate (0.5, $+1$), High (0.5, $+1$); High–B → High (1.0, $+1$). Calculate the state values after one iteration of synchronous value iteration. *(Dec 2025 Mid-sem Q1(c))*
7. A recycling robot has states High (H), Medium (M), and Low (L) with actions Search and Wait: H–Search → H (0.7, $+3$), M (0.3, $-2$); H–Wait → H (1.0, $+1$); M–Search → H (0.4, $+2$), L (0.6, $-2$); M–Wait → M (1.0, 0); L–Search → H (0.3, $+4$), L (0.7, $-3$); L–Wait → L (1.0, $-1$). (a) Perform one iteration of synchronous value iteration from $V_0 = 0$ with $\gamma = 0.9$. (b) Derive the policy after iteration 1. What would happen to the policy if $\gamma$ were reduced to 0.1? *(Jun 2026 Mid-sem Regular Set 1 Q3)*
8. A board game has states S1, S2, S3 with actions Roll and Wait. Wait is a self-loop with reward 0 in every state; S1–Roll → S2 (0.5, $+3$), S3 (0.5, $+20$); S2–Roll → S1 (0.5, $+1$), S3 (0.5, $+10$); S3 loops to itself with reward 0 under either action. With initial values 0 and $\gamma = 0.5$, simulate two iterations of synchronous value iteration and write down the policy. *(2022-23 Mid-sem Makeup Q3)*
9. A robot moves North, South, East, or West in a 3×3 grid with deterministic moves; moving off the grid leaves it in place with reward $-1$; entering the goal at (3,3) gives $+10$; all other moves give $-1$; $\gamma = 0.9$. (a) Write the Bellman optimality equation used by value iteration for a cell $(i, j)$. (b) Perform one iteration of value update from $V = 0$. (c) What happens to the optimal policy if $\gamma$ is reduced to 0.1? *(Jun 2025 Mid-sem Regular Q2)*
10. States G and B and a terminal state, with the single action Go: G → Terminal (1.0, $+10$); B → G (0.6, $+1$), Terminal (0.4, $+1$); $\gamma = 0.9$; $V(G) = V(B) = 0$. Perform two iterations of value iteration. What policy does $V_2$ suggest? *(Sample 1 practice bank §10)*

**Answers**

1. Policy iteration tends to be more efficient when the state space is small, when the policy stabilizes after few improvement steps (the key point), when $\gamma$ is low so that evaluation settles in few sweeps, and when exact evaluation is cheap, for example solving small or sparse linear systems.
2. Convergence speed: policy iteration usually needs fewer outer iterations, because each iteration fully evaluates the current policy before improving it. Cost per iteration: value iteration is cheaper, since each iteration is a single optimality sweep, whereas policy iteration's evaluation step requires many sweeps or a linear solve.
3. Each value-iteration sweep moves the values only one backup closer to $v_*$, without ever completing an evaluation, so many sweeps are needed, more so as $\gamma$ approaches 1; each policy-iteration round is expensive but can jump directly to a much better policy. Value iteration is preferable when a full evaluation is too costly, for example with a very large state space, where an approximate greedy policy can be accepted once it stops changing.
4. $V_*(s) = \max_a \sum_{s', r} p(s', r \mid s, a)[r + \gamma V_*(s')]$. $V_*$ is unique when $\gamma < 1$, because the Bellman optimality operator is then a $\gamma$-contraction with exactly one fixed point; with $\gamma = 1$, the MDP must be guaranteed to terminate.
5. Initialize $V(s)$ arbitrarily with $V(\text{terminal}) = 0$; repeat sweeps in which, for each state, $v \leftarrow V(s)$, $V(s) \leftarrow \max_a \sum_{s', r} p(s', r \mid s, a)[r + \gamma V(s')]$, and $\Delta \leftarrow \max(\Delta, |v - V(s)|)$, until $\Delta < \theta$; then output the deterministic policy $\pi(s) = \arg\max_a \sum_{s', r} p(s', r \mid s, a)[r + \gamma V(s')]$.
6. With $V_0 = 0$, each value is the best expected immediate reward: Resting $= \max(1,\ 0.4(2) + 0.6(1)) = 1.4$; Moderate $= \max(0.6(1) + 0.4(2),\ 0.4(1) + 0.6(2)) = 1.6$; High $= \max(0.5(1) + 0.5(1),\ 1) = 1.0$.
7. (a) H: Search $0.7(3) + 0.3(-2) = 1.5$, Wait $1.0$, so $V_1(H) = 1.5$; M: Search $0.4(2) + 0.6(-2) = -0.4$, Wait 0, so $V_1(M) = 0$; L: Search $0.3(4) + 0.7(-3) = -0.9$, Wait $-1.0$, so $V_1(L) = -0.9$. (b) The policy after iteration 1 is Search in H, Wait in M, Search in L. With $V_0 = 0$, $\gamma$ has no effect in the first iteration; from the second iteration onward, $\gamma = 0.1$ makes the agent myopic, favouring immediate rewards over long-term returns, which can change the policy.
8. Iteration 1: S1: Roll $0.5(3) + 0.5(20) = 11.5$, Wait 0, so 11.5; S2: Roll $0.5(1) + 0.5(10) = 5.5$, Wait 0, so 5.5; S3: 0. Iteration 2: S1: Roll $0.5[3 + 0.5(5.5)] + 0.5[20 + 0.5(0)] = 12.875$, Wait $0.5(11.5) = 5.75$, so 12.875; S2: Roll $0.5[1 + 0.5(11.5)] + 0.5[10 + 0] = 8.375$, Wait $0.5(5.5) = 2.75$, so 8.375; S3: 0. Policy: Roll in S1 and S2; in S3 either action is equivalent.
9. (a) $V(i, j) = \max_a [r(i, j, a) + \gamma V(\text{next cell})]$, with the next cell and reward determined by the deterministic move, $-1$ for ordinary or blocked moves and $+10$ for entering (3,3). (b) From zero values, every cell becomes $-1$ except (2,3) and (3,2), which can enter the goal directly and become 10. (c) With $\gamma = 0.1$, future rewards are heavily discounted and the agent emphasizes immediate rewards; cells far from the goal hardly distinguish between paths, so the long-term route to the goal carries little weight.
10. $V_1(G) = 10$ and $V_1(B) = 0.6(1) + 0.4(1) = 1.0$; $V_2(G) = 10$ and $V_2(B) = 0.6[1 + 0.9(10)] + 0.4[1] = 6.4$. The only action is Go, so the policy is Go in every state.

</details>

<details className="alert alert--info">
<summary>Test Your Understanding</summary>

**Questions**

1. Change the race car so that Warm + Fast earns $+3$ (it still overheats, and Overheated remains terminal with value 0). With $\gamma = 0.9$, run two value-iteration sweeps from zero values, and extract the greedy policy after each sweep. What happens in Warm?
2. Value iteration stops when the residual falls below 0.01, with $\gamma = 0.95$. What is the worst-case error of the final values, and is the extracted policy guaranteed to be exactly optimal?

**Answers**

1. Sweep 1 from $(0, 0)$: Cool: Slow 1, Fast 2; Warm: Slow 1, Fast $3 + 0.9(0) = 3$; so $V_1 = (2, 3)$, with Fast winning in both states. Sweep 2 from $(2, 3)$: Cool: Slow $1 + 0.9(2) = 2.8$, Fast $2 + 0.45(5) = 4.25$; Warm: Slow $1 + 0.45(5) = 3.25$, Fast 3; so $V_2 = (4.25, 3.25)$ with Fast in Cool and Slow in Warm. Extraction from $V_2$: Cool: Slow $4.825$, Fast $5.375$; Warm: Slow $4.375$, Fast 3; so Fast in Cool and Slow in Warm. The greedy choice in Warm flips from Fast to Slow: with only immediate rewards counted, $+3$ beats $+1$, but once the future is included, Fast ends the episode with nothing more to gain, while Slow keeps the car earning. An early greedy policy can be wrong because it has not looked far enough ahead. The exact optimum agrees: policy B still has values $(15.5, 14.5)$, and $q(\text{Warm}, \text{Fast}) = 3 < 14.5$.
2. The worst-case error is $0.01/(1 - 0.95) = 0.2$. The extracted policy is not strictly guaranteed to be optimal: it is greedy with respect to approximate values, and if two actions differ by about that margin, the approximation could favour the wrong one. A finite tolerance gives an approximation, and a stable approximate policy is strong evidence but not proof of optimality; in practice the policy is usually optimal or very close, because the greedy policy settles well before the values converge.

</details>
