---
status: completed
ai_involvement: ai-summarized
---

Every sentence is a sequence of words doing jobs: naming things, naming actions, describing, gluing. Part-of-speech tagging builds a system that automatically labels each word's job in its sentence. The module's machinery for doing this is probabilistic: the Hidden Markov Model supplies the concept, the Viterbi algorithm implements the search, and maximum-entropy Markov models and bidirectionality improve on the basic model.

## What POS Tagging Is and Why It Matters

Every word in a sentence does a job. "Dog" names a thing, "run" names an action, "the" points at a thing. The name of that job is the word's **part of speech (POS)**, and **POS tagging** is the process of assigning a part-of-speech — or lexical class marker — to each word in a sentence, and to all sentences in a collection. The same words go in and the same number of tags come out, lined up one to one:

```text
the lead paint is unsafe  →  the/Det lead/N paint/N is/V unsafe/Adj
```

In this sentence *lead* is the **metal**, a noun — not the verb of "lead the team". The tag belongs to the word **in this sentence**, not to the word in the dictionary. A tagged sentence looks like:

```text
a/DT dog/NN is/VBZ chasing/VBG a/DT cat/NN ./.
a/DT fox/NN is/VBZ running/VBG ./.
a/DT boy/NN is/VBZ singing/VBG ./.
a/DT happy/JJ bird/NN
```

Reading the pattern: `DT` = determiner (*a, the*), `NN` = singular common noun, `VBZ` = 3rd-person singular present verb (*is*), `VBG` = the *-ing* verb form (*chasing*), `JJ` = adjective (*happy*), and even the full stop gets its own tag `.`. The verb tags split the verb family by form: `VB` base (*sing*), `VBD` past (*sang*), `VBG` *-ing*, `VBN` past participle (*sung*), `VBZ` 3sg present (*sings*), `VBP` non-3sg present (*sing*). The tag marks the **word's form**, not the tense of the whole clause — *was singing* is past continuous because *was* (VBD) combines with *singing* (VBG).

:::tip[Think It Through]
**Prompt:** Given the tagged lines above, what job does each label `DT`, `NN`, `VBZ`, `VBG`, `JJ` mark — and what is the tag sequence of `a happy cat was singing .`?

**Answer:** `a/DT happy/JJ cat/NN was/VBD singing/VBG ./.` — determiner, adjective, singular noun, past-tense verb, *-ing* verb form, punctuation. Note the trap: VBZ is specifically 3rd-person singular **present** (*is*), while *was* is past tense and takes VBD. And VBG marks the *-ing* **form** of the word, not the clause's tense — *was singing* is past continuous because VBD combines with VBG.
:::

### Why a tag is a role, not a dictionary entry

A tag captures a word's grammatical **role**, much as a programming language treats `x = a + b` as an assignment statement in which `x` is a *variable*, `=` an *assignment symbol*, and `+` an *operator*. Those category names are the "parts of speech" of code: any name — `x`, `a`, `i`, `x2` — can fill the variable slot, because what matters is the role, not the specific spelling. Programming adds a second contextual layer: the variable on the left of `=` denotes a **location**, the one on the right a **value** — same category, different role picked up from position. Natural-language tags give the same structural handle on sentences.

:::tip[Think It Through]
**Prompt:** Why is a tag like `NN` more like "variable" than like the specific name `x2`? What does that tell you about what a tag captures?

**Answer:** A tag names the role a word plays in this sentence, not the word itself — just as "variable" names a role any identifier can fill.
:::

Because words are one-to-many — *lead* is a noun in "lead paint" but a verb in "lead the way" — a dictionary that maps each word to one fixed tag cannot work. The tag depends on the sentence and the word's role in it; resolving that choice is the actual tagging problem.

:::tip[Think It Through]
**Prompt:** *Lead* is a noun in "lead paint" but a verb in "lead the way". Why can't a tagger just be a dictionary mapping each word to one fixed tag?

**Answer:** One word can play different roles in different sentences — noun in one, verb in another, adjective in a third — so no fixed word-to-tag mapping exists. The correct tag depends on context.
:::

### Why tagging is useful

Tagging is the first step of a vast number of practical tasks:

- **Stemming / lemmatization:** finding a word's root. *Parsing* reduces to root *parse* + *-ing*; knowing the category tells you which reduction rules apply. *Saw* as a verb lemmatizes to *see*; *saw* as a noun stays *saw* (the tool).
- **Parsing:** you must know whether a word is a noun or a verb before you can parse — nouns and verbs link to other words differently. Parsers can build trees **directly on the POS tags** instead of maintaining a complete dictionary of all words.
- **Named entity recognition (NER) and information extraction:** finding names, relations, etc. *BITS WILP* is an institute name; a student's BITS ID has a unique format no other college uses, so recognizing it lets a system extract the fact "*this person* is a BITS student".
- **Machine translation:** translating English to Hindi or Tamil, *book* the noun and *book* the verb become different words — the role decides the translation.
- **Information retrieval:** selecting words of specific categories before searching. In the query "Where is Ganymede located", tagging identifies **Ganymede as the noun**; the search uses that word, not *where* or *is*.

### Word classes: open and closed

Behind the tags sit roughly **eight traditional parts of speech**: noun, verb, adjective, preposition, adverb, article, interjection, pronoun, conjunction. The same categories are also called lexical categories, word classes, morphological classes, or lexical tags. Linguistics debates their number, nature, and universality; for tagging purposes what matters is one structural split:

- **Closed class:** a small, **fixed membership** — prepositions (*of, in, by*), auxiliaries (*may, can, will, had, been*), pronouns (*I, you, she, mine, his, them*). These are usually **function words**: short, common words that play a role in grammar. They are effectively "frozen"; a new preposition hardly ever enters English.
- **Open class:** new members are created **all the time**. English has four: **nouns, verbs, adjectives, adverbs**. Many languages have these four, but not all — in Korean, for example, words corresponding to English adjectives act as a subclass of verbs.

Another worked tagging: *the koala put the keys on the table* → `the/DET koala/N put/V the/DET keys/N on/P the/DET table/N`. A tagger can use both a lexicon and regularities of tag order — a noun can follow a noun, but two main verbs hardly come together.

:::tip[Think It Through]
**Prompt:** English keeps absorbing new words — *selfie*, *to google*, *laptop*. Which family do such arrivals join, and why does the open/closed split matter for a tagger?

**Answer:** New words join open classes. Closed-class words can be safely memorized in a fixed lexicon; open classes guarantee the tagger will keep meeting words it has never seen — unknown words are a structural problem every tagger must handle, not an edge case.
:::

<details className="alert alert--info">
<summary>Test Your Understanding</summary>

**Questions**

1. In "I read the book" vs "I will book the table", what are the two tags of *book* (coarse N/V suffices), and why does getting this right matter for machine translation specifically?
2. Sort into open vs closed class: *although*, *selfie*, *can*, *quickly*, *the*, *to google* (as a verb).

**Answers**

1. Noun in the first, verb in the second. The word's role determines which target-language word it translates to — *book* the noun and *book* the verb translate to different Hindi words, so mistagging causes mistranslation.
2. Closed: *although* (subordinating conjunction), *can* (auxiliary), *the* (determiner). Open: *selfie* (noun), *to google* (verb), *quickly* (adverb — adverbs are one of the four open classes).

</details>

## Choosing a Tagset: Penn Treebank and Word Ambiguity

A tagger must first fix its **tagset** — the standard menu of labels it may assign. A coarse menu (`N, V, Adj, Adv`) is possible, but the commonly used choice is the finer-grained **Penn Treebank tagset with 45 tags**. A finer set gives later tools more to work with, but needs more training data per tag.

### The tag inventory

The full 45 tags include symbols, quotes, brackets, and punctuation. The working core, grouped:

