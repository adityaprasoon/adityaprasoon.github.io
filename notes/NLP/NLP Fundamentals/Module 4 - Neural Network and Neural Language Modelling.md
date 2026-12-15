---
status: completed
ai_involvement: ai-summarized
---

N-gram language models predict words from counts, which ties them to word sequences seen in a corpus. Neural networks offer a different way to model language: instead of counting, they learn weighted connections between simple computing units, inspired loosely by neurons in the brain. This module builds that machinery from the ground up. A single artificial neuron combines its inputs with weights and a bias and passes the result through a non-linear activation function. Units are then arranged into feedforward networks that can solve problems a single unit cannot, applied to NLP tasks such as classification, trained by comparing outputs with expected outputs and propagating the error backward, and finally used as neural language models that predict the next word.

## The Artificial Neuron

A neural network is built from many copies of one small computing unit. Each unit takes some numbers as input, decides how much each input matters, adds them up, and turns that sum into an output. Understanding this single unit is the foundation for every network that follows, because larger networks are simply many such units connected together.

### From the Biological Neuron to an Artificial Unit

The artificial unit is modelled loosely on a neuron in the brain. A biological neuron has three parts that matter here:

- **Dendrites:** branches that receive input signals, which are chemical, from other neurons.
- **Nucleus (cell body):** where the incoming signals are combined and processed.
- **Axon:** carries the neuron's output signal on to other neurons.

The axon of one neuron does not touch the dendrite of the next. There is a small gap between them called the **synapse**. A signal crosses the gap only if it is strong enough, so the neuron fires only when its combined input passes some level. This is the idea of a **threshold**. When a path is used repeatedly, the gap effectively becomes easier to cross, so even a weak signal can trigger the response. Habit formation can be pictured this way: good habits are strengthened by making the path easy to trigger, while bad habits are weakened by making it harder to cross.

| Biological neuron | Artificial unit |
| --- | --- |
| Dendrites receive signals | Inputs $x_1, x_2, \dots, x_n$ |
| Strength of each connection | Weights $w_1, w_2, \dots, w_n$ |
| Combining signals in the cell body | Weighted sum $z$ |
| Firing only above a threshold | Bias $b$ and activation function |
| Axon carries the output | Output $y$ |

In a feedforward network, signals travel in only one direction: the output of one unit becomes an input to units in the next layer.

### The Computation Inside a Unit

A neural unit performs two steps. It first computes a **weighted sum** of its inputs plus a bias, and then applies a **non-linear activation function** to that sum.

```mermaid
flowchart BT
    x1["x₁"] -- "w₁" --> S(("Σ"))
    x2["x₂"] -- "w₂" --> S
    x3["x₃"] -- "w₃" --> S
    one["+1"] -- "b" --> S
    S -- "z (weighted sum)" --> F["σ (non-linear transform)"]
    F -- "a" --> y["y (output value)"]
```

*A single neural unit, read from bottom to top: each input is multiplied by its weight, the bias enters as the weight on a constant input of $+1$, everything is summed into $z$, and the activation function turns $z$ into the output.*

- **Weights $w_i$:** how much each input contributes. A larger weight makes that input matter more; a negative weight makes it pull the sum down.
- **Bias $b$:** a single number added to the sum regardless of the inputs. It can be viewed as the weight on an extra input that is always $+1$.
- **Weighted sum $z$:**

$$
z = b + \sum_i w_i x_i
$$

or, in vector form using the dot product,

$$
z = w \cdot x + b
$$

- **Activation $a$:** the result of applying a non-linear function $f$ to $z$. For a single unit, this is also the output:

$$
y = a = f(z)
$$

On its own, $z$ is just a linear function of the inputs and can be any real number. The activation function is what makes the unit non-linear and maps its output into a useful range.

#### Why Is It Called z, and Is h the Same as z?

There is no special meaning to the letter $z$; it is not an abbreviation for a word. It is simply the standard symbol for the **pre-activation** value, the weighted sum plus bias before the activation function is applied.

$h$ is different. It names a **hidden unit** or **hidden layer**, and when used as a value it means the hidden layer's output **after** activation, for example $h = \sigma(Wx + b)$. In a ReLU hidden unit $h_1$ with $z = 0.7$, $h_1$ is the unit's name, $z = 0.7$ is its pre-activation value, and $a = \text{ReLU}(0.7) = 0.7$ is its output.

| Symbol | Meaning |
| --- | --- |
| $z$ | Weighted sum plus bias, before activation |
| $a$ | Output of the activation function |
| $h$ | A hidden unit, or the output of a hidden layer after activation |
| $y$ | The network's final output |

For a single unit, $y = a$. In a larger network, $y$ refers only to the final output.

### Bias as a Threshold

The weights decide how much each input counts. The bias decides how much total evidence is needed before the unit responds strongly. Because $b$ is added to the sum, a negative bias raises the bar: the weighted inputs must first overcome it before $z$ becomes positive. A positive bias lowers the bar.

⚠️ **Emphasized by instructor:** the bias acts as a **cut-off** or shift that filters out weak, unimportant signals before the weights rank the important features.

Several everyday situations show the same idea:

- **Escalation to a manager:** team leads raise many small issues. A manager who reacts to every one is overwhelmed, so only issues whose combined seriousness crosses a cut-off are escalated. The bias sets that cut-off.
- **Noise reduction:** small background signals are ignored so that only meaningful signals pass through.
- **Driving:** a driver ignores roadside distractions and reacts only to signals that matter for the road.
- **Campus recruitment:** a cut-off score first removes candidates below a minimum, and only those above it are compared in detail.

The bias does not change how much any single feature is weighted. It shifts the whole sum $z$ up or down, which moves the point at which the unit switches on. The weights then decide which features matter most among the inputs that make it past the cut-off.

:::tip[Think It Through]
**Prompt:** A manager should escalate an issue only when the weighted sum of the inputs, before adding the bias, reaches 3. The unit escalates when $z \ge 0$. What bias achieves this?

**Answer:** $b = -3$. Then $z = (\text{weighted sum}) - 3$, so $z \ge 0$ exactly when the weighted sum is at least 3. The bias lowers the whole sum by 3, and the unit responds only once the inputs overcome it.
:::

### The Sigmoid Activation

The **sigmoid** (also called the logistic function) is a classic activation function:

$$
y = \sigma(z) = \frac{1}{1 + e^{-z}}
$$

Combining it with the weighted sum, the unit computes

$$
y = \sigma(w \cdot x + b) = \frac{1}{1 + \exp\left(-(w \cdot x + b)\right)}
$$

⚠️ **Emphasized by instructor:** remember the sigmoid formula.

```mermaid
xychart-beta
    title "Sigmoid: y = 1 / (1 + e^-z)"
    x-axis "z" [-8, -6, -4, -2, 0, 2, 4, 6, 8]
    y-axis "y" 0 --> 1
    line [0.0003, 0.0025, 0.018, 0.119, 0.5, 0.881, 0.982, 0.9975, 0.9997]
```

*The sigmoid curve: near 0 for large negative $z$, exactly 0.5 at $z = 0$, rising fastest near the middle, and levelling off near 1 for large positive $z$.*

| $z$ | −8 | −4 | −2 | 0 | 2 | 4 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $\sigma(z)$ | ≈0.000 | 0.018 | 0.119 | **0.5** | 0.881 | 0.982 | ≈1.000 |

The sigmoid has four useful properties:

- **Bounded output:** it squashes any real $z$ into the range $(0, 1)$, which is convenient when the output should behave like a probability.
- **Near-linear middle:** around $z = 0$ the curve is steep and roughly linear.
- **Saturation:** for large positive or negative $z$, the curve flattens out near 1 or 0. In these **saturated** regions, increasing or decreasing $z$ further barely changes the output.
- **Differentiable:** the curve is smooth, which matters when the network learns from its errors.

The shape is like crowds in a supermarket over a day: at first almost nobody comes, then the numbers rise quickly during the busy hours, and finally the crowd stops growing because the store is full.

#### Worked Example

A unit has weights $w = [0.2, 0.3, 0.9]$, bias $b = 0.5$, and receives input $x = [0.5, 0.6, 0.1]$.

$$
z = (0.5)(0.2) + (0.6)(0.3) + (0.1)(0.9) + 0.5 = 0.10 + 0.18 + 0.09 + 0.5 = 0.87
$$

$$
y = \sigma(0.87) = \frac{1}{1 + e^{-0.87}} \approx 0.70
$$

:::tip[Think It Through]
**Prompt:** Keep the same weights and input as the worked example, but change the bias from $0.5$ to $-0.37$. What is $z$, and what does the unit output?

**Answer:** The new bias replaces $0.5$; it is not subtracted from the old $z$. The weighted inputs sum to $0.10 + 0.18 + 0.09 = 0.37$, so $z = 0.37 - 0.37 = 0$ and $y = \sigma(0) = \frac{1}{1 + e^{0}} = 0.5$. The bias exactly cancels the inputs and places the unit at the midpoint of the sigmoid.
:::

:::tip[Think It Through]
**Prompt:** If $z$ increases from 6 to 10, does the sigmoid output change much? What does this show about the curve?

**Answer:** No. $\sigma(6) \approx 0.9975$ and $\sigma(10) \approx 0.99995$. The unit is already saturated near 6, so the curve approaches $y = 1$ asymptotically and further increases in $z$ have almost no effect on the output.
:::

### tanh and ReLU

The sigmoid is not the only choice of activation function. Two other common ones are **tanh** and **ReLU**.

**tanh (hyperbolic tangent)** has the same S shape as the sigmoid, but it ranges from $-1$ to $1$ and is centred at 0:

$$
y = \tanh(z) = \frac{e^{z} - e^{-z}}{e^{z} + e^{-z}}
$$

```mermaid
xychart-beta
    title "tanh(z), output range -1 to 1"
    x-axis "z" [-10, -8, -6, -4, -2, 0, 2, 4, 6, 8, 10]
    y-axis "y" -1 --> 1
    line [-1.0, -1.0, -1.0, -0.999, -0.964, 0, 0.964, 0.999, 1.0, 1.0, 1.0]
```

*tanh passes through 0 at $z = 0$ and saturates at $-1$ and $1$, already almost flat by about $|z| = 3$.*

**ReLU (Rectified Linear Unit)** outputs 0 for any negative $z$ and passes positive $z$ through unchanged:

$$
y = \text{ReLU}(z) = \max(z, 0)
$$

```mermaid
xychart-beta
    title "ReLU(z) = max(z, 0)"
    x-axis "z" [-10, -8, -6, -4, -2, 0, 2, 4, 6, 8, 10]
    y-axis "y" 0 --> 10
    line [0, 0, 0, 0, 0, 0, 2, 4, 6, 8, 10]
```

*ReLU is flat at 0 for negative inputs and a straight line of slope 1 for positive inputs.*

| | Sigmoid | tanh | ReLU |
| --- | --- | --- | --- |
| Formula | $\frac{1}{1 + e^{-z}}$ | $\frac{e^{z} - e^{-z}}{e^{z} + e^{-z}}$ | $\max(z, 0)$ |
| Output range | 0 to 1 | −1 to 1 | 0 to ∞ |
| Output at $z = 0$ | 0.5 | 0 | 0 |
| Saturates? | Yes, at both ends | Yes, at both ends | No, for positive $z$ |
| Key property | Smooth and differentiable | Almost always better than sigmoid; maps outlier values toward the mean | Simplest; perhaps the most commonly used |

All three are widely used in practice.

#### Saturation and Vanishing Gradients

A network learns by using the **slope** (derivative) of each unit's output with respect to $z$ to decide how to adjust its weights. In a saturated region of the sigmoid or tanh, the curve is almost flat, so the slope is close to 0. Very little learning signal passes back through that unit, and its weight updates become tiny. This is the **vanishing gradient** problem.

ReLU avoids this for positive $z$: there its slope is always 1, however large $z$ becomes. For negative $z$, however, ReLU is flat at 0, so its slope there is also 0.

:::tip[Think It Through]
**Prompt:** One unit receives $z = -5$ and another receives $z = +5$. What does each output with sigmoid, tanh, and ReLU? Which function gives outputs of the same size with only the sign reversed?

**Answer:**

| $z$ | Sigmoid | tanh | ReLU |
| --- | --- | --- | --- |
| −5 | ≈ 0.007 | ≈ −0.9999 | 0 |
| +5 | ≈ 0.993 | ≈ +0.9999 | 5 |

