---
status: work-in-progress
ai_involvement: ai-summarized
---

Module 6 built the Hidden Markov Model as a scoring concept: hidden tag-states chain by transitions and emit words, and the best tag sequence maximizes a product of per-step factors. This module turns that concept into working algorithms and then improves on them. The Viterbi algorithm finds the best sequence exactly and efficiently; the forward algorithm sums over all sequences to compute observation likelihoods; worked examples make both concrete. Bidirectionality and the Maximum Entropy Markov Model then address the HMM's limits — one-way context and rigid probability families — pointing toward feature-rich discriminative and neural taggers.

## The Viterbi Algorithm: Trellis, Backpointers, and Pseudocode

HMM is the concept; **Viterbi is the implementation**. Enumerating all hidden-state sequences costs N^T — a 20-day diary already has about a million candidates. Viterbi finds the *exact* best path in O(N²T) time by dynamic programming.

### The trellis

The computation is laid out on a **trellis** — named after the criss-cross lattice frame garden plants climb, because the diagram has that shape: columns are time steps (one per observation), rows are states, and every state at time t−1 connects to every state at time t, forming a repeating lattice of cross-arrows. Each cell (s, t) stores one number: the probability of the **best path so far** ending in state s at time t.

![Viterbi trellis for the ice-cream diary 3, 1](./attachments/NLP%20POS%20Slide%2055.png)

On the ice-cream model (start H .8 / C .2; H→H .7, H→C .3, C→C .6, C→H .4; emissions Hot .2/.4/.4 and Cold .5/.4/.1 for 1/2/3 ice creams), reading the diary **3, 1**:

- Column 1: v₁(H) = .8 × .4 = .32; v₁(C) = .2 × .1 = .02 — start × emission.
- Column 2: each cell takes the best incoming path (previous score × transition), then multiplies the emission:
  - v₂(H) = max(.32 × .6, .02 × .5) × .2 = .0384
  - v₂(C) = max(.32 × .4, .02 × .5) × .5 = .064

The slide writes the same products with the emission folded into each incoming path before the max: v₂(H) = max(.32 × .6 × .2, .02 × .5 × .2) = .038; v₂(C) = max(.32 × .4 × .5, .02 × .5 × .5) = .064. The two conventions are algebraically identical — the emission is the same for every path entering a cell, so max(a·e, b·e) = max(a, b)·e.

:::tip[Think It Through]
**Prompt:** Why is it safe to keep only the best path into each trellis cell and discard the others?

**Answer:** By the Markov assumption, the future depends only on the current state. Extending a path needs only the best score into each state, not the history of how it was reached, so losing paths can never matter later. This dynamic-programming reuse is what replaces N^T enumeration with O(N²T) work.
:::

### Backpointers and backtrace

Keeping the best score is not enough — the path itself must be recoverable. Each cell therefore also stores a **backpointer**: which previous state won its maximum.

![Viterbi trellis with backpointers](./attachments/NLP%20POS%20Slide%2056.png)

![Backtrace through the trellis backpointers](./attachments/NLP%20POS%20Slide%2057.png)

At the end, pick the highest-scoring final cell and follow the backpointers backwards to the start; that reversed chain is the best state sequence. In the ice-cream trellis both day-2 cells point back to H: day-1 H scored .32 against C's .02, a 16× head start that beats the small transition differences into either cell. Each cell maximizes over its own incoming transitions independently; both happen to select H because its lead is large. With C winning day 2 (.064 > .0384), the backtrace gives start → H → C.

:::tip[Think It Through]
**Prompt:** In the ice-cream trellis, if C is the overall winner on day 2, what path does the backtrace return, and why do both day-2 cells point back to H?

**Answer:** start → H → C. Both cells' maxima select day-1 H because its .32-versus-.02 lead outweighs the transition differences (H→H .6 vs C→H .5 into H; H→C .4 vs C→C .5 into C). Each cell computes its own maximum; the shared pointer is a consequence of H's head start, not a global early decision.
:::

### The algorithm

![Viterbi algorithm pseudocode: initialization and recursion](./attachments/NLP%20POS%20Slide%2058.png)

