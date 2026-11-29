---
status: completed
ai_involvement: ai-summarized
---
# Module 3 - N-gram Language Modelling

A language model assigns probabilities to word sequences, either scoring a whole sentence or predicting the word that comes next. This makes it the common judge behind autocomplete, machine translation, spell correction, and speech recognition, wherever a system must decide which of several candidate word sequences sounds most like real language. N-gram language modelling builds such a model from counts: the chain rule of probability breaks a sentence's probability into a product of next-word predictions, and the Markov assumption shortens each prediction's history to the last few words so that those predictions can actually be estimated from a corpus. Maximum likelihood estimation then turns corpus counts into those probabilities by counting and dividing, which captures real regularities of language but also assigns zero probability to anything the corpus never contained. In practice these probabilities are handled as log probabilities, and very large corpora such as Google's web n-gram counts supply the statistics at scale. Because a single unseen word sequence drives a sentence's probability to zero, smoothing methods such as Laplace (add-one) smoothing move some probability from seen to unseen events, at a cost that reconstituted counts make visible. Backoff and interpolation instead borrow evidence from shorter n-grams, with interpolation weights tuned on held-out data. Unknown words are handled with an `<UNK>` token, and web-scale collections are made manageable by pruning and by the simple, non-probabilistic stupid backoff. Models are judged either extrinsically, by their effect on a real task, or intrinsically by perplexity, the inverse test-set probability normalized per word, which can be read as the effective number of equally likely next words.

## What a Language Model Is and Where It Is Used

Many language systems face the same underlying question: among several word sequences that all look possible, which one sounds most like real language? A language model answers that question with a probability.

A **language model (LM)** is a model that computes either of the following:

- **Probability of a sentence:** $P(W) = P(w_1, w_2, \dots, w_n)$, how likely the whole word sequence is.
- **Probability of an upcoming word:** $P(w_n \mid w_1, w_2, \dots, w_{n-1})$, how likely each candidate next word is, given the words so far.

Put simply, a language model learns to predict the probability of a sequence of words; its basic purpose is to predict the next word.

These two jobs are really one job. A model that can bet on the next word can also score a whole sentence: it bets on each word in turn and multiplies the bets. A useful way to picture an LM is as a **fluency judge**. It has read a large amount of text and uses that experience to say, as a number between $0$ and $1$, how natural a sequence of words sounds. It is not reasoning about meaning; it has simply seen some patterns so often that certain continuations feel obvious.

### Applications

In each application below, the language model is not the whole system. It is the judge the rest of the system consults when several candidate word sequences are possible, and it prefers the one that is more probable as real language.

| Application | Candidate sequences | What the language model decides |
| --- | --- | --- |
| Autocomplete | Every possible continuation of what has been typed | Rank continuations by $P(\text{next words} \mid \text{typed so far})$ |
| Machine translation | *high winds tonight* vs *large winds tonight* | $P(\text{high winds tonight}) > P(\text{large winds tonight})$ |
| Spell correction | *about fifteen minuets from* vs *about fifteen minutes from* | $P(\text{about fifteen minutes from}) > P(\text{about fifteen minuets from})$ |
| Speech recognition | *I saw a van* vs *eyes awe of an* | $P(\text{I saw a van}) \gg P(\text{eyes awe of an})$ |
| Grammar correction | *Their are* vs *There are* | *There are* is far more probable, so it is the suggested form |

**Autocomplete.** When a search box suggests completions, it is predicting the most probable next words given the words already typed, based on what people have commonly searched after that prefix. Several next words can be suggested at once, not just one.

![Search autocomplete suggestions for a typed prefix](./attachments/NLP%20LM%20Autocomplete%20Example.png)
*Search autocomplete for the prefix "What is the": each suggestion is a probable continuation of the typed words.*

**Machine translation.** A machine translation system translates text from one language to another. When the translation could be rendered as either *high winds tonight* or *large winds tonight*, the language model prefers *high winds tonight* because that phrase is far more common in English.

**Spell correction.** In the sentence "The office is about fifteen minuets from my house", every word is a valid dictionary word (*minuets* is a kind of dance), so a word-by-word dictionary check finds nothing wrong. A language model looks at words in context: the pair *fifteen minuets* almost never appears in real text, while *fifteen minutes* appears constantly. A low probability in context signals the error and suggests the correction.

![Spell-checker suggestion changing “minuets” to “minutes”](./attachments/NLP%20LM%20Spell%20Correction%20Example.png)
*A word processor flags "minuets" and suggests "minutes" because the corrected phrase is far more probable in context.*

**Speech recognition.** Speech recognition is the ability of a machine or program to identify words and phrases in spoken language and convert them to a machine-readable format. Speaking produces acoustic waves, which are converted into **phonemes** (the basic units of sound). *I saw a van* and *eyes awe of an* produce nearly the same sounds, so acoustics alone cannot choose between them; only one is plausible English, and the language model selects it. The same knowledge helps the system predict the next sound or word even when part of the audio is missed.

**Why next-word prediction matters more broadly.** Large language models are built by training them to predict upcoming words, so the simple idea of next-word prediction underlies modern language technology as well.

<details className="alert alert--success">
<summary>From Previous Question Papers</summary>

**Questions**

1. Identify the type of NLP application (text categorization, language modelling, or named entity recognition) for "look-ahead" typing, where the user is prompted with the next few words to type in an email. *(Jan 2024 Mid-sem Regular Q1a)*

**Answers**

1. Language modelling: suggesting the next few words requires predicting the most probable continuation of the words typed so far. (In the same question, spam filtering and sentiment analysis are text categorization, and classifying entities into predefined labels is named entity recognition.)

</details>

Language models therefore serve as a shared component across many otherwise different systems: wherever word sequences must be ranked by naturalness, the model's probabilities make the choice.

<details className="alert alert--info">
<summary>Test Your Understanding</summary>

**Questions**

1. What are the two things a language model can compute, and how does the first lead to the second?
2. A user types "Their are two midterms". Every word is in the dictionary. How does a language model detect the error, and what would it suggest?

**Answers**

1. A language model computes the probability of the next word given the preceding words, $P(w_n \mid w_1, \dots, w_{n-1})$, and the probability of a whole sentence, $P(w_1, \dots, w_n)$. It scores (rather than generates) a whole sentence by predicting each word in turn given the words before it and multiplying those next-word probabilities.
2. The model judges the words in context rather than individually. *There are* is far more probable than *Their are* as a word sequence, so the low probability of *Their are* flags the error, and the model suggests replacing *Their* with *There*.

</details>

## From the Chain Rule to N-gram Models

Scoring a sentence directly is hopeless, because almost every sentence is new and cannot be counted as a whole. The chain rule of probability solves the decomposition problem exactly, turning a sentence's probability into a product of next-word predictions. Those predictions, however, are conditioned on ever-longer histories that a corpus cannot supply. The Markov assumption trades a little accuracy for feasibility by keeping only the last few words of history, which produces the family of n-gram models.

### The Chain Rule

Conditional probability relates the probability of two events occurring together to the probability of one of them:

$$P(B \mid A) = \frac{P(A,B)}{P(A)} \quad\Longrightarrow\quad P(A,B) = P(A)\,P(B \mid A)$$

The same identity can be rearranged into Bayes' rule, $P(B \mid A) = \dfrac{P(A \mid B)\,P(B)}{P(A)}$, which turns "result given evidence" into "evidence given result". The chain rule itself needs only the conditional-probability definition.

Applying the definition repeatedly extends it to any number of variables:

$$P(A,B,C,D) = P(A)\,P(B \mid A)\,P(C \mid A,B)\,P(D \mid A,B,C)$$

$$P(x_1,\dots,x_n) = P(x_1)\,P(x_2 \mid x_1)\,P(x_3 \mid x_1,x_2)\cdots P(x_n \mid x_1,\dots,x_{n-1})$$

Applied to the words of a sentence, this is the **chain rule for a sentence**, where $w_1^{k-1}$ denotes all the words from $w_1$ up to $w_{k-1}$:

$$P(w_1 w_2 \dots w_n) = \prod_{k=1}^{n} P(w_k \mid w_1^{k-1})$$

Each word contributes one factor, conditioned on every word before it. For the sentence *its water is so transparent*:

$$
\begin{aligned}
P(\text{its water is so transparent}) = {} & P(\text{its}) \times P(\text{water} \mid \text{its}) \times P(\text{is} \mid \text{its water}) \\
& \times P(\text{so} \mid \text{its water is}) \times P(\text{transparent} \mid \text{its water is so})
\end{aligned}
$$

Each conditional factor is estimated by counting: the count of the whole sequence divided by the count of its history. For example,