tanh gives the same size with the sign reversed, because $\tanh(-z) = -\tanh(z)$. This is what makes it zero-centred.
:::

:::tip[Think It Through]
**Prompt:** Suppose a unit's $z$ is very large, such as 8. Why would it learn slowly with sigmoid or tanh but not with ReLU?

**Answer:** At large $z$, sigmoid and tanh are saturated, so their slope is almost zero. Weight updates are proportional to this slope, so they become minuscule and learning slows down. ReLU does not saturate for positive $z$: its slope stays at 1, so the learning signal is preserved. For negative $z$, ReLU's slope is 0.
:::

<details className="alert alert--info">
<summary>Test Your Understanding</summary>

**Questions**

1. A neuron has inputs $x_1 = 2$, $x_2 = -1$, weights $w_1 = 0.5$, $w_2 = 0.2$, and bias $b = -0.3$. Calculate $z$, then find the sigmoid output to two decimal places.
2. Why is a non-linear activation function needed between layers? What would happen if a network stacked only linear transformations?

**Answers**

1. $z = (2)(0.5) + (-1)(0.2) - 0.3 = 1.0 - 0.2 - 0.3 = 0.5$, so $y = \sigma(0.5) = \frac{1}{1 + e^{-0.5}} \approx 0.62$.
2. A composition of linear transformations is itself a single linear transformation: $W_2(W_1 x + b_1) + b_2 = (W_2 W_1)x + (W_2 b_1 + b_2) = W'x + b'$. Without non-linear activations, stacking layers adds nothing, because the whole network collapses into one linear layer. Non-linear activations let the network represent non-linear relationships between inputs and outputs. The difficulty is not that values blow up; it is that depth gives no extra expressive power.

</details>

## The XOR Problem

A single unit can only do so much. Minsky and Papert (1969) showed that even a very simple logical function of two inputs, **XOR**, is beyond the reach of a single perceptron. This limitation is the classic argument for putting **layers** of units between input and output, and it shows what those hidden layers actually do: they re-represent the input so that a hard problem becomes an easy one.

### AND, OR, and XOR

The three logical functions of two binary inputs differ only in which input pairs produce 1:

- **AND:** 1 only when both inputs are 1.
- **OR:** 1 when at least one input is 1.
- **XOR (exclusive OR):** 1 when exactly one input is 1, that is, when the inputs differ; 0 when they are the same.

| $x_1$ | $x_2$ | AND | OR | XOR |
| ---: | ---: | ---: | ---: | ---: |
| 0 | 0 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 | 1 |
| 1 | 0 | 0 | 1 | 1 |
| 1 | 1 | 1 | 1 | 0 |

### The Perceptron

A **perceptron** is a very simple neural unit with a binary output. Instead of a smooth activation such as the sigmoid, it applies a hard threshold to the weighted sum:

$$
y = \begin{cases} 0, & \text{if } w \cdot x + b \le 0 \\ 1, & \text{if } w \cdot x + b > 0 \end{cases}
$$

⚠️ **Emphasized by instructor:** remember the two characteristics of a perceptron: it has **only a single layer**, and it has **no smooth non-linear activation function** such as the sigmoid, only a hard 0/1 threshold.

#### Building AND and OR

AND and OR are easy to build with one perceptron. Both use weights $w_1 = w_2 = 1$; only the bias differs.

```mermaid
flowchart LR
    subgraph AND["AND"]
        a1["x₁"] -- "1" --> A(("Σ, step"))
        a2["x₂"] -- "1" --> A
        a3["+1"] -- "−1" --> A
    end
    subgraph OR["OR"]
        o1["x₁"] -- "1" --> O(("Σ, step"))
        o2["x₂"] -- "1" --> O
        o3["+1"] -- "0" --> O
    end
```

*Perceptrons for AND and OR. The arrows carry the weights; the arrow from $+1$ carries the bias.*

- **AND, $z = x_1 + x_2 - 1$:** with one input on, $z = 0$, so the output is 0. The bias of $-1$ suppresses it. Only when both inputs are on does $z = 1 > 0$ give an output of 1. Here the bias does the real work: the weights are simply 1.
- **OR, $z = x_1 + x_2$:** any single input that is on makes $z > 0$, so the output is 1. Only $(0, 0)$ gives 0.

These are just one choice among infinitely many weight and bias settings that implement the same functions.

### Why a Perceptron Cannot Compute XOR

A perceptron is a **linear classifier**. With two inputs, the boundary between output 0 and output 1 is where the weighted sum equals zero:

$$
w_1 x_1 + w_2 x_2 + b = 0
$$

This is the equation of a straight line. Rearranged into the familiar $y = mx + c$ form, it becomes

$$
x_2 = \left(-\frac{w_1}{w_2}\right) x_1 + \left(-\frac{b}{w_2}\right)
$$

where $-w_1/w_2$ is the slope and $-b/w_2$ is the intercept. Just as $c$ tells where a line starts, the bias decides where the boundary sits. This line is the **decision boundary**: inputs on one side get 0, and inputs on the other side get 1. With more than two inputs, the boundary becomes a flat hyperplane instead of a line, but the idea is the same.

A function whose 0s and 1s can be split by such a straight line is **linearly separable**, and a linearly separable problem needs only one layer of units.

```text
   a) x₁ AND x₂           b) x₁ OR x₂            c) x₁ XOR x₂

x₂                     x₂                     x₂
1  ○         ●         1  ●         ●         1  ●         ○
   │                      │                      │    ?
   │                      │                      │
0  ○─────────○── x₁    0  ○─────────●── x₁    0  ○─────────●── x₁
   0         1            0         1            0         1

● output 1     ○ output 0
```

*The four input pairs plotted in the input plane. For AND, a diagonal line just below $(1, 1)$ cuts off the single 1. For OR, a diagonal line just above $(0, 0)$ cuts off the single 0. For XOR, the two 1s sit on opposite corners, and no line works.*

For AND, a line can cut off the corner $(1, 1)$. For OR, a line can cut off the corner $(0, 0)$. For XOR, the 1s are at $(0, 1)$ and $(1, 0)$, and the 0s at $(0, 0)$ and $(1, 1)$: each class occupies one diagonal of the square. **XOR is not linearly separable.** A curved boundary, such as an ellipse around the two 1s, could separate them, but a single straight line cannot.

⚠️ **Emphasized by instructor:** AND and OR can each be separated by a straight line, but XOR cannot, so XOR cannot be computed by a single perceptron.

:::tip[Think It Through]
**Prompt:** Can a single straight line put $(0, 1)$ and $(1, 0)$ on one side, and $(0, 0)$ and $(1, 1)$ on the other?

**Answer:** No. The two diagonals cross at the same midpoint, $(0.5, 0.5)$. If a straight line put both 1s on one side, their midpoint would also be on that side; but the same reasoning applied to the two 0s puts that midpoint on the other side. No line can do both, so no single perceptron can compute XOR.
:::

#### Why Not Use the Line x₁ = x₂?

The 0s of XOR, $(0, 0)$ and $(1, 1)$, both lie exactly on the line $x_1 = x_2$, while the 1s lie off it. So "output 0 if the point is **on** the line, 1 otherwise" does describe XOR. But a perceptron does not test whether a point is on its line; it tests which **side** of the line the point is on. The two 1s, $(0, 1)$ and $(1, 0)$, lie on **opposite** sides of $x_1 = x_2$, so this line cannot serve as a perceptron's decision boundary.

### Solving XOR with a Layered Network

XOR cannot be computed by one perceptron, but it **can** be computed by a **layered** network of units: more than one layer, not just more than one neuron. The network below uses three ReLU units arranged in two layers.

The design comes from noticing that OR is almost XOR. OR gets three of the four rows right; its only mistake is $(1, 1)$, where it says 1 but XOR needs 0. So the network should **detect that at least one input is on, and then cancel that signal when both are on**. One unit gathers the evidence, another spots the both-on case, and the output unit subtracts the second from the first.

The two units in the middle are **hidden units**, written $h$, because they are neither inputs nor outputs: their values are internal and not directly observed.

```mermaid
flowchart BT
    X1["x₁"] -- "1" --> H1["h₁ (ReLU)"]
    X2["x₂"] -- "1" --> H1
    X1 -- "1" --> H2["h₂ (ReLU)"]
    X2 -- "1" --> H2
    B1["+1"] -- "0" --> H1
    B1 -- "−1" --> H2
    H1 -- "1" --> Y["y₁ (ReLU)"]
    H2 -- "−2" --> Y
    B2["+1"] -- "0" --> Y
```

*The XOR network, read from bottom to top. Both hidden units receive both inputs with weight 1; they differ only in their bias. The output unit adds $h_1$ and subtracts $2h_2$.*

$$
h_1 = \text{ReLU}(x_1 + x_2) \qquad h_2 = \text{ReLU}(x_1 + x_2 - 1) \qquad y_1 = \text{ReLU}(h_1 - 2h_2)
$$

- **$h_1$ counts how many inputs are on.** It is positive whenever OR is true, but it is a count (0, 1 or 2), not a 0/1 gate.
- **$h_2$ fires only when both inputs are on.** Its bias of $-1$ exactly cancels a single active input, just as in the AND perceptron.
- **$y_1$ subtracts the both-on case.** It passes on $h_1$ unless $h_2$ is active, in which case the $-2$ weight cancels it.

| $(x_1, x_2)$ | $x_1 + x_2$ | $h_1$ | $h_2$ | $y_1 = \text{ReLU}(h_1 - 2h_2)$ | XOR |
| --- | ---: | ---: | ---: | ---: | ---: |
| $(0, 0)$ | 0 | 0 | $\text{ReLU}(-1) = 0$ | $0$ | 0 ✓ |
| $(0, 1)$ | 1 | 1 | $\text{ReLU}(0) = 0$ | $1$ | 1 ✓ |
| $(1, 0)$ | 1 | 1 | $\text{ReLU}(0) = 0$ | $1$ | 1 ✓ |
| $(1, 1)$ | 2 | 2 | $\text{ReLU}(1) = 1$ | $\text{ReLU}(2 - 2) = 0$ | 0 ✓ |

The same construction works with sigmoid units instead of ReLU.

⚠️ **Emphasized by instructor:** be able to design such a network yourself. Start from what the output must do (keep OR, suppress AND), then choose weights that give the OR-like unit a positive path to the output and give the AND-like unit a negative weight that suppresses it.

:::tip[Think It Through]
**Prompt:** Trace $(1, 0)$ and $(1, 1)$ through the XOR network. What are $(h_1, h_2, y_1)$ in each case? Why does the connection from $h_2$ to the output need a weight of $-2$ rather than $-1$?

**Answer:** For $(1, 0)$: $h_1 = \text{ReLU}(1) = 1$, $h_2 = \text{ReLU}(0) = 0$, and $y_1 = \text{ReLU}(1) = 1$. For $(1, 1)$: $h_1 = \text{ReLU}(2) = 2$, $h_2 = \text{ReLU}(1) = 1$, and $y_1 = \text{ReLU}(2 - 2) = 0$. When both inputs are on, $h_1$ counts **two**, so the both-on signal must subtract 2. A weight of $-1$ would leave $y_1 = \text{ReLU}(2 - 1) = 1$, which is wrong. With only one input on, $h_2 = 0$, so the $-2$ has nothing to subtract.
:::

### The Hidden Representation

The hidden layer does not draw a cleverer boundary in the original input space. It **maps each input to new coordinates** $(h_1, h_2)$, and in those coordinates a plain straight line is enough.

```text
a) Original input space          b) Hidden space (h₁, h₂)

x₂                               h₂
1  ●         ○                   1  │                    ○ (1,1)→(2,1)
   │                                │               ╱
   │                                │          ╱
   │                                │     ╱
0  ○─────────●── x₁              0  ○──╱────────●────────┼── h₁
   0         1                      0           1        2
                                 (0,0)→(0,0)   (0,1),(1,0)→(1,0)

● XOR = 1     ○ XOR = 0     ╱ separator h₁ − 2h₂ = 0.5
```

*The hidden layer forms a new representation of the input. The two positive inputs $(0, 1)$ and $(1, 0)$ both map to the single point $h = (1, 0)$, and the dashed line now separates them from the negatives.*

In hidden space, the four inputs become $(0, 0)$, $(1, 0)$, $(1, 0)$ and $(2, 1)$. The two XOR-positive inputs **merge** into one point, so the line $h_1 - 2h_2 = 0.5$ separates the 1s from the 0s. The output unit only has to do the easy, linearly separable part of the job.