![Viterbi algorithm pseudocode: termination and backtrace](./attachments/NLP%20POS%20Slide%2059.png)

- **Initialization** (column 1): v[s,1] = π(s) × b_s(o₁); backpointer to start.
- **Recursion** (columns 2…T): v[s,t] = max over s′ of (v[s′,t−1] × a(s′,s)) × b_s(o_t); backpointer = winning s′.
- **Termination**: best final score = max over s of v[s,T] (times the transition to the end state, if one exists); pick the winning final state.
- **Backtrace**: follow backpointers from that state back to the start.

The table has N+2 rows and T columns; total work is O(N²T). The pseudocode is exactly the by-hand computation, done programmatically.

#### Why is it called a trellis?

The word comes from gardening: a trellis is the lattice frame climbing plants grow along. The Viterbi diagram's repeating cross-connections between columns have that lattice shape, so the structure is a trellis and the procedure is trellis decoding.

### The forward algorithm: sum instead of max

Replacing **max** with **sum** in the same recursion answers a different question. Viterbi cells store the single best path's score; **forward** cells store the total probability of *all* paths ending in that state:

$$
\alpha_t(j) = \Big( \sum_i \alpha_{t-1}(i) \, a_{ij} \Big) b_j(o_t), \qquad P(O) = \sum_i \alpha_T(i)
$$

"Forward" names the sweep direction: the computation accumulates left to right from the first observation, never needing the future. (A right-to-left **backward** pass also exists; combining the two gives the forward–backward algorithm used for HMM training.)

Same diary, both operators:

| cell | Viterbi (max) | Forward (sum) |
|------|---------------|---------------|
| day 2, H | max(.192, .010) × .2 = .0384 | (.192 + .010) × .2 = .0404 |
| day 2, C | max(.128, .010) × .5 = .064 | (.128 + .010) × .5 = .069 |
| final | max = .064 → best path H→C | sum = .1094 → P(diary "3,1") |

Each forward cell includes the paths Viterbi discards (.0404 = .0384 + .002; .069 = .064 + .005). The forward total is necessarily larger than any single path's score because it adds the lesser paths too.

#### How does the forward total relate to brute force?

P(diary) is by definition the sum of joint probabilities over every hidden path. For "3,1" the four paths give .0384 (HH) + .064 (HC) + .002 (CH) + .005 (CC) = .1094 — the same number the forward recursion produces. The column-2 cells are these four terms pre-grouped by ending state; partial sums are reusable, so paths are never enumerated. Same dynamic-programming insight as Viterbi, with + in place of max.

#### Joint scores are not conditional probabilities

The best path's score .064 is a **joint** probability — P(weather HC *and* diary 3,1) — not the probability of the weather given the diary. Normalizing by the forward total converts it:

$$
P(\text{HC} \mid \text{3,1}) = \frac{.064}{.1094} \approx 0.585
$$

The best path accounts for about 58.5% of the diary's total probability. The denominator is exactly the P(words) factor dropped in the HMM argmax: safe to drop for ranking, required (via forward) whenever real probabilities are wanted.

:::tip[Think It Through]
**Prompt:** Why is forward's total larger than Viterbi's best-path score, and which computation answers "what is the probability the weather was Hot-then-Cold given the diary"?

**Answer:** Forward sums all paths, including the less likely ones, so its total exceeds any single path's score. The conditional probability needs both algorithms: the best path's joint score (Viterbi) divided by the observation likelihood (forward), .064/.1094 ≈ 0.585. Viterbi alone gives the joint probability, not the conditional.
:::

<details className="alert alert--success">
<summary>From Previous Question Papers</summary>

**Questions**
1. A speech-recognition HMM has hidden states Vowel/Consonant/Noise (or Silence), given initial, transition, and emission tables, and observations "ah", "sh", "uh". (a) Compute the filtered posterior P(X₂ | O₁, O₂) using the forward algorithm. (b) Without new forward computation, determine the one-step prediction P(X₃ | O₁, O₂). *(2026 Feb Endsem Q2b; 2026 Mar Endsem makeup Q2B)*