| Group | Tags |
|-------|------|
| Nouns | `NN` singular/mass (*llama*), `NNS` plural (*llamas*), `NNP` proper singular (*IBM*), `NNPS` proper plural (*Carolinas*) |
| Verbs | `VB` base (*eat*), `VBD` past (*ate*), `VBG` gerund *-ing* (*eating*), `VBN` past participle (*eaten*), `VBP` non-3sg present (*eat*), `VBZ` 3sg present (*eats*), `MD` modal (*can, should*) |
| Describers | `JJ` adjective (*yellow*), `JJR` comparative (*bigger*), `JJS` superlative (*wildest*); `RB` adverb (*quickly*), `RBR` (*faster*), `RBS` (*fastest*), `WRB` wh-adverb (*how, where*) |
| Glue / function | `DT` determiner (*a, the*), `PDT` predeterminer (*all, both*), `IN` preposition/subordinating conjunction (*of, in, by, although*), `TO` (*to*), `CC` coordinating conjunction (*and, but, or*), `RP` particle (*up, off*) |
| Pronouns & wh- | `PRP` personal (*I, you, he*), `PRP$` possessive (*your*), `WP` (*what, who*), `WP$` (*whose*), `WDT` wh-determiner (*which, that*) |
| Misc | `CD` cardinal number, `EX` existential *there*, `FW` foreign word (*mea culpa*), `POS` possessive *'s*, `LS` list marker, `UH` interjection (*ah, oops*), `SYM` symbol, `.` sentence-final punctuation |

The verb family splits by form (*eat / eats / ate / eating / eaten*), the noun family by number and properness, and modals (*can, should, will*) get `MD`. Even borrowings entering English, like *mea culpa*, have a tag: `FW`.

### Two conventions that trip people up

Worked example:

```text
The/DT grand/JJ jury/NN commented/VBD on/IN a/DT number/NN of/IN other/JJ topics/NNS ./.
```

- **`IN` covers both prepositions and subordinating conjunctions** — *although/IN I/PRP…* is also `IN`, not a separate conjunction tag. (Interjection is a different tag entirely: `UH`.)
- **The preposition *to* is the exception: always `TO`, never `IN`.** In "I want *to* leave", *to* marks an infinitive rather than a noun's relation, so the tagset gives it its own label.

Four traps worth memorizing: *to* is always `TO`; after a modal (*will, can*) the verb is `VB`; *is* is `VBZ` but *was* is `VBD`; the full stop gets its own tag `.`.

:::tip[Think It Through]
**Prompt:** Tag "The small dog can run quickly ." with Penn tags — watch the modal.

**Answer:** `The/DT small/JJ dog/NN can/MD run/VB quickly/RB ./.` — after the modal `can/MD`, the verb takes base form `VB`, not `VBP`.
:::

### One word, many tags

Words often have more than one part of speech; *back* has four faces:

| Phrase | Tag | Role |
|--------|-----|------|
| the **back** door | JJ | describes the door |
| on my **back** | NN | a body part — a thing |
| win the voters **back** | RB | says how/where |
| promised to **back** the bill | VB | the action itself |

Likewise *I read a **book*** (noun) versus *I **book** a ticket* (verb). This is a **one-to-many mapping**: the tagging problem is to determine the tag of a particular *instance* of a word from its context — disambiguation, not dictionary lookup. In the WSJ and Brown corpora, about 85% of word *types* have only one tag, but the ambiguous ones are the common words: **55–67% of tokens in running text are ambiguous**. Even so, modern taggers reach about 97% accuracy, roughly the human ceiling; simply picking each word's most frequent tag already scores about 92%.

<details className="alert alert--success">
<summary>From Previous Question Papers</summary>

**Questions**

1. "I will book the table" vs "I read the book": explain how a POS tagging system prevents mistranslation or semantic confusion by identifying whether *book* is a verb or a noun in each context; also name the Penn Treebank tags used for nouns and verbs. *(2025 Dec Midsem Q6a,b)*
2. Given a lexicon where *first* is JJ/RB, *adult* JJ/NN, *developed* VBD/VBN, *programs* NNS/VBZ, and all other words single-tagged, how many different POS taggings does "my daughter whose first adult tooth has just developed programs" have? Justify. *(2024 Midsem makeup Q6a)*
3. Using the Penn Treebank, find the POS tag sequence for "The actor was happy he got a part in a movie even though the part was small." *(Sample Q&A paper, POS section Q1.1)*

**Answers**

1. The tag captures the word's role in the sentence: noun in "I read the book", verb in "I will book the table". Translation maps roles to different target-language words — *book* the noun and *book* the verb become different Hindi words — so correct tagging prevents choosing the wrong translation. Noun tags: `NN, NNS, NNP, NNPS`; verb tags: `VB, VBD, VBG, VBN, VBP, VBZ` (modals are `MD`).
2. Each of the four ambiguous words independently doubles the number of tag sequences: $2 \times 2 \times 2 \times 2 = 16$ possible taggings. Ambiguity multiplies across positions — a first hint of why tagging needs a model rather than enumeration.
3. `The/DT actor/NN was/VBD happy/JJ he/PRP got/VBD a/DT part/NN in/IN a/DT movie/NN even/RB though/IN the/DT part/NN was/VBD small/JJ ./.` — *was* is past tense (VBD, not VBZ or bare VB), and *small* after *was* is a predicate adjective (JJ). The provided answer key is loose here (writing *was/VB*, *small/ADV*, *even though/CC*); the tagset rules take precedence.

</details>

<details className="alert alert--info">
<summary>Test Your Understanding</summary>

**Questions**

1. In "although I left" vs "I want to leave", what tags do *although* and *to* get, and what is the logic behind treating them differently?
2. A coarse tagset (N, V, Adj, Adv) is easier to learn than the 45-tag Penn set. Why might lemmatization or translation still prefer the finer set, and what does the finer detail cost at training time?

**Answers**

1. *Although* gets `IN` — Penn lumps prepositions and subordinating conjunctions under one tag. *To* gets `TO`, never `IN`: in "want to leave" it is an infinitive marker rather than a relation-marking preposition, so it earns its own label.
2. Fine tags encode verb form and noun type, which downstream tasks consume directly: *saw/VBD* lemmatizes to *see* but *saw/NN* stays *saw*; VBD vs VBZ and NN vs NNS carry the tense, person, and number translation needs. The cost is data sparsity — 45 labels means each fine distinction must appear enough times in training to be learned reliably.

</details>

## Tagging as Sequence Labeling

Given a sentence — an **observation**, or sequence of observations — POS tagging asks for the **best sequence of tags** corresponding to it. The probabilistic view: consider all possible tag sequences and, out of this universe, choose the one most probable given the observed words $w_1 \dots w_n$. Order matters: the tag at each position depends on the words around it, so context must be brought into play.

The sentence *Secretariat is expected to race tomorrow* shows why. Read alone, *Secretariat* sounds like a government office. But governments don't race: the later word *race* forces a re-reading in which **Secretariat is the name of a (famous race)horse**, a proper noun `NNP`. And *race* itself is ambiguous — noun ("the space race") or verb ("to race") — with the infinitive marker *to* demanding a verb. ⚠️ **Emphasized by instructor:** context decides tags; the order of words is what brings context into play, and distant words can disambiguate each other.

:::tip[Think It Through]
**Prompt:** In "Secretariat is expected to race tomorrow", which reading of *race* does the sentence force, and which neighbouring word gives it away?

**Answer:** *Race* is a verb (`VB`): the preceding infinitive marker *to* (`TO`) demands a base-form verb after it. The two disambiguations lean on each other — *race* being a verb is what makes *Secretariat* a horse's name.
:::

:::tip[Think It Through]
**Prompt:** With the 45-tag Penn set and an $n$-word sentence, how many candidate tag sequences does "consider all possible sequences" mean, and what does that imply for implementation?

**Answer:** $45^n$ sequences — about 185 million for 5 words and $3.4 \times 10^{16}$ for 10. Brute-force enumeration is hopeless; a practical tagger needs a model that scores sequences cheaply plus a smart search. (These magnitudes motivate HMM + Viterbi: the HMM is the concept, Viterbi the implementation.)
:::

### The same shape everywhere: applications of sequence labeling

One label per item in an ordered sequence is the **sequence labeling** shape, and it appears far beyond POS tagging.

**Information extraction** identifies phrases referring to specific types of entities and relations in text. Its best-known subtask, **named entity recognition (NER)**, finds names of people, places, and organizations:

> <span style={{color: 'red'}}>Michael Dell</span> is the CEO of <span style={{color: 'green'}}>Dell Computer Corporation</span> and lives in <span style={{color: 'magenta'}}>Austin Texas</span>.

— person, organization, place; the same pattern as *Shiv Nadar is the founder of HCL*. A second flavor extracts application-specific fields, such as **make, model, year, mileage, price** from used-car ads:

> For sale, <span style={{color: 'magenta'}}>2002</span> <span style={{color: 'red'}}>Toyota</span> <span style={{color: 'green'}}>Prius</span>, <span style={{color: '#4da6ff'}}>20,000 mi</span>, <span style={{color: 'orange'}}>\$15K or best offer</span>.

Tags need not be the general grammatical menu — they can be **created for a domain**. Once every ad is tagged this way, the tags become spreadsheet columns and each ad a row, making cars comparable field by field. A résumé system could likewise invent tags for database-management skill, UI-design skill, or transaction experience.

**Semantic role labeling** determines, for each clause, the semantic role of each noun phrase that is an argument to the verb — **agent, patient, source, destination, instrument**:

> <span style={{color: 'red'}}>John</span> drove <span style={{color: 'orange'}}>Mary</span> from <span style={{color: 'green'}}>Austin</span> to <span style={{color: '#4da6ff'}}>Dallas</span> in <span style={{color: 'magenta'}}>his Toyota Prius</span>.
> <span style={{color: 'magenta'}}>The hammer</span> broke <span style={{color: 'orange'}}>the window</span>.

John is the agent (doer), Mary the patient (undergoer), Austin the source, Dallas the destination, the Prius the instrument. In the second sentence the hammer is the instrument and the window the patient — there is no agent at all. Also called *case role analysis*, *thematic analysis*, or *shallow semantic parsing*; "case" here means the role a phrase plays, not letter case.

**Bioinformatics** applies the same shape to genetic sequences: in genome analysis, each letter of a DNA string is labeled, e.g. **extron** vs **intron** — in `AGC`**`TAACGTTC`**`GATACG`**`GATTACA`**`GCCT`, the bold spans are extrons, the rest introns. Same one-label-per-position structure, completely different alphabet.

One caveat: HMM-style tagging assumes **every unit gets exactly one label**, one-to-one. NER as practiced tags *spans* ("Dell Computer Corporation" as a single unit), so it is not a pure per-word sequence model in the same sense. ⚠️ **Emphasized by instructor:** POS tagging is a sequence model — every word receives a corresponding part-of-speech tag.

:::tip[Think It Through]
**Prompt:** In "The hammer broke the window", why is *the hammer* the instrument rather than the agent, even though it sits in the subject position where *John* sat in "John drove Mary"?

**Answer:** Roles are defined by meaning, not position. The agent is the intentional doer; the instrument is the thing used by some (possibly unmentioned) agent. A hammer cannot intend anything — someone swung it — so it is the instrument despite occupying the subject slot.
:::

:::tip[Think It Through]
**Prompt:** The car-ad tagger invents tags like *mileage* and *price*. Is the Penn 45-tag menu a law of nature or a design choice?

**Answer:** A design choice. A tagset is application-specific: Penn's 45 tags are a general-English menu, while a car-ad or résumé system designs its own labels. The labeling model itself does not care what the labels mean — it needs observations, labels, and training data.
:::

### Why independent per-word classification fails

Training a classifier that tags each word locally and moves on runs into two problems:

1. **Integrating information from tokens on both sides is not easy.** Evidence a few words away — like *race* deciding *Secretariat* — cannot be cleanly fed into a local decision.
2. **Propagating uncertainty between decisions is difficult**, as is *collectively* determining the most likely **joint** assignment of labels to the whole sequence. With three candidate tags at one position and two at the next, how do the uncertainties combine — add, subtract, multiply? A deterministic rule like "if A here then B there" has no place to put doubt.

The fix is to make everything probabilistic: instead of "if A then B", say "if A with confidence 0.7, then A→B with confidence 0.8". Both the input's uncertainty and the transition's uncertainty then live in the same currency and combine by multiplication along the sequence. A **probabilistic sequence model** integrates uncertainty over multiple interdependent classifications and collectively determines the most likely **global** assignment. The standard model of this kind is the **Hidden Markov Model (HMM)**.

:::tip[Think It Through]
**Prompt:** An independent classifier tags *Secretariat* left-to-right and confidently picks "government office" before reaching *race*. Which of the two problems does this illustrate, and what would a joint whole-sequence decision do differently?

**Answer:** The first problem — the decisive evidence sits beyond the local window, so the classifier cannot use end-of-sentence information for the first word. A joint model assigns probabilities to complete candidate tag sequences and picks the globally most probable one, letting *race*'s verb reading rescue *Secretariat*'s horse-name reading.
:::

<details className="alert alert--info">
<summary>Test Your Understanding</summary>

**Questions**

1. In "People continue to inquire the reason for the race for outer space", what tag does *race* take, and which neighbouring words force it?
2. Why does the probabilistic approach let "Secretariat = horse-name" and "race = verb" support each other, where a rule-based per-word classifier could not?

**Answers**

1. Noun (`NN`): the determiner *the* immediately before it announces a noun, and *for* after it fits a noun's modifier — `the/DT race/NN for/IN`. Same word, opposite tag from the Secretariat sentence, decided by neighbors.
2. The sequence score is a product of per-step probabilities, so the coherent pairing (Secretariat = NNP **and** race = VB) scores higher than mixtures where one word's reading fights the other's — each reading reinforces the other. A per-word classifier commits early, cannot combine two positions' probabilities before deciding, and can never revisit.

</details>

## From Markov Chains to the Hidden Markov Model

The standard probabilistic sequence model is the **Hidden Markov Model (HMM)**. Its formal description has three parts:

- A **sequence model**: it assigns a label to each unit in a sequence, mapping a *sequence of observations* to a *sequence of labels*. For POS tagging, the **observations are the words** of the sentence and the **labels are the parts of speech**. ⚠️ **Emphasized by instructor:** this one-label-per-word pairing is what makes POS tagging a sequence model.
- **Probabilistic**: given a sequence of units (words, letters, morphemes, sentences), it computes a probability distribution over possible label sequences and chooses the best one.
- A kind of **generative model**: the output tag sequence is not known in advance — the model generates what the result will be, the same generative idea met with language models earlier in the course.

The name itself carries the design:

- **Model** — the probabilistic machinery above.
- **Markov** — units arrive as a continuous sequence, and a fixed, finite stretch of history suffices to decide the next step; there is no need to look back to the first word every time.
- **Hidden** — the words of the sentence are observable, but the tag for every word is not written out. Hidden, not absent: each word already *has* its role in the sentence; the labels exist but are unobserved, and the tagger's job is to uncover them. An HMM thus pairs an observable surface (words) with an unobserved underlying process (the tag sequence).

:::tip[Think It Through]
**Prompt:** In "a happy cat was singing" you can read every word. What exactly is "hidden", and why is that the natural thing to call hidden?

**Answer:** The tag of each word is hidden. Hidden rather than absent: the words are present with fixed roles in the sentence, so each word already has a role — it is simply not written out as an explicit label.
:::

### The Markov chain: the observable cousin

Before the hidden machinery, the simpler building block is the **Markov chain** — a *first-order observable Markov model*. Its pieces:

| Piece | Symbol | Meaning |
|-------|--------|---------|
| States | $Q = q_1, q_2, \dots, q_N$ | the situations the process can be in; state at time $t$ is $q_t$ |
| Transition probabilities | $a_{ij}$ | probability of moving from state $i$ to state $j$ |
| Transition matrix | $A$ | all the $a_{ij}$ in one table; each row sums to 1 |
| Initial distribution | $\pi$ | $\pi_i$ = probability of starting in state $i$; sums to 1 |

The one rule that makes it Markov — the **Markov assumption**:

$$
P(q_i \mid q_1 \dots q_{i-1}) = P(q_i \mid q_{i-1})
$$