Both spaces are two-dimensional. The gain does not come from adding an axis; it comes from computing new coordinates non-linearly, so that the problem becomes linearly separable. A useful picture is folding a sheet of paper: the two positive dots cannot be cut from the negative ones with one straight cut, but after folding the paper so that they land on top of each other, one straight cut works. A hidden layer acts like that fold.

Here the weights were chosen by hand. In real networks the weights are **learned** from data by training, so hidden layers learn by themselves to form representations that make the task easier. This ability to learn useful representations of the input automatically is one of the key advantages of neural networks.

:::tip[Think It Through]
**Prompt:** Remove the ReLU from $h_2$, so that it outputs $x_1 + x_2 - 1$ directly. Where does the input $(0, 0)$ land in hidden space, and can one straight line still separate the 1s from the 0s?

**Answer:** $(0, 0)$ lands at $(h_1, h_2) = (0, -1)$: $h_2 = -1$, while $h_1 = \text{ReLU}(0) = 0$. The hidden points are then $(0, -1)$ for target 0, $(1, 0)$ for target 1, and $(2, 1)$ for target 0. All three lie on the same straight line, $h_2 = h_1 - 1$, with the positive point exactly in the middle of the two negatives, so no straight line can separate them. The old separator also fails, because $h_1 - 2h_2 = 2$ at $(0, -1)$ puts that point on the positive side. ReLU clips $-1$ to 0, which moves $(0, 0)$ off that line and makes separation possible: the non-linear bend is what makes the solution work.
:::

<details className="alert alert--info">
<summary>Test Your Understanding</summary>

**Questions**

1. A single perceptron predicts 1 when $w_1 x_1 + w_2 x_2 + b > 0$, and 0 otherwise. Explain briefly why it cannot compute XOR.
2. In the two-hidden-unit ReLU network, $h_1 = \text{ReLU}(x_1 + x_2)$, $h_2 = \text{ReLU}(x_1 + x_2 - 1)$, and $y = \text{ReLU}(h_1 - 2h_2)$. Calculate $(h_1, h_2, y)$ for input $(1, 1)$, and explain why the $-2$ weight matters.

**Answers**

1. The perceptron's decision boundary, $w_1 x_1 + w_2 x_2 + b = 0$, is a single straight line in the $x_1$–$x_2$ plane, with output 1 on one side and 0 on the other. XOR's 1s, $(0, 1)$ and $(1, 0)$, and its 0s, $(0, 0)$ and $(1, 1)$, lie on opposite diagonals of the square, so no straight line can separate them. XOR is not linearly separable, so a single perceptron cannot compute it.
2. $h_1 = \text{ReLU}(2) = 2$, $h_2 = \text{ReLU}(1) = 1$, and $y = \text{ReLU}(2 - 2) = 0$. $h_1$ counts how many inputs are on, and $h_2$ fires only when both are on. In the both-on case $h_1$ counts 2, so $h_2$'s connection needs weight $-2$ to cancel it completely; a weight of $-1$ would leave $y = 1$, which is wrong for XOR.

</details>

## Feedforward Networks

The XOR network showed why a hidden layer is useful: it recomputes the inputs as features that are easier for the output layer to work with. A **feedforward network** generalizes that arrangement. Information moves from input to output without any cycles, and in a **fully connected** layer, every unit receives every output from the preceding layer.

```mermaid
flowchart BT
    X["Input vector x"] -- "Weights W" --> H["Hidden vector h"]
    B["+1"] -- "Bias weights b" --> H
    H -- "Weights U" --> Y["Output vector y"]
```

*Read from bottom to top. Each arrow from a vector represents the connections between a pair of layers, not a single connection.*

A fully connected feedforward network with hidden layers is often called a **multilayer perceptron (MLP)**, even though its units need not be hard-threshold perceptrons. With one hidden layer and one output layer it already has two layers that perform computations; the input is not counted in this convention. Since counting conventions vary, it is clearer to say which layers are present.

### One Layer: One Output or One Score per Class

Binary logistic regression is a classifier, not linear regression. It computes a weighted sum and applies a sigmoid, $y = \sigma(w \cdot x + b)$. The result is one scalar: for binary sentiment, it can represent the probability of positive sentiment, with $1-y$ giving the probability of negative sentiment.

![Binary classifier: all inputs feed one sigmoid unit with a single bias](./attachments/NLP%20FFN%20Slide%2025.png)

*Each input contributes to the same sigmoid unit. There is one weight per input and one bias, represented by the connection from $+1$.*

For a task with several mutually exclusive classes, such as choosing a part-of-speech tag, the output layer can compute one score per class: $z = Wx + b$. There is one row of $W$ and one component of $b$ for each class. Softmax then turns the whole vector of scores into a probability vector, $y = \operatorname{softmax}(z)$.

![Multiclass output layer computing one score per class before softmax](./attachments/NLP%20FFN%20Slide%2026.png)

*Each output receives all the inputs and its own bias. Although the diagram shows separate output nodes, softmax normalizes their scores together, not independently.*

:::tip[Think It Through]
**Prompt:** If a classifier must choose among several classes, why might a vector of outputs be more useful than just one scalar?

**Answer:** A vector provides one score for every class. Softmax converts those scores together into a probability distribution, so the classifier can compare the classes and choose the most probable one. In binary classification a single probability suffices because it also determines its complement.
:::

### Softmax: From Logits to Probabilities

The raw scores going into softmax are called **logits**. Softmax exponentiates each logit and divides it by the sum of all the exponentials:

$$
y_i = [\operatorname{softmax}(z)]_i = \frac{e^{z_i}}{\sum_{j=1}^{k} e^{z_j}}
$$

For multiple classes and finite logits, each probability is strictly between 0 and 1, and together they sum to 1. This is normalization, not averaging the scores. For two classes, the probability of the first is $\sigma(z_1-z_2)$, which shows how softmax generalizes the binary sigmoid.

![Softmax worked example turning logits into probabilities](./attachments/NLP%20FFN%20Slide%2027.png)

*In the example, the largest logit, $3.2$, receives about $74\%$ of the probability. Negative logits still receive positive probabilities; for example, $-1.5$ receives about $0.0067$.*

:::tip[Think It Through]
**Prompt:** If $z = [2,2,2]$, what probability does softmax give each class? What if $z = [102,102,102]$?

**Answer:** Each class gets exactly $\tfrac{1}{3}$ in both cases. The logits are tied, so their exponentials are identical. Adding $100$ to every logit multiplies each numerator and the denominator by the same factor $e^{100}$, which cancels.
:::

:::tip[Think It Through]
**Prompt:** In the worked example, $3.2$ is less than three times the next score, $1.2$, yet it gets about seven times the probability. Which step of softmax causes that?

**Answer:** Exponentiation causes it. The denominator is shared, so the ratio of probabilities is $e^{3.2}/e^{1.2} = e^{3.2-1.2} = e^2 \approx 7.4$. The difference between the logits, not their ratio, controls how far apart their probabilities are relative to each other.
:::

### Two Layers: Learning Intermediate Features

A one-layer classifier makes its decision directly from the inputs. A two-layer classifier first computes $h = g(Wx + b)$, where $g$ applies an activation such as ReLU or tanh to each hidden pre-activation. This lets the model learn useful intermediate features instead of requiring every feature to be designed by hand. The XOR network illustrates what these features can do, even though its weights were chosen by hand. In deeper networks, later layers can combine the features computed by earlier layers.

![Two-layer network combining hidden features into one sigmoid output](./attachments/NLP%20FFN%20Slide%2028.png)

*For a scalar output, the output layer combines the hidden features into one score $z = Uh$ and applies a sigmoid, $y = \sigma(z)$. This example omits the output bias.*

![Highlighted weight W_ji from input i to hidden unit j](./attachments/NLP%20FFN%20Slide%2029.png)

*The highlighted connection illustrates $W_{ji}$: the weight from input $i$ to hidden unit $j$. Each row gathers the incoming weights for one hidden unit.*

![Two-layer network with one output row per class and softmax](./attachments/NLP%20FFN%20Slide%2031.png)

*For a multi-class output, $U$ has one row per class. The vector $z = Uh$ contains all the logits, and $y = \operatorname{softmax}(z)$ gives the class probabilities.*

If there are $n_0$ input features, $n_1$ hidden units and $n_2$ outputs, the column-vector convention gives:

| Quantity | Meaning | Shape |
| --- | --- | --- |
| $x$ | Input features | $n_0 \times 1$ |
| $W$ | Input-to-hidden weights | $n_1 \times n_0$ |
| $b$, $h$ | Hidden bias and hidden activations | $n_1 \times 1$ |
| $U$ | Hidden-to-output weights | $n_2 \times n_1$ |
| $z$, $y$ | Output scores and final output | $n_2 \times 1$ |

:::tip[Think It Through]
**Prompt:** A sentiment classifier has 4 input features, 3 hidden units, and 3 output classes (positive, negative, neutral). What are the shapes of $W$, $b$, $U$, and $y$?

**Answer:** $W$ is $3\times4$, $b$ is $3\times1$, $U$ is $3\times3$, and $y$ is $3\times1$. Multiplying $W$ by the $4\times1$ input gives a $3\times1$ column, so $b$ must match it. Multiplying $U$ by the $3\times1$ hidden vector gives a $3\times1$ logit column, which retains its shape after softmax.
:::

:::tip[Think It Through]
**Prompt:** To compute hidden unit $h_2$, which part of $W$ do you need: a row or a column? Why?

**Answer:** Row 2 contains the weight from each input to hidden unit 2. Take that row's dot product with $x$, add $b_2$, and apply the hidden activation to get $h_2$.
:::

### Layer Notation and the Forward Pass

Instead of giving each weight matrix its own letter, label it with the layer that receives its connections. Start with $a^{[0]} = x$. At each layer $i$, first compute the pre-activation $z^{[i]}$, then apply that layer's activation function $g^{[i]}$ to get $a^{[i]}$:

$$
z^{[i]} = W^{[i]}a^{[i-1]} + b^{[i]}, \qquad a^{[i]} = g^{[i]}(z^{[i]}), \qquad i=1,\ldots,n
$$

![Layer-indexed forward pass with per-layer weights, biases, and activations](./attachments/NLP%20FFN%20Slide%2032.png)

*The first layer turns the inputs into hidden activations; the second turns those hidden activations into the network's output. The hidden layer can use ReLU while the output uses sigmoid or softmax.*

![Weighted-sum and activation steps repeating across layers](./attachments/NLP%20FFN%20Slide%2033.png)

*The same weighted-sum and activation steps repeat until the final layer. The neuron at the top right shows these steps for one unit.*

⚠️ **Emphasized by instructor:** layer $i$ uses its own weights $W^{[i]}$ and bias $b^{[i]}$, but its input is the **previous** layer's activation, $a^{[i-1]}$.

The final activation is the prediction, $\hat y = a^{[n]}$. Training compares it with the true target $y$ using a loss. Softmax produces the probability distribution; cross-entropy is a loss that can compare it with the target, not an output activation.

:::tip[Think It Through]
**Prompt:** In a 3-layer network ($n=3$), which activation vector is multiplied by $W^{[3]}$, and what is $\hat y$?

**Answer:** $W^{[3]}$ multiplies $a^{[2]}$, the activation from the previous layer. After the bias and activation are applied, the computed output is $\hat y = a^{[3]}$. Training compares that prediction with the true $y$ to measure error.
:::

### Folding the Bias into the Weight Matrix

The separate bias term can be absorbed into the matrix without changing the computation. Prepend a constant $x_0 = 1$ to the input and store $b_j$ as $W_{j0}$, the new first entry in row $j$. The extra term in the weighted sum is $W_{j0}x_0 = b_j$:

$$
h_j = g\!\left(\sum_{i=1}^{n_0} W_{ji}x_i + b_j\right)
    = g\!\left(\sum_{i=0}^{n_0} W_{ji}x_i\right)
$$

![Bias absorbed into the weight matrix via a constant input x0 = 1](./attachments/NLP%20FFN%20Slide%2035.png)

*The separate $+b$ is gone from the formula, but the bias is still present in column 0 of the expanded $W$.*

![Separate bias connections versus bias weights from x0 = 1](./attachments/NLP%20FFN%20Slide%2036.png)

*The green links do the same job on both sides. On the left they carry the separate biases; on the right they are the connections from $x_0=1$ and belong to $W$.*

The same convention works between any two layers: prepend $a_0^{[i-1]}=1$ before the matrix multiplication for layer $i$. This constant is not a computed activation or a new destination unit. It adds one **column** to the weight matrix, never another row.