**Answers**
1. (a) Forward to column 2, then normalize the column. With the Mar 2026 tables: α₁ = (.08, .20, .06) for V/C/N after "ah"; α₂(V) = (.08×.1 + .20×.6 + .06×.3) × .2 = .0292; α₂(C) = (.08×.7 + .20×.2 + .06×.3) × .2 = .0228; α₂(N) = (.08×.2 + .20×.2 + .06×.4) × .6 = .048. Sum Z = .10, so P(X₂ | "ah","sh") = (V .292, C .228, N .480) — Noise leads because "sh" is noise-like. (b) Push the filtered distribution through one transition step, with no emission factor (nothing new observed): P(X₃=V) = .292×.1 + .228×.6 + .480×.3 = .310; C = .394; N = .296. Prediction is the forward recursion minus the emission factor.
2. Filtering uses only past evidence; a posterior over an *earlier* state using *future* evidence (smoothing) additionally needs the backward pass: multiply each forward score by the probability of the remaining observations from that state, then normalize. Normalizing a later forward column answers a question about that later position, not the earlier one.

</details>

<details className="alert alert--info">
<summary>Test Your Understanding</summary>

**Questions**
1. Why does the Viterbi backpointer store the argmax of (previous score × transition) without the emission factor — would including the emission change which previous state wins?
2. For the phoneme HMM, can P(X₂ = N | "ah", "sh", "uh") — the middle state's posterior using all three observations — be obtained by normalizing forward column 2? If not, what is missing?

**Answers**
1. The emission depends only on the destination state, so it is a common factor across all incoming paths and cannot change which one wins; it is applied after the argmax.
2. No. Column 2 uses only the first two observations; normalizing column 3 would give the distribution of X₃, not X₂. The middle state's posterior with future evidence requires smoothing: each column-2 forward score multiplied by the probability of the remaining observation from that state (the backward quantity), then normalized.

</details>

## Viterbi Worked Examples: "I want to race" and "the doctor is in"

### "I want to race" on Brown-corpus tables

Real tables from the 87-tag Brown corpus (a classic tagged English collection), restricted to four tags: VB (base verb), TO, NN, and **PPSS** — the Brown tagset's personal pronoun (*I, you, he*; the Penn set calls it PRP):

![Brown-corpus transition and emission tables for VB, TO, NN, PPSS](./attachments/NLP%20POS%20Slide%2060.png)

The top table holds transitions (row = conditioning tag), the bottom emissions. Zeros prune whole paths instantly: only PPSS emits *I* (.37), only TO emits *to* (.99).

**Column 1** (*I*): v₁(PPSS) = .067 × .37 = .02479; all other cells 0.

**Column 2** (*want*): two tags can emit *want* — VB (.0093) and NN (.000054). The recursion is previous × transition × emission:

- v₂(VB) = .02479 × .23 × .0093 = 5.30 × 10⁻⁵
- v₂(NN) = .02479 × .0012 × .000054 = 1.61 × 10⁻⁹

VB survives by about 33,000×. Computing transition × emission alone (without the previous cell) gives the wrong scale — the previous score is part of every product, though it cancels in the ratio between candidates.

**Column 3** (*to*): only TO emits *to* (.99): v₃(TO) = 5.30 × 10⁻⁵ × .035 × .99 = 1.84 × 10⁻⁶. The NN cell of column 2 is not skipped — its extension (1.61 × 10⁻⁹ × .016 × .99 ≈ 2.6 × 10⁻¹¹) enters the max and loses; the backpointer records VB. Every live cell is always compared; small cells simply lose here, though a strong enough transition could in principle let one win.

**Column 4** (*race*): the familiar ambiguity, now inside the algorithm — VB: 1.84 × 10⁻⁶ × .83 × .00012 = 1.83 × 10⁻¹⁰; NN: 1.84 × 10⁻⁶ × .00047 × .00057 = 4.9 × 10⁻¹³. VB wins (~370×). Backtrace: **I/PPSS want/VB to/TO race/VB**.

