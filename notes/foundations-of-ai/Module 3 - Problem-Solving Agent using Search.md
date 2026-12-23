---
status: work-in-progress
ai_involvement: ai-summarized
---

A problem-solving agent turns a task into states, actions, transitions, and path costs, then searches for a sequence of actions from the start to a goal. The search strategy decides which candidate to examine next: uninformed strategies rely only on the problem definition, informed strategies add a heuristic estimate of the remaining cost, and local search methods improve complete candidate states directly. A heuristic helps the agent decide which candidate to examine first, but the best-looking candidate does not necessarily lead to the cheapest route.

## Uninformed Search Recap: BFS and DFS

:::note[Optional — not in the exam syllabus]
The instructor stated that the uninformed algorithms (BFS, DFS, UCS, iterative deepening) are not examinable in this course; they are background foundations for informed search. Older question papers still include BFS evaluation and UCS traces, and a 2026 paper critiqued IDS, so their properties remain worth knowing.
:::

An **uninformed** (or **blind**) search has nothing beyond the formulated problem: the states, actions, transitions, and path costs written down at formulation time. It has no extra insight about which non-goal state looks more promising. Breadth-first and depth-first search are the two basic traversal orders over the resulting search tree; uniform-cost and iterative deepening search refine them. These uninformed methods are background foundations rather than directly examinable algorithms, but their properties recur in every later strategy.

### What "uninformed" means

The only input is the problem definition itself — a tree or graph with path costs. Any knowledge about *how close* a state is to the goal is extra information the search does not have, which is exactly what informed search will later add.

### Breadth-first search: the cautious strategy

Breadth-first search (BFS) is "cautious": it examines all paths of length $i$ before any path of length $i+1$, finishing one level of the tree before moving to the next. It stores pending nodes in a **FIFO queue**, so the oldest discovered node is selected next.

On a tree rooted at A with goal H two levels deep, the visit order is A, B, C, D, E, F, G, H, stopping at H. The panel sequence below shows BFS filling one level before descending; red underlines mark the current depth limit and the black node is the goal:

![BFS visit order on a tree from A to O, one level at a time](attachments/m3-l3-s06-bfs-order.png)

```mermaid
graph TD
  A --> B
  A --> C
  B --> D
  B --> E
  C --> F
  C --> G
  D --> H["H (goal)"]
  D --> I
  E --> J
  E --> K
  F --> L
  F --> M
  G --> N
  G --> O
```

Jumping straight from A to C to F to another node because that branch "looks right" is not BFS: the systematic level-by-level order must be respected even when a shortcut seems obvious.

The **branching factor** $b$ is the number of children a node has. It exposes BFS's main drawback: if the root had 5,000 children and the goal sat one level below them, BFS would still visit all 5,000 children before reaching the goal.

Properties:

- **Complete:** if $b$ is finite, generating all shallower nodes eventually reaches the goal's depth $d$.
- **Optimal:** only when path cost never decreases as depth increases, such as when every action costs the same.
- **Time:** $b + b^2 + \dots + b^d = O(b^d)$; with a late goal test the search may generate one extra level, $O(b^{d+1})$.
- **Space:** $O(b^d)$ — about $O(b^{d-1})$ in the explored set plus $O(b^d)$ on the frontier; every generated node stays in memory.

An **early goal test** checks whether a node is a solution as soon as it is generated, giving $O(b^d)$; a **late goal test** waits until a node is selected for expansion, generating one more level, hence $O(b^{d+1})$.

:::tip[Think It Through]
**Prompt:** A tree has branching factor $b = 3$ and the only goal at depth 2. With a late goal test, how many nodes are generated in the worst case before the goal is selected?

**Answer:** At most $1 + 3 + 9 = 13$ nodes: the root, its three children, and all nine grandchildren. Expanding the depth-1 nodes generates every depth-2 node before the goal is selected. If the goal is the first depth-2 node expanded, only $1 + 3 + 3 = 7$ nodes are generated.
:::

### Depth-first search: the aggressive strategy

Depth-first search (DFS) is "aggressive": it follows one path as deep as possible and backtracks only at dead ends. It uses a **LIFO stack**, so the newest discovered node is selected next. On the same tree the order is A, B, D, H, I, E, J, K, C, F, L, M, G, N, O — from B it dives to D instead of crossing to C. The panel sequence shows DFS completing each subtree (dark nodes) before backtracking:

![DFS visit order on the same tree, completing one path before backtracking](attachments/m3-l3-s09-dfs-order.png)

Its drawback mirrors BFS's: if the goal is the shallow node C but B's subtree is a deep **skewed tree** — one that grows long in one direction — DFS keeps going A → B → D → H → … and wastes effort while C sits one level down.

Properties:

- **Complete:** only in finite state spaces, where it eventually expands every node.
- **Not optimal:** it stops at the first goal reached without checking for a cheaper path.
- **Time:** $O(b^m)$, where $m$ is the maximum depth; $m$ can be much larger than the goal depth $d$ and can even exceed the size of the state space.
- **Space:** $O(bm)$ — only the current path plus the unexpanded siblings of nodes on that path.

### Why does BFS need exponentially more memory than DFS?

BFS keeps everything it generates: the frontier holds an entire level, up to $b^d$ nodes, and the explored set holds all shallower levels, about $b^{d-1}$. Nothing can be discarded because the queue must still visit every pending node, so the total is $O(b^d)$.

DFS keeps only the path it is standing on plus the alternatives not yet tried: its stack holds the current root-to-node path and the unexpanded siblings along it, at most $m$ levels times $b$ siblings, so $O(bm)$. When a subtree is fully explored, DFS backtracks and can free that entire subtree — it never returns there. BFS never finishes a level until the search ends, so it cannot free anything.

The trade-off in one line: BFS buys completeness and equal-cost optimality with exponential memory; DFS gets linear memory but risks wandering deep and is not optimal.

### Which strategy is better?

⚠️ **Emphasized by instructor:** asking "which is best?" is the wrong question — each has strengths, and the right choice depends on the problem. The comparison is not only which finds the goal quicker: in infinite or very deep spaces DFS may never return (it is not complete), while BFS is guaranteed to find a shallow goal; and when memory is tight, BFS may be infeasible where DFS fits. Goal depth, memory budget, and the need for a cheapest path all matter.