:::tip[Think It Through]
**Prompt:** In the network with 4 inputs, 3 hidden units, and 3 classes, after the bias trick what shape is $W$, and where in $W$ have the values of $b$ gone?

**Answer:** $W$ grows from $3\times4$ to $3\times5$. The three values of $b$ form column 0, and row $j$ receives $b_j$ because the new input is always 1. If the same convention is applied at the output, $U$ grows from $3\times3$ to $3\times4$; its added column is all zeros if the original output layer had no bias.
:::

<details className="alert alert--success">
<summary>From Previous Question Papers</summary>

**Questions**

1. A word-prediction network uses the embeddings of two context words to choose the next word from a three-word vocabulary. It has two hidden units and three output units. The reported output probabilities sum to more than 1. Why is that wrong? *(2024 Mid-sem Makeup Q4.1)*
2. The hidden activations are given as $[1,1]$, and the stated range is from $-1$ to $1$. Which of the activations studied matches that range? *(2024 Mid-sem Makeup Q4.2)*
3. Using those hidden values, compute the corrected probabilities if the weights from the hidden layer are $[0.435,0.946]$, $[0.407,0.761]$, and $[0.255,0.917]$ for the three outputs, with no output bias. *(2024 Mid-sem Makeup Q4.3)*

**Answers**

1. The three outputs describe mutually exclusive possibilities that exhaust the vocabulary, so their probabilities must sum to 1.
2. Among sigmoid, tanh, and ReLU, **tanh** is the match. For finite inputs its exact range is $(-1,1)$, so $1$ is a limiting value, not an exact finite-input output. Use the stated $[1,1]$ for the next calculation.
3. With both hidden values set to 1, the logits are $[1.381,1.168,1.172]$. Exponentiate each and divide by the total, approximately $10.4227$, to get $[0.3817,0.3085,0.3097]$ after rounding.

</details>

<details className="alert alert--info">
<summary>Test Your Understanding</summary>

**Questions**

1. A classifier has logits $z=[0,\ln 2,\ln 3,\ln 4]$. What probability distribution does softmax produce, and which class has the highest probability?
2. A network has 5 input features, 4 hidden units, and 3 output classes. Using column vectors and the bias trick (a constant 1 added to the input and hidden layers), what are the dimensions of the weight matrices from input to hidden and hidden to output?

**Answers**

1. The exponentials are $[1,2,3,4]$ and sum to 10. The distribution is $[0.1,0.2,0.3,0.4]$, so the fourth class has the highest probability ($40\%$).
2. The input-to-hidden matrix is $4\times6$: four rows for the four hidden units and six columns for the five input features plus the constant. The hidden-to-output matrix is $3\times5$: three rows for the three output classes and five columns for the four hidden activations plus the constant. The bias changes the number of columns, not the number of real units in the next layer.

</details>

## Feedforward Networks for NLP Classification

A text classifier assigns a label to a review or document. Binary sentiment classification chooses positive or negative sentiment; a multiclass classifier might choose GOOD, BAD, or AVERAGE. Feedforward networks make these decisions by turning a numerical representation of the text into hidden features and then class probabilities. Text classification and language modelling are two useful applications of this machinery, although these simple networks are not the most powerful architectures available.

The central design choice is what information reaches the network. A hidden layer can learn non-linear relationships among its inputs, but it cannot recover word order or relationships that the input representation has already discarded.

### Hand-Designed Sentiment Features

A simple sentiment classifier can reuse the document features used in logistic regression. Each review becomes a vector of six numbers:

![Six hand-designed sentiment features extracted from a review](./attachments/NLP%20FFN%20Slide%2039.png)

| Feature | Meaning |
| --- | --- |
| $x_1$ | Count of words belonging to a positive-sentiment lexicon |
| $x_2$ | Count of words belonging to a negative-sentiment lexicon |
| $x_3$ | 1 if the word "no" appears anywhere in the document; otherwise 0 |
| $x_4$ | Count of first- and second-person pronouns |
| $x_5$ | 1 if "!" appears; otherwise 0 |
| $x_6$ | Logarithm of the document's word count |

These features mix counts, binary flags, and a transformed count; they are not all binary. In particular, $x_6$ is a feature in its own right, not a denominator used to normalize the other features.

![Sentiment network: features through W to hidden units, then U to a sigmoid output](./attachments/NLP%20FFN%20Slide%2038.png)

*The input features feed a hidden layer through $W$, and the hidden activations feed a single sigmoid output through $U$. The sigmoid produces a continuous probability of positive sentiment; the eventual classification decision is 0 or 1.*

### What a Non-Linear Hidden Layer Adds

Logistic regression combines the input features directly into one score. Adding a hidden layer first computes new features, $h=g(Wx+b)$, and then combines them into the output, $\hat y=\sigma(Uh)$. A non-linear $g$ allows the hidden features to reflect interactions rather than only additive contributions.

![Logistic regression compared with a network adding a non-linear hidden layer](./attachments/NLP%20FFN%20Slide%2040.png)

*On the left, each input contributes directly to the sigmoid score. On the right, the hidden units combine the inputs before the output unit makes its decision.*

⚠️ **Emphasized by instructor:** non-linear hidden features can capture interactions among the original features, but adding a layer does not guarantee better performance.

For example, a hidden feature could respond differently to a positive-lexicon count when the "no" flag is also on. However, that flag only says that "no" occurs somewhere; it does not say which word it modifies. The network can learn an interaction between the available counts and flags, not reconstruct the original sentence from them.

:::tip[Think It Through]
**Prompt:** What could a hidden layer learn beyond the hand-designed sentiment features, and why does adding it not necessarily improve the result?

**Answer:** It could learn non-linear combinations, such as an interaction between the presence of "no" and positive lexical words. Improvement is not guaranteed because the input features are simplistic and discard local relationships. A document-wide "no" flag cannot identify which positive word, if any, is negated.
:::

### Representation Learning with Embeddings

Instead of defining every feature by hand, use learned representations such as word embeddings. An embedding gives each word a dense numerical vector, and the hidden layer can combine those vectors into features useful for classification.

![Sentiment network whose inputs come from learned word embeddings](./attachments/NLP%20FFN%20Slide%2041.png)

*The network structure remains similar, but its inputs now come from learned embeddings rather than manually chosen document features.*

A class-membership indicator answers a predefined yes/no question. A dense embedding instead represents a word through several learned coordinates. Words that share contexts can acquire related representations. The car-viewpoint analogy helps distinguish a representation from the thing it represents: different views can describe the same underlying object, while a useful representation captures information that matters for the task.

**Static embeddings** assign the same vector to a word wherever it occurs. **Contextual embeddings** allow a word's representation to depend on its surrounding text. The lookup examples here use static embeddings.

#### Lookup and Ordered Concatenation

For the text "The dessert is", suppose the word IDs are 534, 23864, and 7. An embedding table $E$ contains one row per vocabulary word and $d$ columns. Looking up those three IDs produces three $d$-dimensional vectors; concatenating them in word order produces one $3d$-dimensional input.

```mermaid
flowchart BT
    T["The: ID 534"] --> ET["Embedding E, row 534"]
    D["dessert: ID 23864"] --> ED["Embedding E, row 23864"]
    I["is: ID 7"] --> EI["Embedding E, row 7"]
    ET & ED & EI --> X["Ordered concatenation x: 3d by 1"]
    X -->|"W: dh by 3d, plus b"| H["Hidden h: dh by 1"]
    H -->|"U: 1 by dh"| Y["Sigmoid: probability of positive sentiment"]
```

*Read upward: each word selects a row of the same embedding table; the three vectors are placed in separate ordered slots before the hidden layer combines them. The single sentiment output requires one row of $U$.*

⚠️ **Emphasized by instructor:** weight matrices have one row per destination unit and one column per source component. Here $3d$ means three words times $d$ coordinates per word, not three coordinates per word.

| Quantity | Shape |
| --- | --- |
| Embedding table $E$ | $|V|\times d$ |
| Concatenated input $x$ | $3d\times1$ |
| Input-to-hidden weights $W$ | $d_h\times3d$ |
| Hidden bias $b$ and hidden output $h$ | $d_h\times1$ |
| Hidden-to-output weights $U$ for binary sigmoid sentiment | $1\times d_h$ |
| Sentiment probability $\hat y$ | $1\times1$ |

An output matrix with $|V|$ rows instead belongs to a vocabulary-prediction task with one output per word, not this single-output sentiment classifier.

:::tip[Think It Through]
**Prompt:** With three 50-dimensional word embeddings, eight hidden units, and one sigmoid sentiment output, what are the shapes of $x$, $W$, and $U$?

**Answer:** Ordered concatenation gives $x:150\times1$. The eight hidden units require $W:8\times150$, and the single output requires $U:1\times8$. The hidden representation is $8\times1$.
:::

#### Why Lookup Is a Matrix Product

A one-hot row vector $o_w$ has a 1 at word $w$'s vocabulary ID and zeros elsewhere. Multiplying it by $E$ selects exactly that word's embedding:

$$
o_w E=E_{w,:},\qquad
(1\times|V|)(|V|\times d)=(1\times d)
$$

```mermaid
flowchart LR
    O["One-hot dessert: 1 at ID 23864"] -->|"Multiply by E"| R["Select row 23864: d coordinates"]
```

*All other rows contribute zero. In practice, a lookup can index the row directly instead of constructing and multiplying a mostly-zero vector.*

The embedding table is a learnable parameter matrix. The row-vector lookup above can be transposed into the column-vector convention used for $x$.

### Handling Reviews of Different Lengths

Concatenation assumes a fixed number of word slots, but reviews contain different numbers of words. A fixed weight matrix cannot accept an arbitrarily changing number of input components.

![Fixed ordered slots versus pooling for variable-length reviews](./attachments/NLP%20FFN%20Slide%2043.png)

*The two simple approaches are to reserve a fixed number of ordered slots or to combine all word vectors into one fixed-dimensional sentence vector.*

- **Padding and truncation:** reserve enough slots for the longest training review, fill unused slots with zero embeddings, and truncate longer reviews at test time. The retained words keep their ordered positions, but truncation discards the excess words.
- **Mean pooling:** average all the word embeddings coordinate by coordinate.
- **Max pooling:** take the largest value in each coordinate across all the word embeddings. Different coordinates may come from different words.

Both pooling methods produce a $d$-dimensional vector regardless of the number of words. For two embeddings $[2,-1]$ and $[0,3]$, the mean is $[1,1]$ and the coordinatewise maximum is $[2,3]$.

| Representation of $n$ words | Input dimension | Preserves order? |
| --- | --- | --- |
| Ordered concatenation | $nd$ | Yes, through separate slots |
| Mean pooling | $d$ | No |
| Coordinatewise max pooling | $d$ | No |

Pooling is order-independent. With static embeddings, "dog bites man" and "man bites dog" contain the same collection of vectors, so their mean and max pooled inputs are identical. Ordered concatenation distinguishes them when the exchanged word vectors differ. Once two inputs are identical, any deterministic sequence of hidden layers gives the same output for both.

:::tip[Think It Through]
**Prompt:** Suppose "dog bites man" and "man bites dog" use the same fixed embedding for each word. Would concatenation, mean pooling, and max pooling give the classifier the same or different inputs for these sentences? If two inputs are identical, can adding another hidden layer recover the difference?

**Answer:** Concatenation gives different inputs when the embeddings for "dog" and "man" differ, because their slots are exchanged. Mean and max pooling give identical inputs because they combine the same vectors independently of order. No number of later deterministic hidden layers can recover a distinction that is absent from the input.
:::

### Multiclass Sentiment Outputs

For mutually exclusive labels such as GOOD, BAD, and AVERAGE, compute one logit per class and normalize them jointly with softmax. A hidden layer with eight units therefore needs $U:3\times8$ rather than the binary classifier's $1\times8$.

![GOOD, BAD, AVERAGE outputs normalized jointly by softmax](./attachments/NLP%20FFN%20Slide%2044.png)

*Each output receives all hidden activations. Softmax turns the vector of logits into one distribution over the possible labels; the number of output units must equal the number of classes.*

$$
z=Uh,\qquad
\hat y_i=\frac{e^{z_i}}{\sum_{j=1}^{k}e^{z_j}},\qquad i=1,\ldots,k
$$

The denominator sums exponentiated logits, not the number of classes. The predicted label is the class with the largest probability.

### Processing Several Examples in a Batch