![Completed Viterbi trellis for I want to race](./attachments/NLP%20POS%20Slide%2063.png)

:::tip[Think It Through]
**Prompt:** Compute column 2 for *want* (VB and NN readings) from v₁(PPSS) = .02479, and give the winning factor.

**Answer:** VB = .02479 × .23 × .0093 = 5.30 × 10⁻⁵; NN = .02479 × .0012 × .000054 = 1.61 × 10⁻⁹; VB wins by about 33,000×. The previous cell's score multiplies every extension.
:::

:::tip[Think It Through]
**Prompt:** In column 3, why extend only from the VB cell when the NN cell is also nonzero?

**Answer:** The algorithm does not skip the NN extension — the max compares it (≈ 2.6 × 10⁻¹¹) against VB's 1.84 × 10⁻⁶ and it loses. All live cells are considered each step; the backpointer stores the winner.
:::

### "the doctor is in": a five-state table

![Five-state transition and emission tables for the doctor is in](./attachments/NLP%20POS%20Slide%2064.png)

Five states (Noun, Verb, Det, Prep, Adv) plus STOP. Working the columns:

- **the**: only Det emits it (.7): v₁(Det) = .3 × .7 = .21.
- **doctor**: Noun = .21 × .9 × .4 = .0756; Verb = .21 × .01 × .1 = .00021 (a verb reading exists — "to doctor a report"). Noun leads 360× on both a stronger transition (Det→Noun .9 vs Det→Verb .01) and a stronger emission (.4 vs .1).
- **is**: Noun = max(.0756 × .2, .00021 × .3) × .1 = .001512; Verb = max(.0756 × .4, .00021 × .05) × .9 = .027216. Both backpointers pick Noun.
- **in**: Prep = .027216 × .2 × 1.0 = .005443; Adv = .027216 × .1 × .1 = .000272. Both backpointers pick Verb.

![Viterbi trellis for the doctor is in with backtrace](./attachments/NLP%20POS%20Slide%2066.png)

Backtrace from the winning final cell: Prep ← Verb ← Noun ← Det, giving **the/Det doctor/Noun is/Verb in/Prep**. The *doctor* disambiguation is joint: the Noun reading feeds the stronger *is/Verb* continuation, and the winning path's backpointers run through it — the mutual reinforcement of coherent readings, computed.

**The STOP column, corrected:** the slide prints STOP as .005443, identical to v₄(Prep), but P(STOP | Prep) = 0. The correct termination applies the transition into STOP: max(.005443 × 0, .000272 × .1) = **.000027216**, reached via the Adv cell — ⚠️ **Emphasized by instructor:** the STOP value must multiply the transition probability; the Prep route contributes zero. The tag path and all four word columns are unaffected.

:::tip[Think It Through]
**Prompt:** Fill column 3 (*is*) — v₃(Noun) and v₃(Verb) with both incoming products inside each max — and name each backpointer.

**Answer:** v₃(Noun) = max(.0756 × .2, .00021 × .3) × .1 = .001512; v₃(Verb) = max(.0756 × .4, .00021 × .05) × .9 = .027216. Both backpointers pick Noun, whose .0756 dominates.
:::

<details className="alert alert--success">
<summary>From Previous Question Papers</summary>

**Questions**
1. Using an HMM/Viterbi tagger, disambiguate *play* in "He likes to play" given transition and emission tables. *(2024 Oct Endsem Q1a)*
2. Use the Viterbi algorithm to tag "The girl laughed" given transition and emission probabilities. *(2024 Oct Endsem, answers paper)*
3. Fill the Viterbi table for "He can". *(2024 Midsem makeup Q7)*
4. Find the most likely tag sequence for "run fast" (tags Noun/Verb/Adj, uniform start 1/3). *(Unknown-year Endsem Q1)*
5. Find the most probable hidden state sequence for observations "A B" (states S1/S2). *(Unknown-year Endsem Q2)*
6. Viterbi for "the small cat chases mouse" (DT/JJ/NN/VB; use the given emission scores directly). *(Midsem regular Q5, undated)*
7. Viterbi for "the small cat"; also compute P(DT JJ NN) and name the output layer of a neural POS tagger. *(Midsem makeup Q6, undated answer key)*
8. Viterbi for "smart book flight" (states N/V/A). *(Midsem Dubai Q5, undated)*
9. Viterbi for "a dog barks" — show initialization, recursion, termination. *(2026 Feb Endsem Q2a)*
10. Viterbi for "that fish swims" — show initialization, recursion, backtracking. *(2026 Mar Endsem makeup Q2A)*