$$P(\text{transparent} \mid \text{its water is so}) = \frac{\#(\text{its water is so transparent})}{\#(\text{its water is so})}$$

The first factor, $P(\text{its})$, has no preceding words, so it is the count of *its* divided by the total number of words. At this stage nothing has been approximated: the chain rule is exact.

### Why the Full History Cannot Be Estimated

The chain rule asks for the probability of a word given its entire history, and that history grows by one word at every step. Two problems make this impossible in practice.

- **Long histories never repeat:** language is creative and new sentences are invented constantly. Even the whole web may never contain *its water is so transparent*, giving a count of $0$ on top; the history *its water is so* may also be unseen, making the denominator $0$ as well.
- **There is nowhere to store the counts:** with a vocabulary of $|V| = 50{,}000$ word types there are $50{,}000^5 \approx 3.1 \times 10^{23}$ possible 5-word sequences, whereas a billion-word corpus contains at most about $10^9$ n-grams. Most possible sequences therefore receive a count of zero.

The practical question becomes how far back the history should reach: three words, four, or forty?

:::tip[Think It Through]
**Prompt:** Why does the estimation problem get worse, not better, as the history being conditioned on gets longer?

**Answer:** Each extra word of history multiplies the number of possible histories by roughly the vocabulary size $|V|$, while the amount of training text stays the same. Any specific long history therefore appears fewer and fewer times in the corpus (often never), so the counts become zero and the probability cannot be estimated.
:::

:::tip[Think It Through]
**Prompt:** If conditioning on the full history is hopeless, what could be done to the history so that the counts become usable?

**Answer:** Use only a short trailing window of the most recent words as the history for predicting the next word. Short histories recur often in a corpus, so their counts are reliable. This is the Markov assumption.
:::

### The Markov Assumption

The **Markov assumption**, named after Andrei Markov, limits the history to a fixed number of words. Instead of conditioning on the whole history, a word is predicted from only the last one or two words:

$$P(\text{the} \mid \text{its water is so transparent that}) \approx P(\text{the} \mid \text{that}) \quad \text{or} \quad \approx P(\text{the} \mid \text{transparent that})$$

In general, only the last $k$ words are kept, which approximates each component of the chain-rule product:

$$P(w_i \mid w_1 \dots w_{i-1}) \approx P(w_i \mid w_{i-k} \dots w_{i-1}) \qquad\Rightarrow\qquad P(w_1 w_2 \dots w_n) \approx \prod_i P(w_i \mid w_{i-k} \dots w_{i-1})$$

The assumption is like a job application: a candidate's chances depend on recent work, such as the current company or the last five years of experience, not on records going back to first standard, school, and college. In the same way, the next word depends mostly on the words just before it. A board game such as Snakes and Ladders follows the same principle, because the next square depends only on the current square and the dice, never on the route taken to reach it. This simplifying assumption is what makes language modelling computationally feasible.

#### What Is an N-gram?

An **n-gram** is a sequence of $n$ consecutive tokens (words). In *its water is*, the word *water* is a 1-gram (**unigram**), *its water* is a 2-gram (**bigram**), and *its water is* is a 3-gram (**trigram**). The term is also used, somewhat ambiguously, for the probabilistic model that predicts a word from the $n-1$ words before it, that is, a model using a trailing window of $n-1$ words of history.

### Unigram, Bigram, and Trigram Models

An n-gram model looks at a window of $n$ words: the word being predicted plus the $n-1$ words before it.

| Model | Words of history | Approximation |
| --- | --- | --- |
| Unigram ($N=1$) | $0$ | $P(w_1 \dots w_n) \approx \prod_i P(w_i)$ |
| Bigram ($N=2$) | $1$ | $P(w_i \mid w_1 \dots w_{i-1}) \approx P(w_i \mid w_{i-1})$ |
| Trigram ($N=3$) | $2$ | $P(w_i \mid w_1 \dots w_{i-1}) \approx P(w_i \mid w_{i-2}, w_{i-1})$ |

For the sentence *I want to eat healthy food*, the unigram model multiplies each word's individual probability, ignoring all neighbours:

$$P(\text{I want to eat healthy food}) \approx P(\text{I})\,P(\text{want})\,P(\text{to})\,P(\text{eat})\,P(\text{healthy})\,P(\text{food})$$

The bigram model conditions each word on the single word before it:

$$
\begin{aligned}
P(\text{I want to eat healthy food}) \approx {} & P(\text{I} \mid \langle s\rangle)\,P(\text{want} \mid \text{I})\,P(\text{to} \mid \text{want})\,P(\text{eat} \mid \text{to}) \\
& \times P(\text{healthy} \mid \text{eat})\,P(\text{food} \mid \text{healthy})\,P(\langle/s\rangle \mid \text{food})
\end{aligned}
$$

The unigram model is not very useful, while bigram and trigram models are the popular choices and are sufficient in many cases.

:::tip[Think It Through]
**Prompt:** Under a unigram model, compare $P(\text{I like food})$ with $P(\text{food like I})$. What does the comparison reveal about what a unigram model knows?

**Answer:** The two probabilities are identical, because each is just the product of the same individual word probabilities and multiplication ignores order. A unigram model knows which words are common but nothing about the order in which words combine, which is why it is not very useful as a language model.
:::

The bigram example uses two **boundary markers**:

- **Start marker `<s>`:** gives the first word a history, so $P(\text{I} \mid \langle s\rangle)$ means "how often does a sentence begin with *I*?"
- **End marker `</s>`:** lets the model state how likely the sentence is to stop at this point. Without it, the probabilities of all sentences of all lengths would not sum to $1$; instead there would be a separate probability distribution for each sentence length.

#### Do Trigram Models Need Start and End Markers?

Trigram models need the markers too, and the start needs more padding than a bigram. A trigram conditions on two previous words, so the first word is given two start pseudo-words, $P(\text{I} \mid \langle s\rangle\,\langle s\rangle)$, and the second word uses one marker plus one real word, $P(\text{want} \mid \langle s\rangle\,\text{I})$. The end marker still makes the model predict where the sentence stops, here $P(\langle/s\rangle \mid \text{healthy food})$. In general, larger n-gram models assume extra context to the left and right of the sentence, padding the start with $n-1$ start markers.

$$
\begin{aligned}
P(\text{I want to eat healthy food}) \approx {} & P(\text{I}\mid\langle s\rangle\langle s\rangle)\,P(\text{want}\mid\langle s\rangle\,\text{I})\,P(\text{to}\mid\text{I want})\,P(\text{eat}\mid\text{want to}) \\
& \times P(\text{healthy}\mid\text{to eat})\,P(\text{food}\mid\text{eat healthy})\,P(\langle/s\rangle\mid\text{healthy food})
\end{aligned}
$$

### Long-Distance Dependencies

The window can be extended to 4-grams and 5-grams, but in general an n-gram model is an insufficient model of language, because language has **long-distance dependencies**: a word can depend on another word far earlier in the sentence.

> "The **computer(s)** which I had just put into the machine room on the fifth floor **is (are)** crashing."

Whether the verb is *is* or *are* depends on whether the subject is *computer* or *computers*, more than a dozen words earlier. A model with a window that long would be far too complex.

:::tip[Think It Through]
**Prompt:** A bigram model predicts the verb in "…the machine room on the fifth floor ___ crashing". Which word does it condition on, and can it choose correctly between *is* and *are* if the subject is *computers*?

**Answer:** It conditions only on the previous word, *floor*. Because the subject is outside its window, it makes the same prediction whether the subject is *computer* or *computers*, so it is bound to be wrong for one of them and can be right only by luck.
:::

Choosing $n$ is therefore a trade-off:

- **Smaller $n$ (bigram):** counts are plentiful and reliable and easy to compute, but one word of context can produce text that is locally fine and globally odd.
- **Larger $n$ (4-gram, 5-gram):** more context and more fluent output, but each longer window is rarer in the data, so counts become sparse, with more zeros and more storage.

Despite these limitations, n-gram models still give useful answers and introduce the core ideas of language modelling.

<details className="alert alert--success">
<summary>From Previous Question Papers</summary>

**Questions**

1. A product team is building a smart email typing assistant. One engineer suggests a simple bigram model; another recommends a neural language model. Justify why a neural language model is better than the bigram model for this task. *(2025–26 Mid-sem Regular Q2a; Mid-sem Regular (Dubai) Q2a)*

**Answers**

1. A bigram model conditions only on the single previous word, whereas a neural language model (built from word embeddings followed by an RNN, LSTM, or Transformer that predicts the next word) can capture long-range context. It also learns semantic similarity between words through embeddings and handles unseen or rare word combinations better than a count-based bigram model, which assigns them zero probability.

</details>

<details className="alert alert--info">
<summary>Test Your Understanding</summary>

**Questions**

1. Write the bigram approximation for $P(\text{its water is so transparent})$, including the boundary markers.
2. What does the Markov assumption gain, and what does it give up?

**Answers**

1. $P(\text{its} \mid \langle s\rangle)\,P(\text{water} \mid \text{its})\,P(\text{is} \mid \text{water})\,P(\text{so} \mid \text{is})\,P(\text{transparent} \mid \text{so})\,P(\langle/s\rangle \mid \text{transparent})$
2. It gains estimability: by conditioning on a short trailing window instead of the whole preceding history, it uses histories that recur often enough in a corpus for their counts to be meaningful, whereas a specific long history may never have occurred at all. The result is an approximation of the true conditional probability. It gives up long-range context: each prediction depends only on the local preceding words, so long-distance dependencies such as subject–verb agreement across a long clause cannot be captured.

</details>

## Estimating Bigram Probabilities with Maximum Likelihood

With the Markov assumption in place, every probability an n-gram model needs is a fraction of two counts: how often a short word sequence occurred, divided by how often its history occurred. This counting-and-dividing estimate is called the maximum likelihood estimate. Applied to a real corpus, it produces tables of probabilities that predict the next word, score whole sentences, and quietly absorb facts about grammar, the task, and even culture, while also revealing a serious weakness: many perfectly possible word pairs receive a probability of zero.

⚠️ **Emphasized by instructor:** When computing bigram probabilities by hand, identify the denominator for each factor first (the count of the history word) and then the numerator (the count of the history followed by the target word).

### The Maximum Likelihood Estimate

If *samosa* has been seen 100 times and was followed by *chai* 60 times, the natural estimate is $P(\text{chai} \mid \text{samosa}) = 0.6$. That relative frequency is the whole method.

The **maximum likelihood estimate (MLE)** of a bigram probability is

$$P(w_i \mid w_{i-1}) = \frac{\text{count}(w_{i-1}, w_i)}{\text{count}(w_{i-1})} = \frac{c(w_{i-1}, w_i)}{c(w_{i-1})}$$

The numerator counts how often the pair occurred, and the denominator counts how often the first word, the **history**, occurred. Strictly, the estimate divides by the total count of all bigrams beginning with $w_{i-1}$; that total equals the number of times $w_{i-1}$ appears with a word after it, which is why the unigram count of the history serves as the denominator. Because it divides an observed frequency by the frequency of its prefix, this ratio is also called a **relative frequency**.

The general n-gram version divides the count of the full n-gram by the count of its $(n-1)$-word prefix:

$$P(w_n \mid w_{n-N+1}^{\,n-1}) = \frac{c(w_{n-N+1}^{\,n-1}\, w_n)}{c(w_{n-N+1}^{\,n-1})}$$

The name comes from what the estimate achieves: among all the probabilities that could be assigned, counting and dividing is the choice that makes the observed training text as likely as possible. Likelihood reasons backwards from a result: given the outcome that was observed, which parameter value most probably produced it?

#### How Is the Likelihood Calculated and Maximized?

**Likelihood** answers the question: if the model's parameter had the value $p$, how probable would the data actually observed be?

Suppose the word *I* was followed by something three times: *am*, *am*, and *do*. To keep the example small, assume only these two words can follow *I*, and let $p = P(\text{am} \mid \text{I})$, so $P(\text{do} \mid \text{I}) = 1 - p$. Treating the three observations as independent, their joint probability is the product

$$L(p) = \underbrace{p}_{\text{am}} \times \underbrace{p}_{\text{am}} \times \underbrace{(1-p)}_{\text{do}} = p^2(1-p) = p^2 - p^3$$

Trying a few values shows that $L$ rises, peaks, and falls like a hill:

| $p$ | $L(p) = p^2(1-p)$ |
| --- | --- |
| $0.5$ | $0.125$ |
| $2/3 \approx 0.667$ | $\approx 0.148$ |
| $0.8$ | $0.128$ |

Maximum likelihood chooses the $p$ at the top of the hill. At the peak the curve is flat, so its slope (derivative) is zero:

$$\frac{dL}{dp} = 2p - 3p^2 = p(2 - 3p) = 0 \;\Rightarrow\; p = 0 \;\text{ or }\; p = \tfrac{2}{3}$$

The solution $p = 0$ gives $L = 0$ and would make the observed data impossible, so it is the bottom rather than the top. The maximum is at $p = 2/3$, exactly $c(\text{I am}) / c(\text{I})$. The intuitive "two out of three" is therefore the value that makes the training data most probable. In calculations, counting and dividing is all that is required; the derivation only explains the name.

### A Worked Example: The "I am Sam" Corpus

Consider a corpus of three sentences, each padded with boundary markers:

```text
<s> I am Sam </s>
<s> Sam I am </s>
<s> I do not like green eggs and ham </s>
```

Each probability is computed by first counting the history word (the denominator) and then counting how often the target word comes immediately after it (the numerator).

| Bigram | Counting | Value |
| --- | --- | --- |
| $P(\text{I} \mid \langle s\rangle)$ | *I* begins 2 of the 3 sentences | $2/3 \approx 0.67$ |
| $P(\text{Sam} \mid \langle s\rangle)$ | *Sam* begins 1 of the 3 sentences | $1/3 \approx 0.33$ |
| $P(\text{am} \mid \text{I})$ | *I* occurs 3 times and is followed by *am* twice | $2/3 \approx 0.67$ |
| $P(\text{do} \mid \text{I})$ | *I* is followed by *do* once | $1/3 \approx 0.33$ |
| $P(\langle/s\rangle \mid \text{Sam})$ | *Sam* occurs 2 times and ends a sentence once | $1/2 = 0.5$ |
| $P(\text{Sam} \mid \text{am})$ | *am* occurs 2 times and is followed by *Sam* once | $1/2 = 0.5$ |

A useful self-check is that the probabilities of all continuations of one history sum to $1$; after *I*, $2/3 + 1/3 = 1$.

:::tip[Think It Through]
**Prompt:** Using the bigram probabilities from the "I am Sam" corpus, compute $P(\langle s\rangle\ \text{I am Sam}\ \langle/s\rangle)$ as a fraction.

**Answer:** $P(\text{I} \mid \langle s\rangle)\,P(\text{am} \mid \text{I})\,P(\text{Sam} \mid \text{am})\,P(\langle/s\rangle \mid \text{Sam}) = \tfrac{2}{3} \times \tfrac{2}{3} \times \tfrac{1}{2} \times \tfrac{1}{2} = \tfrac{4}{36} = \tfrac{1}{9} \approx 0.111$.
:::

:::tip[Think It Through]
**Prompt:** For $P(\text{I} \mid \langle s\rangle)$, the denominator can be described as "the number of sentences", whereas the MLE formula says it is $c(w_{i-1})$. Why are these the same here?

**Answer:** Every sentence contains exactly one start marker, so $c(\langle s\rangle)$ equals the number of sentences. The estimate asks: out of all the start markers, how many are followed by *I*? Dividing by the number of sentences is therefore just $c(w_{i-1})$ when the history is `<s>`.
:::

### The Berkeley Restaurant Project Corpus

The **Berkeley Restaurant Project (BeRP)** was a dialogue system that answered users' questions about a database of restaurants in Berkeley, California. Its corpus of about 9,222 user queries provides a real, if small, example of bigram estimation. Typical queries include:

- *can you tell me about any good cantonese restaurants close by*
- *mid priced thai food is what i'm looking for*
- *i'm looking for a good place to eat breakfast*
- *when is caffe venezia open during the day*

#### Raw Bigram Counts

The first step is to count, for a selection of eight words, how often each column word follows each row word. The row is the previous word $w_{i-1}$ and the column is the next word $w_i$, so the cell in row *i* and column *want* records that *want* followed *i* 827 times.

![Raw bigram counts for the Berkeley Restaurant Project corpus](./attachments/NLP%20BeRP%20Raw%20Bigram%20Counts.png)
*Raw bigram counts for eight words of the Berkeley Restaurant Project corpus (row word followed by column word).*

Several patterns are visible in the counts:

- **Plausible continuations:** *lunch* follows *eat* 42 times, *to* 6 times ("I'm going to lunch"), and *want* 5 times ("I want lunch now").
- **Order matters:** *to spend* occurs 211 times, but *spend to* only once, so bigram counts are not symmetric.
- **Prediction:** the largest count in a row identifies the most probable next word. After *want* the prediction is *to* (608), and after *i* it is *want* (827).
- **Many zeros:** a large share of cells are zero, which will cause problems once probabilities are multiplied.

#### From Counts to Probabilities

The second step divides each row by the unigram count of its row word, giving MLE bigram probabilities. The unigram counts are i = 2533, want = 927, to = 2417, eat = 746, chinese = 158, food = 1093, lunch = 341, and spend = 278. For example:

$$P(\text{want} \mid \text{i}) = \frac{827}{2533} = 0.33 \qquad P(\text{to} \mid \text{want}) = \frac{608}{927} = 0.66 \qquad P(\text{eat} \mid \text{to}) = \frac{686}{2417} = 0.28$$

![MLE bigram probabilities for the Berkeley Restaurant Project corpus](./attachments/NLP%20BeRP%20Raw%20Bigram%20Probabilities.png)
*Unigram counts (top), sample calculations, and the resulting MLE bigram probabilities, with zero probabilities in blue.*

:::tip[Think It Through]
**Prompt:** Using the bigram probability table and $P(\text{i} \mid \langle s\rangle) = 0.25$, compute the probability that a sentence begins with *i want to eat*, that is $P(\text{i} \mid \langle s\rangle)\,P(\text{want} \mid \text{i})\,P(\text{to} \mid \text{want})\,P(\text{eat} \mid \text{to})$ (no end marker, since only the start of a sentence is being scored).

**Answer:** $0.25 \times 0.33 \times 0.66 \times 0.28 \approx 0.0152$.
:::

#### Scoring a Sentence

A whole sentence is scored by multiplying its bigram probabilities, including the start and end factors. Some words in the sentence below, such as *english*, are not among the eight table words, so their probabilities are given separately: $P(\text{i} \mid \langle s\rangle) = 0.25$, $P(\text{english} \mid \text{want}) = 0.0011$, $P(\text{food} \mid \text{english}) = 0.5$, and $P(\langle/s\rangle \mid \text{food}) = 0.68$.

$$
\begin{aligned}
P(\langle s\rangle\ \text{i want english food}\ \langle/s\rangle) &= P(\text{i} \mid \langle s\rangle)\,P(\text{want} \mid \text{i})\,P(\text{english} \mid \text{want})\,P(\text{food} \mid \text{english})\,P(\langle/s\rangle \mid \text{food}) \\
&= 0.25 \times 0.33 \times 0.0011 \times 0.5 \times 0.68 \approx 0.000031
\end{aligned}
$$

🎯 **Exam hint:** N-gram language modelling is examined in the mid-semester exam. The count or probability tables do not need to be memorized, because the question provides the data. A typical question asks for the probability of certain words or of a whole sentence, computed from the given counts or probabilities.

#### What Kinds of Knowledge Do the Probabilities Capture?

The BeRP estimates include $P(\text{english} \mid \text{want}) = 0.0011$, $P(\text{chinese} \mid \text{want}) = 0.0065$, $P(\text{to} \mid \text{want}) = 0.66$, $P(\text{eat} \mid \text{to}) = 0.28$, $P(\text{food} \mid \text{to}) = 0$, $P(\text{want} \mid \text{spend}) = 0$, and $P(\text{i} \mid \langle s\rangle) = 0.25$. Without being taught anything, the model has absorbed several kinds of knowledge from the counts:

- **Syntax:** *to* is usually followed by a verb, so $P(\text{eat} \mid \text{to})$ is high while $P(\text{food} \mid \text{to}) = 0$; *want* is usually followed by *to*.
- **The task:** a personal-assistant corpus contains many requests beginning with *I*, giving $P(\text{i} \mid \langle s\rangle) = 0.25$.
- **Culture:** these users ask about Chinese food more often than English food ($0.0065$ versus $0.0011$).

Some of what the counts capture is simply a property of this particular dataset rather than of English in general.

:::tip[Think It Through]
**Prompt:** $P(\text{food} \mid \text{to}) = 0$ in the BeRP corpus. Is *to food* genuinely impossible in English, and what happens to the probability of a test sentence that contains it?

**Answer:** It is not impossible; phrases such as "access to food" or "close to food stalls" are ordinary English, and the pair simply never occurred in this corpus. Because a sentence's probability is a product of its bigram probabilities, the single zero factor makes the probability of the whole test sentence zero. This is a fundamental weakness of plain MLE estimation, which treats "never seen" as "impossible".
:::

### Beyond N-grams: Which Words Matter?

N-gram models have no notion of which earlier words are important for a prediction; they simply use the last $n-1$ words. Modern large language models address this with the **attention mechanism**, introduced in the paper *Attention Is All You Need*, which lets a model learn which words in the context matter most. The progression ran from n-grams to context windows to attention.

<details className="alert alert--success">
<summary>From Previous Question Papers</summary>

**Questions**

1. A machine translation system must choose between *I gave a book* and *I book gave a*. Given unigram counts `<s>` = 4, I = 2, gave = 2, a = 3, book = 2, and bigram counts $c(\langle s\rangle, \text{I}) = 1$, $c(\text{I}, \text{gave}) = 1$, $c(\text{I}, \text{a}) = 1$, $c(\text{gave}, \text{a}) = 1$, $c(\text{a}, \text{book}) = 2$, $c(\text{book}, \langle/s\rangle) = 1$ (all others $0$): (i) compute the unigram probabilities of both sentences and say which is more likely; (ii) compute their bigram probabilities and say which is more likely. *(Jan 2024 Mid-sem Regular Q2a)*
2. Training set: "The Arabian knights", "These are the fairy tales of the east", "The stories of the Arabian knights are translated in many languages". Using the bigram model, compute the probability of "The Arabian knights are the fairy tales of the east", including start and end symbols. *(Sample Questions & Answers, Language Model Q1)*
3. A text-completion system is trained on: "machine learning improves prediction", "machine learning improves accuracy", "deep learning improves prediction", "machine learning enables automation", "deep learning enables prediction". (a) List all trigrams with their frequencies. (b) Compute the MLE trigram probabilities $P(\text{prediction} \mid \text{learning, improves})$, $P(\text{accuracy} \mid \text{learning, improves})$, and $P(\text{automation} \mid \text{learning, enables})$. (c) If the user types "machine learning improves", which word is predicted next? *(2025–26 Mid-sem Makeup Q4a–c)*

**Answers**

1. (i) Dividing each word's count by the total of all the given counts ($13$, including `<s>`, as in the answer key), $P(\text{I gave a book}) = \tfrac{2}{13} \cdot \tfrac{2}{13} \cdot \tfrac{3}{13} \cdot \tfrac{2}{13} = 24/13^4 \approx 8.4 \times 10^{-4}$, and *I book gave a* has exactly the same value, so the unigram model cannot choose between them because it ignores word order. (ii) $P(\text{I gave a book}) = P(\text{I} \mid \langle s\rangle)\,P(\text{gave} \mid \text{I})\,P(\text{a} \mid \text{gave})\,P(\text{book} \mid \text{a})\,P(\langle/s\rangle \mid \text{book}) = \tfrac{1}{4} \cdot \tfrac{1}{2} \cdot \tfrac{1}{2} \cdot \tfrac{2}{3} \cdot \tfrac{1}{2} = \tfrac{1}{48}$. *I book gave a* contains unseen bigrams such as $P(\text{book} \mid \text{I}) = 0/2$, so its probability is $0$, and *I gave a book* is chosen.
2. Counting case-sensitively (*The* and *the* are different words): $P(\text{The} \mid \langle s\rangle) = 2/3$, $P(\text{Arabian} \mid \text{The}) = 1/2$, $P(\text{knights} \mid \text{Arabian}) = 2/2$, $P(\text{are} \mid \text{knights}) = 1/2$, $P(\text{the} \mid \text{are}) = 1/2$, $P(\text{fairy} \mid \text{the}) = 1/3$, $P(\text{tales} \mid \text{fairy}) = 1$, $P(\text{of} \mid \text{tales}) = 1$, $P(\text{the} \mid \text{of}) = 2/2$, $P(\text{east} \mid \text{the}) = 1/3$, and $P(\langle/s\rangle \mid \text{east}) = 1$. The product is $1/108 \approx 0.00926$. (The provided key uses $P(\text{the} \mid \text{of}) = 2/3$ and obtains $1/162$, but both occurrences of *of* are followed by *the*, so that factor is $1$; the key also omits the end factor, which equals $1$ here.)
3. (a) *machine learning improves* = 2, *learning improves prediction* = 2, and *learning improves accuracy*, *deep learning improves*, *machine learning enables*, *learning enables automation*, *deep learning enables*, *learning enables prediction* = 1 each. (b) $2/3 \approx 0.667$, $1/3 \approx 0.333$, and $1/2 = 0.5$. (c) A trigram model uses only the last two words, *learning improves*, and predicts *prediction* because $2/3 > 1/3$.

</details>

<details className="alert alert--info">
<summary>Test Your Understanding</summary>

**Questions**

1. Using the BeRP raw bigram counts and unigram counts, compute $P(\text{lunch} \mid \text{eat})$ and $P(\text{spend} \mid \text{to})$.
2. Given the corpus `<s> I like tea </s>`, `<s> I like coffee </s>`, `<s> you like tea </s>`, compute the MLE bigram probability $P(\langle s\rangle\ \text{you like coffee}\ \langle/s\rangle)$. Why does this sentence receive a non-zero probability even though it never appears in the corpus?

**Answers**

1. $P(\text{lunch} \mid \text{eat}) = 42/746 \approx 0.056$ and $P(\text{spend} \mid \text{to}) = 211/2417 \approx 0.087$.
2. $P(\text{you} \mid \langle s\rangle) \cdot P(\text{like} \mid \text{you}) \cdot P(\text{coffee} \mid \text{like}) \cdot P(\langle/s\rangle \mid \text{coffee}) = \tfrac{1}{3} \cdot 1 \cdot \tfrac{1}{3} \cdot 1 = \tfrac{1}{9}$. Every factor is non-zero because each individual bigram (*`<s>` you*, *you like*, *like coffee*, *coffee `</s>`*) occurs somewhere in the corpus. Under the Markov assumption, the model needs only each short pair to have been seen, not the whole sentence, so it generalizes to new sentences built from familiar pairs.

</details>

## Practical Issues: Log Space and Web-Scale N-gram Counts

Turning counts into usable sentence scores raises two practical concerns. Multiplying many probabilities produces numbers too small for a computer to store, so real systems work with log probabilities instead. And good estimates need very large amounts of text, which is why large organizations have released n-gram counts computed over enormous corpora.

### Working in Log Space

Every probability is at most $1$, so the more factors are multiplied, the smaller the product becomes. Multiplying enough of them yields a number smaller than the smallest value a computer can represent, and the result silently becomes $0$. This is **numerical underflow**. For example, a product of probabilities of $0.01$ falls below the smallest normal 64-bit floating-point number after about 154 words. Underflow is not the same as division by zero: it is a product becoming too small to represent and being rounded to zero.

Language model probabilities are therefore stored and computed as **log probabilities**. The logarithm of a product is the sum of the logarithms:

$$\log(p_1 \times p_2 \times p_3 \times p_4) = \log p_1 + \log p_2 + \log p_3 + \log p_4$$

A sentence score accordingly becomes a sum:

$$\log P(W) = \sum_{i} \log P(w_i \mid w_{i-1})$$

Working in log space has two benefits:

- **No underflow:** a sum of moderate negative numbers remains representable, however long the sentence.
- **Speed:** adding is faster than multiplying.

Because the logarithm is an increasing function, the sentence with the higher log-score is always the more probable one, so sentences can be compared without converting back. If an actual probability is needed, it is recovered once at the end by exponentiating with the same base, for example $p_1 p_2 p_3 p_4 = \exp(\log p_1 + \log p_2 + \log p_3 + \log p_4)$ for natural logarithms. Any base works as long as it is used consistently; when no base is stated, $\log$ conventionally means the natural logarithm ($\ln$).

For the "I am Sam" sentence, using base $10$:

$$\log_{10}\tfrac{2}{3} + \log_{10}\tfrac{2}{3} + \log_{10}\tfrac{1}{2} + \log_{10}\tfrac{1}{2} = -0.176 - 0.176 - 0.301 - 0.301 = -0.954$$

$$10^{-0.954} \approx 0.111 = \tfrac{1}{9}$$

### The Google N-gram Release

In 2006, Google Research, which had been using word n-gram models in many research and development projects, publicly released its n-gram counts so that others could use them.

![Announcement of Google's public n-gram release](./attachments/NLP%20Google%20N-gram%20Release.png)
*Announcement of Google's public n-gram release, with the size of the corpus and the counts published.*

| Quantity | Value |
| --- | --- |
| Running words of text processed | $1{,}024{,}908{,}267{,}229$ (about $1$ trillion) |
| Five-word sequences published | $1{,}176{,}470{,}663$, keeping only those appearing at least $40$ times |
| Unique words | $13{,}588{,}391$ (about $13.6$ million), after discarding words appearing fewer than $200$ times |

A slice of the 5-gram data shows what the counts look like. Every entry below shares the three-word prefix *serve as the*, followed by a candidate fourth word and the number of times that sequence appeared:

| N-gram | Count |
| --- | --- |
| serve as the incoming | 92 |
| serve as the incubator | 99 |
| serve as the independent | 794 |
| serve as the index | 223 |
| serve as the indication | 72 |
| serve as the indicator | 120 |
| serve as the indicators | 45 |
| serve as the indispensable | 111 |
| serve as the indispensible | 40 |
| serve as the individual | 234 |

These counts are exactly the raw material for estimating $P(\text{next word} \mid \text{serve as the})$; the most frequent continuation is *independent* (794). Such large-scale text statistics form the foundation of statistical language modelling. *Indispensable* and the misspelling *indispensible* appear as separate entries because the counts treat every distinct string as a different word. The threshold of $40$ occurrences is an example of keeping only frequent n-grams, known as pruning.

<details className="alert alert--info">
<summary>Test Your Understanding</summary>

**Questions**

1. A bigram model gives a four-factor sentence the probabilities $0.5$, $0.2$, $0.25$, and $0.4$. Compute the sentence's $\log_{10}$ score and convert it back to a probability.
2. Two sentences have log-probabilities of $-12.3$ and $-9.8$ (same base). Which is more probable, and why can this be decided without converting back?

**Answers**

1. $\log_{10} 0.5 + \log_{10} 0.2 + \log_{10} 0.25 + \log_{10} 0.4 = -0.301 - 0.699 - 0.602 - 0.398 = -2$, which is $\log_{10}(0.5 \times 0.2 \times 0.25 \times 0.4) = \log_{10} 0.01$. Converting back must use the same base: $10^{-2} = 0.01$. (Computing $e^{-2} \approx 0.135$ would wrongly mix a base-10 log with the natural exponential.)
2. The sentence with log-probability $-9.8$ is more probable. The logarithm is an increasing function, so a higher (less negative) log-probability always corresponds to a higher probability.

</details>

## The Zero Problem and Laplace Smoothing

Maximum likelihood estimates fit the training corpus perfectly, including its accidental gaps. Any word sequence that never occurred in training receives probability zero, and a single zero factor makes an entire test sentence impossible. Smoothing repairs this by moving a little probability from events that were seen to events that were not. Laplace (add-one) smoothing is the simplest way to do this, and measuring its effect on a real corpus shows both why it works and why it is too crude for n-gram language models.

### Overfitting and Zeros

N-gram models predict well only if the test corpus looks like the training corpus, and in real life it often does not. Robust models must **generalize** beyond their training data. Sentences generated from an n-gram model trained on Shakespeare and from one trained on the Wall Street Journal share almost no phrases, even though both are English, so the training corpus should match the genre of the task: legal documents for translating legal text, or questions for a question-answering system.

One specific failure of generalization is **zeros**: word sequences that never occur in the training set but do occur in the test set.

| Training set | Test set |
| --- | --- |
| … denied the allegations | … denied the offer |
| … denied the reports | … denied the loan |
| … denied the claims | |
| … denied the request | |

A model trained only on the left column estimates

$$P(\text{offer} \mid \text{denied the}) = 0$$

even though *denied the offer* and *denied the loan* are perfectly good English.

Zeros cause three problems:

- **Zero test-set probability:** bigrams with zero probability make the probability of the whole test set zero, because one zero factor wipes out a product.
- **Underestimation:** the model underestimates the probability of word sequences that can genuinely occur, which hurts any application built on it.
- **Evaluation fails:** perplexity, the standard evaluation measure, divides by the test-set probability, so it cannot be computed when that probability is zero.

The general remedy is **smoothing**, also called **discounting**: shave off a little probability mass from events that were seen and give it to events that were not. Absence of evidence in the training text is not evidence of absence in the world.

### The Maximum Likelihood Estimate Revisited

The maximum likelihood estimate of a parameter of a model $M$ from a training set $T$ is the value that maximizes the likelihood of $T$ given $M$. Suppose *bagel* occurs 400 times in a corpus of one million words. The MLE of the probability that a random word from some other text is *bagel* is

$$\frac{400}{1{,}000{,}000} = 0.0004$$

This may be a poor estimate for another corpus, where *bagel* may be more or less common, but it is the estimate that makes it most likely that *bagel* occurs 400 times in a million-word corpus. That is the root of the zero problem: MLE fits the training data as closely as possible, so smoothing deliberately gives up some of that fit in exchange for better generalization.

### Laplace (Add-One) Smoothing

Laplace smoothing pretends that every word was seen one more time than it actually was: it simply adds one to all the counts before normalizing them into probabilities.

$$P_{\text{MLE}}(w_i \mid w_{i-1}) = \frac{c(w_{i-1}, w_i)}{c(w_{i-1})} \qquad\longrightarrow\qquad P_{\text{Add-1}}(w_i \mid w_{i-1}) = \frac{c(w_{i-1}, w_i) + 1}{c(w_{i-1}) + V}$$

Here $V$ is the **vocabulary size**, the total number of unique words (word types) in the corpus. Every possible next word now has a count of at least one, so no probability is zero. The same pattern applies to trigrams:

$$P_{\text{Add-1}}(w_i \mid w_{i-2}, w_{i-1}) = \frac{c(w_{i-2}, w_{i-1}, w_i) + 1}{c(w_{i-2}, w_{i-1}) + V}$$

⚠️ **Emphasized by instructor:** In add-one smoothing, the numerator gets $+1$ and the denominator gets $+V$.

#### Why Is V Added to the Denominator?

The MLE denominator $c(w_{i-1})$ is really the total of all counts in that history's row: the number of times $w_{i-1}$ was followed by anything. Dividing each cell by its row total makes the row's probabilities sum to $1$.

"Pretend every word was seen one more time" means, for a fixed history: **pretend that each word in the vocabulary followed this history one extra time.** Consider the history *I*, seen 3 times (followed by *am* twice and *do* once), with a vocabulary of $V = 5$ possible next words:

| Next word after *I* | am | do | Sam | like | `</s>` | Row total |
| --- | --- | --- | --- | --- | --- | --- |
| Real counts | 2 | 1 | 0 | 0 | 0 | $3 = c(\text{I})$ |
| MLE probability ($\div 3$) | $2/3$ | $1/3$ | $0$ | $0$ | $0$ | sums to $1$ |
| Counts after adding 1 to every cell | 3 | 2 | 1 | 1 | 1 | $8 = 3 + 5$ |
| Add-one probability ($\div 8$) | $3/8$ | $2/8$ | $1/8$ | $1/8$ | $1/8$ | sums to $1$ |

Each of the $V$ cells in the row gains one imaginary observation, which gives the numerator $c(w_{i-1}, w_i) + 1$. Because $V$ cells each gained one, the row total grows from $c(w_{i-1})$ to $c(w_{i-1}) + V$, and dividing by this new total re-normalizes the row:

$$P_{\text{Add-1}}(w_i \mid w_{i-1}) = \frac{\overbrace{c(w_{i-1}, w_i) + 1}^{\text{this cell plus its imaginary 1}}}{\underbrace{c(w_{i-1}) + V}_{\text{old row total plus } V \text{ imaginary 1s}}}$$

:::tip[Think It Through]
**Prompt:** What would go wrong if $1$ were added to every numerator but the denominator were left as $c(w_{i-1})$?

**Answer:** The row's probabilities would no longer sum to $1$, so they would not form a probability distribution. In the example above, dividing the new counts $3, 2, 1, 1, 1$ by the old total of $3$ gives a row sum of $8/3 \approx 2.67$. Because each of the $V$ cells gained one count, the denominator must grow by $V$ to re-normalize.
:::

:::tip[Think It Through]
**Prompt:** In the *denied the* training set, $c(\text{denied the}) = 4$. With $V = 10$ and add-one smoothing on trigrams, compute $P(\text{offer} \mid \text{denied the})$ and $P(\text{allegations} \mid \text{denied the})$, and compare the latter with its MLE value of $1/4$.

**Answer:** $P(\text{offer} \mid \text{denied the}) = \frac{0+1}{4+10} = \frac{1}{14}$ and $P(\text{allegations} \mid \text{denied the}) = \frac{1+1}{4+10} = \frac{1}{7} \approx 0.143$, down from $0.25$. It falls because the row must still sum to $1$: the probability given to the unseen words has to come from the seen ones. The six unseen words together now receive $6/14 \approx 0.43$, while the four seen words drop from a combined $1$ to $8/14 \approx 0.57$. Smoothing redistributes probability rather than creating it.
:::

### Add-One Smoothing on the Berkeley Restaurant Corpus

Applying add-one smoothing to the Berkeley Restaurant Project bigrams, with $V = 1446$ unique words, first adds one to every cell of the raw count table, so every former zero becomes a one.

![Add-one smoothed bigram counts for the Berkeley Restaurant Project corpus](./attachments/NLP%20BeRP%20Laplace%20Smoothed%20Counts.png)
*Add-one smoothed bigram counts for the Berkeley Restaurant Project; cells shown in blue were zero before smoothing.*

Each row is then divided by its new total, $c(w_{i-1}) + V$. The same $+1446$ is added to every row's denominator, giving $3979$ for *i*, $2373$ for *want*, and $3863$ for *to*.

| Bigram | MLE | Add-one |
| --- | --- | --- |
| $P(\text{want} \mid \text{i})$ | $827/2533 = 0.33$ | $828/3979 = 0.21$ |
| $P(\text{to} \mid \text{i})$ | $0/2533 = 0$ | $1/3979 = 0.00025$ |
| $P(\text{eat} \mid \text{i})$ | $9/2533 = 0.0036$ | $10/3979 = 0.0025$ |
| $P(\text{to} \mid \text{want})$ | $608/927 = 0.66$ | $609/2373 = 0.26$ |
| $P(\text{eat} \mid \text{to})$ | $686/2417 = 0.28$ | $687/3863 = 0.18$ |

![Add-one smoothed bigram probabilities for the Berkeley Restaurant Project corpus](./attachments/NLP%20BeRP%20Laplace%20Smoothed%20Probabilities.png)
*Add-one smoothed bigram probabilities; within each row, all previously zero cells (blue) receive the same small value $1/(c(w_{i-1}) + V)$.*

Two effects are visible. The zeros are gone, so a sentence containing *i to* no longer receives probability zero. But the frequent bigrams have been hit hard: $P(\text{to} \mid \text{want})$ fell from $0.66$ to $0.26$, even though *want to* is a strong habit of English.

:::tip[Think It Through]
**Prompt:** Given $c(\text{eat}, \text{lunch}) = 42$ and $c(\text{eat}) = 746$, compute $P_{\text{Add-1}}(\text{lunch} \mid \text{eat})$ with $V = 1446$ and compare it with the MLE value of $0.056$.

**Answer:** $\frac{42+1}{746+1446} = \frac{43}{2192} \approx 0.0196$, which rounds to the table value of $0.02$. That is almost three times smaller than the MLE value of $0.056$.
:::

:::tip[Think It Through]
**Prompt:** Adding just $1$ to a count of $608$ barely changes it. Why, then, did $P(\text{to} \mid \text{want})$ collapse from $0.66$ to $0.26$?

**Answer:** The unseen cells all receive a small probability, and because each row must sum to $1$, that probability is taken from the seen bigrams; with so many zero cells, the seen bigrams lose a great deal. Quantitatively, *want* was actually seen $927$ times, but add-one pretends it was followed $1446$ extra times, once by every vocabulary word. The denominator grows from $927$ to $2373$, so more than $60\%$ of the row total is imaginary, and every real count in the row is diluted by a factor of about $927/2373 \approx 0.39$. The larger $V$ is relative to $c(\text{history})$, the more add-one distorts that row.
:::

### Reconstituted Counts

Changes in probabilities such as $0.66 \to 0.26$ are hard to appreciate intuitively. A **reconstituted (adjusted) count** $c^*$ converts a smoothed probability back into the count that, divided by the original MLE denominator $c(w_{n-1})$, would give that smoothed probability. It allows smoothed values to be compared directly with the raw counts:

$$c^*(w_{n-1} w_n) = \frac{\left[c(w_{n-1} w_n) + 1\right] \times c(w_{n-1})}{c(w_{n-1}) + V} = P_{\text{Add-1}}(w_n \mid w_{n-1}) \times c(w_{n-1})$$

For the bigram *i want*:

$$c^*(\text{i, want}) = \frac{828 \times 2533}{2533 + 1446} = \frac{828 \times 2533}{3979} \approx 527$$

A bigram actually seen 827 times now behaves as if it had been seen only 527 times. The **discount** $d = c^*/c$ is the fraction of the observed count that survives; for *i want*, $d = 527/827 \approx 0.64$, so add-one erased about $36\%$ of a count observed 827 times.

![Raw and reconstituted bigram counts compared](./attachments/NLP%20BeRP%20Raw%20vs%20Reconstituted%20Counts.png)
*Raw bigram counts (top) compared with add-one reconstituted counts (bottom); former zeros are shown in blue.*

| Bigram | Raw count $c$ | Reconstituted $c^*$ |
| --- | --- | --- |
| i want | 827 | 527 |
| want to | 608 | 238 |
| to eat | 686 | 430 |
| to spend | 211 | 133 |
| i i | 5 | 3.8 |
| eat lunch | 42 | 15 |
| i to (previously 0) | 0 | 0.64 |
| chinese want (previously 0) | 0 | 0.098 |

Every seen count shrank because the large denominator divides everything down, and every zero became a small positive count, with all former zeros in a row sharing the same value.

:::tip[Think It Through]
**Prompt:** Compute $c^*(\text{want, to})$ from $c(\text{want, to}) = 608$, $c(\text{want}) = 927$, and $V = 1446$, and find its discount $d$. Why is $d$ for *want to* much worse than the $0.64$ for *i want*?

**Answer:** $c^* = \frac{609 \times 927}{2373} \approx 238$, so $d = 238/608 \approx 0.39$: add-one kept $39\%$ of the observed count and lost about $61\%$. For a large count the $+1$ barely matters, so $d \approx \frac{c(\text{history})}{c(\text{history}) + V}$. For *i*, $\frac{2533}{2533 + 1446} \approx 0.64$; for *want*, $\frac{927}{927 + 1446} \approx 0.39$. Because $V$ is the same for every row, it forms a much larger share of a rare history's row total, so the rarer the history, the more add-one damages its observed counts.
:::

### Add-One Is a Blunt Instrument

Because it adds one to everything indiscriminately, add-one smoothing does not work as it should for n-gram language models, and better methods are used for them instead. Add-one is still used to smooth other NLP models, such as those for **text classification**, and in domains where the number of zeros is not huge. It also serves as a useful baseline and introduces ideas shared by other smoothing algorithms.

:::tip[Think It Through]
**Prompt:** Add-one smoothing is acceptable only "where the number of zeros isn't huge". Why does the number of zeros decide whether it is acceptable?

**Answer:** Every zero cell receives an equal slice of probability, and all of that probability is taken from the seen cells. With many zeros, the observed events lose a large share of their probability; with few zeros, the loss is small and acceptable. N-gram tables are mostly zeros, whereas tasks such as text classification have relatively few.
:::

### Add-k Smoothing (Optional)

Add-k smoothing moves less probability mass from seen to unseen events by adding a fractional count $k$ (such as $0.5$ or $0.01$) instead of $1$:

$$P_{\text{Add-}k}(w_n \mid w_{n-1}) = \frac{c(w_{n-1} w_n) + k}{c(w_{n-1}) + kV}$$

The value of $k$ must be chosen, for example by optimizing it on a separate development set. Add-k is useful for some tasks, including text classification, but it still does not work well for language modelling.

<details className="alert alert--success">
<summary>From Previous Question Papers</summary>

**Questions**

1. A text-completion system is trained on `<s> deep learning </s>`, `<s> machine learning </s>`, and `<s> deep thought </s>`. Calculate the Laplace-smoothed probability of *learning* occurring after *deep*, assuming the vocabulary $V$ consists of all unique words in the corpus, including `<s>` and `</s>`. *(Feb 2026 End-sem Regular Q1 Part A)*
2. A weather prediction system is trained on `<s> sun hot </s>`, `<s> rain cold </s>`, and `<s> sun bright </s>`. Calculate the probability of *bright* occurring after *sun* (vocabulary including `<s>` and `</s>`). *(Mar 2026 End-sem Makeup Q1 Part A)*
3. A toy corpus has two sentences, "read a book" and "read a blog". (a) Calculate the MLE probability $P(\text{map} \mid \text{a})$ for the test sequence "read a map". What problem arises when calculating the total sentence probability? (b) Calculate $P_{\text{Laplace}}(\text{map} \mid \text{a})$ with vocabulary size $V = 5$ (read, a, book, blog, map). *(Dec 2025 Mid-sem Regular Q2)*
4. Using the trigram corpus "machine learning improves prediction", "machine learning improves accuracy", "deep learning improves prediction", "machine learning enables automation", "deep learning enables prediction", compute $P(\text{efficiency} \mid \text{learning, improves})$ with add-one smoothing and vocabulary size $V = 8$. *(2025–26 Mid-sem Makeup Q4d)*
5. A tea stall's training corpus is `<s> garam chai please </s>`, `<s> garam chai boss </s>`, and `<s> garam coffee boss </s>`, with vocabulary `{garam, chai, coffee, please, boss}` so $V = 5$. For the new order `<s> garam coffee please </s>`: (a) compute its unsmoothed bigram probability; (b) apply add-one smoothing with $V = 5$, showing every bigram probability and the final probability. *(Mid-sem Regular (Dubai) Q4a–b)*
6. Training corpus: "Akbar Birbal and Panchatantra are stories from India." and "The stories of the Akbar Birbal and Panchatantra are translated in many languages." Using a bigram model with add-one smoothing, including start and end symbols, compute the probability of "Akbar Birbal and Panchatantra are the stories from India translated in many languages." *(2023–24 Mid-sem Makeup Q2)*

**Answers**

1. $V = |\{\langle s\rangle, \text{deep}, \text{learning}, \text{machine}, \text{thought}, \langle/s\rangle\}| = 6$, $c(\text{deep}) = 2$, and $c(\text{deep learning}) = 1$, so $P = \frac{1+1}{2+6} = \frac{2}{8} = 0.25$.
2. The MLE estimate is $\frac{c(\text{sun bright})}{c(\text{sun})} = \frac{1}{2} = 0.5$. If Laplace smoothing is applied, $V = 7$ (`<s>`, sun, hot, rain, cold, bright, `</s>`) and $P = \frac{1+1}{2+7} = \frac{2}{9} \approx 0.222$. (The provided key states the Laplace value as $1/9$, which is incorrect.)
3. (a) $P(\text{map} \mid \text{a}) = 0/2 = 0$; the whole sentence probability becomes $0$, which is the zero-count (data sparsity) problem. (b) $\frac{0+1}{2+5} = \frac{1}{7} \approx 0.143$.
4. $\frac{0+1}{c(\text{learning improves}) + V} = \frac{0+1}{3+8} = \frac{1}{11} \approx 0.0909$.
5. (a) $P(\text{garam} \mid \langle s\rangle) = 3/3$, $P(\text{coffee} \mid \text{garam}) = 1/3$, $P(\text{please} \mid \text{coffee}) = 0/1$, and $P(\langle/s\rangle \mid \text{please}) = 1/1$, so the probability is $0$ because *coffee please* is unseen. (b) $\frac{3+1}{3+5} \cdot \frac{1+1}{3+5} \cdot \frac{0+1}{1+5} \cdot \frac{1+1}{1+5} = \frac{4}{8} \cdot \frac{2}{8} \cdot \frac{1}{6} \cdot \frac{2}{6} = \frac{1}{144} \approx 0.00694$.
6. Assuming lowercasing, no punctuation, and $V = 15$ (14 word types plus `</s>`): histories seen twice (`<s>`, akbar, birbal, and, panchatantra, are, the, stories) have denominator $2 + V$, and histories seen once (from, india, translated, in, many, languages) have denominator $1 + V$. The factors are akbar\|`<s>` $= 2/(2+V)$; birbal\|akbar, and\|birbal, panchatantra\|and, are\|panchatantra $= 3/(2+V)$ each; the\|are (unseen) $= 1/(2+V)$; stories\|the and from\|stories $= 2/(2+V)$ each; india\|from, in\|translated, many\|in, languages\|many, and `</s>`\|languages $= 2/(1+V)$ each; translated\|india (unseen) $= 1/(1+V)$. The product is $\frac{20736}{(2+V)^8 (1+V)^6} \approx 1.77 \times 10^{-13}$ for $V = 15$ (or $\approx 4.24 \times 10^{-13}$ for $V = 14$).

Papers differ on whether $V$ includes the boundary markers, so the value of $V$ stated in the question should be used; when it is not stated, the assumption should be written down.

</details>

<details className="alert alert--info">
<summary>Test Your Understanding</summary>

**Questions**

1. Given the corpus `<s> I like tea </s>`, `<s> I like coffee </s>`, `<s> you like tea </s>` and $V = 6$ (I, you, like, tea, coffee, `</s>`), compute $P_{\text{Add-1}}(\text{tea} \mid \text{like})$ and $P_{\text{Add-1}}(\text{coffee} \mid \text{like})$, then the reconstituted count $c^*(\text{like, tea})$ and its discount $d$.
2. Why is add-one smoothing called a blunt instrument, and where is it still used?

**Answers**

1. $c(\text{like}) = 3$, so $P_{\text{Add-1}}(\text{tea} \mid \text{like}) = \frac{2+1}{3+6} = \frac{1}{3}$ and $P_{\text{Add-1}}(\text{coffee} \mid \text{like}) = \frac{1+1}{3+6} = \frac{2}{9}$. $c^*(\text{like, tea}) = \frac{(2+1) \times 3}{3+6} = 1$, so $d = 1/2$: add-one halved the observed count.
2. It pretends every possible pair was seen one extra time, seen and unseen alike. This lifts the unseen bigrams off zero, but at the expense of the observed bigrams, whose probabilities drop sharply; the damage is greatest for rare histories, where $V$ dominates the denominator. It is therefore not used for n-gram language models, but it is still used for text classification and in other domains where the number of zeros is not huge.

</details>

## Backoff and Interpolation

Add-one smoothing invents counts for unseen events. Backoff and interpolation take a different route: when a long n-gram has little or no evidence, they borrow evidence from shorter n-grams that the model has seen. If the trigram *eat Chinese food* never occurred, the bigram *Chinese food* and the unigram *food* still carry useful information, and conditioning on less context helps the model generalize for contexts it has not learned much about.

### Backoff Versus Interpolation

There are two ways to draw on lower-order n-grams:

- **Backoff:** use the trigram if there is good evidence for it; otherwise use the bigram; otherwise use the unigram. The most specific model is consulted first, and the model falls back to a shorter one only when the longer one has nothing to offer.
- **Interpolation:** always mix the unigram, bigram, and trigram estimates together, whether or not the trigram was seen.

Interpolation works better than backoff.

```mermaid
flowchart LR
    subgraph Backoff["Backoff: ask in turn"]
        T1["Trigram seen?"] -- yes --> U1["use trigram"]
        T1 -- no --> B1["Bigram seen?"]
        B1 -- yes --> U2["use bigram"]
        B1 -- no --> U3["use unigram"]
    end
    subgraph Interp["Interpolation: always blend"]
        T2["λ1 × trigram"] --> S["sum = P̂"]
        B2["λ2 × bigram"] --> S
        G2["λ3 × unigram"] --> S
    end
```

*Backoff consults one model at a time and stops at the first with evidence; interpolation always combines all three.*

### Simple Linear Interpolation

In **simple linear interpolation**, the trigram estimate is replaced by a weighted combination of the trigram, bigram, and unigram probabilities:

$$\hat{P}(w_n \mid w_{n-2} w_{n-1}) = \lambda_1 P(w_n \mid w_{n-2} w_{n-1}) + \lambda_2 P(w_n \mid w_{n-1}) + \lambda_3 P(w_n), \qquad \sum_i \lambda_i = 1$$

Each **lambda** ($\lambda$) is the weight, or importance, given to one n-gram order; here $\lambda_1$ weights the trigram, $\lambda_2$ the bigram, and $\lambda_3$ the unigram. In simple interpolation the lambdas are constants, the same for every context. Different sources number the lambdas differently (some use $\lambda_1$ for the unigram), so each weight must be matched to the order stated in the problem.

For example, suppose *eat Chinese food* is unseen, so the trigram estimate is $0$, while $P(\text{food} \mid \text{Chinese}) = 0.5$ and $P(\text{food}) = 0.01$. With weights $0.7$, $0.2$, and $0.1$ for the trigram, bigram, and unigram:

$$\hat{P}(\text{food} \mid \text{eat Chinese}) = 0.7(0) + 0.2(0.5) + 0.1(0.01) = 0 + 0.1 + 0.001 = 0.101$$

The interpolated estimate is never zero as long as the unigram probability is non-zero.

:::tip[Think It Through]
**Prompt:** $P(\text{food} \mid \text{priced thai})$ is unseen ($0$), $P(\text{food} \mid \text{thai}) = 0.4$, and $P(\text{food}) = 0.05$. With trigram, bigram, and unigram weights of $0.6$, $0.3$, and $0.1$, compute the interpolated estimate. What would simple backoff give instead?

**Answer:** Interpolation gives $0.6(0) + 0.3(0.4) + 0.1(0.05) = 0.12 + 0.005 = 0.125$. Simple backoff skips the unseen trigram and uses the bigram, giving $0.4$.
:::

#### Why Must the Lambdas Sum to One?

Each model being mixed is a probability distribution over the next word: for a fixed context, its probabilities over all vocabulary words sum to $1$. Summing the interpolated estimate over all words therefore gives

$$\sum_{w} \hat{P}(w) = \lambda_1 \underbrace{\sum_w P_{\text{tri}}(w \mid \cdot)}_{=1} + \lambda_2 \underbrace{\sum_w P_{\text{bi}}(w \mid \cdot)}_{=1} + \lambda_3 \underbrace{\sum_w P_{\text{uni}}(w)}_{=1} = \lambda_1 + \lambda_2 + \lambda_3$$

The blended values form a valid probability distribution only if $\lambda_1 + \lambda_2 + \lambda_3 = 1$. Consider a context after which only *food* or *rice* can follow:

| Next word | Trigram | Bigram | Unigram |
| --- | --- | --- | --- |
| food | $0.9$ | $0.8$ | $0.7$ |
| rice | $0.1$ | $0.2$ | $0.3$ |
| Row sum | $1$ | $1$ | $1$ |

With weights $0.5$, $0.3$, $0.2$ (summing to $1$), $\hat{P}(\text{food}) = 0.83$ and $\hat{P}(\text{rice}) = 0.17$, which sum to $1$. With weights $0.75$, $0.45$, $0.3$ (summing to $1.5$), $\hat{P}(\text{food}) = 1.245$, a "probability" greater than $1$, and the two values sum to $1.5$. Weights summing to $1$ make the interpolated value a **weighted average** of the three estimates, so it always lies between the smallest and largest of them.

:::tip[Think It Through]
**Prompt:** Why must the lambdas sum to $1$, and what would go wrong if they summed to $1.5$?

**Answer:** Each component model's probabilities over the vocabulary sum to $1$, so the interpolated probabilities sum to $\lambda_1 + \lambda_2 + \lambda_3$. Only when the weights sum to $1$ is the result a valid probability distribution (a weighted average of the three estimates). With weights summing to $1.5$, the probabilities over the vocabulary would sum to $1.5$, and individual values could even exceed $1$.
:::

### Context-Conditioned Lambdas

In a more refined version of interpolation, the weights depend on the preceding two-word context instead of being constant:

$$\hat{P}(w_n \mid w_{n-2} w_{n-1}) = \lambda_1(w_{n-2}^{n-1})\, P(w_n \mid w_{n-2} w_{n-1}) + \lambda_2(w_{n-2}^{n-1})\, P(w_n \mid w_{n-1}) + \lambda_3(w_{n-2}^{n-1})\, P(w_n)$$

The weights express confidence based on the volume of data behind each estimate:

- **Frequent history:** if the two-word history appears thousands of times in the training corpus, its trigram estimate is statistically reliable, so the trigram weight $\lambda_1$ is set high.
- **Rare history:** if the history appears only once or twice, the trigram estimate is noisy, so $\lambda_1$ is lowered and weight shifts towards $\lambda_2$ and $\lambda_3$.

Equivalently, when a particular bigram has accurate counts, the trigrams built on that bigram are more trustworthy and can be given more weight.

:::tip[Think It Through]
**Prompt:** The history *priced thai* appears 5,000 times in training, while *priced indian* appears twice. In context-conditioned interpolation, which history should get the higher trigram weight $\lambda_1$, and why?

**Answer:** *Priced thai* should get the higher $\lambda_1$. Because it appears far more often, its trigram estimate is statistically reliable and deserves more trust; with only two occurrences, the *priced indian* trigram estimate is noisy, so its weight shifts to the bigram and unigram.
:::

### Setting the Lambdas with a Held-Out Corpus

The lambdas, both simple and context-conditioned, are learned from a **held-out corpus**: additional training data that is held out from the data used to compute the n-gram counts. The data is divided into three parts:

```mermaid
flowchart LR
    A["Training data<br/>→ compute n-gram probabilities"] --> B["Held-out data<br/>→ choose the λs"] --> C["Test data<br/>→ final evaluation only"]
```

The procedure has two steps:

1. Fix the n-gram probabilities computed on the training data.
2. Search for the lambdas that give the largest probability to the held-out set, written in log form as

$$\log P(w_1 \dots w_n \mid M(\lambda_1 \dots \lambda_k)) = \sum_i \log P_{M(\lambda_1 \dots \lambda_k)}(w_i \mid w_{i-1})$$

Here $M(\lambda_1 \dots \lambda_k)$ denotes the interpolated model with those weights. One standard method for finding the optimal lambdas is the **EM algorithm**, an iterative learning algorithm that converges on locally optimal values. The held-out data stands in for unseen text, but it is not the test set; the test set remains untouched until the final evaluation.

![Training, held-out, and test data used to tune interpolation weights](./attachments/NLP%20Setting%20Interpolation%20Lambdas.png)
*Lambdas are chosen to maximize the log-probability of held-out data, separate from both the training and test data.*

:::tip[Think It Through]
**Prompt:** Why not choose the lambdas to maximize the probability of the training data itself?

**Answer:** On the training data, the trigram MLE is already the best possible fit, and the training data contains no unseen trigrams. Maximizing training probability would therefore put all the weight on the trigram ($\lambda_1 = 1$, $\lambda_2 = \lambda_3 = 0$), which is no interpolation at all, and the zeros would return as soon as the model meets new text. The held-out set contains n-grams the model has never seen, just like real new text, so tuning on it rewards giving some weight to the bigram and unigram.
:::

<details className="alert alert--success">
<summary>From Previous Question Papers</summary>

**Questions**

1. A query-completion model has unigram $P(\text{food}) = 0.05$; bigrams $P(\text{food} \mid \text{thai}) = 0.40$ and $P(\text{food} \mid \text{indian}) = 0.30$; trigrams $P(\text{food} \mid \text{priced thai}) = 0.60$ and $P(\text{food} \mid \text{priced indian}) = 0$ (unseen). The models are linearly interpolated with $\lambda_1 = 0.1$ (unigram), $\lambda_2 = 0.3$ (bigram), and $\lambda_3 = 0.6$ (trigram). (a) Compute the interpolated probability of *food* after *priced thai*. (b) Compute $\hat{P}(\text{food} \mid \text{priced indian})$ and state what interpolation achieved. (c) What would simple backoff give for $P(\text{food} \mid \text{priced indian})$? *(2025–26 Mid-sem Regular Q4)*
2. Students write plays in the style of Shakespeare, which are scored automatically by a trigram model trained on all of Shakespeare's plays. Most sentences in the students' plays score $0$ because the data is not enough. What options are available to still score the plays automatically? *(Sample Questions & Answers, Language Model Q2)*

**Answers**

1. (a) $0.1(0.05) + 0.3(0.40) + 0.6(0.60) = 0.005 + 0.12 + 0.36 = 0.485$. (b) $0.1(0.05) + 0.3(0.30) + 0.6(0) = 0.005 + 0.09 = 0.095$; interpolation gives the unseen trigram a non-zero probability by drawing on the bigram and unigram estimates. (c) Simple backoff moves to the highest available lower-order model, giving $P(\text{food} \mid \text{indian}) = 0.30$.
2. Back off to simpler bigram and unigram models, use smoothing to give probability to n-grams missing from the corpus, or interpolate using a weighted linear combination of n-gram models for $n = 1, 2, 3$. The zero scores arise because the students' trigrams are mostly unseen in a corpus as small as Shakespeare's works.

</details>

<details className="alert alert--info">
<summary>Test Your Understanding</summary>

**Questions**

1. Compute the interpolated $\hat{P}(w_3 \mid w_1 w_2)$ with weights $0.5$ (trigram), $0.3$ (bigram), and $0.2$ (unigram), given $P(w_3 \mid w_1 w_2) = 0.2$, $P(w_3 \mid w_2) = 0.05$, and $P(w_3) = 0.01$.
2. Name the three data splits used with interpolation and what each is used for. Why can the lambdas not be tuned on the test set?

**Answers**

1. $0.5(0.2) + 0.3(0.05) + 0.2(0.01) = 0.1 + 0.015 + 0.002 = 0.117$.
2. The training data is used to compute the MLE n-gram probabilities; the held-out data is used to choose the lambdas (simple or context-conditioned); and the test data is used only for the final evaluation. Tuning on the test set would leak test information into the model, making the evaluation over-optimistic, so it would no longer measure performance on genuinely unseen data.

</details>

## Unknown Words, Pruning, and Stupid Backoff

Before n-gram models can work on real text and at web scale, three practical problems need solutions. Test text contains words the model has never seen at all, which smoothing between known words cannot fix. Web-scale collections contain too many n-grams to store. And at that scale, tuning interpolation weights becomes impractical, so a much simpler backoff scheme is used instead.

### Unknown Words: Open Versus Closed Vocabulary

Smoothing handles unseen pairs of known words, but some test words, such as a new author's name, a typo, or a brand, have never been seen at all. Two kinds of task differ in how they treat such words:

- **Closed vocabulary task:** all words are known in advance, so the vocabulary $V$ is fixed. This is rarely true in practice.
- **Open vocabulary task:** new words can appear at test time. Words absent from the vocabulary are called **out-of-vocabulary (OOV)** words.

The standard solution introduces a special **unknown-word token, `<UNK>`**, which lets an open-vocabulary task be handled with a closed vocabulary:

1. Create a fixed lexicon $L$ of size $V$ before training, for example every word seen at least twice.
2. During text normalization, change every training word that is not in $L$ to `<UNK>`.
3. Train the probabilities of `<UNK>` like those of any normal word; it receives its own counts and n-gram probabilities.
4. At decoding (test) time, map any word not seen in training to `<UNK>` and use its learned probabilities.

For example, a model may learn that *by `<UNK>`* is common, because author names are often rare. The query "books by Perumal Murugan" then becomes "books by `<UNK>` `<UNK>`", which no longer receives probability zero.

Perplexities of two models are comparable only if the models use the same vocabulary. A model with a tiny vocabulary maps many words to `<UNK>`, which is easy to predict, and so looks deceptively good. Modern language models largely avoid unknown words by working with **subword tokens** (such as those produced by byte-pair encoding), because any word can be built from known smaller pieces, so the test set never contains an unseen token.

#### What Is a Lexicon?

A **lexicon** is the fixed list of word types that the model treats as known, that is, its vocabulary or word list. Creating "a fixed lexicon $L$ of size $V$" means deciding in advance exactly which $V$ words the model keeps as themselves, with every other word becoming `<UNK>`. For example, with the rule "keep words seen at least twice", the training text *the cat sat on the mat the cat ran* gives $L = \{\text{the}, \text{cat}\}$ (so $V = 2$, plus `<UNK>`), and the text becomes *the cat `<UNK>` `<UNK>` the `<UNK>` the cat `<UNK>`*. The token `<UNK>` now has a count of $4$ and receives probabilities like any other word.

### Pruning Web-Scale N-gram Collections

At the scale of collections such as the Google N-gram corpus, storing every n-gram is impractical, so the collection is **pruned**:

- **Count threshold:** store only n-grams whose count exceeds a threshold; the Google release, for example, kept only five-word sequences appearing at least 40 times.
- **Remove singletons:** discard higher-order n-grams that occur only once.

### Stupid Backoff

At web scale, interpolation becomes difficult because suitable lambda values would have to be found for an enormous number of contexts. **Stupid backoff** (Brants et al., 2007) is a much simpler alternative: it applies no discounting and simply uses relative frequencies.

$$
S(w_i \mid w_{i-k+1}^{i-1}) =
\begin{cases}
\dfrac{\text{count}(w_{i-k+1}^{i})}{\text{count}(w_{i-k+1}^{i-1})} & \text{if } \text{count}(w_{i-k+1}^{i}) > 0 \\[2ex]
0.4 \, S(w_i \mid w_{i-k+2}^{i-1}) & \text{otherwise}
\end{cases}
\qquad\qquad S(w_i) = \frac{\text{count}(w_i)}{N}
$$

The formula works as follows:

- **Seen $k$-gram:** if the full $k$-word sequence occurred, its score is the raw relative frequency, the count of the $k$ words divided by the count of the $(k-1)$-word history, with no discount.
- **Unseen $k$-gram:** otherwise, the oldest word is dropped from the history (the history changes from $w_{i-k+1}^{i-1}$ to $w_{i-k+2}^{i-1}$, one word shorter), the shorter n-gram is scored recursively, and the result is multiplied by a fixed penalty of $0.4$, a value found to work well in practice.
- **Unigram base case:** the recursion ends at a single word with no history, whose score is its count divided by $N$, the total number of word tokens in the corpus.

⚠️ **Emphasized by instructor:** When the training corpus is sufficiently large, discounting can be skipped entirely and raw relative frequencies used instead; they perform as well as the more complex smoothing methods, which is why this simple approach works at web scale.

#### A Worked Example

Consider a corpus of four sentences containing $N = 16$ word tokens (not counting `<s>` and `</s>`):

```text
<s> i like green tea </s>
<s> i like black tea </s>
<s> you like green tea </s>
<s> i drink green tea </s>
```

| Unigrams | Bigrams | Trigrams |
| --- | --- | --- |
| i = 3, like = 3, green = 3, tea = 4, black = 1, you = 1, drink = 1 | i like = 2, like green = 2, like black = 1, green tea = 3, black tea = 1, you like = 1, i drink = 1, drink green = 1 | i like green = 1, i like black = 1, like green tea = 2, like black tea = 1, you like green = 1, i drink green = 1, drink green tea = 1 |

At every step the rule is the same: if the full n-gram was seen, return count(n-gram) divided by count(history) and stop; otherwise drop the oldest history word, multiply by $0.4$, and try again.

**Seen trigram.** For $S(\text{green} \mid \text{i like})$, the trigram *i like green* occurs once, so

$$S(\text{green} \mid \text{i like}) = \frac{\text{count}(\text{i like green})}{\text{count}(\text{i like})} = \frac{1}{2} = 0.5$$

**One backoff step.** For $S(\text{black} \mid \text{you like})$, the trigram *you like black* never occurs, so the model backs off to the bigram *like black*, which occurs once:

$$S(\text{black} \mid \text{you like}) = 0.4 \times S(\text{black} \mid \text{like}) = 0.4 \times \frac{\text{count}(\text{like black})}{\text{count}(\text{like})} = 0.4 \times \frac{1}{3} \approx 0.133$$

**Two backoff steps.** For $S(\text{tea} \mid \text{you like})$, neither the trigram *you like tea* nor the bigram *like tea* occurs (*like* is always followed by *green* or *black*), so the recursion reaches the unigram:

$$S(\text{tea} \mid \text{you like}) = 0.4 \times 0.4 \times S(\text{tea}) = 0.4 \times 0.4 \times \frac{4}{16} = 0.16 \times 0.25 = 0.04$$

```mermaid
flowchart TD
    A["S(tea | you like)<br/>trigram 'you like tea' = 0"] -->|"× 0.4"| B["S(tea | like)<br/>bigram 'like tea' = 0"]
    B -->|"× 0.4"| C["S(tea) = 4/16 = 0.25"]
    C --> D["S = 0.4 × 0.4 × 0.25 = 0.04"]
```

*Each backoff step drops one word of history and multiplies in another penalty of $0.4$.*

The more context is lost, the more penalties are paid, so a word reached only through the unigram receives a heavily reduced score.

:::tip[Think It Through]
**Prompt:** In a corpus of $N = 10{,}000$ tokens, neither the trigram *priced indian food* nor the bigram *indian food* was ever seen, and $\text{count}(\text{food}) = 50$. Compute $S(\text{food} \mid \text{priced indian})$ with stupid backoff.

**Answer:** Both higher orders are unseen, so the score backs off twice to the unigram: $S = 0.4 \times 0.4 \times \frac{50}{10{,}000} = 0.16 \times 0.005 = 0.0008$.
:::

#### Scores, Not Probabilities

Stupid backoff is written with $S$ rather than $P$ because it produces **scores, not probabilities**. A proper backoff model must discount the higher-order n-grams to save some probability mass for the lower orders; stupid backoff deliberately skips this discounting and gives up on being a true probability distribution. It nevertheless ranks candidate words well at web scale, where simplicity and speed matter most.

:::tip[Think It Through]
**Prompt:** In add-one smoothing and interpolation, the probability given to unseen events was taken from the seen ones. Does stupid backoff take anything away from the seen n-grams, and what does that imply about whether the scores for all possible next words add up to $1$?

**Answer:** Stupid backoff takes nothing away from the seen n-grams, so the scores do not form a probability distribution. Computing one word's score stops at the first level with evidence, but the sum is taken over all possible next words for the same history. In the worked example with history *i like*, the seen continuations already account for the whole total: $S(\text{green} \mid \text{i like}) = 0.5$ and $S(\text{black} \mid \text{i like}) = 0.5$. Every unseen word then receives an extra positive score on top, such as $S(\text{tea} \mid \text{i like}) = 0.4 \times 0.4 \times \tfrac{4}{16} = 0.04$ and $S(\text{i} \mid \text{i like}) = 0.4 \times 0.4 \times \tfrac{3}{16} = 0.03$, so the total exceeds $1$.
:::

<details className="alert alert--info">
<summary>Test Your Understanding</summary>

**Questions**

1. How does the `<UNK>` token let a model handle an open-vocabulary task? Describe what happens at training time and at test time.
2. What are the two pruning strategies for web-scale n-gram collections, and why are they needed?

**Answers**

1. At training time, a fixed lexicon $L$ of size $V$ is chosen, every training word outside $L$ is replaced by `<UNK>`, and the model is trained so that `<UNK>` behaves like a normal word with its own counts and n-gram probabilities. At test time, every word not in the vocabulary is likewise mapped to `<UNK>`, and the probabilities learned for `<UNK>` are used, so unknown words no longer receive probability zero.
2. Store only n-grams whose count exceeds a threshold (for example, at least 40 occurrences in the Google N-gram release), and remove singletons of higher-order n-grams (long n-grams seen only once). They are needed because web-scale collections contain far too many n-grams to store and use efficiently.

</details>

## Evaluating Language Models: Extrinsic and Intrinsic

Once several language models have been built, a principled way is needed to decide which is better. Evaluation separates the data used to train a model from the data used to judge it, and it can be done either by embedding the model in a real task (extrinsic evaluation) or by measuring the model directly (intrinsic evaluation), most commonly with perplexity.

### What Makes a Language Model Good?

A good language model prefers good sentences to bad ones: it assigns higher probability to "real" or frequently observed sentences than to ungrammatical or rarely observed ones. Measuring this fairly requires separating training from testing:

- **Training set:** the data on which the model's parameters are learned; for an n-gram model, the corpus whose counts are normalized into probabilities.
- **Test set:** an unseen dataset, different from the training set and totally unused during training, on which the model's performance is measured.
- **Evaluation metric:** a measure of how well the model does on the test set.

Of two language models, the one that assigns the higher probability to the test set is the better model, because it predicts the test data more accurately.

### The Experimental Setup

In a typical experiment, a model is trained on training sentences and then tested on separate test sentences, producing accuracy measures for the model.

![Language-model training and evaluation setup](./attachments/NLP%20LM%20Experimental%20Setup.png)
*Training data produces a model; the model is evaluated on separate testing data, yielding likelihood, log-likelihood, entropy, and perplexity.*

The training sentences (*i live in osaka*, *i am a graduate student*, *my school is in nara*) and the test sentences (*i live in nara*, *i am a student*, *i have lots of homework*) overlap in places but are not identical, which is exactly the situation in which a model's ability to generalize is measured.

Choosing the data well matters:

- **Representative test set:** the test set should reflect the language the model will be used for. A model for recognizing chemistry lectures should be tested on chemistry-lecture text, and a general-purpose model should be tested on text drawn from many sources rather than a single document or author.
- **No data contamination:** test sentences must never be included in the training set. **Training on the test set**, or **data contamination**, makes the model assign artificially high probabilities to those sentences, so the evaluation looks far better than it really is.
- **Development set:** even without training on the test set, repeatedly evaluating on it after each change implicitly tunes the model to its characteristics. Intermediate testing is therefore done on a separate **development (dev) set**, drawn from the same kind of text as the test set, and the test set is used only once, or a very few times, at the end.

### Extrinsic Evaluation

**Extrinsic evaluation** is the best way to compare two language models, A and B:

1. Put each model into a real task, such as a spelling corrector, a speech recognizer, or a machine translation system.
2. Run the task and obtain an accuracy for A and for B, for example how many misspelled words were corrected properly or how many words were translated correctly.
3. Compare the accuracies of A and B.

This is the language-model equivalent of black-box testing in software: the model is judged only by its effect on the task. The comparison rests on the particular test set used, and a model may behave differently on other data, so the test set must be diverse enough to cover real-world use; building a good test set is an engineering skill in its own right.

### Intrinsic Evaluation

Extrinsic evaluation, also called **in-vivo** evaluation, is time-consuming: running full tasks can take days or weeks. Language models are therefore sometimes evaluated **intrinsically**, measuring the model itself independently of any application. The standard intrinsic metric is **perplexity**. It is a poor approximation unless the test data looks just like the training data, so it is generally most useful in pilot experiments, but it is still helpful to think about. An improvement in perplexity does not guarantee an improvement on the real task; because the two usually correlate, perplexity is widely used, but an improvement should be confirmed by an end-to-end evaluation when possible.

| | Extrinsic (in-vivo) | Intrinsic |
| --- | --- | --- |
| Measures | Performance on a real task that uses the language model | The language model itself, independent of any task |
| Example metric | Misspellings corrected or words translated correctly | Perplexity |
| Strength | The truest test of whether the model helps | Fast and cheap, suited to day-to-day development |
| Weakness | Time-consuming (days or weeks) | May not reflect task performance; mainly for pilot experiments |

<details className="alert alert--info">
<summary>Test Your Understanding</summary>

**Questions**

1. Two n-gram models have been built for a speech recognizer. How would they be compared extrinsically, and why might an intrinsic comparison be used instead?
2. What is data contamination, and why does it make a model look better than it really is?

**Answers**

1. Plug each model into the same speech recognizer, run both on the same test speech data, and compare a task metric such as the accuracy of the transcribed words. Because extrinsic evaluation is slow and can take days or weeks, an intrinsic comparison such as perplexity offers a quick alternative, especially during development and pilot experiments.
2. Data contamination (training on the test set) occurs when test data leaks into the training data. The model then assigns artificially high probabilities to the test sentences it has effectively already seen, so it appears to perform better than it would on genuinely unseen data.

</details>

## Perplexity

Perplexity is the standard intrinsic measure of a language model. It turns the probability a model assigns to unseen test text into a per-word number that does not depend on the length of the text, and that number has a simple meaning: the effective number of equally likely words the model is choosing between at each step. Lower perplexity means the model is less surprised by real text, and therefore a better model.

### The Shannon Game

The intuition behind perplexity is the **Shannon game**: how well can the next word be predicted?

| Context | Likely next words |
| --- | --- |
| *I always order pizza with cheese and ____* | mushrooms $0.1$, pepperoni $0.1$, anchovies $0.01$, …, fried rice $0.0001$, …, *and* $10^{-100}$ |
| *The 33rd President of the US was ____* | essentially one fixed answer |
| *I saw a ____* | almost anything |

The more the context constrains the answer, the easier the prediction. *The 33rd President of the US was* has a single answer, whereas *I saw a* leaves very many possibilities open. Longer context helps: *the telescope saw a* points to something far away, while *I saw a* allows almost any nearby object. A better model of a text is one that assigns a higher probability to the word that actually occurs.

:::tip[Think It Through]
**Prompt:** Why are unigram models terrible at the Shannon game?

**Answer:** A unigram model stores only how often each word occurs, without any context or history. It therefore makes the same guess whatever came before, always favouring the most frequent words, and so assigns low probability to the word that actually occurs. Adding even one word of context, as in *saw a* or *telescope saw a*, narrows the possibilities sharply.
:::

### Defining Perplexity

The best language model is the one that best predicts an unseen test set, giving it the highest probability. **Perplexity** is the inverse probability of the test set, normalized by the number of words:

$$PP(W) = P(w_1 w_2 \dots w_N)^{-\frac{1}{N}} = \sqrt[N]{\frac{1}{P(w_1 w_2 \dots w_N)}}$$

Expanding the probability with the chain rule, and then with the bigram approximation, gives

$$PP(W) = \sqrt[N]{\prod_{i=1}^{N} \frac{1}{P(w_i \mid w_1 \dots w_{i-1})}} \qquad\qquad PP(W) = \sqrt[N]{\prod_{i=1}^{N} \frac{1}{P(w_i \mid w_{i-1})}}$$

Minimizing perplexity is the same as maximizing probability: lower perplexity means less confusion and more confidence.

Raw sentence probability has two practical flaws as a metric:

- **Length bias:** longer sentences multiply more factors and so automatically receive smaller probabilities, even when every word is predicted well.
- **Unreadable magnitudes:** values such as $10^{-40}$ or $10^{-45}$ are hard to compare intuitively.

Perplexity fixes both. Taking the inverse $1/P$ flips the scale, so a higher probability gives a lower perplexity, and turns a tiny number into a manageable one. Taking the $N$-th root normalizes for length: the $N$-th root of a product of $N$ numbers is their **geometric mean**, so perplexity is one over the typical per-word probability.

**What counts in $N$:** every predicted token is counted, including the end marker `</s>`, because the model predicts it. The start marker `<s>` is not counted, because it is given and never predicted. Over a test set spanning many sentences, one `</s>` is counted per sentence.

:::tip[Think It Through]
**Prompt:** The bigram model trained on the "I am Sam" corpus gives $P(\langle s\rangle\ \text{I am Sam}\ \langle/s\rangle) = 1/9$. What is $N$, and what is the perplexity?

**Answer:** The predicted tokens are *I*, *am*, *Sam*, and `</s>`; the start marker is given, so $N = 4$ (not $5$). $PP = (1/9)^{-1/4} = 9^{1/4} = \sqrt{3} \approx 1.73$. Counting `<s>` would give $9^{1/5} \approx 1.55$ and understate the model's uncertainty. Since each of the four predictions was nearly certain ($2/3$, $2/3$, $1/2$, $1/2$), a perplexity between $1$ and $2$ is sensible on the model's own training sentence.
:::

### Perplexity as a Branching Factor

Consider a sentence of random digits from $0$ to $9$ and a model that assigns each digit probability $1/10$. The perplexity follows in three steps:

1. **Joint probability:** each of the $N$ digits has probability $1/10$, so $P(W) = (1/10)^N$.
2. **Normalize by length:** raising to the power $-1/N$ cancels the length, giving $PP(W) = \left((1/10)^N\right)^{-1/N} = (1/10)^{-1}$.
3. **Invert:** $(1/10)^{-1} = 10$.

The perplexity is exactly the number of equally likely options at each step. In general, a model that spreads probability evenly over $k$ choices has perplexity $k$.

⚠️ **Emphasized by instructor:** Perplexity is the **weighted average branching factor** of a language: the effective number of equally likely words the model is choosing between at each step. A perplexity of $109$ means the model is, on average, as uncertain as someone choosing uniformly among $109$ words.

The word *weighted* matters. Consider a three-word language `{red, blue, green}` and the test text *red red red red blue*:

- **Uniform model A:** each colour has probability $1/3$, so $PP_A = 3$, equal to the raw branching factor.
- **Model B:** red is very likely, with $P(\text{red}) = 0.8$ and $P(\text{green}) = P(\text{blue}) = 0.1$, so $PP_B = (0.8^4 \times 0.1)^{-1/5} \approx 1.89$.

Three words are still possible, but because red is so predictable, the effective number of choices falls to about $1.89$: probabilities weight the branching.

### Computing Perplexity in Log Space

Raising tiny products to the power $-1/N$ underflows just like any other long product, so perplexity is computed with logarithms:

$$PP(W) = 2^{-\frac{1}{N}\sum_{i=1}^{N} \log_2 P(w_i \mid w_{i-1})}$$

For the "I am Sam" sentence, $-\tfrac{1}{4}\left(\log_2\tfrac{2}{3} + \log_2\tfrac{2}{3} + \log_2\tfrac{1}{2} + \log_2\tfrac{1}{2}\right) = -\tfrac{1}{4}(-0.585 - 0.585 - 1 - 1) = 0.792$, and $2^{0.792} \approx 1.73$, matching the direct calculation. The exponent is the average number of **bits** of surprise per word, which links perplexity to **entropy**, the information-theoretic measure listed among the accuracy measures of the experimental setup.

### Comparing Models: Lower Perplexity Is Better

Unigram, bigram, and trigram models trained on 38 million words of the Wall Street Journal and tested on 1.5 million words give the following perplexities:

| N-gram order | Unigram | Bigram | Trigram |
| --- | --- | --- | --- |
| Perplexity | 962 | 170 | 109 |

Each extra word of history makes the model far less surprised: moving from unigram to trigram narrows the effective choice from about $962$ words to about $109$. The gains also taper off. The drop from unigram to bigram ($962 \to 170$) is far larger than the drop from bigram to trigram ($170 \to 109$), and 4-, 5-, and 6-gram models would require much more computation for ever-smaller improvements, which is why practical systems often stop at trigrams.

:::tip[Think It Through]
**Prompt:** Using the Wall Street Journal perplexities, why might a practitioner choose a trigram rather than a 5-gram model, even though the 5-gram would probably have lower perplexity?

**Answer:** The improvements show diminishing returns: unigram to bigram cuts perplexity from $962$ to $170$, but bigram to trigram only from $170$ to $109$, and further orders would help less still. Higher orders need much more computation and storage, and their counts are sparser, with more zeros. The trigram reduces the effective choice from about $962$ words to about $109$ at a reasonable computational cost.
:::

Several pitfalls must be avoided when computing and comparing perplexities:

- **Use unseen test data:** never compute perplexity on the training text; the model must be built without knowledge of the test set, or the perplexity will be artificially low.
- **Use identical vocabularies:** perplexities are comparable only between models with the same vocabulary.
- **Take the root:** $1/P$ alone (for example $9$) is not the perplexity (for example $1.73$).
- **Confirm extrinsically:** lower perplexity usually, but not always, means better task performance.

:::tip[Think It Through]
**Prompt:** Model A assigns $P(\text{the} \mid \langle s\rangle) = 0.5$, $P(\text{cat} \mid \text{the}) = 0.2$, $P(\text{sat} \mid \text{cat}) = 0.25$, and $P(\langle/s\rangle \mid \text{sat}) = 0.4$ to the test sentence `<s> the cat sat </s>`; Model B assigns $0.2$ to each of the same four events. Compute both perplexities and decide which model is better.

**Answer:** $P_A = 0.5 \times 0.2 \times 0.25 \times 0.4 = 0.01$, and with $N = 4$, $PP_A = 0.01^{-1/4} = 100^{1/4} = \sqrt{10} \approx 3.16$. $P_B = 0.2^4 = 0.0016$, so $PP_B = (0.2^4)^{-1/4} = 1/0.2 = 5$, like a fair five-sided die. Model A is better: its perplexity is lower because it assigns the test sentence a higher probability ($0.01 > 0.0016$).
:::

### Corpora and a Trigram Model in Code

Language models are trained and tested on standard collections of text and speech, including the Brown Corpus, the Wall Street Journal, the AP newswire, Hansards, the DARPA/NIST text and speech corpora (Call Home, ATIS, Switchboard, Broadcast News, TDT, Communicator), TRAINS, and Radio News.

A trigram model can be built in a few lines of Python with NLTK on the Reuters corpus: count how often each word follows each two-word history, divide those counts by the history's total count (the MLE), and use the resulting probabilities to predict, or randomly generate, the next word.

<details className="alert alert--success">
<summary>From Previous Question Papers</summary>

**Questions**

1. Using the add-one smoothed probability of the tea-stall order `<s> garam coffee please </s>` (computed with $V = 5$ from the corpus `<s> garam chai please </s>`, `<s> garam chai boss </s>`, `<s> garam coffee boss </s>`), compute the perplexity of the sequence. *(Mid-sem Regular (Dubai) Q4c)*

**Answers**

1. The add-one probability is $1/144$, and the predicted tokens are *garam*, *coffee*, *please*, and `</s>`, so $N = 4$. $PP = (1/144)^{-1/4} = 144^{1/4} = \sqrt{12} \approx 3.46$.

</details>

<details className="alert alert--info">
<summary>Test Your Understanding</summary>

**Questions**

1. A language model assigns $P(w_1) = 0.5$, $P(w_2 \mid w_1) = 0.2$, and $P(w_3 \mid w_1, w_2) = 0.1$ to the words of a three-word test sentence (no end marker is given). Compute the perplexity.
2. A unigram model assigns equal probability to every word of a 50-word vocabulary. What is its perplexity on any text, and what does a perplexity of $10$ mean?

**Answers**

1. $P(W) = 0.5 \times 0.2 \times 0.1 = 0.01$ and $N = 3$, so $PP = 0.01^{-1/3} = 100^{1/3} = 10^{2/3} \approx 4.64$: the model is about as uncertain as choosing among four to five equally likely words at each step. Reporting $1/P = 100$ without the root would be wrong.
2. Each word has probability $1/50$, so for any $N$ words $P = (1/50)^N$ and $PP = \left((1/50)^N\right)^{-1/N} = 50$. A perplexity of $10$ means the model is, on average, as uncertain at each step as if it were choosing uniformly among $10$ equally likely words.

</details>

## Quick Reference

### Definitions and Keywords

- **Language model (LM):** a model that assigns a probability to a whole word sequence, $P(W)$, or to the next word given the previous words, $P(w_n \mid w_1 \dots w_{n-1})$.
- **Chain rule of probability:** the exact decomposition of a sequence's joint probability into a product of each word's probability given all preceding words.
- **Markov assumption:** the approximation that a word depends only on the last few words rather than on its entire history.
- **N-gram:** a sequence of $n$ consecutive tokens, and also the model that predicts a word from the previous $n-1$ words.
- **Unigram, bigram, trigram:** n-gram models conditioning on $0$, $1$, and $2$ previous words respectively.
- **Start and end markers (`<s>`, `</s>`):** padding tokens that give the first word a history and let the model predict where a sentence stops.
- **Long-distance dependency:** a link between words far apart in a sentence, such as subject–verb agreement, which a short n-gram window cannot capture.
- **History (context):** the preceding words a prediction is conditioned on.
- **Maximum likelihood estimate (MLE):** the relative-frequency estimate (count of the n-gram divided by the count of its history) that makes the training data most probable.
- **Relative frequency:** an observed count divided by the count of its prefix.
- **Likelihood:** the probability of the observed data as a function of the model's parameters.
- **Berkeley Restaurant Project (BeRP):** a restaurant-query dialogue corpus of about 9,222 sentences used to illustrate bigram estimation.
- **Numerical underflow:** a product of many small probabilities becoming too small to represent and being rounded to zero.
- **Log probability:** the logarithm of a probability, used so that products become sums and underflow is avoided.
- **Google N-gram release:** Google's public counts of n-grams from about one trillion words of web text, keeping only frequent sequences.
- **Overfitting:** fitting the training corpus so closely that the model generalizes poorly to different test text.
- **Zeros:** n-grams absent from the training data but present in test data, which receive zero MLE probability.
- **Smoothing (discounting):** moving some probability mass from seen events to unseen events so that nothing receives zero probability.
- **Laplace (add-one) smoothing:** adding one to every count and $V$ to every history count before normalizing.
- **Vocabulary size ($V$):** the number of unique word types in the vocabulary.
- **Reconstituted (adjusted) count ($c^*$):** the count that, divided by the original MLE denominator, reproduces a smoothed probability.
- **Discount ($d$):** the ratio $c^*/c$, the fraction of an observed count retained after smoothing.
- **Add-k smoothing (optional):** adding a fractional count $k$ instead of one, with $k$ tuned on a development set.
- **Backoff:** using the highest-order n-gram with evidence and falling back to lower orders only when it has none.
- **Linear interpolation:** always combining trigram, bigram, and unigram estimates as a weighted sum whose weights sum to one.
- **Lambda ($\lambda$):** an interpolation weight expressing the importance given to one n-gram order.
- **Context-conditioned lambdas:** interpolation weights that depend on the preceding context, higher for the trigram when that context is frequent.
- **Held-out corpus:** data kept separate from the training counts and used to choose hyperparameters such as the lambdas.
- **EM algorithm:** an iterative method that converges on locally optimal interpolation weights.
- **Closed vocabulary task:** a task in which every word is known in advance.
- **Open vocabulary task:** a task in which unknown words can appear at test time.
- **Out-of-vocabulary (OOV) word:** a word not in the model's vocabulary.
- **`<UNK>` token:** a special token that replaces out-of-lexicon words in training and unknown words at test time, receiving learned probabilities.
- **Lexicon:** the fixed list of word types the model treats as known.
- **Subword tokens:** smaller word pieces (such as those from byte-pair encoding) from which any word can be built, avoiding unseen tokens.
- **Pruning:** discarding n-grams below a count threshold or higher-order singletons to make large collections manageable.
- **Stupid backoff:** a non-discounted backoff that uses raw relative frequencies and multiplies by $0.4$ at each backoff step, producing scores rather than probabilities.
- **Training set:** the data on which a model's parameters (n-gram counts) are learned.
- **Development (dev) set:** data used for intermediate testing and tuning so that the test set is used only at the end.
- **Test set:** unseen data, unused during training, on which final performance is measured.
- **Data contamination (training on the test set):** test data leaking into training, artificially inflating test-set probabilities.
- **Extrinsic (in-vivo) evaluation:** comparing models by their performance on a real task such as speech recognition or translation.
- **Intrinsic evaluation:** measuring a model directly, independent of any application, most commonly by perplexity.
- **Shannon game:** the exercise of predicting the next word from its context, the intuition behind perplexity.
- **Perplexity (PP):** the inverse probability of the test set normalized by the number of words; lower is better.
- **Geometric mean:** the $N$-th root of a product of $N$ numbers, giving the typical per-word probability.
- **Weighted average branching factor:** the interpretation of perplexity as the effective number of equally likely next words.
- **Entropy:** an information-theoretic measure of uncertainty in bits, to which perplexity is related.

### Exam Formulas

**Chain rule for a sentence**

$$P(w_1 w_2 \dots w_n) = \prod_{k=1}^{n} P(w_k \mid w_1^{k-1})$$

**Markov (n-gram) approximation**

$$P(w_i \mid w_1 \dots w_{i-1}) \approx P(w_i \mid w_{i-k} \dots w_{i-1})$$

**Unigram and bigram sentence approximations**

$$P(w_1 \dots w_n) \approx \prod_i P(w_i) \qquad\qquad P(w_1 \dots w_n) \approx \prod_i P(w_i \mid w_{i-1})$$

Include $P(w_1 \mid \langle s\rangle)$ and $P(\langle/s\rangle \mid w_n)$; a trigram model pads the start with two `<s>` markers.

**MLE bigram and n-gram estimates**

$$P(w_i \mid w_{i-1}) = \frac{c(w_{i-1}, w_i)}{c(w_{i-1})} \qquad\qquad P(w_n \mid w_{n-N+1}^{\,n-1}) = \frac{c(w_{n-N+1}^{\,n-1}\, w_n)}{c(w_{n-N+1}^{\,n-1})}$$

**Log-space sentence score**

$$\log P(W) = \sum_i \log P(w_i \mid w_{i-1}) \qquad\qquad p_1 p_2 \cdots p_n = \exp\!\left(\sum_i \log p_i\right) \text{ (natural log; undo any base with the same base)}$$

**Laplace (add-one) smoothing**

$$P_{\text{Add-1}}(w_i \mid w_{i-1}) = \frac{c(w_{i-1}, w_i) + 1}{c(w_{i-1}) + V} \qquad\qquad P_{\text{Add-1}}(w_i \mid w_{i-2}, w_{i-1}) = \frac{c(w_{i-2}, w_{i-1}, w_i) + 1}{c(w_{i-2}, w_{i-1}) + V}$$

**Reconstituted count and discount**

$$c^*(w_{n-1} w_n) = \frac{\left[c(w_{n-1} w_n) + 1\right] \times c(w_{n-1})}{c(w_{n-1}) + V} \qquad\qquad d = \frac{c^*}{c}$$

**Add-k smoothing (optional)**

$$P_{\text{Add-}k}(w_n \mid w_{n-1}) = \frac{c(w_{n-1} w_n) + k}{c(w_{n-1}) + kV}$$

**Simple linear interpolation**

$$\hat{P}(w_n \mid w_{n-2} w_{n-1}) = \lambda_1 P(w_n \mid w_{n-2} w_{n-1}) + \lambda_2 P(w_n \mid w_{n-1}) + \lambda_3 P(w_n), \qquad \sum_i \lambda_i = 1$$

Match each $\lambda$ to the n-gram order stated in the question.

**Context-conditioned interpolation**

$$\hat{P}(w_n \mid w_{n-2} w_{n-1}) = \lambda_1(w_{n-2}^{n-1})\, P(w_n \mid w_{n-2} w_{n-1}) + \lambda_2(w_{n-2}^{n-1})\, P(w_n \mid w_{n-1}) + \lambda_3(w_{n-2}^{n-1})\, P(w_n)$$

**Choosing lambdas on held-out data**

$$\text{choose } \lambda_1 \dots \lambda_k \text{ to maximize } \log P(w_1 \dots w_n \mid M(\lambda_1 \dots \lambda_k)) = \sum_i \log P_{M(\lambda_1 \dots \lambda_k)}(w_i \mid w_{i-1})$$

**Stupid backoff**

$$
S(w_i \mid w_{i-k+1}^{i-1}) =
\begin{cases}
\dfrac{\text{count}(w_{i-k+1}^{i})}{\text{count}(w_{i-k+1}^{i-1})} & \text{if } \text{count}(w_{i-k+1}^{i}) > 0 \\[2ex]
0.4 \, S(w_i \mid w_{i-k+2}^{i-1}) & \text{otherwise}
\end{cases}
\qquad\qquad S(w_i) = \frac{\text{count}(w_i)}{N}
$$

**Perplexity**

$$PP(W) = P(w_1 w_2 \dots w_N)^{-\frac{1}{N}} = \sqrt[N]{\prod_{i=1}^{N} \frac{1}{P(w_i \mid w_1 \dots w_{i-1})}} \qquad\qquad PP_{\text{bigram}}(W) = \sqrt[N]{\prod_{i=1}^{N} \frac{1}{P(w_i \mid w_{i-1})}}$$

$N$ counts every predicted token, including `</s>` but not `<s>`.

**Perplexity in log form**

$$PP(W) = 2^{-\frac{1}{N}\sum_{i=1}^{N} \log_2 P(w_i \mid w_{i-1})}$$

**Perplexity of a uniform model**

$$P(w) = \frac{1}{k} \text{ for every word} \;\Rightarrow\; PP = \left(\left(\tfrac{1}{k}\right)^N\right)^{-1/N} = k$$