The same network can process several reviews together. Stack $m$ input examples as rows of $X$, giving shape $m\times n$ for $n$ input features. Since $W$ still has destination rows and source columns, use its transpose:

$$
H=g(XW^\top+b),\qquad Z=HU^\top,\qquad
\hat Y=\operatorname{softmax}(Z)\text{ row by row}
$$

The hidden bias is added to each row. If there are $d_h$ hidden units and $k$ classes, $H$ has shape $m\times d_h$, while $Z$ and $\hat Y$ have shape $m\times k$. Each row of $\hat Y$ is a separate review's probability distribution, not one distribution shared across the batch.

### Worked Design: A Restaurant Review Classifier

Consider the restaurant review "The gulab jamoon is really quite good here." The task is to classify it as GOOD, BAD, or AVERAGE using three hidden units. The eight provided word embeddings each have three coordinates:

| Word | Coordinate 1 | Coordinate 2 | Coordinate 3 |
| --- | --- | --- | --- |
| the | 0.1 | 0.2 | 0.3 |
| gulab | 0.4 | 0.5 | 0.6 |
| jamoon | 0.7 | 0.8 | 0.9 |
| is | 0.2 | 0.1 | 0.4 |
| really | 0.5 | 0.7 | 0.2 |
| quite | 0.9 | 0.6 | 0.3 |
| good | 0.3 | 0.8 | 0.5 |
| here | 0.6 | 0.1 | 0.7 |

The coordinate sums are $[3.7,3.8,3.9]$. Mean pooling divides by eight, giving $x=[0.4625,0.4750,0.4875]^\top$. Sum pooling is also a valid design here.

Compute $h=g(Wx+b)$ with $W:3\times3$ and $b:3\times1$. Use sigmoid or ReLU for the three hidden units. Then compute three logits with $U:3\times3$ and apply softmax.

```mermaid
flowchart LR
    E["Eight word embeddings: three coordinates each"] --> P["Mean pooling: x = [0.4625, 0.4750, 0.4875]"]
    P -->|"W and b"| H1["h1"]
    P --> H2["h2"]
    P --> H3["h3"]
    H1 & H2 & H3 -->|"U"| S["Three logits and softmax"]
    S --> O["P GOOD, P BAD, P AVERAGE"]
```

*Pooling creates three input components, every hidden unit receives all three, and every output receives all three hidden activations.*

The positive review has target $y=[1,0,0]^\top$ in class order GOOD, BAD, AVERAGE. This is a training label, not a claim that softmax produces exact zeros and ones for finite logits. Without weights, the network's actual output probabilities cannot be calculated.

<details className="alert alert--success">
<summary>From Previous Question Papers</summary>

**Questions**

1. Given the eight three-dimensional embeddings for "The gulab jamoon is really quite good here", design a GOOD/BAD/AVERAGE sentiment classifier with three hidden nodes. Include the architecture with input values, activation functions, and expected target. Weights and computed output values are not required. *(Jan 2024 Mid-sem Regular Q3(a))*

**Answers**

1. Mean-pool the embeddings to $x=[0.4625,0.4750,0.4875]^\top$; sum pooling to $[3.7,3.8,3.9]^\top$ is also accepted. Connect this input to three hidden units using $W:3\times3$ and $b:3\times1$, with sigmoid or ReLU. Use $U:3\times3$ to produce three logits and apply softmax for GOOD, BAD, AVERAGE. The target is $[1,0,0]^\top$. The diagram above shows these connections; actual predicted probabilities require the weights.

</details>

<details className="alert alert--info">
<summary>Test Your Understanding</summary>

**Questions**

1. A review has 8 words, each represented by a 50-dimensional embedding. If you mean-pool them, then use a hidden layer with 6 units and a 3-class softmax output, what are the shapes of the pooled input, hidden-layer weight matrix, and output-layer weight matrix?
2. Why might adding a nonlinear hidden layer help a sentiment classifier using the six hand-designed features, and what limitation remains if those features have already discarded useful information?

**Answers**

1. The pooled input is $50\times1$, the hidden-layer weight matrix is $6\times50$, and the output-layer weight matrix is $3\times6$. Pooling preserves embedding dimension, not the number of word slots.
2. A non-linear hidden layer can learn interactions among the available features. The six features are aggregate counts and flags, so they discard word order and local relationships, such as which word "no" modifies. Extra layers cannot recover distinctions absent from the input, and improved classification is not guaranteed.

</details>

## Feedforward Neural Language Models

A language model calculates the probability of the next word in a sequence given some history. N-gram models do this by counting exact word sequences in a corpus. Neural language models do the same job with a network: they read the previous words as embeddings and output a probability distribution over the whole vocabulary. Neural language models far outperform n-gram models. State-of-the-art neural language models use more powerful architectures such as Transformers, but even a simple feedforward language model does almost as well, and it reuses exactly the machinery already built: embeddings, a hidden layer, and a softmax output.

### The Sliding Context Window

The task is to predict the next word $w_t$ given the prior words $w_{t-1}, w_{t-2}, w_{t-3},\ldots$. The difficulty is that the history has arbitrary length, while a feedforward network needs a fixed-size input. The solution is a **sliding window of fixed length**: keep only the most recent $N-1$ words and ignore everything earlier.

$$
P(w_t\mid w_1,\ldots,w_{t-1})\approx P(w_t\mid w_{t-N+1},\ldots,w_{t-1})
$$

This is the same Markov-style approximation used by n-gram models. The difference lies in how the probability is computed from that window: by a network over embeddings rather than by counts. As prediction moves along the text, the window slides forward one word at a time.

:::tip[Think It Through]
**Prompt:** With a three-word context window, what context is used to predict "on" in "the cat sat on the mat"? When the target moves on to the next word, which word leaves the window?

**Answer:** To predict "on", the context is "the cat sat". To predict the following word, the window slides one step to "cat sat on", so "the" leaves the window. The learner correctly identified that the first word drops out as the window moves; the precise indexing is that the window always holds the three words immediately before the target.
:::

### Architecture of a Feedforward Language Model

Consider the text "… and thanks for all the ?", where the model must predict the word after "the". With a three-word window, the context is "for all the".

![Feedforward language model: embedding lookup, concatenation, hidden layer, softmax over the vocabulary](./attachments/NLP%20FFN%20Slide%2047.png)

*Read the figure from bottom to top. Each of the three context words selects its row from the shared embedding matrix $E$. The three embeddings are concatenated in order into a $3d\times1$ projection layer, mapped by $W$ to a $d_h\times1$ hidden layer, and mapped by $U$ to one score per vocabulary word. Softmax turns those $|V|$ scores into probabilities such as $p(\text{aardvark}\mid\ldots)$, $p(\text{fish}\mid\ldots)$, and $p(\text{for}\mid\ldots)$.*

The forward pass has four stages:

1. **Embedding lookup:** each context word retrieves its $d$-dimensional row from $E$, which has shape $|V|\times d$. The same $E$ is shared by all window positions.
2. **Concatenation:** the embeddings are joined in order, giving $x:3d\times1$. Concatenation, unlike pooling, keeps track of which word was in which position.
3. **Hidden layer:** $h=g(Wx+b)$, with $W:d_h\times3d$ and $h:d_h\times1$.
4. **Output layer:** $z=Uh$ with $U:|V|\times d_h$, then $\hat y=\operatorname{softmax}(z)$, giving $\hat y:|V|\times1$.

```mermaid
flowchart LR
    C["Context: for, all, the"] -->|"lookup in E"| X["Concatenated x: 3d × 1"]
    X -->|"W: dh × 3d, then g"| H["Hidden h: dh × 1"]
    H -->|"U: V-size × dh"| Z["Scores z: V-size × 1"]
    Z -->|"softmax"| Y["ŷ: probability of every vocabulary word"]
```

*The output layer has one unit per vocabulary word, so the predicted next word is the one with the largest probability.*

Next-word prediction is a classification over the entire vocabulary. The output must be a full probability distribution with one probability per candidate word, which is why it uses softmax rather than a single sigmoid output or unnormalized continuous scores.

#### Which Shapes Depend on Context Length and Vocabulary?

The shapes respond differently to the two design choices: how many context words are used, and how large the vocabulary is.

| Change | $E$ | $x$ | $W$ | $U$ | $\hat y$ |
| --- | --- | --- | --- | --- | --- |
| General case, $N-1$ context words | $\lvert V\rvert\times d$ | $(N-1)d\times1$ | $d_h\times(N-1)d$ | $\lvert V\rvert\times d_h$ | $\lvert V\rvert\times1$ |
| Longer context window | Unchanged | Grows | Gains columns | Unchanged | Unchanged |
| Larger vocabulary | Gains rows | Unchanged | Unchanged | Gains rows | Grows |

:::tip[Think It Through]
**Prompt:** If the context window grows from three words to four, which of $E$, $W$, and $U$ change shape, and why?

**Answer:** Only $W$ changes. The input $x$ gains one more $d$-dimensional embedding block, growing from $3d\times1$ to $4d\times1$, so $W$ grows from $d_h\times3d$ to $d_h\times4d$. $E$ is a lookup table with one row per vocabulary word, so it does not depend on how many words are looked up. $U$ maps the hidden layer to the vocabulary, so it is also unchanged. The learner initially included $E$ as changing, because the concatenated input grows; the concatenated vector is $x$, not the shared table $E$.
:::

:::tip[Think It Through]
**Prompt:** If the vocabulary doubles from $k$ words to $2k$ words while the context length and $d$ stay fixed, what happens to $x$, $E$, $W$, and $U$?

**Answer:** $x$ is unchanged because it still holds the same number of $d$-dimensional embeddings. $E$ grows from $k\times d$ to $2k\times d$ because every vocabulary word needs its own embedding row. $W$ is unchanged because it only connects $x$ to the hidden layer. $U$ also changes, from $k\times d_h$ to $2k\times d_h$, because the output layer needs one score for every vocabulary word. The learner correctly identified the changes to $x$, $E$, and $W$, but initially said $U$ was unchanged.
:::

### Why Embeddings Help: Generalizing to Unseen Contexts

An n-gram model can only assign useful probability to word sequences it has counted. A neural language model represents words by embeddings, and words used in similar contexts tend to have nearby embeddings. This lets the model generalize to contexts it has never seen.

Suppose training contained "the cat gets fed" but never "the dog gets fed". Because the embeddings of "cat" and "dog" are similar, the input vector $x$ for "the dog gets" is close to the input for "the cat gets". Similar inputs pass through the same weights to give similar hidden activations and similar output scores, so "fed" still receives high probability after "dog". A count-based model has no such mechanism: an unseen sequence has no count to draw on.

### Limitations and Trade-offs

The fixed window is also the model's main limitation. Any word outside the last $N-1$ positions has no influence on the prediction, regardless of how relevant it is. Widening the window does not remove the problem; it moves the boundary and enlarges $W$, because $W$ has $d_h\times(N-1)d$ entries. The vocabulary also drives parameter size, since both $E$ and $U$ have $|V|$ rows. With vocabularies in the tens of thousands, these two matrices usually dominate the parameter count. Architectures that model longer-range context, such as recurrent networks and Transformers, address the fixed-window limitation.

<details className="alert alert--success">
<summary>From Previous Question Papers</summary>

**Questions**

1. Using the restaurant review "The gulab jamoon is really quite good here" and the given three-dimensional embeddings, set up a neural word predictor that uses the three context words "jamoon is really" and a 4-node hidden layer to predict the following word "quite". Give the architecture with input values, activation functions, and expected output $y$. Weights and output values are not required. *(Jan 2024 Mid-sem Regular Q3(b))*
2. A smart email typing assistant must choose between a bigram model and a neural language model. Design a neural language model solution and justify why it is better than the bigram model. *(2025–26 Mid-sem Regular Q2(a))*
3. A healthcare chatbot predicts the next word of "The doctor prescribed a ___". Three one-hot words pass through an embedding lookup of dimension 5, the three embeddings are summed, then pass through sigmoid layers $h_1$ (4 neurons) and $h_2$ (3 neurons) to 15 continuous outputs, with $|V|=15$ and no biases. (a) What is the role of the embedding layer? (b) Find the dimensions of $W_1$ and $U$. (c) Why are continuous-valued outputs unsuitable for next-word prediction? (d) Suggest one modification to better model sentence context. *(2025–26 Mid-sem Makeup Q2)*
4. For context "deep", compute $P(\text{learning}\mid\text{deep})$ with a feedforward language model: embedding $x=[0.4,-0.2]$, one ReLU hidden neuron with $w=[0.5,-0.5]$ and $b=0.1$, scores $z(\text{learning})=2h$ and $z(\text{thought})=0.5h$, followed by softmax. *(Feb 2026 End-sem Regular Q1(B))*
5. For context "sun", compute the softmax probability of "bright" with one sigmoid hidden neuron, pre-activation $z=(0.5\times0.2)+(1.0\times0.4)-0.5$, and scores $z(\text{bright})=1.5h$ and $z(\text{hot})=0.5h$. *(Mar 2026 End-sem Makeup Q1(B))*