**Answers**
1. Same procedure as "the doctor is in": initialize with start × emission of *He* (PRP .6 × .8 = .48 leads), extend column by column with max(previous × transition) × emission. The key's final column favors **NN** for *play* (.041472 via TO) over VB — with that paper's tables, the noun reading wins; the method, not the particular winner, is the examinable skill.
2. Identical trellis procedure on the paper's tables; the answer key walks initialization, per-column maxima, and backtrace to the winning tag sequence.
3. *He* forces PRP; *can* is emitted by MD (and VB): compare .067-style PRP→MD × P(can|MD) against PRP→VB × P(can|VB) with the paper's values; MD wins — the modal reading after a pronoun.
4. Column 1 (*run*): Noun = 1/3 × .8 = .2667; Verb = 1/3 × .2 = .0667; Adj = 0. Column 2 (*fast*): Noun = max(.2667 × .4, .0667 × .1) × .6 = .064; Adj = max(.2667 × .3, .0667 × .1) × .4 = .032. Backtrace: **run/Noun fast/Noun** — the key's answer; transition strength decides.
5. Same two-state trellis as the ice-cream example with the paper's A/B tables; initialize, take per-column maxima, backtrace the winning S1/S2 sequence.
6. Four-tag trellis: *the* forces DT; *small* favors JJ; *cat* favors NN; *chases* favors VB; *mouse* favors NN — giving DT JJ NN VB NN, with each column computed as max(previous × transition) × emission using the given scores directly.
7. DT JJ NN with joint path probability 0.1176 under the key's tables; a neural POS tagger's output layer is **softmax**, converting scores to per-tag probabilities.
8. Three-state trellis over N/V/A: *smart* favors A, *book* N or V, *flight* N; compute columns with the paper's initial (.2/.1/.7), transition, and emission values and backtrace.
9. Initialize DT/NN/VB with start × emission of *a*; recurse through *dog* and *barks*; terminate (with STOP transition where given); backtrace to DT NN VB.
10. Key's worked trellis: *that*: DT .18, NN .08, VB .03; *fish*: DT .0072, NN .054, VB .0162; *swims*: DT .001296, NN .00324, VB .01944; backtrace VB ← NN ← DT: **that/DT fish/NN swims/VB**.

</details>

<details className="alert alert--info">
<summary>Test Your Understanding</summary>

**Questions**
1. Fill the Viterbi table for "I will": transitions start→(VB .019, MD .0043, PRP .067), PRP→(VB .23, MD .23); emissions VB: I=0, will=0; MD: I=0, will=.7; PRP: I=1, will=0. Give both columns and the winning path.
2. Why did *doctor*/Noun win over *doctor*/Verb in column 2 before *is* was seen, and how did the *is* column reinforce that choice through the backpointers?

**Answers**
1. Column 1: VB = .019 × 0 = 0; MD = .0043 × 0 = 0; PRP = .067 × 1 = .067. Column 2: VB = .067 × .23 × 0 = 0 (VB cannot emit *will*); MD = .067 × .23 × .7 = .010787, backpointer PRP. Winning path **I/PRP will/MD**, score ≈ .0108.
2. Column 2 favored Noun 360× on both factors: Det→Noun .9 vs Det→Verb .01, and P(doctor|Noun) .4 vs P(doctor|Verb) .1. The *is* column reinforced it: both of its maxima selected the Noun cell as predecessor, so the winning is/Verb path runs through doctor/Noun — the backpointers lock the coherent Det–Noun–Verb–Prep chain.

</details>