The current state depends only on the previous state. An everyday picture: in a *listening* state, there is some chance of moving to *understanding* — one state, another state, a probability between them; the set of these is the transition matrix. A second matrix will join it later: transitions say *where the process goes next*, while **output (emission) probabilities** say *what can be observed while in a state* — the A and B matrices of the HMM.

The day before yesterday is already "baked into" today, so the chain forgets it — like Snakes & Ladders: the next square depends only on the current square and the dice, not on whether you arrived by ladder or snake. Over tags: if the last tag was DT, the next is almost surely a noun or perhaps an adjective, and nothing older than DT is needed.

:::tip[Think It Through]
**Prompt:** A Markov chain whose states are words and whose transitions are $P(w_i \mid w_{i-1})$ — what is this model, met earlier in the course?

**Answer:** The bigram language model ($n = 2$): $P(w_i \mid w_{i-1})$ is exactly a transition probability between word-states. PageRank is likewise a Markov chain over web pages, and reinforcement learning adds actions and rewards to the same skeleton (the MDP's transition dynamics).
:::

#### Why does a whole path cost only one factor per step?

The chain rule of probability factorizes any state sequence as

$$
P(q_1, q_2, q_3) = P(q_1)\cdot P(q_2 \mid q_1)\cdot P(q_3 \mid q_1, q_2)
$$

with each factor conditioning on the *entire* history so far — which would require a separate number for every possible history, growing like $N^{n-1}$. The Markov assumption cuts each history down to one state: $P(q_1) = \pi_{q_1}$, $P(q_2 \mid q_1) = a_{q_1 q_2}$, and $P(q_3 \mid q_1, q_2) = P(q_3 \mid q_2) = a_{q_2 q_3}$. So a whole path costs one start lookup plus one transition lookup per step:

$$
P(q_1, q_2, \dots, q_n) = \pi_{q_1}\, a_{q_1 q_2}\, a_{q_2 q_3} \cdots a_{q_{n-1} q_n}
$$

Storage collapses from exponentially many history-conditioned numbers to $N$ start probabilities plus $N^2$ transitions. For example, with the weather chain below, $P(\text{HOT}, \text{HOT}, \text{COLD}) = \pi_1 \cdot a_{11} \cdot a_{12} = 0.5 \times 0.5 \times 0.2 = 0.05$. Without the Markov assumption, $P(\text{COLD} \mid \text{HOT}, \text{HOT})$ and $P(\text{COLD} \mid \text{WARM}, \text{HOT})$ would be different stored numbers; with it, both collapse to $a_{12} = 0.2$ — how you got to today doesn't matter, only today.

### Worked example: the weather chain

A three-state weather Markov chain, with Start and End nodes framing the state sequence:

- States: HOT₁, COLD₂, WARM₃
- $\pi = [.5, .3, .2]$ — start chances for HOT, COLD, WARM
- Self-loops: HOT $.5$, COLD $.5$, WARM $.6$
- Cross-transitions: HOT→COLD $.2$, HOT→WARM $.3$, COLD→HOT $.2$, COLD→WARM $.3$, WARM→HOT $.3$, WARM→COLD $.1$

Each state's outgoing arrows sum to 1 (check WARM: $.6 + .3 + .1 = 1$).

**Probability of 4 consecutive warm days:** the sequence warm-warm-warm-warm is the state sequence $3\text{-}3\text{-}3\text{-}3$:

$$
P(3,3,3,3) = \pi_3\, a_{33}\, a_{33}\, a_{33} = 0.2 \times 0.6^3 = 0.0432
$$

About 4.3%. The first day costs a *start* probability; each subsequent day costs a *transition* — so 4 days need only 3 transition factors. Each extra warm day multiplies in another $0.6$, and products of sub-1 numbers shrink fast: long warm spells are rare under this model (a 10-day spell: $0.2 \times 0.6^9 \approx 0.002$).

:::tip[Think It Through]
**Prompt:** Write $P(3,3,3,3)$ as a product and evaluate it. Why one fewer transition factor than days? Should long warm spells be common or rare?

**Answer:** $0.2 \times 0.6 \times 0.6 \times 0.6 = 0.0432$. One start probability plus three self-loop transitions — transitions happen *between* days, so 4 days have 3 gaps. Long spells are rare because multiplying numbers below 1 keeps shrinking the product.
:::

<details className="alert alert--info">
<summary>Test Your Understanding</summary>

**Questions**

1. The weather chain is an *observable* Markov model; the tagger is a *hidden* Markov model. In each case, what is directly visible and what is not?
2. Using the weather chain, compute $P(\text{COLD}, \text{COLD}, \text{HOT})$, showing the factors.

**Answers**

1. Observable: the states themselves are what you see — weather is directly observed as HOT/COLD/WARM, so state sequence and observation sequence coincide. Hidden: the states (tags) are never directly seen; only the words they emit are visible, and the state sequence must be inferred. The distinction concerns the states themselves, not the history.
2. $\pi_2 \cdot a_{22} \cdot a_{21} = 0.3 \times 0.5 \times 0.2 = 0.03$.

</details>

## The HMM Machinery: Components, Automata View, and Second-Order HMMs

An HMM for tagging combines two kinds of probability:

- **Transition probability** $P(t_i \mid t_{i-1})$: given one part of speech, which part of speech comes next — noun→verb, determiner→adjective→noun.
- **Emission probability** $P(w_i \mid t_i)$: given a part of speech, which word comes out of it — if the tag is verb, is the word *eat*, *read*, *drink*? Each verb has its own chance.

An everyday model of the distinction: **student → employee** is a *transition* between states; what each state produces is an *emission* — a student emits answer sheets, a software employee emits software. Transition = which state next; emission = what output while in a state.

Sentence beginnings are uneven: many sentences start with *the* or *a* (determiners), so the initial vector $\pi$ gives determiners high probability; a sentence *can* start with a verb ("Represent hexadecimal in binary form"), but with much lower chance.

### The generative story and latent states

The model tells a generation recipe: tags chain along $t_1 \to t_2 \to t_3 \to t_4$ by transitions, and **each tag emits its word** $w_1, w_2, w_3, w_4$ by emissions. The tags are **latent states** — hidden causes that generate the observed sentence. **Inference** runs the story backwards: given the observed words, find the latent tag sequence that most likely generated them.

The joint probability of tags and words splits along the story:

$$
P(\text{tags}, \text{words}) = \underbrace{P(\text{DT JJ NN})}_{\text{tag path}} \times \underbrace{P(\text{a smart dog} \mid \text{DT JJ NN})}_{\text{words emitted along it}}
$$

— the tags doing their chain-walk, then the words being emitted from it. This split is the backbone of HMM tagging.

:::tip[Think It Through]
**Prompt:** In "a smart dog", is the relationship *a*→DT an emission or a transition? And DT→JJ?

**Answer:** Neither direction as stated: the word sitting at a position is not itself a probability. The emission is the tag→word direction, DT→*a* ("given DT, what is the chance *a* comes out"); DT→JJ is a transition between tag states.
:::

:::tip[Think It Through]
**Prompt:** In the Bayes fraction $P(\text{DT JJ NN} \mid \text{a smart dog}) = \frac{P(\text{DT JJ NN},\ \text{a smart dog})}{P(\text{a smart dog})}$, what two factors does the numerator split into, in words?

**Answer:** The tag-path probability $P(\text{DT JJ NN})$ (transitions chaining start→DT→JJ→NN) times the emission probability $P(\text{a smart dog} \mid \text{DT JJ NN})$ (each tag dropping its word).
:::

### HMMs as probabilistic finite-state automata

A DFA has determined transitions; an NDFA allows several possible next states. An HMM is a **probabilistic FSA**: several next states are possible *and each transition carries a probability*. The machine below has tags as nodes, transitions as arrows between nodes, and emissions as arrows from each node down to words:

![HMM as probabilistic FSA: tag states DT, JJ, NN, VBZ with red transition probabilities and blue word emissions](./attachments/NLP%20POS%20Slide%2026.png)

Reading the machine: gold nodes are tags (DT, JJ, NN, VBZ); black arrows with red numbers are transitions — DT→JJ 0.7, DT→NN 0.3, JJ self-loop 0.4, JJ→NN 0.6, NN self-loop 0.45, NN→VBZ 0.55. Blue arrows are emissions — from DT: *the* 0.5, *a* 0.2, *every*/*some*/*no* 0.1 each; from NN: *zone* 0.002, *abandonment* 0.00024; from VBZ: *acts* 0.02, *yields* 0.001. Real language shows in the numbers: after a determiner an adjective is likelier than a direct noun (0.7 vs 0.3), and *the* dominates DT's emissions. An HMM defines exactly these two probability families — nothing more.

:::tip[Think It Through]
**Prompt:** Using this machine, compute the joint probability of the sentence "the zone acts" generated along DT→NN→VBZ (transitions DT→NN and NN→VBZ plus the three emissions).

**Answer:** $0.3 \times 0.5 \times 0.55 \times 0.002 \times 0.02 = 3.3 \times 10^{-6}$. One transition per step, one emission per word. Joint scores are tiny because many fractions multiply — what matters in tagging is which candidate scores *highest*, not the absolute size.
:::

### Second-order HMMs: remembering two tags

A first-order (bigram) tag model conditions each tag on one previous tag. A **second-order HMM** conditions on the **previous two** — a trigram model over POS tags:

$$
P(\mathbf{t}) = \prod_{i=1}^{n} P(t_i \mid t_{i-1}, t_{i-2}), \qquad P(\mathbf{w}, \mathbf{t}) = \prod_{i=1}^{n} P(t_i \mid t_{i-1}, t_{i-2})\, P(w_i \mid t_i)
$$

The structural trick: a second-order model can still be drawn as a **first-order machine** by redefining states as **tag pairs**:

![Bigram automaton with single-tag states (top) versus trigram automaton with tag-pair states like JJ_DT and NN_NN (bottom)](./attachments/NLP%20POS%20Slide%2028.png)

- Top machine (bigram): states are single tags — DT, JJ, NN, VBZ.
- Bottom machine (trigram): states are tag pairs — `JJ_DT`, `NN_NN`, `VBZ_NN`, … Each node's label is (current tag, previous tag), so a one-step transition between pair-states carries a two-tag condition: the edge `NN_DT → NN_NN` scores $P(\text{NN} \mid \text{DT}, \text{NN})$, and the self-loop `NN_NN → NN_NN` scores $P(\text{NN} \mid \text{NN}, \text{NN})$.

#### Does a pair-state really remember two tags?

A node stores exactly two tags — current and previous — and not the tag before those: arriving at `NN_NN` from `NN_DT` (history DT-NN-NN) versus from `NN_JJ` (history JJ-NN-NN) is indistinguishable at the node. That is not a defect. To score the **next** tag, the second-order assumption needs only the two most recent tags, which relative to the next position are precisely the node's current and previous components. Older history is exactly what the assumption declares irrelevant. As the walk continues (`NN_NN → VBZ_NN`), the older tag drops out — the two-tag window slides forward. Forgetting is the Markov assumption implemented structurally.

With $T$ tags and history length $k$, the pair-state construction needs $T^k$ states — pairs allow repetition (`NN_NN` exists), so the trigram machine over the 45-tag Penn set has $45^2 = 2025$ states, not $^{45}P_2 = 1980$. Growth is polynomial in tagset size for fixed order but **exponential in the order**: each extra step of memory multiplies the state space by another $T$, and each state's probabilities are estimated from fewer counts. This sparsity cost is why practical HMM taggers stay at bigram or trigram order.

:::tip[Think It Through]
**Prompt:** With states = tag pairs, how many states would the trigram machine need for the full 45-tag Penn set, and what does that say about the cost of more history?

**Answer:** $45^2 = 2025$ states, not $^{45}P_2 = 1980$: pairs allow repetition (self-pairs like `NN_NN` exist), so both components range over all 45 tags. States grow as $T^k$: quadratic in tagset size for pairs, exponential in the history length $k$; more memory means more states and sparser counts per state.
:::

### Worked example: "the dog barks" with padding symbols

For a trigram model, the sentence is padded so every position has a full two-tag context: `* * the dog barks STOP` with tag sequence `* * DT NN VB *` ($y_{-1} = y_0 = *$ as special start symbols).

![Padded trigram scoring of the dog barks with start stars and STOP, written as a product of transition and emission factors](./attachments/NLP%20POS%20Slide%2029.png)

The joint probability multiplies all transitions, then all emissions:

$$
T(\text{DT} \mid *,*) \cdot T(\text{NN} \mid *,\text{DT}) \cdot T(\text{VB} \mid \text{DT},\text{NN}) \cdot T(\text{STOP} \mid \text{NN},\text{VB}) \cdot E(*\mid*) \cdot E(*\mid*) \cdot E(\text{the} \mid \text{DT}) \cdot E(\text{dog} \mid \text{NN}) \cdot E(\text{barks} \mid \text{VB}) \cdot E(\text{STOP} \mid *)
$$

$T(\text{VB} \mid \text{DT NN})$ looks back two tags; $T(\text{STOP} \mid \text{NN VB})$ does not reach back to DT — the window has slid.

#### Why does E(\*|\*) appear twice?

Because the padded sentence contains **two** `*` positions, and every position contributes its own emission factor. It is per-position bookkeeping, not a repeated transition: just as the sequence *a a* needs the probability of *a* once and then once more, two stars need two star-emission factors. Modern Transformers use a special **[CLS]**-style token to mark sentence boundaries; the `*` plays the same boundary-marking role here.

A first-order scoring example on a tag automaton:

![Tag automaton with the path start, NNP, VB, DT, NNPS, stop highlighted in red and scored as 0.0076](./attachments/NLP%20POS%20Slide%2030.png)

The highlighted path scores the tag sequence NNP VB DT NNPS: start→NNP 0.4, NNP→VB 0.8, VB→DT 0.25, DT→NNPS 0.95, NNPS→stop 0.1, giving $0.4 \times 0.8 \times 0.25 \times 0.95 \times 0.1 = 0.0076$. This scores **one** candidate; scoring alternatives the same way and picking the highest is tagging.

### The component card

| Component | Symbol | Meaning |
|-----------|--------|---------|
| States (tags) | $T = t_1 \dots t_N$ | hidden |
| Observations (words) | $W = w_1 \dots w_N$, each from vocabulary $V$ | visible |
| Transition matrix | $A = \{a_{ij}\}$, $a_{ij} = P(t_i = j \mid t_{i-1} = i)$ | tag→tag |
| Emission matrix | $B = \{b_i(k)\}$, $b_i(k) = P(w_i = v_k \mid t_i = i)$ | tag→word |
| Initial vector | $\pi_i = P(t_1 = i)$ | sentence-start tag chances |

⚠️ **Emphasized by instructor:** the A matrix is *not* fixed for a language. Tag-transition patterns differ by domain — medical documents, poetry, legal text, and engineering prose each favor different tag sequences (poetry leans on nouns and adjectives; engineering prose on verbs) — and domains keep absorbing new vocabulary. Learning A and B from corpus data rather than fixing them is the machine-learning advantage.

:::tip[Think It Through]
**Prompt:** In the padded product, why does $T(\text{NN} \mid *, \text{DT})$ condition on `*,DT` rather than just `DT`, and what breaks without the two stars?

**Answer:** The `*` marks the DT as sentence-initial, distinguishing it from a mid-sentence DT whose earlier context is a real tag; without padding, the first two predictions would lack their full trigram context and need special-case handling. Padding gives every position the same uniform formula.
:::

<details className="alert alert--info">
<summary>Test Your Understanding</summary>

**Questions**

1. Classify each as transition or emission and name its matrix: $P(\text{NN} \mid \text{DT})$, $P(\text{dog} \mid \text{NN})$, $P(\text{VB} \mid \text{DT}, \text{NN})$, $P(\text{the} \mid \text{DT})$.
2. Using the tag automaton above, score the path start→DT→NNPS→stop (start→DT = 0.5) and say which part of the HMM the calculation uses.

**Answers**

1. $P(\text{NN} \mid \text{DT})$: transition, A. $P(\text{dog} \mid \text{NN})$: emission, B. $P(\text{VB} \mid \text{DT}, \text{NN})$: transition (second-order), A. $P(\text{the} \mid \text{DT})$: emission, B.
2. $0.5 \times 0.95 \times 0.1 = 0.00475$ — three transitions, **only matrix A**; no words are emitted, so B never enters.

</details>

## HMM Tagging Math: From Argmax to Counting

The tagging goal, stated precisely: out of all tag sequences, find the single one maximizing the probability of tags given the observed words:

$$
\hat{t}_1^n = \underset{t_1^n}{\operatorname{argmax}}\; P(t_1^n \mid w_1^n)
$$

The **hat** marks "our estimate of the best one"; **argmax** returns the *argument* that maximizes the function — the tag sequence itself, not its probability value.

### The Bayes flip and the dropped denominator

$P(\text{tags} \mid \text{words})$ is hard to estimate directly. Bayes rule turns it around — result-given-evidence becomes evidence-given-result:

$$
\hat{t}_1^n = \underset{t_1^n}{\operatorname{argmax}}\; \frac{P(w_1^n \mid t_1^n)\, P(t_1^n)}{P(w_1^n)}
$$

For a *given* observed sentence, the denominator $P(w_1^n)$ is the same constant for every candidate tag sequence, so it cannot change which candidate wins and is dropped:

$$
\hat{t}_1^n = \underset{t_1^n}{\operatorname{argmax}}\; \underbrace{P(w_1^n \mid t_1^n)}_{\text{likelihood}} \times \underbrace{P(t_1^n)}_{\text{prior}}
$$

- **Prior** $P(t_1^n)$: how likely the tag sequence is on its own.
- **Likelihood** $P(w_1^n \mid t_1^n)$: how likely the words are given those tags.

:::tip[Think It Through]
**Prompt:** Why is dropping $P(w_1^n)$ safe for choosing the best tag sequence, but not for reporting the probability that the chosen tagging is correct?

**Answer:** Ranking is invariant to a common positive factor: dividing every candidate's score by the same constant preserves the argmax. But the unnormalized product is no longer a valid probability — reporting it as "the probability of this tagging" would be wrong, since the values don't form a normalized distribution.
:::

### The two simplifying assumptions

Both factors still condition on whole sequences — exponentially many possibilities. Two assumptions cut them to per-position factors.

**Markov assumption (tags):** each tag depends only on the previous tag — a bigram model over tags:

$$
P(t_1^n) \approx \prod_{i=1}^{n} P(t_i \mid t_{i-1})
$$

**Independence assumption (words):** each word depends only on its own tag, not on neighboring words or tags:

$$
P(w_1^n \mid t_1^n) \approx \prod_{i=1}^{n} P(w_i \mid t_i)
$$

If the tag is verb, the word is *eat*, *draw*, *paint*, *cook* — chosen based only on the tag being verb; prior words do not matter. Real language bends this: in *New York*, the word *York* is far likelier right after *New* than in general, even given the tag — words are correlated even when their tags are fixed. The independence assumption is the one that ignores this; the model still works because the *ranking* of tag sequences usually survives the simplification.

**Combined — the HMM tagging formula:**

$$
\hat{t}_1^n = \underset{t_1^n}{\operatorname{argmax}} \prod_{i=1}^{n} \underbrace{P(w_i \mid t_i)}_{\text{emission (B)}} \times \underbrace{P(t_i \mid t_{i-1})}_{\text{transition (A)}}
$$

One emission and one transition per word — the generative recipe turned into a scoring function. In English: *probability of the word given its tag, times probability of the tag given the previous tag*, repeated per position. For "a smart dog" tagged DT JJ NN:

$$
P(a \mid \text{DT})\, P(smart \mid \text{JJ})\, P(dog \mid \text{NN}) \times P(\text{DT} \mid start)\, P(\text{JJ} \mid \text{DT})\, P(\text{NN} \mid \text{JJ})
$$

:::tip[Think It Through]
**Prompt:** For "New York", the model computes $P(\text{New} \mid \text{NNP}) \times P(\text{York} \mid \text{NNP})$. What fact does this ignore, and which assumption is the culprit?

**Answer:** *New York* is a city name: *York*'s probability is not independent of appearing next to *New*. The independence (emission) assumption is the culprit — it treats each word as drawn in isolation given its tag.
:::

### Where the numbers come from: counting

Both families are estimated by counting in a labeled corpus — the same maximum-likelihood counting as n-gram language models, now over tags and tag–word pairs:

$$
P(t_i \mid t_{i-1}) = \frac{C(t_{i-1}, t_i)}{C(t_{i-1})} \qquad\qquad P(w_i \mid t_i) = \frac{C(t_i, w_i)}{C(t_i)}
$$

- **Transition:** out of all occurrences of $t_{i-1}$, how many were *followed by* $t_i$. Corpus example: $P(\text{NN} \mid \text{DT}) = \frac{56{,}509}{116{,}454} = .49$ — determiners precede nouns about half the time (most of the rest are adjectives, as in *the yellow hat*).
- **Emission:** out of all occurrences of tag $t_i$, how many were on word $w_i$. Corpus example: $P(\text{is} \mid \text{VBZ}) = \frac{10{,}073}{21{,}627} = .47$ — nearly half of all 3sg-present verbs are *is*.

A coin-toss picture: the denominator is how many times you tossed; the numerator is how many times the outcome you're asking about occurred. Each denominator counts the **conditioning event** — the thing after the "given" bar.

:::tip[Think It Through]
**Prompt:** Why do the two formulas divide by different counts — $C(t_{i-1})$ for transitions but $C(t_i)$ for emissions?

**Answer:** Each fraction answers a different conditional question. Transition: out of all times $t_{i-1}$ occurred, how many were followed by $t_i$. Emission: out of all times tag $t_i$ occurred, how many were on word $w_i$. The denominator always counts the conditioning event.
:::

<details className="alert alert--info">
<summary>Test Your Understanding</summary>

**Questions**

1. Write the full HMM scoring product for "the dog barks" tagged DT NN VB — all six factors plus the start transition, in $P(\cdot \mid \cdot)$ form.
2. In a small corpus: DT occurs 100 times, 60 of them followed by NN; NN occurs 200 times, 30 of them on the word *dog*. Compute $P(\text{NN} \mid \text{DT})$ and $P(\text{dog} \mid \text{NN})$ and name each matrix.

**Answers**

1. $P(\text{the} \mid \text{DT})\, P(\text{DT} \mid start)\, P(\text{dog} \mid \text{NN})\, P(\text{NN} \mid \text{DT})\, P(\text{barks} \mid \text{VB})\, P(\text{VB} \mid \text{NN})$ — one emission and one transition per word, plus the start transition into DT.
2. $P(\text{NN} \mid \text{DT}) = \frac{60}{100} = 0.6$ (transition, A matrix); $P(\text{dog} \mid \text{NN}) = \frac{30}{200} = 0.15$ (emission, B matrix).

</details>

## Disambiguating "race" and a Mini-Corpus Worked Example

The HMM scoring formula earns its keep on a real ambiguity. Two sentences use *race* with different tags:

```text
Secretariat/NNP is/VBZ expected/VBN to/TO race/VB tomorrow/NR
People/NNS continue/VB to/TO inquire/VB the/DT reason/NN for/IN the/DT race/NN for/IN outer/JJ space/NN
```

(`NR` = adverbial noun, like *tomorrow*.) **The position of *to* decides where the verb lands:** in the first sentence *to* joins the participle *expected* to a following base verb, so *race* is VB; in the second, *to* is already spent joining *continue* to *inquire*, and the second *race* sits after *the*, so it is NN.

### Scoring the two readings

The candidate taggings differ only at *race*; everything before is shared. The relevant factors (NLTK-derived):

| | verb reading | noun reading |
|---|---|---|
| transition into *race* | $P(\text{VB} \mid \text{TO}) = .83$ | $P(\text{NN} \mid \text{TO}) = .00047$ |
| emission of *race* | $P(\text{race} \mid \text{VB}) = .00012$ | $P(\text{race} \mid \text{NN}) = .00057$ |
| transition out to *tomorrow* | $P(\text{NR} \mid \text{VB}) = .0027$ | $P(\text{NR} \mid \text{NN}) = .0012$ |

![Two tag chains for the Secretariat sentence differing only at race, VB on top and NN below, with NLTK-derived probabilities](./attachments/NLP%20POS%20Slide%2046.png)

The two chains differ only in the *race* node (VB on top, NN below). Multiplying:

- Verb: $.83 \times .00012 \times .0027 = 2.69 \times 10^{-7}$
- Noun: $.00047 \times .00057 \times .0012 = 3.21 \times 10^{-10}$

The verb wins by roughly 840×. **The emission alone favors the noun** ($.00057 > .00012$ — *race* is a more common noun in the corpus), yet the verb wins because the transition context (TO→VB = .83) overwhelms it. A most-frequent-tag baseline would pick NN and be wrong; transition context can outweigh emission frequency.

:::tip[Think It Through]
**Prompt:** Compute both three-factor products for *race* and say which tag wins; then explain why the verb wins even though the emission alone favors the noun.

**Answer:** Verb $2.69 \times 10^{-7}$ vs noun $3.21 \times 10^{-10}$ — verb wins. The transition probability of a verb following the infinitive *to* (.83) is far higher than a noun following it (.00047), so the tag-sequence context outweighs the emission difference.
:::

<details className="alert alert--success">
<summary>From Previous Question Papers</summary>

**Questions**

1. Using an HMM tagger, disambiguate the POS tag of *chase* in "Cut to the chase", given transition and emission tables. *(2024 Jan Midsem Q6a)*

**Answers**

1. *Cut* is VB or NN, *to* is TO, *the* is Det — a shared prefix; only the last step differs. NN reading: $P(\text{NN} \mid \text{Det}) \times P(\text{chase} \mid \text{NN}) = 0.23 \times 0.5 = 0.115$. VB reading: $P(\text{VB} \mid \text{Det}) \times P(\text{chase} \mid \text{VB}) = 0.12 \times 0.5 = 0.06$. The emissions tie, so the transition decides: Det→NN beats Det→VB, giving *chase* = NN, full path VB TO Det NN.

</details>

### Building A and B from a tiny corpus

Three tagged sentences form the whole corpus:

```text
S1: the employees pass an exam .      → DT NNS VB DT NN STOP
S2: the employees wait for the pass . → DT NNS VB IN DT VB STOP
S3: employers fire employees .        → NNS VB NNS STOP
```

(This toy corpus tags the second *pass* as VB.) Both matrices are built by counting:

![Emission matrix and tag transition matrix counted from the three-sentence mini corpus](./attachments/NLP%20POS%20Slide%2047.png)

**Emission (B), word rows × tag columns:** count each tag's occurrences, then each word's share. DT occurs 4 times (*the*×3, *an*×1) → $P(\text{the} \mid \text{DT}) = 3/4$. NNS occurs 4 times (*employees*×3, *employers*×1) → $P(\text{employees} \mid \text{NNS}) = 3/4$. VB occurs 4 times (*pass*×2, *wait*, *fire*) → $P(\text{pass} \mid \text{VB}) = 2/4$.

**Transition (A), first-tag rows × second-tag columns:** count each tag's outgoing pairs. The 3 sentences start DT, DT, NNS → row `*`: DT 2/3, NNS 1/3. NNS occurs 4 times, followed by VB three times and STOP once → row NNS: VB 3/4, STOP 1/4. VB's 4 occurrences are followed by DT, IN, NNS, STOP once each → row VB: 1/4 across.

The same A matrix redrawn as an automaton — every arrow is one nonzero cell (table for computation, graph for intuition):

![Mini-corpus transition matrix redrawn as a tag automaton with hand-annotated probability arrows](./attachments/NLP%20POS%20Slide%2048%20%28with%20transitions%29.png)

#### What does a transition probability of 1 tell you?

Row NN has STOP = 1 because NN occurred once (*exam*) and happened to end its sentence. That 1 is a **small-corpus artifact**, not a fact about English: real nouns continue into verbs, prepositions, and other nouns (*exam results*, *exam is hard*). A tiny corpus turns "never observed" into probability 0 and "observed once" into probability 1 — the **sparsity problem**, which is why smoothing and large corpora are needed.

:::tip[Think It Through]
**Prompt:** Verify $P(\text{VB} \mid \text{DT})$ from the corpus, and explain why row NN has STOP = 1 and what a 1 says about the corpus versus English.

**Answer:** $P(\text{VB} \mid \text{DT}) = 1/4$ (of the 4 DT tokens, one — the second *the* in S2 — is followed by VB). NN→STOP = 1 because NN occurred once and ended its sentence; it is a one-observation artifact, not an English rule — the sparsity problem.
:::

<details className="alert alert--info">
<summary>Test Your Understanding</summary>

**Questions**

1. In *race* the emission favored NN but VB won; in *chase* the emissions tied. Which probability family broke the tie in each case, and what general principle does that illustrate?
2. From the mini-corpus B matrix, what is $P(\text{pass} \mid \text{VB})$, and why is the denominator 4 rather than 2?

**Answers**

1. The transition family in both: for *race* the strong TO→VB transition overpowered the noun-favoring emission; for *chase* the equal emissions left the Det→NN vs Det→VB transition to decide. Principle: neither A nor B alone determines the tagging — their **product** scores the sequence jointly, which is why HMM tagging beats a most-frequent-tag dictionary.
2. $2/4$. The denominator counts **all VB occurrences** (pass×2, wait, fire = 4), because the probability conditions on the tag: "of every verb token, what fraction is *pass*?" Using 2 would condition on *pass* instead and give 1.

</details>

## The Ice-Cream HMM: Scoring Hidden Weather Sequences

The classic HMM puzzle: you are a climatologist in the year **2799** studying global warming. No weather records survive for Baltimore, summer 2007 — but you find **Jason Eisner's diary**, listing how many ice creams he ate each day. The job: infer how hot each day was. The observation sequence `1, 2, 3, 2, 2, 2, 3…` must produce a hidden weather sequence `H, C, H, H, H, C, C…`.

The idea generalizes far beyond NLP: an HMM applies anywhere you observe a surface but want the hidden cause. A car shows petrol level, oil, RPM, and speed, but not the carbon in the engine or a gearbox-oil leak. A classroom shows who is present, not what is in their minds. A **doctor** sees symptoms (a swollen ankle, a fever) but not the dysfunctional organ — so the doctor orders tests focused on a particular organ, narrowing the hidden cause from visible signs. From an observable surface, infer the dependable unobservables.

### The model and the enumeration

For the short observation sequence **1, 3, 1**, a two-state HMM:

![Two-state ice-cream HMM: Hot and Cold with start vector, transition probabilities, and ice-cream emission tables](./attachments/NLP%20POS%20Slide%2052.png)

- $\pi = [.8, .2]$ (start Hot / Cold)
- Transitions: H→H .7, H→C .3, C→C .6, C→H .4
- Emissions: Hot → 1/2/3 ice creams = .2 / .4 / .4; Cold → .5 / .4 / .1

With 2 states and 3 days there are $2^3 = 8$ candidate weather sequences — HHH, HHC, HCH, HCC, CCC, CCH, CHC, CHH — and the task is $\operatorname{argmax} P(\text{sequence} \mid 1\,3\,1)$:

![The eight candidate Hot/Cold sequences for the observation 1 3 1 beside the ice-cream HMM and the argmax objective](./attachments/NLP%20POS%20Slide%2053.png)

### Scoring candidates by hand

Score one path by alternating transition and emission factors. For **CHC**:

![CHC scored step by step: alternating start, emission, and transition factors multiply to 0.0024](./attachments/NLP%20POS%20Slide%2054.png)

| step | factor | value |
|------|--------|-------|
| start Cold | $P(C \mid start)$ | .2 |
| emit 1 on Cold | $P(1 \mid C)$ | .5 |
| C→H | $P(H \mid C)$ | .4 |
| emit 3 on Hot | $P(3 \mid H)$ | .4 |
| H→C | $P(C \mid H)$ | .3 |
| emit 1 on Cold | $P(1 \mid C)$ | .5 |

$$
P(\text{CHC}) = 0.2 \times 0.5 \times 0.4 \times 0.4 \times 0.3 \times 0.5 = 0.0024
$$

Similarly **CCC** = $0.2 \times 0.5 \times 0.6 \times 0.1 \times 0.6 \times 0.5 = 0.0018$ — lower than CHC because the middle day's 3 ice creams are unlikely on a cold day (.1). And **HHH** = $0.8 \times 0.2 \times 0.7 \times 0.4 \times 0.7 \times 0.2 = 0.006272$ — higher than CHC, because the strong Hot start (.8) and Hot self-loop (.7) outweigh the weak first emission.

The emission ratios show each observation's "vote": the **3** votes Hot most strongly ($P(3|H)/P(3|C) = .4/.1 = 4\times$); each **1** votes Cold ($.5/.2 = 2.5\times$). So one Hot-leaning observation against two Cold-leaning ones — yet HHH can still win on transition strength. Emissions and transitions compete, and the joint product decides.

:::tip[Think It Through]
**Prompt:** Score HHH for 1-3-1 and compare with CHC; then say which observation most strongly votes Hot and which votes Cold.

**Answer:** HHH = $0.8 \times 0.2 \times 0.7 \times 0.4 \times 0.7 \times 0.2 = 0.006272$, higher than CHC's 0.0024. The 3 votes Hot (4× ratio); each 1 votes Cold (2.5× ratio).
:::

<details className="alert alert--info">
<summary>Test Your Understanding</summary>

**Questions**

1. Score HCH for the observation 1-3-1 (six factors).
2. Why does scoring all 8 sequences by hand not scale to a 20-day diary, and what does that motivate?

**Answers**

1. $0.8 \times 0.2 \times 0.3 \times 0.1 \times 0.4 \times 0.2 = 0.000384$ — start H (.8), emit 1 on H (.2), H→C (.3), emit 3 on C (.1), C→H (.4), emit 1 on H (.2).HCH scores lowest of the candidates tried because the middle Cold day rarely emits 3 ice creams (.1).
2. A 20-day diary has $2^{20} \approx 10^6$ candidate sequences — enumeration explodes. This motivates the **Viterbi algorithm**, which is *exact* (not approximate): dynamic programming reuses partial-path scores to find the true best path in $O(N^2 T)$ time.

</details>

## Module Summary

Part-of-speech tagging assigns each word its grammatical role in its sentence. Because words are ambiguous (*book*, *back*, *race*), a fixed dictionary lookup fails — the tag depends on context, and distant words can disambiguate each other. Tagging is therefore **sequence labeling**: choose the best whole tag sequence, not independent per-word labels. The **Hidden Markov Model** does this probabilistically: hidden tag-states chain by **transitions** (A) and emit visible words by **emissions** (B), with a start vector π. Bayes' rule plus two assumptions (Markov on tags, independence on words) turn the goal into a product of per-word emission × transition factors, estimated by counting in a labeled corpus. Disambiguation (*race*, *chase*) shows the joint product — not either matrix alone — decides the tag. The ice-cream puzzle makes the hidden-state idea concrete and exposes the enumeration explosion that the Viterbi algorithm (Module 7) resolves.

```mermaid
flowchart TD
    A["Words are ambiguous<br/>(book, back, race)"] --> B["Tagging = sequence labeling<br/>best whole tag sequence"]
    B --> C["Hidden Markov Model"]
    C --> D["Transitions A<br/>P(tag | prev tag)"]
    C --> E["Emissions B<br/>P(word | tag)"]
    C --> F["Start vector π"]
    D --> G["Bayes + 2 assumptions<br/>argmax ∏ P(w|t)·P(t|t_prev)"]
    E --> G
    F --> G
    G --> H["Counting in a corpus<br/>fills A and B"]
    H --> I["Disambiguation<br/>joint product decides"]
    I --> J["Ice-cream HMM<br/>hidden weather from counts"]
    J --> K["Enumeration explodes 2^T<br/>→ Viterbi (Module 7)"]
```

The two probability families and how they combine:

```mermaid
flowchart LR
    S(("start")) -->|π| T1["tag t1"]
    T1 -->|"A: P(t2|t1)"| T2["tag t2"]
    T2 -->|"A: P(t3|t2)"| T3["tag t3"]
    T1 -->|"B: P(w1|t1)"| W1["word w1"]
    T2 -->|"B: P(w2|t2)"| W2["word w2"]
    T3 -->|"B: P(w3|t3)"| W3["word w3"]
```

## Quick Reference

### Definitions and Keywords

- **Part of speech (POS):** the grammatical role a word plays in its sentence (noun, verb, adjective, …).
- **POS tagging:** assigning one POS tag to each word in a sentence, one-to-one.
- **Tagset:** the fixed menu of labels a tagger may choose from; the Penn Treebank set has 45 tags.
- **Open class:** word classes that gain new members (nouns, verbs, adjectives, adverbs).
- **Closed class:** small fixed-membership classes of function words (prepositions, auxiliaries, pronouns, determiners).
- **Ambiguity (one-to-many):** a word can take several tags; the correct one depends on context.
- **Sequence labeling:** assigning one label per item in an ordered sequence (POS, NER, semantic roles, genome spans).
- **Named entity recognition (NER):** tagging spans that name people, places, organizations.
- **Semantic role labeling:** marking each verb argument's role — agent, patient, source, destination, instrument.
- **Markov assumption:** the next state depends only on the current state, not the older history.
- **Markov chain:** an observable state model with states $Q$, transition matrix $A$, and start vector $\pi$.
- **Hidden Markov Model (HMM):** a Markov chain whose states are hidden and emit observable outputs; adds emission matrix $B$.
- **Transition probability:** $P(t_i \mid t_{i-1})$, chance of the next tag given the previous tag (matrix $A$).
- **Emission probability:** $P(w_i \mid t_i)$, chance a tag emits a word (matrix $B$).
- **Initial distribution $\pi$:** probability of starting in each state.
- **Latent (hidden) states:** the unobserved tag sequence that generates the observed words.
- **Independence assumption:** each word depends only on its own tag, not on neighboring words or tags.
- **Prior / likelihood:** $P(t_1^n)$ the tag-sequence probability; $P(w_1^n \mid t_1^n)$ the words-given-tags probability.
- **argmax:** returns the argument (tag sequence) that maximizes a function, not the maximum value.
- **Second-order HMM:** each tag depends on the previous two tags (trigram over tags); drawn as a first-order machine over tag-pair states.
- **Sparsity:** tiny corpora turn "seen once" into probability 1 and "never seen" into 0; motivates smoothing and large corpora.

### Exam Formulas

**HMM tagging goal (after Bayes, dropping the constant denominator):**

$$
\hat{t}_1^n = \underset{t_1^n}{\operatorname{argmax}}\; P(w_1^n \mid t_1^n)\, P(t_1^n)
$$

**HMM scoring product (Markov + independence assumptions):**

$$
\hat{t}_1^n = \underset{t_1^n}{\operatorname{argmax}} \prod_{i=1}^{n} P(w_i \mid t_i)\, P(t_i \mid t_{i-1})
$$

**Second-order (trigram) version:**

$$
\hat{t}_1^n = \underset{t_1^n}{\operatorname{argmax}} \prod_{i=1}^{n} P(w_i \mid t_i)\, P(t_i \mid t_{i-1}, t_{i-2})
$$

**Counting estimates (maximum likelihood):**

$$
P(t_i \mid t_{i-1}) = \frac{C(t_{i-1}, t_i)}{C(t_{i-1})}, \qquad P(w_i \mid t_i) = \frac{C(t_i, w_i)}{C(t_i)}
$$

**Markov chain path probability:**

$$
P(q_1, \dots, q_n) = \pi_{q_1}\, a_{q_1 q_2}\, a_{q_2 q_3} \cdots a_{q_{n-1} q_n}
$$

**Sequence-count explosion:** $T^n$ candidate tag sequences for $n$ words and $T$ tags; $N^T$ hidden-state sequences for $T$ steps and $N$ states — motivates Viterbi (Module 7).