**Answers**

1. Concatenate the three embeddings in order: jamoon $[0.7,0.8,0.9]$, is $[0.2,0.1,0.4]$, really $[0.5,0.7,0.2]$, giving $x=[0.7,0.8,0.9,0.2,0.1,0.4,0.5,0.7,0.2]^\top$ of shape $9\times1$. Use $W:4\times9$ and a 4-node hidden layer with sigmoid or ReLU. Use $U:|V|\times4$ to produce one score per vocabulary word, then softmax. The expected output $y$ is a one-hot vector over the vocabulary with 1 at "quite" and 0 elsewhere.
2. Look up embeddings for a fixed window of the previous words, concatenate them, pass them through a hidden layer, and apply a softmax over the vocabulary to suggest the most probable next word. It is better than a bigram model because it can condition on more than one previous word, and because similar words have similar embeddings, it generalizes to word combinations that are rare or unseen in training, where a bigram count would be zero or unreliable.
3. (a) The embedding layer maps each one-hot word vector to a dense 5-dimensional vector, so similar words have similar representations. (b) Summing keeps the input at 5 dimensions, so $W_1:4\times5$; $U$ maps $h_2$ (3) to 15 outputs, so $U:15\times3$. (c) Next-word prediction needs a probability distribution over all vocabulary words; raw continuous scores are not probabilities, so a softmax is needed. (d) Summing the embeddings loses word order; use ordered concatenation to keep positions within the window, or a sequence model such as an LSTM or Transformer to capture order and longer-range dependencies.
4. $z_h=(0.4)(0.5)+(-0.2)(-0.5)+0.1=0.4$, so $h=\operatorname{ReLU}(0.4)=0.4$. The scores are $0.8$ and $0.2$. Then $P(\text{learning}\mid\text{deep})=\dfrac{e^{0.8}}{e^{0.8}+e^{0.2}}=\dfrac{1}{1+e^{-0.6}}\approx0.6457$.
5. $z_h=0.1+0.4-0.5=0$, so $h=\sigma(0)=0.5$. The scores are $0.75$ and $0.25$. Then $P(\text{bright}\mid\text{sun})=\dfrac{e^{0.75}}{e^{0.75}+e^{0.25}}=\dfrac{1}{1+e^{-0.5}}\approx0.6225$.

</details>

<details className="alert alert--info">
<summary>Test Your Understanding</summary>

**Questions**

1. A feedforward language model uses a three-word context, embedding dimension $d=50$, hidden size $d_h=8$, and vocabulary size $|V|=20{,}000$. What are the shapes of $x$, $W$, $U$, and $\hat y$?
2. The model saw "the cat gets fed" during training but never "the dog gets fed". How do embeddings let it still predict "fed" after "the dog gets", and what limits the context this feedforward model can use?

**Answers**

1. $x:150\times1$ (three concatenated 50-dimensional embeddings), $W:8\times150$, $U:20{,}000\times8$, and $\hat y:20{,}000\times1$.
2. "cat" and "dog" have similar embeddings, so the parts of $x$ representing them are similar, giving similar hidden activations and output scores. "fed" therefore remains highly probable even though the exact context was never seen. The fixed context window limits the model: words outside the last $N-1$ positions cannot affect the prediction.

</details>

## Training Neural Networks: Loss, Gradient Descent, and Backpropagation

With random initial weights, a network's answer is usually wrong. Training fixes this by measuring how wrong the answer is and adjusting the network so it becomes less wrong, one example at a time. The measurement is a **loss function**, the adjustment is **gradient descent**, and the mechanism that carries the error signal to every weight is **backpropagation**. ⚠️ **Emphasized by instructor:** this material is fundamental; take the time to understand it rather than memorize formulas.

### What Training Can Change

The output of a unit depends on three things: the input, the weights, and the activation function. The input comes from outside and cannot be changed; changing the activation function would alter the whole system drastically. So the only thing training adjusts is the **weights**.

![Forward pass, loss comparison with the true answer, and backward weight updates](./attachments/NLP%20FFN%20Slide%2048.png)

*Read bottom to top for the forward pass: the training instance $x_1\ldots x_n$ passes through weights $W$ to the hidden layer, then through $U$ to the system output $\hat y$. At the top, $\hat y$ is compared with the actual answer $y$ by the loss function $L(\hat y, y)$. The backward pass runs in the opposite direction, from the loss down toward the inputs, updating weights on the way.*

For every training tuple $(x, y)$:

1. Run the **forward** computation to get the estimate $\hat y$. If the error is zero, there is nothing to do.
2. Otherwise run the **backward** computation:
   - For every **output node**, compute the loss $L$ between true $y$ and estimated $\hat y$, and update every weight from the hidden layer to the output layer (the $U$ weights).
   - For every **hidden node**, assess how much **blame** it deserves for the current answer, and update every weight from the input layer to the hidden layer (the $W$ weights).

The order matters: $U$ first, then $W$ — starting at the end where the error is measured and working back toward the input. This is why the procedure is called **backpropagation**.

:::tip[Think It Through]
**Prompt:** The loss compares $\hat y$ with $y$ at the output layer. A hidden unit $h_2$ has no "correct value" to compare against. How can we decide how much blame $h_2$ deserves for the wrong answer?

**Answer:** Use the derivative $\partial L/\partial h_2$: it tells how much the error changes per unit change in $h_2$, so a hidden unit whose value strongly influences the error carries more blame. The learner identified this derivative as the blame signal. One refinement: $h_2$ cannot be adjusted directly, since it is computed from $x$ and $W$; its blame is passed on to the weights that produced it. And because $h_2$ feeds every output unit, its total blame sums its contributions to each output's error, weighted by the connecting $U$ weights.
:::

### Measuring the Error: Cross-Entropy Loss

A loss function measures how far the current answer is from the right answer. For binary logistic regression, the cross-entropy loss is

$$
L_{CE}(\hat y, y) = -\log p(y\mid x) = -\big[y\log\hat y + (1-y)\log(1-\hat y)\big],\qquad \hat y=\sigma(w\cdot x+b)
$$

The two terms are the **true case and the false case**: when $y=1$ only $-\log\hat y$ survives; when $y=0$ only $-\log(1-\hat y)$ survives. The loss is minus the log of the probability assigned to the correct answer. Confident and right ($\hat y\to1$ when $y=1$) gives loss near 0; confident and wrong ($\hat y\to0$ when $y=1$) makes $-\log\hat y$ explode. Cross-entropy compares two probability distributions — the one wanted and the one currently produced — and applies to multiclass problems as well: for a softmax output with a one-hot target, it reduces to $L=-\ln\hat y_{\text{correct}}$.

### Gradient Descent and the Weight Update Rule

The loss depends on the weights, and training brings it down by moving each weight **opposite to the gradient** of the loss:

$$
w^{t+1} = w^{t} - \eta\,\frac{d}{dw}L\big(f(x;w),y\big)
$$

- **Gradient:** points uphill, toward more loss. A weight that is too high is brought down; one that is too low is moved up.
- **Learning rate $\eta$:** the step size. The error does not drop to zero in one jump; descent is gradual, step by step. A useful picture is walking down a foggy hill: the valley is invisible, but the slope can be felt underfoot — take a small step downhill, feel again, step again.

For logistic regression the derivative simplifies to

$$
\frac{\partial L_{CE}(\hat y,y)}{\partial w_j} = \big[\sigma(w\cdot x+b) - y\big]\,x_j = (\hat y - y)\,x_j
$$

This is an instance of a general pattern, the **golden rule**: the gradient of a weight equals the **error at its destination** times the **input from its source**. For softmax outputs with cross-entropy loss, the same clean error signal appears: differentiating $L=-\ln\hat y_{\text{correct}}$ with respect to each logit gives exactly $\hat y_i - y_i$, prediction minus target.

#### Worked Backward Pass: Predicting the Word After "I love"

A tiny language model predicts the next word after the context "I love" over the vocabulary \{I, love, NLP\}; the correct word is "NLP". Its forward pass produced $\hat y = (0.26, 0.33, 0.41)$ with target $(0,0,1)$, hidden activations $h=(0.54, 0.57)$, and output weights

$$
U = \begin{bmatrix}0.2 & 0.1\\ 0.4 & 0.3\\ 0.6 & 0.5\end{bmatrix}
\quad\text{(rows: I, love, NLP; columns: } h_1, h_2\text{)},\qquad \eta=0.1
$$

The output errors are $\delta_o = \hat y - y = (+0.26, +0.33, -0.59)$. Read the signs: positive error means that word was scored too high, push it down; negative error means "NLP" was scored too low, push it up.

:::tip[Think It Through]
**Prompt:** Should the weight $U_{3,1}=0.6$ (from $h_1=0.54$ to the "NLP" output) go up or down after the update, and what are its gradient and new value with $\eta=0.1$?

**Answer:** It must go up: "NLP" was under-scored, so strengthening this connection raises its score toward the target. The gradient is $\delta_{\text{NLP}}\times h_1 = (-0.59)(0.54) = -0.3186$, and $U_{3,1}^{\text{new}} = 0.6 - 0.1\times(-0.3186) = 0.6319$. The learner correctly predicted the direction but initially computed $+0.3186$ and subtracted it, getting $0.56814$ — two sign slips that contradicted the correct direction reasoning. Keeping the error's sign ($\hat y - y = -0.59$) and the minus in the update rule makes the arithmetic agree with the intuition. Meanwhile the positive errors for "I" and "love" push their incoming weights down: one update raises the right word and lowers the wrong ones.
:::

### The Chain Rule Behind the Gradient

The clean derivative $(\hat y - y)x_j$ comes from the **chain rule**. For a composition $f(x) = u(v(x))$,

$$
\frac{df}{dx} = \frac{du}{dv}\cdot\frac{dv}{dx}
$$

A single neuron is a composition of three functions, and its gradient factors the same way:

![Chain-rule factors inside one unit: weighted sum, sigmoid, and loss](./attachments/NLP%20FFN%20Slide%2052.png)

*Inside the unit: inputs $x_1,x_2,x_3$ enter the sum $\Sigma$ (the bias $b$ arrives as a weight on a constant $+1$ input), producing $z$; the sigmoid turns $z$ into the unit's output (labelled $y$, also marked $a$, in this figure); the loss compares that output with the truth.*

$$
\frac{\partial L}{\partial w_i} = \underbrace{\frac{\partial L}{\partial \hat y}}_{\text{derivative of the loss}}\cdot\underbrace{\frac{\partial \hat y}{\partial z}}_{\text{derivative of the activation}}\cdot\underbrace{\frac{\partial z}{\partial w_i}}_{\text{derivative of the weighted sum}}
$$

Each factor answers one local question: how the loss responds to the prediction, how the prediction responds to the pre-activation, and how the pre-activation responds to this weight. The dependencies chain — $L$ on $\hat y$, $\hat y$ on $z$, $z$ on $w_i$ — so understanding the product replaces memorizing the final formula.

#### Should the chain rule use $\hat y$ rather than $y$?

Yes. The unit diagram labels its computed output $y$, but under the convention where $y$ is the true label and $\hat y$ the computed output, the first two factors must be $\partial L/\partial \hat y$ and $\partial \hat y/\partial z$. The loss is differentiated with respect to the prediction, never the fixed label.

:::tip[Think It Through]
**Prompt:** For the true case $y=1$ the loss is $L=-\log\hat y$. What is $\partial L/\partial\hat y$, and what does the product of the three chain-rule factors simplify to? Use $\partial z/\partial w_j = x_j$ and the sigmoid slope $\hat y(1-\hat y)$.

**Answer:** $\partial L/\partial\hat y = -1/\hat y$. The product is $\left(-\frac{1}{\hat y}\right)\hat y(1-\hat y)\,x_j = -(1-\hat y)x_j = (\hat y-1)x_j$: the $-\frac{1}{\hat y}$ cancels one $\hat y$ from the sigmoid slope, leaving prediction minus target times the input — exactly the golden rule. The learner derived both parts correctly.
:::