## Bidirectionality and the Limits of HMMs

HMMs as presented run **exclusively left-to-right**. Viterbi is not blind to the future — the joint backtrace lets future decisions influence present tags **indirectly** — but that influence travels only through the model's narrow pipe: one-step tag-to-tag transitions, with each word's evidence entering solely through its own emission. In "the doctor is in", *is* helped select *doctor/Noun* only via the Noun→Verb transition.

### What the transition pipe cannot carry

Evidence a richer tagger would use for *back* in "Janet will back the bill" — the identity of the word two positions right (*bill*), the capitalization of *Janet*, an *-ing* suffix, the assigned tags of right-side words — has no direct route to *back* in an HMM. *Bill*'s identity enters only its own emission and touches *back* only through the VB→DT→NN transition chain; capitalization and suffixes have no place in the A/B matrices at all. The limitation is not "no future influence" but **future influence only through a one-tag-wide, tag-only channel**. (This subsection answers why bidirectionality is needed even though Viterbi already allows indirect future influence.)

### Making a sequence model bidirectional

Any sequence model can be turned into a bidirectional model by **multiple passes**:

```mermaid
flowchart LR
    subgraph P1["Pass 1: left to right"]
        A["tag each word using<br/>left-context features only"]
    end
    subgraph P2["Pass 2"]
        B["all words now have tags —<br/>use right-side words and tags<br/>as features too"]
    end
    P1 --> P2
```

- **Two-pass refinement:** the first pass uses only part-of-speech features from already-disambiguated words on the left; in the second pass, tags for all words — including those on the right — can be used. One tagging, refined.
- **Run twice, pick the winner:** run the tagger once left-to-right and once right-to-left; in Viterbi decoding, keep the higher-scoring of the two complete sequences.

Modern taggers are generally run bidirectionally — the same spirit as BERT (Bidirectional Encoder Representations from Transformers). For a pure HMM with exact Viterbi this is a modest refinement; the payoff is largest for feature-based taggers, where right-context features can be used directly, and for greedy decoding, where future influence is otherwise zero. ⚠️ **Emphasized by instructor:** later words can decide earlier words' usage, so POS taggers can and should be run bidirectionally. The deeper architectures (BiLSTMs, BERT's attention) belong to later modules; this module covers the concept and the two schemes.

### Remaining HMM weaknesses

- **Unknown words:** a word never seen in training has zero emission probability under *every* tag, so its whole trellis column is zero and the zeros propagate forward — no complete path survives. Fixes: **smoothing**, or interpolation/backoff to shorter contexts when the full context is unseen.
- **Limited context:** one previous tag is a narrow window. Fix: trigram/4-gram tag models (higher-order HMMs) — at the sparsity cost of a state space multiplied by the tagset size per extra order.

These patch symptoms; the structural limit is the rigid A/B probability families, which makes using any other evidence awkward — the gap MEMMs address.

:::tip[Think It Through]
**Prompt:** If Viterbi's backtrace already lets future observations influence present tags, why talk about bidirectionality at all?

**Answer:** Viterbi's influence is joint but model-limited: future evidence reaches a present tag only through adjacent tag transitions, and non-tag evidence (capitalization, suffixes, distant word identities) cannot enter the model at all. Bidirectional passes let a classifier use right-side words and their tags directly as features, widening the channel beyond the transition pipe.
:::

<details className="alert alert--info">
<summary>Test Your Understanding</summary>

**Questions**
1. Why does an unknown word collapse the whole Viterbi computation to zero rather than just one cell, and which tool fixes it?
2. Name the two bidirectional schemes and say which produces two complete candidate taggings.

**Answers**
1. Every path must pass through the unknown word's column, and its emission is zero under every tag — the entire column is zero and the zeros propagate to all later columns, so no complete path survives. Smoothing (assigning unseen events small nonzero probability) fixes it.
2. Two-pass refinement (left-context first pass, then a second pass using all assigned tags including right-side ones) and running the tagger twice — left-to-right and right-to-left — keeping the higher-scoring sequence. The run-twice scheme produces the two complete candidate taggings.

</details>