Typical fits (with a bipartition meaning a split of a graph's nodes into two groups):

| Strategy | Suits |
| --- | --- |
| BFS | Finding a path in a graph with many solutions; finding the bipartitions of a graph |
| DFS | Checking connectedness; topological sorting |

For connectedness, consider a friendship graph in which Sunanda links to Harish and to Dev, Dev links to Jenitta, and Jenitta links to Mukesh. To decide whether Sunanda and Mukesh are connected, DFS tries Sunanda → Harish (dead end), backtracks, then Sunanda → Dev → Jenitta → Mukesh: they are connected indirectly.

BFS and DFS are traversal techniques, not data structures; the underlying graph itself may be stored as an adjacency matrix or an adjacency list.

<details className="alert alert--success">
<summary>From Previous Question Papers</summary>

**Questions**

1. Evaluate Breadth First Search by completeness, optimality, time, and space, using an example. *(Apr 2025 End-sem Regular Q5b; Aug 2019 Mid-sem Regular Q2a asks the same table including UCS, IDDFS, A*, MBA*)*

**Answers**

1. BFS is complete when the branching factor $b$ is finite, and optimal when every action has equal cost (more generally, when path cost never decreases with depth). Time is $O(b^d)$ for a goal at depth $d$ (up to $O(b^{d+1})$ with a late goal test), and space is $O(b^d)$ because generated nodes are retained. For example, on the tree rooted at A above with goal H, BFS visits A, B, C, D, E, F, G before selecting H, never diving into a branch ahead of shallower nodes. The UCS/IDDFS/A* columns require the later algorithms and are completed when those are covered.

</details>

<details className="alert alert--info">
<summary>Test Your Understanding</summary>

**Questions**

1. With $b = 3$ and the only goal at depth 2, how many nodes does BFS generate before stopping with a late goal test, and why is DFS's memory $O(bm)$ while BFS's is $O(b^d)$?
2. Critique: "DFS is useless because it can wander down a deep skewed subtree; always use BFS."

**Answers**

1. Worst case 13 nodes ($1+3+9$), since expanding the depth-1 nodes generates all nine depth-2 nodes before the goal is selected; if the goal is expanded first at depth 2, only 7. BFS retains every generated node — an entire frontier level plus all shallower explored levels. DFS keeps only the current path and its unexpanded siblings ($m$ levels × $b$ siblings) and frees fully explored subtrees on backtracking.
2. Neither strategy is useless; the problem decides. Beyond speed, completeness and memory constrain the choice: DFS may not terminate in infinite or very deep spaces where BFS guarantees a shallow goal, while BFS's exponential memory can be infeasible where DFS fits. DFS also suits connectedness and topological sorting; BFS suits shallow shortest-path problems with equal step costs.

</details>

## Uniform-Cost and Iterative Deepening Search

:::note[Optional — not in the exam syllabus]
Like BFS and DFS, uniform-cost search and iterative deepening are background algorithms; the instructor stated they are not directly examinable. Older papers still contain UCS traces, and a 2026 paper critiqued IDS repetition.
:::

BFS ignores what edges cost and DFS ignores everything but depth. Uniform-cost search keeps BFS's systematic order but drives it by real accumulated cost; iterative deepening keeps DFS's small memory but adds BFS's caution through a growing depth limit.

### Cheapest-first: ordering the frontier by actual cost

When edge costs differ, expanding the shallowest node no longer guarantees the cheapest solution: BFS never looks at edge or path costs. **Uniform-cost search (UCS)**, also called **cheapest-first**, orders the frontier as a priority queue on $g(n)$ — the actual path cost accumulated from the start to $n$ — and each step expands the queue's head, the cheapest pending node. UCS is essentially BFS with cost replacing depth.

![Romania fragment used for UCS: Sibiu, Fagaras, Rimnicu Vilcea, Pitesti, Bucharest with road costs](attachments/m3-l3-s12-ucs-romania.png)

Two rules make it work:

- **Goal test at expansion, not generation.** A goal node sitting on the frontier may have been reached by an expensive path; a cheaper path to it may still be discoverable.
- **Replace on a better path.** If expanding a node reveals a cheaper route to a state already on the frontier, the frontier entry is replaced with the cheaper one.

:::tip[Think It Through]
**Prompt:** On the tree A→B (1), A→C (5), B→D (2), B→E (6), why does BFS no longer guarantee the cheapest solution when edge costs differ, and what should the frontier be ordered by?

**Answer:** BFS expands the shallowest node and ignores edge and path costs entirely, so a cheap deep path can lose to an expensive shallow one. Order the frontier as a priority queue on $g(n)$, the total actual cost from the root to each node, and expand its head each step: uniform-cost search.
:::

### Why is it called "uniform"-cost search?

The name describes how the search spreads, not what it returns. BFS spreads in waves of **uniform depth**: everything at depth 1, then depth 2, and so on. UCS spreads in waves of **uniform path cost**: it finishes every node reachable at cost $\leq c$ before touching anything costlier. Nodes expanded in one wave have roughly the same accumulated cost even when they sit at very different depths. "Minimum-cost search" would describe the output; "uniform-cost" describes the mechanism that produces it.

### The Sibiu to Bucharest trace

With Sibiu as start and Bucharest as goal on the Romania fragment above:

| Step | Expand | Generates (accumulated $g$) | Frontier after (sorted by $g$) |
| --- | --- | --- | --- |
| 1 | Sibiu | Rîmnicu Vîlcea 80, Făgăraș 99 | RV 80, F 99 |
| 2 | Rîmnicu Vîlcea 80 | Pitești $80+97=177$ | F 99, P 177 |
| 3 | Făgăraș 99 | Bucharest $99+211=310$ | P 177, B 310 |
| 4 | Pitești 177 | Bucharest $177+101=278$ — replaces 310 | B 278 |
| 5 | Bucharest 278 | goal test succeeds → return solution | — |

Each generated cost is the sum along the path: reaching Rîmnicu Vîlcea costs 80, so Pitești costs $80+97=177$; Făgăraș costs 99, so its Bucharest costs $99+211=310$. The step-by-step slides state the current node, the frontier, and the generation result at each stage:

![UCS step 1: expand Sibiu, frontier gains Rimnicu Vilcea 80 and Fagaras 99](attachments/m3-l3-s13-ucs-step1.png)

![UCS step 2: expand Rimnicu Vilcea, add Pitesti 177](attachments/m3-l3-s14-ucs-step2.png)

![UCS step 3: expand Fagaras, generate Bucharest 310 without goal-testing it](attachments/m3-l3-s15-ucs-step3.png)

![UCS step 4: expand Pitesti, replace Bucharest with cheaper 278](attachments/m3-l3-s16-ucs-step4.png)

![UCS step 5: expand Bucharest 278, goal test satisfied, return solution](attachments/m3-l3-s17-ucs-step5.png)

:::tip[Think It Through]
**Prompt:** At step 3 Bucharest — the goal — is already on the frontier at cost 310. Why is stopping there wrong, and what does step 4 fix?

**Answer:** The goal is tested only at expansion, not generation. The 310 route through Făgăraș is not the cheapest: expanding Pitești at 177 reveals Bucharest at $177+101=278$, which replaces the 310 entry. Stopping at generation would return the more expensive route.
:::

### Why is UCS cost-optimal?

Provided every step cost is at least some $\epsilon > 0$, the first goal UCS *expands* is guaranteed cheapest. Any node along a cheaper path to the goal has accumulated cost below that cheaper total, hence below the expensive goal entry on the frontier. The priority queue pops the smallest $g$ first, so every prefix of the cheaper path is expanded before the expensive goal entry can reach the head of the queue — the cheaper route is discovered and replaces it first. Checking the goal at generation instead would forfeit this guarantee and could return the 310 route.

UCS is also **complete**: with $\epsilon > 0$, an infinite path's cost grows without bound, so the cost waves always sweep past it and reach the goal's cost if a goal exists. With zero-cost steps allowed, an infinite zero-cost loop could trap the search.

:::tip[Think It Through]
**Prompt:** Could UCS ever return a suboptimal goal route because a cheaper path to the goal had not yet been generated when the goal reached the frontier?

**Answer:** No, with all step costs $\geq \epsilon > 0$. Every prefix of the cheaper path costs less than the expensive goal entry, so those prefixes are expanded first and the cheaper route is generated before the expensive goal node can be selected. Expansion-time goal testing plus cheapest-first ordering makes the first expanded goal cost-optimal.
:::

### Why can UCS complexity be worse than BFS?

Let $C^*$ be the cost of the cheapest solution and $\epsilon$ the smallest possible cost of any single action. Before UCS may expand the goal at cost $C^*$, the priority queue forces it to expand everything cheaper. A path costing less than $C^*$ has at most $C^*/\epsilon$ steps, since each step adds at least $\epsilon$. In the worst case UCS explores a tree of depth about $C^*/\epsilon$ with $b$ choices per node: the bound is $O(b^{1+\lfloor C^*/\epsilon \rfloor})$, potentially far worse than BFS's $O(b^d)$.

A concrete picture: every road costs 1 km except one highway edge costing 9 km that reaches the goal just 2 steps from home. Then $C^* = 10$ and $\epsilon = 1$. BFS finds the goal at depth 2 with about $b^2$ nodes. UCS must first wander through every cheap 1-km path up to about 9 steps deep — roughly $b^9$ nodes — before taking the highway. Many cheap steps can hide a huge tree; one expensive step can hide the goal. When all steps cost the same, $C^*/\epsilon = d$ and the bounds coincide: UCS collapses back to BFS.

### Iterative deepening: fixing DFS without BFS's memory

DFS can lose itself down a deep skewed subtree while the goal sits one level down; BFS finds shallow goals but pays exponential memory. **Iterative deepening search (IDS)** keeps DFS but hides the tree below a depth limit $l$: run depth-limited search (DLS) with $l = 0$, then $l = 1$, $l = 2$, … until the goal appears. Within each limit the traversal is pure DFS — "DFS only, but cautiously".

The limit sequence on a binary tree — each round exposes one more level and applies DFS on the visible part:

![IDS limit 0: only the root is visible](attachments/m3-l3-s20-ids-limit0.png)

![IDS limit 1: root and its children visible, DFS within the limit](attachments/m3-l3-s21-ids-limit1.png)

![IDS limit 2: tree visible to depth 2, DFS restarts from the root](attachments/m3-l3-s22-ids-limit2.png)

![IDS limit 3: tree visible to depth 3](attachments/m3-l3-s23-ids-limit3.png)

With limit $l=1$, everything below depth 1 is hidden, so after visiting B the traversal must move to C instead of diving into B's subtree — a shallow goal like C is found before any deep wandering.

Standard IDS **restarts from the root at every iteration** with the increased limit; the pseudocode's loop does exactly that. (A spoken remark in class suggested continuing from where the previous iteration stopped; the slide pseudocode and textbook agree on restarting, and the repetition critique below is about precisely those restarts.)

Properties:

- **Complete** when the branching factor is finite, like BFS.
- **Optimal** when step costs are equal (path cost non-decreasing with depth).
- **Time** $(d+1)\cdot 1 + d\cdot b + (d-1)b^2 + \dots + b^d = O(b^d)$ — the sum counts each level's regenerations and is still BFS's order.
- **Space** $O(bd)$ — DFS-like; this is the whole point.

:::tip[Think It Through]
**Prompt:** With limit $l = 1$, why can DFS no longer get lost down B's deep subtree when the goal C is at depth 1? And what is wrong with "IDS is useless because it repeats DFS again and again"?

**Answer:** Below depth 1 the tree is hidden, so after B the depth-limited traversal must move to C and finds the goal. The repetition objection is incorrect: in a tree with branching factor $b$, most nodes live at the bottom — level $d$ alone holds $b^d$ nodes, more than all shallower levels combined. IDS regenerates the root $d+1$ times and level 1 $d$ times, but the huge deepest level only once. The overhead is a small constant factor (about $b/(b-1)$ extra work), and in exchange IDS combines DFS's low memory with BFS's completeness and optimality for equal step costs.
:::

### Iterative lengthening: the cost-limit version

With unequal step costs, the same idea works on **cost** instead of depth: run DFS pruned by an accumulated path-cost limit, then raise the limit to the smallest cost that was pruned, and repeat. This **iterative lengthening** explores in UCS's cost order while keeping DFS-like memory — IDS is to BFS what iterative lengthening is to UCS.

<details className="alert alert--success">
<summary>From Previous Question Papers</summary>

**Questions**

1. Show the result of Uniform Cost Search on the search tree below (initial state A, goal F). *(Jan 2020 Mid-sem Makeup Q2a; ACI EC2 Sample2 Q2a)*
   ![Directed graph: A→B cost 3, A→C cost 1, B→D cost 3, B→E cost 1, C→E cost 2, D→F cost 1, E→F cost 3](attachments/m3-jan2020-ucs-graph.png)
2. Critique: "Iterative Deepening Search is useless because it repeats Depth-First Search again and again." *(2026 Midsem makeup Set 1 Q3B)*
3. Comment on completeness, optimality, time and space of IDDFS and UCS (the same question also covers A* and MBA*, completed when those are taught). *(Aug 2019 Mid-sem Regular Q2a)*

**Answers**

1. Expand A → frontier \{C 1, B 3\}. Expand C(1) → E at $1+2=3$; frontier \{B 3, E 3\}. Expand B(3) → D at 6, and E via B at $3+1=4$, which is worse than the existing E 3, so E stays at 3; frontier \{E 3, D 6\}. Expand E(3) → F at $3+3=6$; frontier \{D 6, F 6\}. With the tie broken toward D, expand D(6) → F at $6+1=7$, worse than 6, no replacement; then expand F(6): goal test succeeds. Expansion order A, C, B, E, D, F; solution A → C → E → F with cost 6. (Ties at equal $g$ may be broken either way; the returned cost is 6 regardless.)
2. The statement is incorrect. The repeated shallow levels are cheap compared with the deepest level, which holds most of the nodes and is generated only once. IDS combines DFS's low memory use with BFS's completeness and optimality for equal step costs.
3. IDDFS: complete (finite $b$); optimal for equal step costs; time $O(b^d)$; space $O(bd)$. UCS: complete (step costs $\geq \epsilon > 0$); cost-optimal; time and space $O(b^{1+\lfloor C^*/\epsilon \rfloor})$.

</details>

<details className="alert alert--info">
<summary>Test Your Understanding</summary>

**Questions**

1. On the tree A→B (1), A→C (5), B→D (2), B→E (6), C→F (1), C→G (3), C→H (4) with goal F, give UCS's expansion order and solution cost.
2. With unequal step costs, what modification makes an IDS-style algorithm cost-optimal with low memory, and how does it differ from plain IDS?

**Answers**

1. Expansion order A, B, D, C, F; cost 6 via A → C → F. Frontier evolution: after A: \{B 1, C 5\}; after B: \{D 3, C 5, E 7\}; D is a leaf; after C: \{F 6, E 7, G 8, H 9\}; F(6) beats E(7) and is selected as the goal.
2. Iterative lengthening: raise a path-cost limit instead of a depth limit. Each round is DFS pruned wherever accumulated cost exceeds the limit; the limit grows to the smallest pruned cost. It yields UCS's cost-ordered optimality with DFS-like memory.

</details>

## From Blind to Informed Search: Heuristics

The uninformed methods all share one limitation: they work blind, using only the given graph, and are slow on large state spaces. Informed search adds one ingredient — an estimate of how close each state is to the goal — and uses it to try promising paths first. This was the historical shift of the 1960s–70s from blind search to heuristic search.

### Why guidance beats blindness

Choosing a career has the same shape as a search problem: a current state, a goal state, many possible paths (a master's degree, a PhD, joining a company, starting one), each with costs such as time and weekends. A smart decision-maker does not navigate alone: mentors, colleagues, or someone experienced offer guidance — extra information that was not in one's own head — which shapes the next decision, though the decision remains one's own. That extra information is what a **heuristic** is in AI.

Guidance can be wrong: a mentor who advises "careers are pointless, go meditate" misleads. Two points hold together: some extra estimate generally beats shooting in the dark, and a heuristic's quality can be judged *before* it is used. The formal quality tests are **admissibility** and **consistency**.

:::tip[Think It Through]
**Prompt:** A senior says "these types of questions come in the exam", so preparation focuses on them. What plays the role of $h(n)$, and what does checking the senior's credibility correspond to in search?

**Answer:** The tip about likely questions is the heuristic — an estimate that guides effort without being guaranteed correct. Checking the senior's credibility (courses completed, knowledge of who sets the paper) corresponds to assessing the heuristic's quality before applying it: the admissibility and consistency checks. Even an imperfect estimate can usefully direct effort, but a misleading heuristic can waste it, which is why the assessment matters.
:::

### The heuristic function

A **heuristic function** $h(n)$ takes the agent's current state as input and returns an **estimate of how close that state is to the goal** — how promising it is. The search selects which node to expand using an **evaluation function** built from this estimate. "Informed search" means the search has been informed by knowledge beyond the problem definition.

⚠️ **Emphasized by instructor:** heuristics are only estimates — guess numbers from domain experts or experience, not guaranteed and not actual data. A heuristic method might not give the best solution, but it finds a good solution in reasonable time, which beats exploring blindly.

### Where do heuristics come from?

Three sources: **historical trends**, **domain experts**, or the agent **learning them itself** from experience (a later topic in this module). The working example's expert is a tourist guide who drives these Romanian routes daily and knows the traffic and timings; companies similarly consult domain experts, check whether the supplied heuristic is good, and only then apply it.

The heuristic is defined *toward a fixed goal*: if the goal changes, every $h(n)$ must change. And $h(\text{goal}) = 0$, because going from the goal to itself costs nothing — a zero heuristic also hints which node is the goal when a question gives only the table.

### Comparing uninformed and informed search

As typical tendencies: informed search uses extra knowledge during searching, finds solutions quicker, consumes less time, costs less, gets direction about where to look, and is more efficient; uninformed search does all the work without suggestions. Examples: DFS, BFS, UCS are uninformed; Best-First and A* are informed.

![Uninformed vs informed comparison table across knowledge, speed, completion, time, cost, direction, efficiency, implementation length, examples](attachments/m3-l3-s26-uninformed-vs-informed.png)

⚠️ The table's *Completion* row is misleading: it claims uninformed search is "always bound to be complete", but DFS is not complete in infinite state spaces. The informed half is defensible: GBFS can indeed be incomplete.

:::tip[Think It Through]
**Prompt:** Why is the claim "uninformed search is always complete" wrong, and why can informed search be incomplete?

**Answer:** DFS, an uninformed method, can descend forever down a deep or infinite branch while a shallow goal exists, so it is not complete in infinite state spaces. Informed search can also fail to terminate: GBFS trusts its heuristic and may keep roaming or looping in a wrong direction without ever reaching an existing goal.
:::

### What does completeness mean?

A search strategy is **complete** if it is guaranteed to find a solution whenever one exists. Completeness says nothing about cost: a complete algorithm may return an expensive path. An **incomplete** strategy may fail to return an existing solution, running forever or giving up.

### Straight-line distance on the Romania map

The course's recurring example: cities are states, roads with kilometre costs are transitions, Arad is a typical start and Bucharest the goal. Each city additionally carries a heuristic — its straight-line distance to Bucharest, drawn as blue lines on the map, e.g. $h(\text{Arad}) = 366$, $h(\text{Timișoara}) = 329$.

![Romania road map with straight-line heuristic lines to Bucharest](attachments/m3-l3-s30-romania-heuristics.png)

Reading the numbers correctly: a value written next to a city is the estimated cost **from that city to the goal**, not the cost of arriving there. The numbers on the edges are the actual road costs $g$; the heuristic values are separate, per-city data.

A straight line is the shortest possible connection between two points, so the actual road distance can never be *shorter* than $h$: this heuristic can **underestimate but never overestimate**. That one-sided, optimistic error is exactly what will make it **admissible**.

:::tip[Think It Through]
**Prompt:** Why can the actual road distance from a city to Bucharest never be shorter than its straight-line distance, and what does that say about the heuristic's errors?

**Answer:** Any road winds at least as much as the straight line, which is the shortest connection between two points, so road distance $\geq h$. The heuristic may underestimate but never overestimates — it is optimistic, the property later formalised as admissibility.
:::

The module covers two classic informed algorithms; many modern variants are spin-offs of them:

- **Greedy Best-First Search (GBFS)** — trusts the heuristic alone.
- **A\*** — combines actual cost so far with the heuristic.

<details className="alert alert--info">
<summary>Test Your Understanding</summary>

**Questions**

1. GBFS ranks a city by $h$ alone while UCS ranks by $g$ alone. What does each ranking ignore, and what failure does that ignorance cause?

**Answers**

1. GBFS ignores $g(n)$, the cost already incurred; it can return a valid but non-optimal (more expensive) route. UCS ignores $h(n)$, the estimated distance to the goal; it stays cost-optimal but is inefficient, expanding everything cheaper than the optimal solution cost in every direction, including away from the goal. A* combines both quantities to avoid both failures.

</details>

## Greedy Best-First Search

Greedy Best-First Search (GBFS) prioritizes the city that looks closest to the goal. It distinguishes three quantities:

- **Edge cost:** the actual cost of one connection between two cities.
- **$g(n)$:** the actual cost already incurred along the route from the start to $n$.
- **$h(n)$:** the estimated cost of the cheapest remaining route from $n$ to the goal.

⚠️ **Emphasized by instructor:** GBFS ranks candidates using only $h(n)$. Connections determine what the search can discover; actual road costs determine what a route costs, not which candidate GBFS selects.

### Choosing a city from the frontier

The **frontier** holds candidates already discovered but not yet selected for examination. Start with the source on the frontier. Remove the city with the smallest $h(n)$ from the **whole frontier**, check whether it is the destination, and, if it is not, expand it by examining its outgoing connections and adding newly discovered cities. Unselected candidates remain available.

To travel from Arad to Bucharest, use each city's straight-line distance to Bucharest as its heuristic. Expanding Arad first puts three cities on the frontier:

| City | Road distance from Arad | Estimated distance to Bucharest |
| --- | ---: | ---: |
| Sibiu | 140 | 253 |
| Timișoara | 118 | 329 |
| Zerind | 75 | 374 |

:::tip[Think It Through]
**Prompt:** Which city does GBFS pick first from this frontier, and why? If expanding that city added no new candidates, what would it pick next?

**Answer:** Sibiu has the smallest estimate, 253. If Sibiu added nothing, Timișoara would be next because it remains on the frontier and $329 < 374$.
:::

In the actual graph, expanding Sibiu adds Făgăraș, Rîmnicu Vîlcea, and Oradea. Făgăraș has the smallest estimate on the frontier, 176, so it is selected. It generates Bucharest with $h=0$, and the search stops when Bucharest is selected. The returned route is valid but not the cheapest:

| Route | Actual road cost |
| --- | ---: |
| Arad → Sibiu → Făgăraș → Bucharest | $140+99+211=450$ |
| Arad → Sibiu → Rîmnicu Vîlcea → Pitești → Bucharest | $140+80+97+101=418$ |

The staged search tree shows a detail of tree-style search: expanding Sibiu re-generates Arad ($h=366$) alongside Făgăraș (176), Oradea (380), and Rîmnicu Vîlcea (193). The revisited Arad stays on the frontier but never wins. Făgăraș generates only Sibiu (253) and Bucharest (0), its two neighbours:

![GBFS from Arad in four stages: initial state, expand Arad, expand Sibiu, expand Fagaras reaching Bucharest](attachments/m3-l3-s33-gbfs-arad-stages.png)

An informed-search problem supplies three separate inputs: the graph (who connects to whom), the actual costs on the edges, and a per-city heuristic table. For GBFS the edge costs play no role in selection — only connectivity and $h$ matter — so they can be erased from the working copy and consulted again only at the end, to cost the returned route.

### Why can an exact heuristic still give a more expensive route?

Even an exact estimate of the remaining cost cannot tell GBFS whether it has already spent too much getting to a candidate. In this example, each edge label is its actual cost. S is the source, and G is the goal.

```mermaid
graph LR
  S -->|"100"| A
  A -->|"1"| G
  S -->|"1"| B
  B -->|"5"| G
```

From A the exact remaining cost is 1; from B it is 5. GBFS picks A and then G, returning a route that costs $100+1=101$. The route through B costs only $1+5=6$. The 100 is the cost of the edge from S to A, not part of A's heuristic.

:::tip[Think It Through]
**Prompt:** If $h(n)$ gives the exact cheapest remaining cost from every city to the destination, is GBFS guaranteed to return the cheapest route from the source?

**Answer:** No. GBFS compares only the remaining cost. It chooses A because $1<5$, even though the route to A has already cost 100.
:::

:::tip[Think It Through]
**Prompt:** X is on the frontier with $g=50$ and $h=2$, and Y is on it with $g=1$ and $h=5$. Which city does GBFS choose, and which route looks cheaper overall when the costs are comparable?

**Answer:** GBFS chooses X because $2<5$. Y looks cheaper overall: $1+5=6$ versus $50+2=52$ for X.
:::

### Can the cost so far and the estimate use different units?

Adding $g(n)$ and $h(n)$ only makes sense when both measure the same cost in compatible units. For distance-based routing, $g(n)$ sums actual road lengths and $h(n)$ can estimate the remaining distance using a straight line. They're measured differently, but both are distances. If $g(n)$ measured fuel in litres, the matching heuristic would estimate fuel remaining to be consumed, not distance in kilometres.

A* ranks candidates by $g(n)+h(n)$; GBFS does not add them. The same cost measure is also necessary when asking whether a heuristic is **admissible**: its estimate must not exceed the true cheapest remaining cost.

### What does the exploration order record?

The **exploration order** lists cities in the order they are removed from the frontier for examination, including the goal when it is selected and recognized. The **returned route** follows the links that led to the destination. Store a candidate's parent when it is first discovered; to reconstruct the route, follow parents from the destination back to the source and reverse that sequence.

:::tip[Think It Through]
**Prompt:** S leads to A ($h=2$) and B ($h=4$). A is a dead end, and B leads to the goal G ($h=0$). What is the exploration order, and what route is returned?

**Answer:** The exploration order is S, A, B, G. A is examined first after S but adds nothing, so B is selected next. The route is S → B → G; A is not on it.
:::

### Do older or newer frontier cities get explored first?

Suppose A leads to B, C, and D, and expanding B discovers E and F. Neither discovery order nor being a neighbor of B gives a city priority under GBFS. All four eligible cities compete on their heuristics. That differs from breadth-first search, whose queue selects the oldest pending candidate, and depth-first search, whose stack selects the newest pending candidate.

```mermaid
graph LR
  A["A (start)"] --> B["B (h=2)"]
  A --> C["C (h=4)"]
  A --> D["D (h=7)"]
  B --> E["E (h=6)"]
  B --> F["F (h=3)"]
  C --> G["G (h=0, goal)"]
```

After A and B are explored, the frontier contains C (4), D (7), E (6), and F (3). The newer F wins first but is a dead end. Then the older C wins and discovers G, which is selected next. The exploration order is **A, B, F, C, G**, but the parent links give **A → C → G**.

:::tip[Think It Through]
**Prompt:** In this graph, change only F's heuristic from 3 to 5. What are the exploration order and the returned route?

**Answer:** The exploration order is A, B, C, G. C now beats F on the frontier, and G is selected before F. The route is still A → C → G.
:::

:::tip[Think It Through]
**Prompt:** Why record the exploration order separately from the returned route? Use the version of the graph where F has a heuristic of 3.

**Answer:** The exploration order shows which candidates the search examined, including dead ends such as F. The returned route shows only the cities linked by the goal's parent chain.
:::

### Greediness, optimality, and completeness

GBFS is **not optimal** because it is greedy: it takes the best-*looking* option now, without regard to future consequences — like eating all the Sunday treats without worrying about tomorrow's health. Two failures should be kept separate:

- Ignoring the **already-incurred** cost $g(n)$ causes **non-optimality**: a candidate can look close to the goal while the route to it was expensive.
- Following a myopic estimate that can mislead about what lies ahead causes possible **non-completion**: the search can end at dead ends or keep roaming in a wrong direction without ever reaching an existing goal.

GBFS is **not complete** in general, and its worst-case time and space are $O(b^m)$, where $m$ is the maximum depth of the search tree. Ties between equal-$h$ candidates may be broken either way. Nothing requires $h(\text{parent}) > h(\text{child})$: heuristic quality is judged in advance, and once accepted, each step simply picks the minimum.

A missing heuristic is not allowed — informed search needs an $h$ value for every node, and $h=0$ does not mean "missing": zero is the goal's value. How to obtain missing heuristics belongs to heuristic design.

#### Can GBFS be incomplete even with a correct heuristic?

Yes — incompleteness is not only about bad estimates:

- **Tree search on infinite state spaces:** GBFS keeps every generated node including revisits, and can chase an endless chain of states whose $h$ keeps looking better while the goal exists elsewhere. Unbounded depth ($m$) means possible non-termination, as with DFS.
- **Even with an exact heuristic** ($h = h^*$ at every node): if infinitely many states lie strictly closer to the goal than the start but none reaches it, GBFS explores all of them forever. Every estimate is perfectly true and the search still never finishes.
- **The fix:** the graph-search version — track visited states and never re-expand them — is complete on finite state spaces, like BFS: finitely many states, each expanded once, so the frontier eventually empties or the goal is selected. Loops between states are handled by the visited record. A dead end alone does not break completeness while other frontier candidates remain.

### A worked example with counts

A five-node directed graph with goal 5 (its $h=0$ hints the goal), heuristics $h(1)=60$, $h(2)=120$, $h(3)=30$, $h(4)=40$, $h(5)=0$. Edges are directed: 5→1 exists but 1→5 does not.

![Five-node directed graph with heuristic table, GBFS search tree selecting 1 then 3 then 5, and the expanded/generated/max-queue counts](attachments/m3-l3-s36-gbfs-counts.png)

1. Expand 1 → generates 2, 3, 4. Pick 3 ($h=30$ beats 120 and 40).
2. Expand 3 → generates 4 (again) and 5. Pick 5 ($h=0$) — goal.

⚠️ **Emphasized by instructor:** the route 1→3→5 does **not** cost 30 — that was node 3's heuristic. The actual cost comes from the edge labels: $100+125=225$. The cheaper route 1→4→5 ($100+50=150$) was never explored because node 4's $h=40$ lost to node 3's $h=30$ at the first selection. Reaching the goal, not reaching it cheapest, is all GBFS attempts.

The three counts:

- **Expanded: 2** — nodes 1 and 3. Expansion means asking a node where it can take the search; the goal is selected and recognised but never expanded. The exploration order (selection order) is 1, 3, 5.
- **Generated: 6** — 1, 2, 3, 4, 4, 5. Node 4 is counted twice because both 1 and 3 generate it: tree-search counting.
- **Max queue length: 3** — from the frontier evolution \{1\} → \{2,3,4\} → \{2,4,5\}. Note the slide's convention: the generated count includes the duplicate 4, while the queue count treats the duplicate as a single pending entry. State the counting convention explicitly when answering such questions.

:::tip[Think It Through]
**Prompt:** A trace of this graph reports "route 1→3→5, cost 30, expanded 3 nodes." What is wrong?

**Answer:** The cost is not 30 — that is node 3's heuristic; the route's actual cost is the sum of edge costs, $100+125=225$. Only nodes 1 and 3 are expanded; the goal (5) is the third node *selected*, recognised at selection, and never expanded. Three nodes appear in the exploration order, two in the expansion count.
:::

### Applying the search to PS08

PS08 asks for the selected route, the exploration order, and whether the destination was reached. The problem supplies connections and heuristics, not actual road costs.

- Track discovered cities so a cycle or repeated connection does not keep adding the same city.
- If source and destination are the same, the first goal check succeeds and the route contains just the source.
- If the frontier empties on a valid finite graph without selecting the goal, report that the goal was not reached and return no route. This is separate from rejecting malformed input or invalid graph data.
- Do not silently replace a missing heuristic with zero; the assignment asks for a value for each city.

The sample table appears to associate values with outgoing neighbors, but the instructions ask for one heuristic per city. For example, the first sample would give D both 4 and 2 if read by neighbor. The expected route does not resolve the conflict. Clarify how to interpret those values, the exact file syntax, and any expected tie-breaking rule in the assignment discussion before relying on assumptions.

<details className="alert alert--success">
<summary>From Previous Question Papers</summary>

**Questions**

1. Critique the claim that GBFS is always smart because it selects the node closest to the goal. *(2026 Midsem regular Set 1 Q3B)*
2. Trace GBFS on the directed graph, showing the steps. *(2026 Midsem regular Set 2 Q3A; 2026 Midsem makeup Set 1 Q3A)*
3. Trace GBFS on the directed graph, showing the steps. *(2026 Midsem makeup Set 2 Q3B)*

**Answers**

1. The claim is false. GBFS picks the smallest $h(n)$ and ignores the cost already incurred, $g(n)$. The paper's example gives a route via A with cost 100 and $h(A)=1$, and a route via B with cost 5 and $h(B)=5$. GBFS selects A because $1<5$, even though the route via B is cheaper.
2. Both papers yield exploration order S, B, D, F, G and route S → B → D → F → G. From S, select B ($h=6$ rather than A's $h=8$); from B, select D ($h=4$); then select F ($h=3$) and G ($h=0$). Edge costs do not determine GBFS priority.
3. Exploration order is S, C, F, G and route S → C → F → G. From S, C has the smallest heuristic ($h=5$); C discovers F ($h=1$); F discovers G ($h=0$). The directed edge labels do not determine GBFS priority.

</details>

<details className="alert alert--info">
<summary>Test Your Understanding</summary>

**Questions**

1. If the frontier eventually empties without the destination ever being selected, what should the program report, and should it return a route? Why?
2. In the five-node example, a trace reports "route 1→3→5, cost 30, expanded 3 nodes." Correct it.

**Answers**

1. Report that no route from the source to the destination was found and return no route. The frontier is empty, so there are no pending candidates left to examine, and none of the candidates already examined was the destination.
2. The route's cost is $100+125=225$, the sum of actual edge costs; 30 was node 3's heuristic. Only nodes 1 and 3 are expanded — the goal 5 is the third node selected, recognised at selection, and never expanded. The exploration order is 1, 3, 5; the expansion count is 2.

</details>

## A* Search

GBFS had both the graph's actual costs and the heuristics but used only one of them. A* uses **both**: it is a best-first search that grows a tree of paths from the start, extending one edge at a time, and it avoids expanding paths that are already expensive — a small remaining estimate cannot rescue a candidate that already cost a lot to reach. A* is widely used for pathfinding in games and web-based maps.

### The evaluation function: using all the given information

A* extends the path minimising the **evaluation function**

$$f(n) = g(n) + h(n)$$

- **$g(n)$:** the actual cost so far, from the start to $n$. Zero at the **source**, which is reached from nowhere.
- **$h(n)$:** the estimated cost from $n$ to the goal. Zero at the **goal**.
- **$f(n)$:** the estimated *total* cost of the cheapest path through $n$ to the goal.

🎯 **Exam hint:** the evaluation function of GBFS is $f(n)=h(n)$; that of A* is $f(n)=g(n)+h(n)$.

The two parts play complementary roles: $g$ is the effort already spent to arrive here; $h$ estimates what each road ahead will still take. Combining them decides where to expand next. Using only $g$ would be uniform-cost search — no sense of direction; using only $h$ would be GBFS — no memory of sunk cost.

### The five-node example and the parent-f trap

The five-node directed graph returns, now with slightly different expert numbers: $h(1)=60$, $h(2)=120$, $h(3)=70$, $h(4)=40$, $h(5)=0$, and edge costs $1{\to}2 = 70$, $1{\to}3 = 125$, $1{\to}4 = 100$, $4{\to}5 = 50$. Node 1 is the source, 5 the goal.

![A* on the five-node graph with f computations 190, 195, 140, then 150 at the goal; route 1-4-5 cost 150](attachments/m3-l3-s39-astar-five-node.png)

1. Expand 1 → frontier: 2 with $70+120=190$, 3 with $125+70=195$, 4 with $100+40=140$. Pick 4.
2. Expand 4 → generates 5 with $g = 100+50 = 150$ and $f = 150+0 = 150$. Goal selected.

Route 1→4→5, cost 150 — the cheaper route GBFS missed on its version of this graph. Expanded: 2 (nodes 1 and 4); generated: 5; max queue length: 3.

⚠️ **Emphasized by instructor:** never compute a child's $f$ as $f(\text{parent}) + \text{edge cost}$. Node 4's $f=140$ contains the guess $h(4)=40$; adding the edge 4→5 to it would carry that guess forward as if it were road actually driven, giving the wrong $140+50=190$. The child's 40 has been superseded by the actual 50.

:::tip[Think It Through]
**Prompt:** Node 4 has $f = 140$. Why is computing $f(5)$ as $140 + 50 = 190$ wrong, and what is the correct value?

**Answer:** $140 = g(4) + h(4) = 100 + 40$ includes node 4's heuristic estimate of the remaining road. Once the edge 4→5 is actually taken at cost 50, that estimate is superseded. The correct computation rebuilds from actual cost: $g(5) = 100 + 50 = 150$, so $f(5) = 150 + h(5) = 150 + 0 = 150$. In general $f(\text{parent}) + c = g(\text{child}) + h(\text{parent})$ wrongly carries the parent's stale heuristic instead of the child's own.
:::

### How does A* relate to Dijkstra's algorithm?

Uniform-cost search and Dijkstra's algorithm are the same procedure under two names — Dijkstra's in the theoretical computer science community, uniform-cost search in the AI community. (Usual presentation difference: Dijkstra computes distances from the source to all nodes; UCS stops when the goal is expanded.) Setting $h \equiv 0$ turns A*'s $f = g+h$ into $f = g$: A* without a heuristic is UCS/Dijkstra. The heuristic is the only addition, and it supplies the direction that pure cost ordering lacks.

### A* on Romania: the whole-frontier rule and the switch-back

Arad to Bucharest with straight-line heuristics. $f(\text{Arad}) = 0 + 366 = 366$. Every frontier node competes on its own $f$; the smallest **anywhere on the frontier** is expanded next, not merely the best of the newest children.

1. **Expand Arad** → Sibiu $140+253=393$, Timișoara $118+329=447$, Zerind $75+374=449$. Pick Sibiu (393).

![A* stage 1: Arad expanded to Sibiu 393, Timisoara 447, Zerind 449; Sibiu expanded next](attachments/m3-l3-s41-astar-arad-stage1.png)

2. **Expand Sibiu** → children carry cumulative $g$ from Arad: Arad $280+366=646$, Făgăraș $239+176=415$, Oradea $291+380=671$, Rîmnicu Vîlcea $220+193=413$. Pick RV (413).
3. **Expand RV** → Craiova $366+160=526$, Pitești $317+100=417$, Sibiu $300+253=553$.

![A* stage 2: Rimnicu Vilcea expanded, children Craiova 526, Pitesti 417, Sibiu 553](attachments/m3-l3-s42-astar-arad-stage2.png)

Among RV's new children Pitești (417) looks best, but the whole frontier still holds Făgăraș at **415** — so Făgăraș is expanded next. A* minimises the sum $g+h$, not each part separately, and it is not committed to the branch it just grew: it jumps to wherever the best estimated total sits, even an older branch.

4. **Expand Făgăraș** → Sibiu $338+253=591$, Bucharest $450+0=450$. The goal is now *generated* but not returned: Pitești's 417 is still smaller. A* **switches back** to the RV branch. (The yellow highlights in these slides are part of the slide design, marking out-competed values.)

![A* stage 3: Fagaras expanded giving Bucharest 450, but Pitesti 417 wins the frontier](attachments/m3-l3-s43-astar-arad-stage3.png)

5. **Expand Pitești** → Bucharest $418+0=418$, Craiova $455+160=615$, RV $414+193=607$. Now 418 is smallest anywhere; Bucharest is selected and the goal test at expansion succeeds.

![A* stage 4: Pitesti expanded, Bucharest 418 smallest on the frontier and selected](attachments/m3-l3-s44-astar-arad-stage4.png)

Route: **Arad → Sibiu → Rîmnicu Vîlcea → Pitești → Bucharest, cost 418.** Where GBFS returned the 450 route, A* refused it: $g$ showed 450 already spent while a cheaper estimated total (417, then 418) was still pending. This is UCS's discipline — goal test at expansion, cheapest-first — plus direction from $h$.

A* does not get stuck in a branch: every earlier $f$ stays in the queue, so when the current branch's estimates grow worse, an older candidate wins and the search switches back, as in step 4.

:::tip[Think It Through]
**Prompt:** After expanding Rîmnicu Vîlcea, its child Pitești has the best value among the new children (417). Is Pitești expanded next?

**Answer:** No. The whole frontier competes: Făgăraș, generated earlier from Sibiu, has $f = 415 < 417$ and is expanded first. A* always selects the minimum $f$ across the entire frontier, so it can switch between branches rather than follow the most recently grown one.
:::

<details className="alert alert--success">
<summary>From Previous Question Papers</summary>

**Questions**

1. Apply A* on the graph (start S, goal G; transition costs on edges, $h$ inside nodes; ties broken alphabetically), showing all steps. *(2026 Midsem regular Set 1 Q3A)*
   ![Directed graph: S(h=9) to A(1) and B(5); A(h=8) to C(3), D(4), B(2); C(h=7) to F(5) and B(4); B(h=6) to D(3) and E(3); D(h=4) to F(6); E(h=6) to D(6) and G(10); F(h=3) to G(5)](attachments/m3-2026reg1-astar-graph.png)
2. Show the sequence of nodes visited by A* on the state space (initial 1, goal 8), with $f$ computations; ties choose the lower-numbered state. *(Aug 2019 Mid-sem Regular Q2b)*
   ![Undirected graph: 1-2 cost 2, 1-4 cost 1, 2-5 cost 2, 2-6 cost 1, 4-3 cost 3, 5-6 cost 1, 6-3 cost 1, 6-8 cost 2, 3-7 cost 2, 7-8 cost 1](attachments/m3-aug2019-astar-graph.png)
   ![Heuristic table: h(1)=7, h(2)=3, h(3)=3, h(4)=6, h(5)=3, h(6)=1, h(7)=1, h(8)=0](attachments/m3-aug2019-astar-htable.png)

**Answers**

1. Using frontier replacement when a cheaper path to a pending state is found: expand S ($f=9$) → A $1+8=9$, B $5+6=11$. Expand A → B improves to $3+6=9$, D $5+4=9$, C $4+7=11$. Tie at 9 between B and D → B (alphabetical). Expand B($g=3$) → E $6+6=12$, D via B $6+4=10$ (worse than 9). Expand D($g=5$) → F $11+3=14$. Frontier \{C 11, E 12, F 14\}: expand C($g=4$) → F improves to $9+3=12$. Tie at 12 between E and F → E. Expand E($g=6$) → G $16+0=16$. Expand F($g=9$) → G improves to $14+0=14$. Expand G: goal. Expansion order S, A, B, D, C, E, F, G; route **S → A → C → F → G, cost $1+3+5+5=14$**, matching the paper's key. (Tree-search bookkeeping that keeps duplicate entries yields extra expansions of worse duplicates but the same route and cost.)
2. Expand 1 ($f=7$) → 2: $g2+f=5$, 4: $g1+f=7$. Expand 2 → 6: $g3+f=4$, 5: $g4+f=7$. Expand 6 → 8: $g5+f=5$, 3: $g4+f=7$. Tie at 5 between 4 and 8 → 4 (lower number). Expand 4 → 3 via 4: $g4+h3=7$, no improvement. Then 8 ($f=5$) is selected: goal. Visited sequence **1, 2, 6, 4, 8**; route 1 → 2 → 6 → 8, cost $2+1+2=5$. Note the tie rule matters: without it, expanding 8 before 4 would end the trace one step earlier with the same route.

</details>

<details className="alert alert--info">
<summary>Test Your Understanding</summary>

**Questions**

1. On the Romania trace, A* expanded Făgăraș before Pitești even though the final route goes through Pitești. Was expanding Făgăraș wasted work?
2. Someone computes a child's value as $f(\text{parent}) + \text{edge cost}$. Give the corrected rule and identify the error.

**Answers**

1. No. At decision time $f(\text{Făgăraș}) = 415$ was a legitimate claim that a 415-cost solution might exist, cheaper than the true 418. A* cannot skip any node with $f$ below the solution cost without risking optimality; expanding Făgăraș is how the search establishes that no cheaper route hides there, certifying 418 as optimal.
2. Correct rule: $f(\text{child}) = g(\text{child}) + h(\text{child})$, where $g(\text{child}) = g(\text{parent}) + \text{edge cost}$. The proposal yields $g(\text{child}) + h(\text{parent})$: it carries the parent's stale heuristic into the child instead of the child's own estimate — a misplaced heuristic, not a sum of accumulated ones.

</details>

## Admissibility and Consistency: When Is A* Optimal?

A*'s optimality is not unconditional: it depends on how good the heuristic is. Random estimates can mislead the search into a costlier solution. Two formal properties decide the heurist ic's quality *before* it is deployed — admissibility and consistency. This is a **design-stage check**: verify the expert's values, and if they fail, return to the expert (or consult another, or combine the best of both) for corrected values, rather than patching things at runtime. Checking shortest paths on a small problem at design time is worthwhile precisely because deploying bad heuristics on the real problem forfeits optimality.

### Admissibility: never exaggerate

A heuristic is **admissible** if it never overestimates the true cost to the goal:

$$0 \le h(n) \le h^*(n)$$

where $h^*(n)$ is the true *cheapest* cost from $n$ to the goal. The heuristic is optimistic: it may underestimate, never exaggerate. Straight-line distance is admissible for route planning because roads cannot be shorter than the straight line.

$h^*(n)$ is not $g(n)$: $g$ looks backward (start → $n$, actual cost incurred); $h^*$ looks forward ($n$ → goal, true cheapest remaining). On the Romania map, $g(\text{Pitești}) = 317$ from Arad while $h^*(\text{Pitești}) = 101$, the direct road to Bucharest; $h = 100 \le 101$ is admissible. Likewise $h(\text{Arad}) = 366 \le 418$, the true optimal cost found by the A* trace.

Underestimating by too much is still admissible but useless for guidance — $h(\text{Pitești}) = 10$ satisfies the inequality yet barely informs the search. Admissibility only demands "never over"; being *close* to the truth is a separate quality, taken up with good-heuristic design.

Admissibility must hold at **every node**: a single overestimating node makes the whole heuristic inadmissible and forfeits A*'s optimality guarantee.

### The checking exercise: goal 3 on the five-node graph

The five-node directed graph returns with **node 3 as goal** ($h(3)=0$) and expert estimates $h(1)=80$, $h(2)=60$, $h(3)=0$, $h(4)=200$, $h(5)=190$. Edge directions matter: 3→4 exists but 4→3 does not, so that edge is unusable from 4.

![Five-node directed graph with goal 3 and the blank admissibility/consistency checking table](attachments/m3-l3-s48-admiss-consist-graph.png)

Computing $h^*$ means finding the cheapest *path* to the goal, not reading one edge:

| $n$ | $h(n)$ | $h^*(n)$ (cheapest path to 3) | Admissible? |
| --- | --- | --- | --- |
| 1 | 80 | $\min(125,\ 70+50) = 120$ | Y |
| 2 | 60 | $50$ (only route 2→3) | **N** — overestimates |
| 3 | 0 | 0 | Y |
| 4 | 200 | $50+75+\min(120,125) = 245$ (4→5→1→2→3) | Y |
| 5 | 190 | $75+120 = 195$ | Y |

Node 2 fails: the expert claims 60 while the only route costs 50. One such node condemns the whole heuristic; the remedy is to take the failing values back to the expert before deployment.

:::tip[Think It Through]
**Prompt:** Compute $h^*(1)$ and decide whether $h(1) = 80$ is admissible. Then judge node 2, whose only route to the goal costs 50 while its estimate is 60 — and what does one such node do to the heuristic as a whole?

**Answer:** From 1 there are two routes to 3: direct at 125, and 1→2→3 at $70+50=120$; so $h^*(1)=120$ and $80 \le 120$ is admissible. Node 2's estimate 60 exceeds its true cost 50 — an overestimate. Admissibility is required at every node, so this single failure makes the entire heuristic inadmissible and removes A*'s optimality guarantee; the values must be corrected before use.
:::

### Consistency: the triangle inequality

**Consistency** (also **monotonicity**) compares neighbours to each other: for every node $n$ and every successor $n'$ reachable by an action of cost $c(n,n')$,

$$h(n) \le c(n,n') + h(n') \qquad\text{equivalently}\qquad h(n) - h(n') \le c(n,n').$$

The estimate may not drop by more than the actual step cost: it should shrink gradually toward the goal, never collapse suddenly. The name comes from the triangle formed by $n$'s estimate, the actual step to $n'$, and $n'$'s estimate of the rest.

Checking procedure: for each node, test its **incoming** edges with $h(\text{source}) \le \text{edge cost} + h(\text{destination})$. Edges out of the goal pass trivially, since $0 \le$ anything. When several paths connect the same pair, using the cheapest path cost instead of the single edge cost is a stricter per-edge test; checking every edge with plain edge costs gives the same overall verdict, because if every edge passes, every path passes by chaining.

On the class graph, the solved consistency column:

| Edge | Test | Verdict |
| --- | --- | --- |
| 5→1 (75) | $190 \le 75+80 = 155$ | **N** |
| 1→2 (70) | $80 \le 70+60 = 130$ | Y |
| 1→4 (100) | $80 \le 100+200 = 300$ | Y |
| 2→4 (75) | $60 \le 75+200 = 275$ | Y |
| 2→5 (125) | $60 \le 125+190 = 315$ | Y |
| 4→5 (50) | $200 \le 50+190 = 240$ | Y |

![Solved checking table: node 2 inadmissible, edge 5-to-1 inconsistent, all other checks pass](attachments/m3-l3-s49-admiss-consist-solved.png)

The edge 5→1 fails: crossing it costs 75, yet the estimate collapses from 190 to 80 — a drop of 110. Node 5's estimate is inflated *relative to its neighbour*. Both values can still be individually admissible; consistency is the extra coherence requirement between neighbours. This heuristic is neither admissible (node 2) nor consistent (edge 5→1), and must go back to the expert.

:::tip[Think It Through]
**Prompt:** Test consistency on edges 5→1 (cost 75) and 1→4 (cost 100). What does a failure say about the estimate's behaviour across that edge?

**Answer:** Edge 5→1: $h(5)-h(1) = 190-80 = 110 > 75$ — inconsistent; the estimate drops by more than the step actually costs, so node 5's estimate is inflated relative to node 1's. Edge 1→4: $h(1)-h(4) = 80-200 = -120 \le 100$ — consistent (estimates may rise; only sudden drops are forbidden). Equality would also pass, since the test is $\le$.
:::

### How do the two properties relate?

**Every consistent heuristic is admissible, provided $h(\text{goal}) = 0$. The converse fails.** Chaining the triangle inequality along the cheapest path $n \to n_1 \to \dots \to G$:

$$h(n) \le c_0 + h(n_1) \le c_0 + c_1 + h(n_2) \le \dots \le c_0 + c_1 + \dots + h(G) = h^*(n).$$

If $h(G) > 0$ the chain only yields $h(n) \le h^*(n) + h(G)$: for instance $h(n) = h^*(n) + 5$ everywhere passes every edge test yet overestimates at every node. The zero-at-goal proviso is essential.

An admissible-but-inconsistent example: towns A, B and goal G with roads A→G = 50 km, A→B = 10 km, B→G = 50 km, and estimates $h(A)=40$, $h(B)=20$, $h(G)=0$. Both estimates are underestimates ($h^*(A) = h^*(B) = 50$), so admissible; but edge A→B fails: $40 \le 10+20 = 30$ is false. The estimate drops 20 over a 10 km step.

### Why do the two properties guarantee optimality?

**Admissible $h$ → A\* tree search is cost-optimal.** Let $C^*$ be the optimal solution cost. Any node $n$ on an optimal path has $g(n)$ equal to the true cost along that path and $h(n) \le h^*(n)$ = the rest of it, so

$$f(n) = g(n) + h(n) \le g(n) + h^*(n) = C^*.$$

The optimal path can never look worse than it is. A suboptimal goal $G_2$ has $f(G_2) = g(G_2) > C^*$ since $h(G_2)=0$. Smallest-$f$-first expansion therefore always prefers some node of the optimal path over $G_2$, and the optimal goal is returned before any costlier one.

Watch it break with one overestimate: roads S→A = 1, A→G = 8 (optimal, $C^*=9$) and S→B = 5, B→G = 5 (cost 10); an exaggerated $h(A)=10$ (true $h^*(A)=8$) with honest $h(B)=5$. Expanding S gives $f(A)=11$, $f(B)=10$; B is expanded, G generated at 10, and G (10) beats A (11) — A* returns cost 10 while the optimum was 9. The lie pushed the optimal path's $f$ above the suboptimal goal's.

**Consistent $h$ → A\* graph search is optimal with no reopening.** Graph search never re-expands visited states, which is efficient but risky: a cheaper path to an already-expanded state could arrive later. With an admissible but inconsistent heuristic this really happens. Roads S→A = 1, S→B = 4, A→B = 1, B→G = 4, A→G = 6; estimates $h(S)=4$, $h(A)=4$, $h(B)=1$, $h(G)=0$ — all admissible ($h^*(S)=6$, $h^*(A)=5$, $h^*(B)=4$), every edge consistent except A→B ($4 \le 1+1$ false). Graph search with ties broken toward B:

1. Expand S → frontier \{A: $f=5$, B: $f=5$\}; tie → B.
2. Expand B with $g=4$ → G at $f=8$; B marked visited.
3. Expand A ($g=1$) → B via A at $g=2$, cheaper than the 4 B was expanded with — but B is visited, so without reopening the better path is discarded.
4. G at 8 is returned: S→B→G, cost 8, while the optimum is S→A→B→G = $1+1+4 = 6$.

Consistency makes this impossible because $f$ is **non-decreasing along every path**: for a successor $n'$,

$$f(n') = g(n) + c(n,n') + h(n') \ge g(n) + h(n) = f(n),$$

the inequality being exactly the triangle inequality. States are expanded in non-decreasing $f$ order; any later route to an expanded state passes through a frontier node with $f$ at least as large, and following it can only keep $f$ growing, so it cannot deliver a smaller $g$ to that state. **The first expansion of every state is already via its cheapest path** — nothing needs reopening. In the failure above, the drop from $f(A)=5$ to $f(B \text{ via } A)=3$ is precisely the sudden collapse consistency forbids.

In one line: admissibility keeps the optimal path honest; consistency keeps every state's first visit final.

:::tip[Think It Through]
**Prompt:** Why does consistency force admissibility when $h(\text{goal})=0$, and why does it make $f$ non-decreasing along a path?

**Answer:** Chaining $h(n) \le c + h(n')$ along the cheapest path to the goal telescopes to $h(n) \le \text{(sum of step costs)} + h(G) = h^*(n)$ when $h(G)=0$. For a successor, $g(n') = g(n)+c(n,n')$, so $f(n') = g(n) + c(n,n') + h(n') \ge g(n)+h(n) = f(n)$ by the triangle inequality. With $h(G) > 0$ the chain only gives $h(n) \le h^*(n)+h(G)$, so consistency alone would not imply admissibility.
:::

<details className="alert alert--success">
<summary>From Previous Question Papers</summary>

**Questions**

1. Is it possible for a heuristic to be admissible but not consistent? Explain with a numerical example and a relatable real-world case. *(Apr 2025 End-sem Regular Q5a)*
2. Formally argue the optimality of the A* algorithm. *(Aug 2019 Mid-sem Makeup Q2b)*
3. When $h(n) \ge \epsilon$ (a small positive constant), the states expanded by A* are a subset of those expanded by uniform-cost search. Why or why not? *(Jan 2020 Mid-sem Makeup Q2c; ACI EC2 Sample2 Q2c)*
4. What is the impact of zero step cost in the A* algorithm? *(Aug 2019 Mid-sem Makeup Q2c)*

**Answers**

1. Define both properties, then exhibit the towns example: A→G = 50 km, A→B = 10 km, B→G = 50 km with $h(A)=40$, $h(B)=20$, $h(G)=0$. True costs are $h^*(A)=h^*(B)=50$, so both estimates are admissible; but edge A→B violates $h(A) \le c(A,B)+h(B)$ since $40 > 10+20=30$. Admissible everywhere, inconsistent on one edge.
2. Precondition: admissible $h$ (and step costs $\ge \epsilon > 0$). Let $C^*$ be the optimal cost. For any node $n$ on an optimal path, $f(n) = g(n)+h(n) \le g(n)+h^*(n) = C^*$. Any suboptimal goal $G_2$ has $f(G_2) = g(G_2) > C^*$. Since A* expands minimum $f$ first and tests goals at expansion, some node of the optimal path is always expanded before $G_2$; the optimal goal is selected first, so the returned solution is cost-optimal.
3. Yes, for non-goal states, assuming admissible $h$ and the same tie handling. UCS expands every state with $g < C^*$. Any non-goal state A* expands satisfies $g+h < C^*$, so $g \le g+h-\epsilon < C^*$ and UCS expands it too. The heuristic only prunes expansions; it never adds states UCS would skip.
4. Zero step costs break the $\epsilon>0$ condition behind the termination argument: cost waves no longer advance past zero-cost paths, so tree-search A* can keep expanding along a zero-cost cycle or infinite zero-cost path forever without reaching the goal's cost. A graph-search visited set bounds re-expansions on finite graphs. (No answer key provided in the paper; grounded in the $\epsilon>0$ condition of uniform-cost/A* analysis.)

</details>

<details className="alert alert--info">
<summary>Test Your Understanding</summary>

**Questions**

1. On the five-node checking graph (goal 3), a student writes "$h^*(4)=100$ because the edge between 3 and 4 costs 100, so $h(4)=200$ is inadmissible." Identify the two errors and give the correct verdict.
2. A heuristic passes the triangle test on every edge but has $h(\text{goal})=5$. Is it consistent? Is it necessarily admissible?

**Answers**

1. First, direction: the edge is 3→4 and cannot be used from 4. Second, $h^*(4)$ is the cheapest path cost, $4{\to}5{\to}1{\to}2{\to}3 = 50+75+70+50 = 245$ (beating 4→5→1→3 at 250). Since $200 \le 245$, node 4 **is admissible**.
2. It is consistent — passing every edge test is the definition. It need not be admissible: the chaining argument only yields $h(n) \le h^*(n)+5$; e.g. $h(n)=h^*(n)+5$ everywhere passes every edge test yet overestimates at every node. The implication consistent ⇒ admissible requires $h(\text{goal})=0$.

</details>

## What Makes a Good Heuristic

A good heuristic helps A* reach the goal faster while preserving correctness. Three qualities matter: **admissible** (never overestimates), **consistent** (triangle inequality across neighbours), and **informative** (close to the actual cost). A good heuristic is like a helpful guide: it does not lie about the distance, but it gives enough direction to avoid exploring everywhere.

### Informativeness and dominance

"Never over" alone is easy to satisfy badly: $h \equiv 0$ never overestimates but supplies no direction, and A* degenerates to uniform-cost search. Being *close* to the truth is what prunes exploration.

| Heuristic type | Effect on A* |
| --- | --- |
| $h(n) = 0$ | Always optimal, but slow — same as uniform-cost search |
| Admissible but weak | Optimal, but may explore many nodes |
| Admissible and informative | Optimal and efficient |
| Overestimating | May be faster, but can lose optimality |
| Inconsistent | May require reopening nodes to preserve optimality |

For route planning, $h_1(n)=0$ gives uniform-cost search; $h_2(n)=$ straight-line distance gives better guidance and fewer expanded nodes.

**Dominance:** if both heuristics are admissible and $h_2(n) \ge h_1(n)$ at every node, $h_2$ dominates $h_1$ and is preferable: closer to the truth, fewer wasted expansions.

:::tip[Think It Through]
**Prompt:** Why does the larger admissible heuristic expand fewer nodes, and is dominance a strict-improvement guarantee?

**Answer:** For every node $f_2 = g+h_2 \ge g+h_1 = f_1$. A* expands essentially the states with $f < C^*$; any state passing that bar under $h_2$ also passes it under $h_1$. Hence the set expanded under $h_2$ is a subset of the set expanded under $h_1$: the dominating heuristic never expands more nodes. The guarantee is "never more", not "always strictly fewer" — the sets can coincide (equal heuristics, or tie effects at $f = C^*$).
:::

### Combining heuristics from multiple experts

Several experts may supply heuristics for the same problem. Options: pick the dominating one (a "superset" of the others' information); pick either when equally good; or combine with weights, trusting the historically more reliable expert more (e.g. weight 0.9 on the trusted expert's estimate).

Two guardrails:

- **Weighted sums can break admissibility.** With $\alpha + \beta > 1$ the combination can exceed $h^*$ even when both inputs are admissible. A convex combination ($\alpha, \beta \ge 0$, $\alpha + \beta = 1$; more generally $\alpha+\beta \le 1$) is safe: $\alpha h_1 + \beta h_2 \le (\alpha+\beta) h^* \le h^*$.
- **The standard safe combiner is the max:** $h(n) = \max(h_1(n), h_2(n))$ picks each expert where they are strongest. When neither dominates the other, the max dominates both.

:::tip[Think It Through]
**Prompt:** Why is $\max(h_1,h_2)$ admissible when both inputs are? Give numbers where weights $\alpha=\beta=0.9$ break admissibility.

**Answer:** The max returns one of the two values, each $\le h^*(n)$, so the result is $\le h^*(n)$. For the weights: with $h^*=5$, $h_1=4$, $h_2=3$ (both admissible), $0.9(4)+0.9(3) = 6.3 > 5$ — inadmissible. Since $\alpha+\beta = 1.8 > 1$, the bound $(\alpha+\beta)h^*$ exceeds $h^*$.
:::

### Exercise: GBFS and A* on the same graph

A directed graph with start S and goal G: S→A (1), S→G (10), A→B (2), A→C (1), B→D (5), C→D (3), C→G (4), D→G (2). Heuristics: $h(S)=5$, $h(A)=3$, $h(B)=4$, $h(C)=2$, $h(D)=6$, $h(G)=0$.

![Exercise graph with directed edge costs and the heuristic values listed below it](attachments/m3-l3-s53-exercise2-graph.png)

**GBFS:** expand S → frontier \{A ($h=3$), G ($h=0$)\}; G is selected immediately. Route **S → G, actual cost 10**. Greediness grabs the direct goal edge: the goal's perfect $h=0$ hides that reaching it costs 10 while a 6-cost route exists.

**A\*:** $f(A) = 1+3 = 4$, $f(G) = 10+0 = 10$ → select A. A generates B ($3+4=7$) and C ($2+2=4$) → select C. C generates D ($5+6=11$) and G ($6+0=6$); frontier \{G 6, B 7, D 11, G 10\} → select G. Route **S → A → C → G, cost $1+1+4=6$** — optimal, and different from GBFS's answer. When computing $f(A)$, the heuristic is $h(A)=3$; using $h(S)=5$ by mistake gives a wrong $f$ even when the selection order survives.

Checking this heuristic as the exercise asks: $h^*(D) = 2$ but $h(D) = 6$ — inadmissible at D (other nodes pass: $h^*(A)=5$, $h^*(B)=7$, $h^*(C)=4$, $h^*(S)=6$). Consistency fails on S→A ($5 \le 1+3$ false) and D→G ($6 \le 2+0$ false); A→C passes with equality ($3 \le 1+2$). Yet A* still returned the optimum **on this instance**: losing the guarantee means a bad heuristic *may* mislead, not that it must. D's inflated estimate only pruned D, which was not on the optimal path anyway.

:::tip[Think It Through]
**Prompt:** Trace GBFS and A* on this graph. Do they return the same route?

**Answer:** GBFS selects S then G (the goal's $h=0$ wins immediately) and returns S→G at actual cost 10. A* selects S, A ($f=4$), C ($f=4$), G ($f=6$) and returns S→A→C→G at cost 6, the optimum. They differ: GBFS's myopic pick of the direct goal edge ignores its cost of 10.
:::

### Exercises: formulating three problems

Formulation requires initial state, actions, transition model, goal test, path cost, and honesty about missing components; PEAS and environment classification round out the specification.

**Delivery drone trip.** A state must capture everything needed to decide the next move: drone position, battery remaining, and which packages are still undelivered. Position alone cannot distinguish success from failure.

| Component | Formulation (assumptions stated) |
| --- | --- |
| Initial state | Drone at depot, full battery, all packages loaded |
| Actions | Fly to an adjacent location; drop a package; recharge at a charging point |
| Transition model | Flying updates position and drains battery by the leg's cost; dropping removes that package at its destination; recharging restores battery |
| Goal test | All packages delivered (and, if required, drone back at depot) |
| Path cost | Total distance / energy / time of the flight legs |
| Missing | Delivery locations, map/connectivity, battery capacity and drain rate, whether return-to-depot is required — all assumed |

**Maze.** State = agent's cell (sufficient for a static, fully known maze); initial = entry cell; actions = move up/down/left/right into open cells; transition = position changes by one cell, walls block; goal test = agent on the exit cell; path cost = number of moves. Missing: layout, entry/exit positions, whether diagonal moves exist. Manhattan distance to the exit is a natural heuristic.

**Clinic appointment scheduling.** A *configuration* problem, not a route: state = assignment of patients to (doctor, time-slot) pairs so far; initial = empty schedule; actions = assign one unassigned patient to a free compatible slot; transition = the schedule gains that assignment; goal test = every patient assigned with no conflicts (double-booking, room/equipment clashes); path cost = total patient waiting time or schedule makespan — or constant per assignment if any valid schedule suffices. Missing: patient list, doctors/slots, compatibility and duration rules, and the objective itself. Well-formulated only once "good" is pinned down. For such problems the path is irrelevant and only the final configuration matters — the motivation for local search.

:::tip[Think It Through]
**Prompt:** For the delivery drone, propose a state representation, goal test, and path cost, and name a missing component that must be assumed.

**Answer:** State = (position, battery, undelivered packages); goal test = all packages delivered (optionally back at depot); path cost = total distance/energy/time flown. The statement omits delivery locations, connectivity, battery capacity and drain rates, and whether returning to the depot is required — these must be assumed and stated for the problem to be well-formulated.
:::

<details className="alert alert--info">
<summary>Test Your Understanding</summary>

**Questions**

1. A* runs with $h(n) = 0$ everywhere. Which algorithm does it become, and why is it still optimal but slow?
2. Two admissible heuristics are combined as $0.9\,h_1 + 0.3\,h_2$. Is the combination guaranteed admissible?

**Answers**

1. Uniform-cost search: $f = g + 0 = g$. It stays optimal because $h=0$ is trivially admissible, and it is slow because it has no direction — it expands everything cheaper than $C^*$ in every direction.
2. No. The safe condition is $\alpha + \beta \le 1$; here $1.2 > 1$, so the combination can exceed $h^*$. It might still happen to be admissible when both estimates are far below the truth, but the guarantee is lost.

</details>

## Why Heuristics Matter: The Design Agenda

*Heuristic* derives from the Greek *heuriskein*, "to find or discover": a practical rule of thumb estimating the cost from a state to the goal, so promising paths are explored before blind enumeration — a compass and map in a maze instead of wandering aimlessly. Humans rarely search blindly: drivers choose roads that seem to move them closer to the destination; Google Maps suggests routes, chess engines evaluate board positions, doctors infer diseases from symptoms, robots estimate distances to targets. The barrier motivating all of this is scale — the 15-puzzle alone has on the order of a trillion states, so brute-force search is impossible for real problems and informed guidance is required.

### The efficiency spectrum

A **perfect heuristic** (always the true remaining cost) walks straight to the goal: $O(d)$. A **zero heuristic** gives uniform-cost search: $O(b^d)$. Every practical heuristic sits between these poles, and the better it is, the less time the search takes: good heuristics prune irrelevant branches, saving both time and memory. Application domains include GPS navigation (Manhattan or Euclidean estimates), game AI (Deep Blue's board evaluation), robotics (collision-free motion planning), and logistics (delivery routing and scheduling).

Named extensions on the horizon, each a one-line idea in this course:

- **IDA\*** (iterative deepening A*): depth-first search with growing limits on $f$ — the iterative-lengthening idea applied to $f = g+h$, bounding A*'s memory.
- **SMA\*** (simplified memory-bounded A*): drops the worst nodes when memory fills, retaining the best paths.
- **Combining heuristics** through the maximum operation; **learning heuristics** from relaxed problems, subproblems, pattern databases, or experience.

The design agenda itself: heuristic functions determine the search strategy and its complexity, so better heuristics must be identified while maintaining admissibility and consistency — via relaxed problems, subproblems, learning from experience, and quality measures such as the **effective branching factor**.

### Designing heuristics for the 8-puzzle

The 8-puzzle: eight numbered tiles on a 3×3 board with one blank; a move slides a tile adjacent to the blank into it; the goal is the ordered arrangement with the blank first. Candidate heuristics brainstormed for a start state include: the Manhattan distance of the *blank alone* to its goal corner; the count of tiles in correct position; the count of misplaced tiles; the total horizontal and vertical moves needed. Candidates must then be checked for admissibility. The two adopted:

![8-puzzle start state (7 2 4 / 5 blank 6 / 8 3 1) and goal state (blank 1 2 / 3 4 5 / 6 7 8), with h1 = misplaced tiles = 8 and h2 = Manhattan sum = 18](attachments/m3-l4-s06-8puzzle-activity.png)

- **$h_1$ = number of misplaced tiles**, excluding the blank. In the pictured start all eight numbered tiles are wrong: $h_1(S) = 8$ (counting the blank would give 9; the convention excludes it). **Admissible** because each misplaced tile needs at least one move and each move relocates only one tile, so the true move count is at least the misplaced count. It is an *underestimate*, not the true cost: tiles obstruct one another, and here $h_2 = 18$ being admissible already proves $h^*(S) \ge 18 > 8$.
- **$h_2$ = sum of Manhattan distances** of the tiles from their goal positions. Per tile in the pictured start: tile 1 needs 3 steps, 2 needs 1, 3/4/5 need 2 each, 6/7 need 3 each, 8 needs 2 — total $3+1+2+2+2+3+3+2 = 18$. **Admissible** because each tile must travel at least its Manhattan distance and one move shifts one tile one step. Manhattan is the applicable distance: moves are only up/down/left/right, no diagonals.

$h_2$ **dominates** $h_1$ at every state: a correctly placed tile contributes 0 to both; a misplaced tile contributes at least 1 to the Manhattan sum and exactly 1 to the mismatch count. Summing over tiles preserves $h_2 \ge h_1$.

**Using the heuristic:** from the start state, sliding 2 down, 5 right, 6 left, or 3 up produces four successor boards. Apply the chosen heuristic to each — with illustrative values 10, 7, 9, 19, the 7-board is explored first. This does not promise the fastest route to the goal; it eliminates the clearly worse-looking options at each decision.

:::tip[Think It Through]
**Prompt:** Why is the misplaced-tiles count admissible, and why does $h_2 \ge h_1$ hold at every state?

**Answer:** Each misplaced tile requires at least one move and each move relocates exactly one tile, so the true optimal move count is at least the number of misplaced tiles — never an overestimate. It is generally a strict underestimate, since tiles obstruct each other. For dominance: per tile, a correctly placed tile contributes 0 to both heuristics; a misplaced tile contributes exactly 1 to $h_1$ and at least 1 to $h_2$. Summing gives $h_2 \ge h_1$ everywhere.
:::

### Choosing among candidate heuristics

⚠️ **Emphasized by instructor:** heuristic design is an art of trade-offs, not a fixed recipe. The selection procedure:

1. **Filter by admissibility** — drop overestimating candidates.
2. **Check consistency** — for unit-cost problems like the 8-puzzle the test reduces to "the heuristic may drop by at most 1 per move", which both $h_1$ and $h_2$ satisfy, so it does not discriminate between them.
3. **Weigh computation cost** — $h_2$ computes and sums eight distances per node while $h_1$ only counts mismatches. A cheaper heuristic may win when quality is comparable, but a heuristic so costly to compute that it consumes the search's savings defeats its purpose; and the cheaper one is not automatically the better guide.
4. **Pick one heuristic and use it for the whole search** — candidates are compared before deployment, not switched per configuration.

<details className="alert alert--info">
<summary>Test Your Understanding</summary>

**Questions**

1. Why is $h_1$ (misplaced tiles) admissible, and why does $h_2 \ge h_1$ hold at every state?

**Answers**

1. Each misplaced tile needs at least one move and each move relocates one tile, so the optimal move count is at least the misplaced count — admissible, and usually a strict underestimate because tiles obstruct one another. Per tile, a placed tile contributes 0 to both; a misplaced tile contributes 1 to $h_1$ and $\ge 1$ to $h_2$; summing preserves $h_2 \ge h_1$.

</details>

## Designing Heuristics: Relaxed Problems, Landmarks, Experience

Heuristics need not come from an expert's intuition alone. Systematic design sources exist: measuring a heuristic's quality, solving easier versions of the problem, precomputing subproblem costs or landmark distances, and learning from solved instances.

### Effective branching factor

If a search generated $N$ nodes and found the solution at depth $d$, the **effective branching factor** $b^*$ is defined by

$$N + 1 = 1 + b^* + (b^*)^2 + \dots + (b^*)^d.$$

It is the branching factor of the *uniform tree that would have cost the same work*: a blind search explores all $b$ children per level, while a good heuristic prunes, so the search behaves like a thinner tree. Values of $b^*$ close to 1 indicate excellent guidance. (The $+1$ is bookkeeping; the substance is the geometric sum: root, children, grandchildren, … to depth $d$.)

### Relaxed problems: exact costs of easier problems

When a good heuristic for the original problem is hard to design, **remove constraints** to obtain a *relaxed* problem, solve it exactly, and use its optimal cost as $h$:

- 8-puzzle with tiles allowed to move **anywhere in one move** ("teleport"): the optimal plan moves each misplaced tile straight home, so the relaxed optimum equals the **misplaced-tiles count**.
- 8-puzzle with tiles allowed to **slide through each other along rows/columns**: the relaxed optimum equals the **Manhattan sum**.

The two familiar heuristics are therefore not lucky guesses — they are exact solution costs of relaxed versions. The recipe generalises: *relax → solve exactly → use the exact relaxed cost as an admissible heuristic*.

The N-queens problem illustrates what relaxation does to the state space. Place $N$ queens on an $N \times N$ board so no two share a row, column, or diagonal ("attacking"); build the search tree by placing one queen at a time. With Q1 and Q2 placed (not attacking) on a 4×4 board, placing Q3 in any empty cell gives **14 children** — but most of those cells attack Q1 or Q2 and are invalid in the original problem. The 14-child tree belongs to the relaxed problem where, say, the same-column rule is dropped.

⚠️ **Emphasized by instructor:** the relaxed state space is a **supergraph** of the original — removing restrictions only adds states and edges, never removes them.

### Why is a relaxed problem's cost a lower bound?

The relaxed optimum can be *strictly cheaper*, not merely equal: the new states create shortcuts through configurations the original problem forbids. The argument for the bound: every solution valid in the original remains valid in the relaxed problem (only restrictions were removed), so the relaxed problem minimises over a **superset** of solutions and its minimum can only be smaller or equal:

$$\text{cost}(\text{relaxed optimum}) \le \text{cost}(\text{original optimum}).$$

That inequality is exactly admissibility of $h = $ relaxed cost. The 8-puzzle numbers show the gap can be large: misplaced-tiles said 8 while the true cost is at least 18.

:::tip[Think It Through]
**Prompt:** Why can the relaxed problem's optimal cost never exceed the original's, and how does this make the misplaced-tiles count admissible?

**Answer:** Removing constraints keeps every original solution valid, so the relaxed problem minimises over a superset of solutions; its optimum is at most the original optimum. Relaxing the 8-puzzle to "a tile may jump to any square in one move" makes the optimal plan one move per misplaced tile — the misplaced count. Being a relaxed optimum, it is a lower bound on the true move count, hence admissible. The original cost counts moves, not misplaced tiles.
:::

### Pattern databases

Solve a **subproblem** exactly — e.g. getting tiles 1–4 and the blank into their goal positions, ignoring the rest — for **every possible configuration** of the pattern, and store configuration → optimal cost in a table. For the 1-2-3-4 pattern the table holds $9 \times 8 \times 7 \times 6 \times 5 = 15{,}120$ entries, built by searching **backward from the goal** so each new pattern's exact cost is immediately available — the dynamic-programming idea of solving a part once, storing it, and reusing it. During the real search, $h_{DB}(n)$ is a single lookup: a strong admissible estimate at near-zero per-node cost. The construction expense pays off when many problem instances will be solved.

#### Are the other tiles ignored or fixed in a subproblem?

**Ignored, not fixed.** The subproblem is "place the pattern tiles and the blank correctly, without worrying what happens to the other tiles": their identities and positions are irrelevant, and pattern tiles may pass through them. (Moves of the other tiles still count toward the subproblem's cost; they are simply not part of the pattern.)

Fixing them as immobile obstacles would **add** a constraint the original problem does not have — in the real puzzle those tiles can move aside. The "subproblem" could then be more expensive than the true cost, or unsolvable, destroying the lower bound. Removing constraints shrinks costs; adding them inflates costs; only removal yields admissibility. A subproblem is a relaxation, so the superset argument transfers directly.

#### How are several pattern databases combined?

Databases for different patterns — \{1,2,3,4\}, \{5,6,7,8\}, \{2,4,6,8\} — each give an admissible estimate capturing different aspects of a board's difficulty. Combine by **maximum**:

$$h(n) = \max\big(h_{1234}(n),\ h_{5678}(n),\ h_{2468}(n)\big).$$

- Still admissible: each input is $\le h^*(n)$, so the largest is too — the strongest true lower bound.
- Dominates every individual database, so it expands no more nodes than any single one; combining databases can cut 15-puzzle node counts by roughly a factor of 1000.
- **Not by addition:** e.g. $12+9+14=35$ counts shared moves (one blank move can serve several patterns) multiple times and can overshoot $h^*$.
- **Exception — disjoint pattern databases:** with disjoint tile sets and counting only *tile* moves (each move affects exactly one subproblem), the costs **can be summed** admissibly; this cuts 15-puzzle node counts by ~10,000× versus Manhattan distance.
- Each extra database costs memory and lookup time with diminishing returns — the recurring trade-off theme.

### Landmarks

Precomputing distances between all pairs of points is infeasible on huge graphs. Instead pick a few **landmark** states — major cities, highway interchanges — precompute distances to them, and estimate the distance to the goal via the landmarks. Everyday analogies: giving directions as "come to the mall, I'll guide you from there" (the mall is a landmark), and Rubik's-cube speedcubers, who manoeuvre any scramble into one of a set of memorised landmark configurations from which the finish is a known short sequence. Landmark estimates can be more informed than simple relaxations on large graphs where basic heuristics struggle.

### Learning from experience

An AI can learn to search better on its own, without a supplied heuristic:

- **Meta-level learning:** the AI "thinks about its own thinking" — examines the search paths it took and learns to avoid dead ends and unhelpful steps in future searches.
- **Feature learning:** solve thousands of random instances, discover which measurable features (such as the number of tiles out of order) predict the final cost, and combine them into a single formula.

Neural networks and other ML techniques apply. The module's case study takes this to its conclusion: a **neural network itself as $h(n)$**, trained on grid domains and plugged into A* and GBFS — covered as its own topic next. Both kinds of learning were introduced conceptually in class; the examinable depth is the ideas and examples, not ML machinery.

### Designing heuristics for N-queens

A state can be represented as coordinates per queen — Q1 at (2,1), Q2 at (4,2) — or as cell numbers 1–16 on the small board. Actions place the next queen; the goal test is "no attacking pair". With four queens there are $\binom{4}{2} = 6$ unordered pairs (Q1-Q2, Q1-Q3, Q1-Q4, Q2-Q3, Q2-Q4, Q3-Q4; reverses are duplicates). Three heuristics designed in class:

- **$H_1$ = number of non-conflicting pairs** — maximise; 6 means all pairs are peaceful.
- **$H_2$ = number of conflicting pairs** — minimise; 0 is the goal condition.
- **$H_3$ = number of safe queens** (attacked by nobody) — maximise.

![Four boards after placing Q3, scored by the three heuristics: (2,1,1) for the conflicting board and (3,0,3) for the others](attachments/m3-l4-s21-nqueens-heuristics.png)

On the first board Q3 sits directly above Q1 (same column): pair Q1-Q3 attacks, so $H_1 = 2$ (Q1-Q2 and Q2-Q3 are peaceful), $H_2 = 1$, $H_3 = 1$ (only Q2 is safe). The other three boards score $(3, 0, 3)$. None is a goal — Q4 is unplaced — but the scores already **prune the first board and its entire subtree**. The candidates are not exhaustive: counting non-safe queens or per-column conflicts are equally valid designs.

#### Are the N-queens heuristics admissible?

No — and the reason clarifies what "heuristic" means. Admissibility requires $h(n) \le h^*(n)$ with $h(\text{goal}) = 0$, where $h^*$ is the true remaining *cost*, and optimistic means never **over**estimates (underestimating is fine).

- **$H_1$ and $H_3$ fail immediately:** $H_1(\text{goal}) = 6$ and $H_3(\text{goal}) = 4$, not 0. They measure *goodness* (bigger = better), not remaining distance — hence the MAX direction.
- **$H_2$ has the right shape** ($0$ at the goal, smaller = better) **but can overestimate:** one queen move can resolve many conflicts at once. Three queens in row 1 give $H_2 = 3$ conflicting pairs, yet moving two of them to other rows fixes everything — $h^* \le 2 < 3$. Inadmissible.

These are perfectly good heuristics *for their purpose*: ranking candidates in greedy best-first or local search, where no optimality guarantee is claimed. **Admissibility is the requirement specifically for A\*'s optimality guarantee.** "Heuristic" is the broader category; "admissible heuristic" is the special kind. Converting a MAX-heuristic to cost shape (e.g. $6 - H_1$) does not rescue admissibility either — the one-move-fixes-many-pairs problem remains.

:::tip[Think It Through]
**Prompt:** Are the N-queens heuristics $H_1$ (non-conflicting pairs, maximise) and $H_2$ (conflicting pairs, minimise) admissible in the A* sense?

**Answer:** $H_1$ is not: its value at a solved board is 6, violating $h(\text{goal})=0$; it scores goodness, not remaining cost. $H_2$ vanishes at the goal but can overestimate the remaining moves, because a single queen move can resolve several conflicting pairs (three queens in one row: $H_2=3$ but two moves suffice). Neither is admissible; both are useful evaluation functions for greedy or local search, where admissibility is not required.
:::

### The N-tile exercise and a slide audit

A new 8-puzzle board: start `1 7 6 / 4 8 5 / _ 2 3`, goal `_ 1 2 / 3 4 5 / 6 7 8`. Exploring two moves deep and scoring the boards with three candidate heuristics: $H_1$ = Manhattan distance of the **blank alone**, $H_2$ = the per-tile Manhattan vector, $H_3$ = misplaced-tile count.

![N-tile start board with successor boards and three heuristic rows; the blank-only heuristic values 2, 4, 2, 0 on the four leaf boards](attachments/m3-l4-s24-ntile-heuristics.png)

The blank-only heuristic checks out: on the start board the blank at (3,1) is 2 steps from its goal cell (1,1), and on the four leaf boards shown the blank's distances are 2, 4, 2, 0 — the last board has the blank home, giving 0. But two entries of the slide's per-tile vector are wrong, and the misplaced count uses a different convention:

- Slide vector for tiles 1–8: `1 4 3 1 0 4 2 1`. Correct: tile 2 at (3,2) → goal (1,3) is $2+1 = \mathbf{3}$ (not 4); tile 8 at (2,2) → goal (3,3) is $1+1 = \mathbf{2}$ (not 1). The corrected vector is `1 3 3 1 0 4 2 2`. Both versions sum to 16 — the errors cancel in the total, which is why per-entry verification matters.
- Tile 5 is already home, so **7** numbered tiles are misplaced. The slide's $H_3 = 8$ counts the blank as well; under the earlier convention (blank excluded) the value is 7. State the convention when answering.

:::tip[Think It Through]
**Prompt:** Recompute the Manhattan entries for tiles 2 and 8 on the start board, and the misplaced count with the blank excluded. Do the slide's numbers match?

**Answer:** Tile 2: (3,2) → (1,3) = 3 steps; tile 8: (2,2) → (3,3) = 2 steps. The slide's 4 and 1 are wrong (though the vector's total coincidentally stays 16). Tile 5 is already in its goal cell, so 7 numbered tiles are misplaced; the slide's 8 includes the blank, a different convention from the misplaced-tiles heuristic defined earlier.
:::

<details className="alert alert--success">
<summary>From Previous Question Papers</summary>

**Questions**

1. A delivery vehicle on a weighted graph must serve remaining targets $U$ from current node $v$ and return to depot $v_0$, with capacity $K$ forcing reload detours. For A* with state $s = (v, U, \text{cargo})$, formulate an admissible heuristic by relaxing the capacity and visit-ordering constraints, define it mathematically, and justify admissibility. *(2026 Midsem makeup Set 1 Q6; Set 2 Q6)*

**Answers**

1. Relax capacity ($K = \infty$: no reload detours) and ordering (ignore the visit sequence; require only cheap connection of the current node, all targets, and the depot). Then $h(s) = \mathrm{MST}(\{v\} \cup U \cup \{v_0\})$, the cost of the minimum spanning tree — the cheapest edge set connecting all required nodes — computed over shortest-path distances (metric closure). Admissible: any valid plan starts at $v$, visits every node of $U$, and returns to $v_0$, possibly with extra depot trips; its route contains a connected subgraph spanning those nodes, so its cost is at least the MST cost, and removing the capacity and ordering constraints only makes the problem easier: $h(s) \le h^*(s)$.

</details>

<details className="alert alert--info">
<summary>Test Your Understanding</summary>

**Questions**

1. A student builds a pattern database for tiles 1–4 by freezing all other tiles as walls. What does freezing do to the constraint set, and why does it destroy the lower-bound property?
2. Name the relaxation whose exact optimal cost equals the Manhattan-sum heuristic, and give the one-line argument that makes any relaxed-problem cost admissible.

**Answers**

1. Freezing adds a constraint (the other tiles cannot move aside, unlike in the real puzzle), making the problem harder — possibly unsolvable — rather than relaxed. Its optimal cost can exceed the true cost, so it is no longer a lower bound and not admissible.
2. Tiles may slide freely along rows/columns through one another to their goal cells; the optimum is then each tile's Manhattan distance, summed. Any relaxed cost is admissible because every original solution remains valid after removing constraints, so the relaxed minimum is taken over a superset of solutions and cannot exceed the original optimum.

</details>

## Use Case: A Neural Network as the Heuristic

Until now $h(n)$ was a value someone supplied — an expert's table, or a formula designed and verified by hand. The learning-heuristics case study asks whether AI can produce $h$ itself, and replaces the table with a trained predictor

$$h(s, \theta)$$

where $s$ is the current grid state (the whole board configuration), $\theta$ the learned network parameters, and the output the predicted heuristic value.

The evaluation uses three domains, all naturally 2-D grids — which is why a **convolutional neural network (CNN)** fits, exploiting grid locality as in images:

- **Sokoban:** a warehouse puzzle where an agent pushes boxes onto target positions; pushing is constrained (stand behind the box, no pulling), making it harder than plain pathfinding.
- **Maze with teleports:** reach the goal, optionally using teleport pairs that jump across the maze.
- **Sliding-tile puzzle:** the familiar N-puzzle.

The network (case-study depth): 7 convolution layers, 4 CoAt (Convolution + Attention) blocks, mean pooling, and a fully connected layer emitting one scalar — the heuristic value.

Plugging into the searches changes nothing about the algorithms, only the origin of $h$:

- **A\*:** generate successors → compute $h(s,\theta)$ for each → $f = g + h$ → expand the smallest $f$.
- **GBFS:** generate successors → predict $h$ → expand the smallest $h$; often faster, never guaranteed optimal.

The optimality conditions still apply: A* requires an *admissible* heuristic, and a trained network carries no built-in admissibility guarantee. Learned heuristics trade the guarantee for guidance quality — the same trade-off spectrum as overestimating heuristics, with the estimate now coming from data.

### What changes in A* when the heuristic is learned?

Only the source of $h$. In a table-based run, $h(\text{Sibiu}) = 253$ is looked up; in a learned run, each successor state is fed to the network and its prediction is used. Everything else is identical: $g$ accumulates actual edge costs, $f = g+h$, the frontier is a priority queue on $f$, the goal is tested at expansion, and the minimum spans the whole frontier. The learned heuristic slots into the existing search without modifying it.

<details className="alert alert--info">
<summary>Test Your Understanding</summary>

**Questions**

1. In this use case, what plays the role of the domain expert, and which part of A* changes compared with a table-based heuristic?

**Answers**

1. The trained neural network replaces the domain expert: it maps each state to a heuristic prediction, $h(s,\theta)$. Only the source of $h$ changes; the algorithm — accumulating $g$, computing $f=g+h$, expanding the whole-frontier minimum, goal test at expansion — is unchanged.

</details>