### Passing Blame to Earlier Layers

The single-unit chain covers the last layer of weights. To update $W$, each hidden unit needs its own error $\delta_h$, assembled from the output errors in two steps. In the worked example, $h_1$ fed all three outputs, so it shares the blame for all three errors in proportion to its connection strengths:

![Output errors travelling back along the U connections to the hidden units](./attachments/NLP%20Backprop%20Blame%20Passing.png)

*Read right to left: each output's error travels back along the same wires the forward pass used, multiplied by that wire's weight in $U$. Each hidden unit collects its weighted shares, then multiplies by its own sigmoid slope to get $\delta_h$.*

$$
\delta_h = (U^\top \delta_o)\odot h(1-h)
$$

- **$U^\top\delta_o$:** sends every output's error backward along the connections, weighted by strength, and sums the shares at each hidden unit. The transpose reverses the direction of the forward wires.
- **$h(1-h)$:** the sigmoid's slope $\sigma'(z)$. On the way forward the signal passed through the sigmoid; on the way back it is scaled by how responsive that sigmoid was. $\odot$ multiplies entry by entry.

All gradients must be computed from the **same forward pass**: pass blame back using the **old** $U$, not the just-updated one; weights change only after every gradient is computed. Then the golden rule applies again, now with the hidden unit as destination and the input as source:

$$
\nabla W = \delta_h\, x^\top
$$

:::tip[Think It Through]
**Prompt:** Using the old $U$ column for $h_1$, $(0.2, 0.4, 0.6)$, and the output errors $(+0.26, +0.33, -0.59)$, compute $h_1$'s weighted share of the blame before the slope factor.

**Answer:** $(U^\top\delta_o)_1 = (0.26)(0.2)+(0.33)(0.4)+(-0.59)(0.6) = 0.052+0.132-0.354 = -0.170$. The sign is negative because the largest error, NLP's $-0.59$, travels along the strongest wire ($0.6$) and dominates the two positive contributions. With slope $0.54\times0.46 = 0.2484$, $\delta_{h_1} = -0.170\times0.2484 = -0.0422$, and the first row of $\nabla W$ is $-0.0422\times[0.1,0.2,0.3,0.4]$, so those weights rise slightly.
:::

:::tip[Think It Through]
**Prompt:** If $h_1$ had been saturated at $0.99$ instead of $0.54$, what happens to its $\delta_h$, and why does that make sense in terms of how much changing this unit's input could have changed the answer?

**Answer:** The slope becomes $0.99\times0.01 = 0.0099$, about 25 times smaller than $0.2484$, so $\delta_{h_1}\approx-0.0017$ and its incoming weights barely move. That is the right behaviour: the unit's output was pinned near 1, so changing its input would hardly have changed the answer — it deserves little blame. Saturation, which flattens the activation curve, shows up in training as slow learning.
:::

### Deeper Networks: Computation Graphs and Backward Differentiation

The chain rule above generalizes: deeper networks have many layers and different activation functions, but every operation still has a local derivative. Organizing all operations as a **computation graph** and applying the chain rule along it — **backward differentiation** — computes the derivative of the loss with respect to any weight automatically. The core tension it resolves: training needs derivatives for weights in early layers, but the loss is computed only at the very end of the network, so error information must travel backward through the graph.

<details className="alert alert--info">
<summary>Test Your Understanding</summary>

**Questions**

1. A model predicts the next word over \{I, love, NLP\} with $\hat y=(0.26, 0.33, 0.41)$ and target "NLP". With $\eta=0.1$, $h_2=0.57$, and $U_{3,2}=0.5$, compute the gradient and updated value of $U_{3,2}$, and state whether the weights into "I" go up or down.
2. Why must blame be passed backward through the network rather than computed directly at the hidden layer, and which two factors turn the output errors into $\delta_h$?

**Answers**

1. The output error is $\delta_{\text{NLP}} = 0.41-1 = -0.59$. The gradient is $(-0.59)(0.57) = -0.3363$, so $U_{3,2}^{\text{new}} = 0.5-0.1\times(-0.3363) = 0.5336$; it grows, raising the correct word's score. The weights into "I" go down: $\delta_I = +0.26$ is positive and, with positive hidden inputs, the gradient is positive, so the update subtracts from them.
2. The loss is only defined at the output by comparing $\hat y$ with the label; hidden units have no targets of their own, so their share of the error must be inferred by chaining local derivatives backward from the loss. The two factors are $U^\top\delta_o$ (each output's error sent back along its connection, weighted by strength and summed) and the activation's local slope, $h(1-h)$ for a sigmoid, which scales blame by how responsive the unit was.

</details>

## Distributed Representations: Why Embeddings Make Neural LMs Work

An n-gram model treats words as tokens: "cat" and "dog" are unrelated symbols landing in different count buckets. The idea that separates neural language models from this is to stop treating words as tokens and instead exploit **semantic similarity**: learn a **distributed representation** of words that lets similar sentences be seen as similar. ⚠️ **Emphasized by instructor:** this conception — similarity embedded in the representation — is the big take-away that led to modern embeddings; similarity plus non-linearity are the two reasons neural models beat n-grams.

### Similar Sentences Through Similar Words

A distributed representation encodes each word by where it sits relative to other words, so similarity itself is embedded, not just meaning. Consider two sentences:

- *The cat is walking in the bedroom.*
- *A dog was walking in the room.*

They are similar because cat and dog are similar animals and a bedroom is a kind of room. Because words are replaceable by similar words, the model can also treat unseen variants as plausible:

- *The cat is running in a room.*
- *The dog was running in the bedroom.*

```mermaid
flowchart LR
    S1["cat ≈ dog<br/>bedroom ≈ room<br/>walking ≈ running"] --> S2["Seen sentences are similar:<br/>'cat walking in bedroom'<br/>'dog walking in room'"]
    S2 --> S3["Unseen combinations stay plausible:<br/>'cat running in a room'<br/>'dog running in the bedroom'"]
```

*Word-level similarity makes sentence-level similarity, which transfers probability to sentences the corpus never contained.*

The neural net represents the conditional probability $P(w_t\mid w_{t-1},\ldots,w_{t-k})$ over these representations. The window itself is the same $(n-1)$th-order Markov approximation used by n-grams — for $k=3$, $P(w_t\mid w_1,\ldots,w_{t-1})\approx P(w_t\mid w_{t-1},w_{t-2},w_{t-3})$ — with backoff to shorter histories when counts are too sparse. A career analogy for this approximation: your next job depends mainly on your recent work, not your first-standard school marks; likewise the next word depends mainly on recent words.

:::tip[Think It Through]
**Prompt:** The corpus never contained "The dog was running in the bedroom." Why does a neural LM give this sentence a sensible probability while an n-gram model may give it near zero, and what property must the embeddings have?

**Answer:** The sentence's words were seen even though the sentence was not, and their embeddings are close to those of the words in seen sentences: dog is similar to cat (both mammals, pets, household animals), running to walking, bedroom to room. This works only if similar words have nearby vectors — small distance in the embedding space, with semantic meaning encoded in the coordinates. The n-gram model has no such bridge: an unseen word sequence has no count, so its probability is zero or near zero however plausible the sentence.
:::

### What a Representation Captures: Perspectives

A useful way to picture a distributed representation is judging a subject from several perspectives: difficulty, prerequisites, problem-solving versus descriptive style, usefulness to current work, and personal interest. Each perspective is one coordinate; a subject's values across all perspectives form its vector, and two subjects scoring alike on the coordinates that matter are similar for that purpose.

Mapped onto one-hot-style bits: each position answers one question. If position 10 asks "is it a pet?", both *dog* and *cat* carry a 1 there, and that shared 1 is why they are similar; other positions differ. Real embeddings generalize the 0/1 answers to continuous values, but the principle holds: **similarity means agreeing on the coordinates that encode shared properties**.

A second example shows the relational richness. The word *toothpaste* is part of the activity *brushing teeth*, whose representation carries its participants and relations: a paste that cleans teeth, applied on a toothbrush, with a hand moving the brush. Because "hand moves brush" is encoded, another agent that can move the brush — an electronic device for someone who cannot use their hand — can take the hand's role. The embedding's relational structure is what makes such substitutions look intelligent.

The companion reason neural models win is **non-linearity**: n-gram models express essentially linear relationships over word identities, while neural networks can represent non-linear relationships, and embeddings give that non-linearity a representation worth working on. Similarity and non-linearity together, not depth by itself, explain the advantage — even a single-hidden-layer feedforward LM already outperforms n-grams.

#### What if a meaning was never represented?

The power and the ceiling come from the same source: unless a relevance is represented in the embedding, it cannot be used. If embeddings are trained only on newswire text where *sick* appears in health contexts ("sick leave", "sick patients"), the slang sense ("that trick was sick!") has no coordinate encoding it. The slang sentence is then processed with the health-context representation and gets predictions that miss the intended meaning. Extra hidden layers cannot fix this: layers transform the representation they receive, and no stack of layers can uncover a relationship that the input representation does not contain — the same principle as pooled inputs that have already lost word order.

:::tip[Think It Through]
**Prompt:** Embeddings trained only on health-news uses of *sick* meet the slang sentence "that trick was sick!". Using the perspectives analogy, what goes wrong, and why can no number of extra hidden layers fix it?

**Answer:** The coordinate that would encode "sick = excellent" never received a meaningful value because the training corpus never exercised that sense, so the vector for *sick* points at health contexts. The model predicts from the wrong representation. Hidden layers only transform the input they are given; they cannot invent information absent from the representation or from the training data, so no depth recovers the missing sense.
:::

### From One-Hot to Embedding: The Lookup

Each context word is first written as a **one-hot vector** of length $|V|$: one dimension per vocabulary word, a single 1 at the word's index, 0 elsewhere. For *toothpaste* at vocabulary index 5: $x_5=1$ and $x_i=0$ for all $i\neq5$.

![One-hot vector selecting column 5 of the d-by-vocabulary embedding matrix](./attachments/NLP%20FFN%20Slide%2059.png)

*Read left to right: the embedding matrix $E$ is stored here as $d\times|V|$, one column per word; the one-hot vector is $|V|\times1$ with its 1 at index 5. The product $E\,x$ is $d\times1$ — exactly column 5, the embedding $e_5$. This is the transpose of the row-per-word convention used elsewhere in these notes: the same table, stored the other way round.*

The one-hot says *which* word; $E$ supplies *what that word is like*. Because the product with a one-hot vector just selects one column, a real implementation does an **index lookup** instead: an $O(d)$ copy rather than $d\times|V|$ multiplications that are almost all by zero. With vocabularies in the tens of thousands this makes the embedding step essentially free; the real computation sits in the dense $W$ and $U$ multiplications.

### Identity Versus Similarity: The Feeding Example

Neural language models represent context words by their embeddings rather than by word identity. Training has seen "I have to make sure that the cat gets fed" but never "dog gets fed"; at test time, "I forgot to make sure that the dog gets ___" leaves an n-gram LM unable to predict "fed", while the neural LM uses the similarity of the "cat" and "dog" embeddings to generalize and predict it. Similarity is the mechanism; the lookup is how the mechanism gets its input.

:::tip[Think It Through]
**Prompt:** Multiplying a $d\times|V|$ matrix by a one-hot vector performs $d\times|V|$ multiplications, almost all by zero. Given what the result actually is, what should a real implementation do instead, and why does that make the embedding layer cheap compared to $W$ and $U$?

**Answer:** The product only selects the column at the word's index, so the implementation looks that column up directly — a constant-time index followed by an $O(d)$ copy instead of $d\times|V|$ multiply-adds. The embedding step becomes essentially free, while $W$ and $U$ remain genuine dense matrix multiplications and dominate the cost.
:::

<details className="alert alert--info">
<summary>Test Your Understanding</summary>

**Questions**

1. A classmate says: "Neural language models beat n-gram models mainly because they have more layers." Correct this using the two paired take-aways.
2. Write the corrected Markov approximation for $k=3$ (the slide's printed formula had a typo making it identical to the full chain rule), and say what a feedforward neural LM with the same three-word window keeps from the n-gram approach and what it changes.

**Answers**

1. The main reasons are the representation and non-linearity, not depth. Embeddings encode semantic meaning and similarity between words, so the model generalizes to words and sentences it has never seen; and non-linear activation functions let it learn non-linear relationships between words that an n-gram model cannot express. Depth is not required at all — a single-hidden-layer feedforward LM already beats n-grams.
2. $P(w_t\mid w_1,\ldots,w_{t-1})\approx P(w_t\mid w_{t-1},w_{t-2},w_{t-3})$. Kept: the Markov assumption — the next word depends on a fixed window of recent history, not the full history from the first word. Changed: the estimate itself — word tokens and counts are replaced by word embeddings and a network, so the conditional probability generalizes by similarity of the input words rather than requiring the exact sequence to have been counted.

</details>

## Training the Language Model and the N-gram vs NLM Trade-off

The forward pass of a feedforward language model can be written as four equations, matching the architecture built earlier:

$$
e = [Ex_{t-3};\,Ex_{t-2};\,Ex_{t-1}],\qquad h=\sigma(We+b),\qquad z=Uh,\qquad \hat y=\mathrm{softmax}(z)
$$

Each $Ex_i$ looks up one context word's embedding, and the semicolons concatenate them in order into $e$. The open question is which parameters training should touch: backpropagation *can* update every weight, but should it update the embedding table $E$?

### Freeze or Learn the Embeddings

There are two ways to train the language model:

- **Freeze the embedding layer.** Compute the initial $E$ with word2vec or another pretraining algorithm (GloVe, or BERT for context-specific encodings), then hold it constant. Only $W$, $U$, and $b$ are modified; $E$ is never updated during language model training.
- **Learn the embeddings simultaneously** with the rest of the network. This is useful when the task itself — sentiment classification, translation, parsing — places strong constraints on what makes a good word representation. ⚠️ **Emphasized by instructor:** for sentiment analysis, do not freeze the embeddings; they must be learned.

When embeddings are learned, the blame does not stop at $W$: the error passes one more step back, $W^\top\delta_h$, and updates the embedding rows used in that example. That is how embeddings are learned. The full backward path is $\delta_o \to U^\top\delta_o \to$ activation slope $\to \delta_h \to W^\top\delta_h \to$ embedding rows.

:::tip[Think It Through]
**Prompt:** A general next-word LM and a movie-review sentiment classifier both start from the same word2vec embeddings. For each, choose freeze or learn, and justify the choice by what the task needs from the representation.

**Answer:** Freeze for the next-word LM: pretraining on a large corpus already gives good general semantic similarity, which is what next-word prediction needs, and freezing avoids updating the huge $|V|\times d$ table. Learn for the sentiment classifier: the task needs words aligned with positive/negative evidence rather than with all their corpus neighbours, so training should reshape the embeddings toward that task-specific geometry. A corollary from the *sick* example: an LM whose data exercises both the ailment and slang senses needs a representation covering both — freezing to embeddings that never saw the slang use locks in that blind spot, while learning lets the data fix it.
:::

### What the Neural Model Buys and Costs

| Dimension | N-gram LM | Neural LM |
| --- | --- | --- |
| History length | Trigram is where most stop; longer histories starve for counts | Five previous words and more is easy |
| Unseen contexts | No count, no prediction | Generalizes via similar-word embeddings |
| Word-prediction accuracy | Lower | Higher |
| Complexity and speed | Simple, fast | Much more complex, slower to train and run |
| Energy | Cheap | Large energy cost in training and computation |
| Interpretability | "These 3 words led to this answer" | Hard to explain |

The interpretability gap is why **explainable AI** exists: visualization tools can show which hidden nodes are active and map them back to attributes, but a neural LM is still far less transparent than an n-gram count. And neural is not always the right choice: classifying news items as sports or politics works well with an n-gram model, and Naive Bayes handles it perfectly well — no deep learning or LLM needed. For many smaller tasks, the simpler model remains the right tool.

:::tip[Think It Through]
**Prompt:** A startup wants next-word suggestions in a mobile keyboard: tiny compute and battery budget, instant response, and explanations for why a suggestion appeared. Which trade-offs push it toward an n-gram model, and what does it give up?

**Answer:** Energy, speed, simplicity, and interpretability all favour the n-gram model for this product. The price is accuracy, the ability to generalize to unseen contexts, and usable history length.
:::

### The Bridge to Transformers

State-of-the-art neural language models use **Transformers**. Deep learning extended shallow artificial networks — which could not be trained beyond roughly five layers — to hundreds or thousands of layers, trained on large corpora and then applied to similar tasks. What makes that depth trainable is the machinery of this module: backpropagation, together with activations such as ReLU that avoid the saturation which stalls learning in deep sigmoid stacks. The lecture continues from here into large language models, which belong to the next module.

<details className="alert alert--info">
<summary>Test Your Understanding</summary>

**Questions**

1. You freeze the embedding layer of a feedforward LM initialized with word2vec. Which parameters does backpropagation still update, and which does it leave untouched? If you instead learn the embeddings, what path does the error signal take from the output layer to the embedding rows?
2. N-gram models stop around trigrams while a neural LM handles five previous words easily, and both use a fixed window. What actually starves the n-gram model as the window grows, and why doesn't the neural model suffer the same fate?

**Answers**

1. Freezing updates $W$, $U$, and the bias $b$, and leaves $E$ untouched. When learning embeddings, the error travels $\delta_o \to U^\top\delta_o \to$ activation slope $\to \delta_h \to W^\top\delta_h$, landing on the embedding rows used in the example and updating them.
2. As the window grows, the chance that the exact word sequence occurred in the training corpus shrinks toward zero, so the count-based estimate starves — which is why backoff to shorter histories exists. The neural LM does not count exact sequences: it learns a conditional probability over embedding representations, so similar contexts share statistical strength and longer windows remain usable.

</details>

## Module Summary

Module 4 built neural language modelling from one computing unit up to a trainable next-word predictor. A single neuron computes a weighted sum plus bias and applies a non-linear activation; non-linearity is what lets a small network solve XOR, which no single linear unit can. Stacking units into feedforward layers with a softmax output gives classifiers over sentiment labels or over the whole vocabulary. Words enter these networks as embeddings — distributed representations encoding similarity — looked up from a table and concatenated within a fixed sliding window, the same Markov approximation n-grams use. Similarity plus non-linearity lets the model generalize to unseen contexts where counts fail. Training measures the miss with cross-entropy loss, steps every weight against its gradient, and carries blame backward through the chain rule — output errors, weighted connections, activation slopes — reaching even the embedding rows when the task calls for learning them. The gains cost compute, energy, and interpretability, so simpler models remain right for small tasks; scaling this machinery with deeper, trainable architectures leads to Transformers and the large language models of the next module.

```mermaid
flowchart TD
    N["Artificial neuron:<br/>z = w·x + b, then activation"] --> X["Non-linearity solves XOR:<br/>hidden layer + output unit"]
    X --> F["Feedforward network:<br/>W, U, softmax over classes"]
    E["Embeddings: similarity as<br/>distributed representation"] --> L["Feedforward LM:<br/>fixed window, concatenate,<br/>predict next word over vocabulary"]
    F --> L
    L --> T["Training: cross-entropy loss,<br/>gradient descent, backpropagation"]
    T -->|"blame reaches E via W⊤δh"| E
    T --> D["Freeze or learn E;<br/>accuracy vs cost trade-offs"]
    D --> M["Deeper trainable architectures:<br/>Transformers → LLMs (Module 5)"]
```

*The module's arc: the neuron supplies non-linearity, embeddings supply similarity, the feedforward LM combines them, and backpropagation makes the whole stack trainable — including, optionally, the representations themselves.*

## Quick Reference

### Definitions and Keywords

- **Artificial neuron:** one unit computing a weighted sum of inputs plus bias, then a non-linear activation.
- **Pre-activation $z$:** the weighted sum plus bias, before the activation function.
- **Bias $b$:** a constant added to the weighted sum that shifts the firing threshold.
- **Activation function:** the non-linearity (sigmoid, tanh, ReLU) applied to $z$; without it, stacked layers collapse to one linear map.
- **Saturation:** the flat regions of sigmoid/tanh where the slope is near zero, so learning slows (vanishing gradients).
- **Linear separability:** classes separable by a single straight boundary; XOR is not linearly separable, so one perceptron cannot compute it.
- **Hidden layer:** intermediate units that learn a new representation in which the problem becomes linearly separable.
- **Feedforward network:** layers connected in one direction, input → hidden → output, with no cycles.
- **Logit:** an unnormalized output score, one per class, before softmax.
- **Softmax:** normalizes logits into a probability distribution over mutually exclusive classes.
- **One-hot vector:** length-$|V|$ vector with a single 1 at a word's index; multiplying it with the embedding table is a lookup.
- **Embedding:** a dense $d$-dimensional vector for a word; similar words have nearby vectors.
- **Distributed representation:** encoding a word by its values across many coordinates (properties/similarities) rather than as an atomic token.
- **Pooling (mean/max):** combining all word vectors into one fixed-size vector, independent of word order.
- **Ordered concatenation:** joining context embeddings in sequence, preserving positions within the window.
- **Sliding context window:** fixed-length Markov approximation keeping only the most recent words as context.
- **Loss function:** measures how far the prediction is from the target; cross-entropy for classification.
- **Gradient descent:** updating each weight opposite to the loss gradient, scaled by the learning rate.
- **Learning rate $\eta$:** the step size of each weight update.
- **Backpropagation:** computing gradients layer by layer from the loss backward using the chain rule.
- **Golden rule:** a weight's gradient = error at its destination × input from its source.
- **$\delta_o$, $\delta_h$:** error signals at the output and hidden layers.
- **Freeze vs learn embeddings:** hold pretrained $E$ constant (update only $W$, $U$, $b$), or train $E$ too when the task shapes what a good representation is (e.g. sentiment).
- **Computation graph / backward differentiation:** organizing operations and their local derivatives so gradients for any weight follow automatically.

### Exam Formulas

**Neuron:**

$$
z = w\cdot x + b,\qquad y = g(z)
$$

**Activations and slopes:**

$$
\sigma(z)=\frac{1}{1+e^{-z}},\quad \sigma'(z)=\sigma(z)\big(1-\sigma(z)\big)
$$

$$
\tanh(z)=\frac{e^{z}-e^{-z}}{e^{z}+e^{-z}},\qquad \mathrm{ReLU}(z)=\max(z,0)
$$

**Softmax** ($k$ classes; denominator sums exponentiated logits):

$$
\hat y_i=\frac{e^{z_i}}{\sum_{j=1}^{k}e^{z_j}}
$$

**Feedforward forward pass** (column convention; batch form transposes):

$$
h=g(Wx+b),\qquad z=Uh,\qquad \hat y=\mathrm{softmax}(z)
$$

$$
H=g(XW^\top+b),\qquad Z=HU^\top,\qquad \hat Y=\mathrm{softmax}(Z)\ \text{row by row}
$$

**LM shapes** ($N-1$ context words, embedding size $d$, hidden size $d_h$, vocabulary $|V|$):

$$
x:(N-1)d\times1,\quad W:d_h\times(N-1)d,\quad U:|V|\times d_h,\quad \hat y:|V|\times1,\quad E:|V|\times d
$$

Longer window: $x$, $W$ grow. Larger vocabulary: $E$, $U$, $\hat y$ grow.

**Cross-entropy loss:**

$$
L_{CE}(\hat y,y)=-\big[y\log\hat y+(1-y)\log(1-\hat y)\big];\qquad \text{one-hot multiclass: } L=-\ln\hat y_{\text{correct}}
$$

**Gradient descent update:**

$$
w^{t+1}=w^{t}-\eta\,\frac{\partial L}{\partial w}
$$

**Logistic-regression gradient / softmax+CE output error:**

$$
\frac{\partial L_{CE}}{\partial w_j}=(\hat y-y)\,x_j;\qquad \delta_o=\hat y-y
$$

**Chain rule for one weight:**

$$
\frac{\partial L}{\partial w_i}=\frac{\partial L}{\partial \hat y}\cdot\frac{\partial \hat y}{\partial z}\cdot\frac{\partial z}{\partial w_i}
$$

**Backprop sequence** (compute all gradients from the same forward pass, old weights, then update):

$$
\delta_o=\hat y-y;\qquad \nabla U=\delta_o h^\top;\qquad \delta_h=(U^\top\delta_o)\odot h(1-h);\qquad \nabla W=\delta_h x^\top
$$

Embedding rows, when learned, receive $W^\top\delta_h$.

**Markov window approximation** (e.g. three-word context):

$$
P(w_t\mid w_1,\ldots,w_{t-1})\approx P(w_t\mid w_{t-1},w_{t-2},w_{t-3})
$$
