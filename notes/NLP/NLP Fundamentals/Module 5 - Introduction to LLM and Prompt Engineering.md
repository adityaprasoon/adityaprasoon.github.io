---
status: completed
ai_involvement: ai-summarized
---

The next-word predictor built in Module 4 is, in spirit, what powers today's chatbots: the same predict–measure-loss–backpropagate loop, scaled to billions of parameters and trained on a large share of the internet, with a Transformer as the network's middle. Such models are too expensive to train from scratch, so the practical skill shifts from building models to *borrowing* them and steering them with well-designed prompts. This module examines what large language models are, how prompting adapts them without changing a single weight, what generative AI builds on top of them, and how pre-trained knowledge is transferred to new tasks.

## What Is a Large Language Model?

A large language model (LLM) is the small next-word network of Module 4 grown enormously: billions of parameters, trained on a huge general corpus, with a smarter middle called a **Transformer** replacing the plain feedforward hidden layers. The training loop itself is unchanged — predict the next word, measure cross-entropy loss, backpropagate. What changes is scale and architecture, and one practical consequence: nobody trains such a model from scratch for an application; they borrow a pre-trained one.

### Where LLMs Sit in the AI Landscape

LLMs are **decoder-only Transformers**: the model has only the generating half of an encoder–decoder design. It treats the prompt as text to be continued rather than something a separate encoder must first digest, and generation is a loop — predict the most plausible next word, append it, predict again. This is the sliding-window picture from language modelling, grown up: "Where is Ganymede" is one context, "located in the" the next, and so on. Because the model goes straight to generating, it can produce genuinely new text — and it can also **hallucinate**.

![Nested regions: AI, machine learning, neural networks, deep learning, LLMs, and generative AI](./attachments/NLP%20FFN%20Slide%2064.png)

The diagram places the field in nested circles: **AI** contains **machine learning**; inside ML, the sub-symbolic branch is **artificial neural networks**; ANNs with many layers form **deep learning**. Deep learning serves many purposes (vision, reasoning, and more); **LLMs are one region inside it**. The second blob, **generative AI**, overlaps the LLM region but also extends outside deep learning — generative AI existed before LLMs (the term caught on in the media only after LLMs arrived), and it can be done without deep learning at all.

:::tip[Think It Through]
**Prompt:** The Module 4 feedforward language model learned $P(\text{next word} \mid \text{context})$ and could generate text word by word. Based on the definition "generative = creates new content from what it learned," is that little model generative?

**Answer:** Yes. A language model is generative because it learns $P(\text{next word} \mid \text{history})$ and can sample one word after another to write new text; scale does not change the category. The learner identified this correctly from the definition.
:::

#### What does decoder-only mean?

The name contrasts with two-stage architectures: an **encoder** first reads the input and builds a separate internal representation, and a **decoder** then generates output from that representation. A decoder-only model keeps only the generating half — there is no separate encoding stage before decoding. One refinement matters: this does *not* mean the model derives no meaning from the input. It still processes the prompt internally through embeddings and hidden layers; the claim is architectural (no separate encoder stage, no verification step), not that the input is ignored. A useful picture is autocomplete grown enormous. The internal machinery of Transformers — attention, encoder–decoder designs — belongs to a later module.

Hallucination follows from the objective, not from a bug. Training rewards matching the word that *actually came next in the training text*; "being true" was never part of the loss. The model learns which words statistically follow which words — it does not ask *why* words co-occur, it just outputs what tends to come next, and the "right answer" is whatever has been happening next through history. A fluent, confident sentence is only a *high-probability* continuation, and probability and truth are different things: if a plausible-sounding but false continuation fits the learned patterns, nothing in the next-word objective stops it. The decoder-only design reinforces this — no separate stage verifies or grounds the input before generation.

:::tip[Think It Through]
**Prompt:** An LLM at its core only computes the probability of the next word given previous words. Given that, why might a fluent, confident-sounding answer still be factually wrong (a hallucination)?

**Answer:** The training objective rewards probable continuations, not true ones. The model reproduces statistical co-occurrence without checking why words belong together, so a false but plausible continuation can be generated with full fluency; there is no fact-verification step anywhere in next-word prediction. The learner was unsure at first; a hint to recall what the Module 4 loss function rewarded (matching the corpus's next word, never truth) led to this answer.
:::

⚠️ **Emphasized by instructor:** LLMs demonstrate intelligence but are far from being fully intelligent; claims that artificial general intelligence has arrived are largely marketing. This is a personal viewpoint rather than an established fact.

### What Makes a Model Large and General Purpose

The defining statement: **large, general-purpose language models can be pre-trained and then fine-tuned for specific purposes.**

![Large general-purpose language models: pre-trained, then fine-tuned for specific purposes](./attachments/NLP%20FFN%20Slide%2065.png)

![Checklist expanding the properties: large, general purpose, pre-trained and fine-tuned](./attachments/NLP%20FFN%20Slide%2066.png)

The checklist expands the three properties:

- **Large:** a large training dataset *and* a large number of parameters.
- **General purpose:** the model exploits the **commonality of human languages** — one broad body of language serves as the medium for many subjects. The analogy: you learn English in school first, then use that same English to learn geometry, engineering drawing in mechanical engineering, Nyquist's theorem in electronics, or databases and data structures in computer science. The language is the shared foundation; the domain comes later. **Resource restriction** is the practical flip side: computing resources are finite, so one reusable general model beats building everything separately.
- **Pre-trained and fine-tuned:** initial training on a general-purpose corpus ("learn English"), then a smaller second round of training on domain-specific data ("use it for electronics").

:::tip[Think It Through]
**Prompt:** The Module 4 sentiment classifier and next-word predictor each had to be trained from scratch on their own task data. Why does "pre-train once on general text, fine-tune per task" make more practical sense, and what exactly gets reused?

**Answer:** The expensive part — months of compute on a huge corpus — is done once; fine-tuning is cheap and repeatable, hours per task. What is reused is the general language knowledge learned in pre-training: grammar, facts, and style. The learner correctly identified the time-and-compute saving and the reuse of general language commonality.
:::

#### Two flavors of fine-tuning

Fine-tuning is not a single procedure:

- **Supervised fine-tuning (SFT):** actually train the model's parameters on domain-specific data. Effective, but it ties up time and compute.
- **LoRA (low-rank adaptation):** the core model stays unchanged; only a small adapter layer in front of the core is trained for each domain. In the school analogy, the same core "English" serves mechanical, electronics, and CS — only the front layer adapts to each branch.

### The Model Zoo

![Model zoo bubbles: GPT, BERT, LLaMA, BLOOM, FLAN-T5, and PaLM](./attachments/NLP%20FFN%20Slide%2067.png)

Each bubble is a model family, and its size suggests relative scale (no exact parameter counts are given): **GPT** (Generative Pre-trained Transformers), **BERT** (Bidirectional Encoder Representations from Transformers), **LLaMA**, **BLOOM**, **FLAN-T5**, and **PaLM**. The zoo mixes architectures: today's headline chat models are decoder-only, but BERT is encoder-style and bidirectional — it reads context in both directions.

Three caveats round off the picture:

- **"Large" is a tendency, not a law.** **Mixture of Experts** designs get by with significantly fewer parameters while capability actually improves — though they remain larger than a plain artificial neural network. And "large" describes the training dataset as much as the parameter count.
- **English-centric training.** Most of these models are trained mostly on English; India (Indic-language efforts), China, Russia, and Japan are building their own. English simply dominates the media.
- **Same idea, different products.** Claude, Gemini, and ChatGPT differ in training-data curation and architectural details, which is why their answers differ. Today's tools are also no longer bare LLMs but **LLM + agentic AI**, which is what lets them carry out tasks rather than only emit text.

:::tip[Think It Through]
**Prompt:** One model in the zoo is not decoder-only in spirit — its very name tells you it processes input with an encoder, bidirectionally. Which one, and which word gives it away?

**Answer:** BERT. The giveaway is "Encoder" in its name (Bidirectional Encoder Representations from Transformers); "Bidirectional" adds that it reads context in both directions, unlike a left-to-right decoder. The learner identified BERT correctly.
:::

:::tip[Think It Through]
**Prompt:** If Claude, Gemini, and ChatGPT all exploit the same commonality of human language, why do they still give noticeably different answers to the same question?

**Answer:** Their training-data curation differs and their architectural details differ, so the learned probabilities differ. The learner gave both reasons and additionally suggested developer guardrails — plausible in practice, but beyond what the course material states.
:::

<details className="alert alert--info">
<summary>Test Your Understanding</summary>

**Questions**

1. In your own words: what does it mean that an LLM is decoder-only, and why does that design — together with its next-word training objective — make hallucinations possible?
2. A colleague claims: "A model can't be an LLM unless it has a huge number of parameters." Give two reasons why that claim is too strong.

**Answers**

1. Decoder-only means the model has no separate encoder stage that first digests the input into a representation before generation; it treats the prompt as base text to continue, predicting the next word from the sequence so far. It still processes the input internally (embeddings and hidden layers), so "derives no meaning" is too strong — the claim is architectural. Hallucination follows because the objective rewards probable continuations, not true ones: nothing verifies facts, so a fluent but false continuation can be generated.
2. First, Mixture of Experts architectures use significantly fewer parameters yet perform better, so a huge parameter count is not required (though such models are still larger than ordinary ANNs). Second, "large" also refers to the training dataset, not only parameters — a huge parameter count is a tendency of LLMs, not a defining requirement.

</details>

## Benefits and the New Development Workflow

Borrowing a pre-trained model instead of training one changes both the economics of building applications and the developer's core skill. Three benefits make the borrowed model attractive, the day-to-day work shifts from training to prompting, and a handful of use-case patterns covers most of what people do with LLMs.

### Three Benefits

![Three benefits of borrowing a pre-trained model](./attachments/NLP%20FFN%20Slide%2068.png)

1. **A single model can be used for different tasks.** The same base model serves mechanical, electrical, or civil engineering queries. The honest caveat: applying one model to medicine "starts becoming a small question mark" — distant domains share less. Within engineering, the basic tenets and approach carry over even when the disciplines differ.
2. **Fine-tuning requires minimal field data** — data from the actual application field. Very little task-specific data is needed compared to training from scratch.
3. **Performance continuously grows with more data and parameters.** This is what we *hope* happens, not a guarantee. During fine-tuning, performance can temporarily **dip before improving**: learning new domain words can confuse existing understanding, because changing one part of the model can affect other things it knew.

### The Development Workflow Changes

![LLM development versus traditional ML development comparison table](./attachments/NLP%20FFN%20Slide%2069.png)

| LLM development (using pre-trained APIs) | Traditional ML development |
| --- | --- |
| NO ML expertise needed | YES ML expertise needed |
| NO training examples | YES training examples |
| NO need to train a model | YES need to train a model |
| — | YES compute time + hardware |
| Thinks about **prompt design** | Thinks about **minimizing a loss function** |

⚠️ **Emphasized by instructor:** the parenthetical **"(using pre-trained APIs)" is the key qualifier** of the whole comparison. Building an LLM from scratch absolutely still needs ML expertise; the "no expertise needed" column applies only to the consumer side. When you use a pre-trained model through an API — Claude, Gemini, ChatGPT, LLaMA — you send queries and get answers, and the skill you need is **prompt engineering**, not model training. Traditional development with scikit-learn or TensorFlow, by contrast, demands knowing what a convolutional network or an autoencoder is and when to use it. Even for API work, ML *familiarity* helps you understand what is happening underneath.

A practical caution for student projects follows from this: blindly calling an LLM API and presenting it as "AI work" is not engineering — an application should differentiate what it itself contributes beyond the API call.

### What People Do with LLMs

![LLM use-case columns: essay writing, summarization, translation, information retrieval, invoking APIs](./attachments/NLP%20FFN%20Slide%2070.png)

Each column reads input (top box) → LLM (purple circle) → output (bottom box):

- **Essay writing:** describe the topic and the desired word count; get an essay (short input → long output).
- **Summarization:** hand over a document, ask for the gist (long input → short output).
- **Translation:** for example, an English document into Hindi, with good quality today.
- **Information retrieval:** given several documents, pull out one specific piece of information from across all of them.
- **Invoke APIs and actions:** the model's text output becomes an **action call** to **external applications**.

⚠️ **Emphasized by instructor:** an LLM by itself cannot execute actions or instructions — all it computes is the probability of the next word given the words so far. The "Invoke APIs" pattern works because a surrounding system reads the model's output and performs the call: the LLM + agentic AI combination. Pure next-word prediction is nonetheless often capable enough — words that commonly occur together do so for a reason, and reproducing that pattern is frequently exactly what the user wants.

The new core skill is therefore **prompt design**, whose varieties — zero-shot, one-shot, chain-of-thought, tree-of-thought — are taken up in the prompting topics that follow.

<details className="alert alert--info">
<summary>Test Your Understanding</summary>

**Questions**

1. A startup fine-tunes a general LLM on a small set of legal-domain documents. At the first evaluation, performance on some general questions has dipped slightly, and a colleague panics: "fine-tuning broke the model." What would you tell them?
2. A classmate says: "I built an AI app by calling the ChatGPT API — so no ML knowledge is needed anywhere in this pipeline, and the LLM executes the actions my app performs." Identify the oversimplifications.

**Answers**

1. A dip during fine-tuning is a known possibility, not breakage: performance can fall temporarily before improving, because adding new domain knowledge changes how existing knowledge is interpreted — a change in one part of the model can affect other understanding. Continued fine-tuning typically recovers and improves performance.
2. First, the LLM executes nothing: the surrounding software harness interprets the model's text output and invokes the actions; the model only computes next-word probabilities. Second, "no ML knowledge anywhere in the pipeline" is wrong — the model behind the API was built by ML experts; the low-expertise claim applies only to the API-consumer side, and even there some ML familiarity helps in understanding what is happening. Calling such an app "AI-powered software" rather than "an AI app" is a fairer description of what was built.

</details>

## Prompts, Completions, and Prompt Engineering

Using an LLM through an API has one simple shape: supply a **prompt** (input text), receive a **completion**. Because the model is a continuation machine, the completion literally contains the prompt — the API returns the input text with the generated continuation appended. The wording of the prompt steers which continuations are probable, which makes prompt writing a skill in its own right.

### The Prompt–Completion Mechanic

![Prompt, LLM, and completion boxes with the Ganymede prompt echoed in grey](./attachments/NLP%20FFN%20Slide%2071.png)

Left to right: the prompt box holds *"Where is Ganymede located in the solar system?"*; the purple circle is the LLM; the completion box shows the prompt **echoed in grey** and the newly generated text in black: *"Ganymede is a moon of Jupiter and is located in the solar system within Jupiter's orbit."* The **context window** — typically a few thousand words — is the total amount of text the model can take in at once.

The prompt works because "Ganymede" co-occurs often with solar-system text in training: given those words, the continuation about Jupiter's moon becomes the high-probability answer.

:::tip[Think It Through]
**Prompt:** Suppose the prompt were only "Where is Ganymede located?" — with no "in the solar system". Why is that risky? What else could the model take "Ganymede" to be?

**Answer:** Without the boundary, Ganymede could be a building or a person of that name; the model might continue in the wrong domain entirely. Adding "in the solar system" puts a boundary on the space of continuations: the answer must be an object in space — planet, satellite, moon — so the high-probability answer becomes Jupiter's moon. The learner identified the lost-context risk correctly.
:::

:::tip[Think It Through]
**Prompt:** The completion ends with "located in the solar system within Jupiter's orbit". Why are those words superfluous — something the LLM need not have generated?

**Answer:** "A moon of Jupiter" already entails the location: a moon is by definition something that orbits its planet, so "within Jupiter's orbit, in the solar system" adds no information. The model emits such phrasing because it co-occurs often in training text — probability, not informativeness, drives generation. The learner gave the probability explanation for why the words appear; the entailment is the reason they are redundant.
:::

### Writing Prompts Well

![Prompt filling only the top of the context-window box, leaving spare room](./attachments/NLP%20FFN%20Slide%2072.png)

The same figure with one visual difference: the prompt fills only the **top part** of the context-window box. The window has room left over — spare space where worked examples can later go (few-shot prompting).

The context window is the sliding window from language-model training, grown up. In a toy 3-word window, *"Where is Ganymede located in the solar system?"* passes through successive contexts — *"Where is Ganymede"*, then *"located in the"*, then *"solar system"* — and the LLM leans most on the **latest** context. Three habits follow:

- **Context first, specifics second.** Set the scene in the first sentence, then ask: *"In the solar system, where is Ganymede located?"* An engineering version: *"In the context of a cloud-based network system, what performance can I expect for this kind of task?"* The specific question, arriving last, is interpreted within the established scene.
- **Assign an expert role.** Beginning with *"You are an expert in X"* narrows which domain's probabilities apply — the same word can mean different things in different domains.
- ⚠️ **Emphasized by instructor:** the core skill is being **precise, concise, and accurate — with precise the most important**. This is a genuinely different capability from ML engineering: given the right prompt, the model's probabilities do the rest.

:::tip[Think It Through]
**Prompt:** A vague prompt like "How do I fix the leak?" could be plumbing or software. Rewrite it for a memory-leak question in a Python service, applying the context-first and expert-role ideas.

**Answer:** The learner's rewrite: "You are a senior Python engineer working on software which does memory operations. The software is showing the following issues: [log excerpt]. How do I fix this leak?" — role first, context second, evidence (the log) third, specific question last. The log excerpt adds precision and consumes part of the context window, exactly the spare room the window picture shows.
:::

<details className="alert alert--info">
<summary>Test Your Understanding</summary>

**Questions**

1. The completion returned by an LLM API contains your prompt text itself, echoed before the generated part. Why does the continuation-machine design make this natural rather than odd?
2. In the 3-word toy window, what are the successive contexts of "Where is Ganymede located in the solar system?", which context does the LLM lean on most, and what prompt-ordering habit follows?

**Answers**

1. The model treats the input as base text to auto-complete, so the natural output is that same text continued — prompt plus generation. Returning the echo makes the continuation pattern explicit.
2. Successive 3-word chunks: "Where is Ganymede", then "located in the", then "solar system". The LLM leans most on the latest context, so the scene-setting sentence should come first and the specific question after it; the question is then understood within the established context.

</details>

## In-Context Learning: Zero-Shot, Few-Shot, and Beyond

A large model can pick up a task **from the prompt itself**, with no change to its weights and no backpropagation — this is **in-context learning**. The techniques form a spectrum: state the task alone, add worked examples, or ask for explicit reasoning steps. All of them steer a frozen model by changing only its input.

### Zero-Shot: Just Ask

**Zero-shot inference** states the task with no examples — "a case of no training." A minimal example: *"Translate 'Hello' to French."* → *"Bonjour"*.

![Zero-shot sentiment prompt completed as a continued sentence](./attachments/NLP%20FFN%20Slide%2073.png)

The sentiment example: the prompt says *"Classify this review: I loved this movie! Sentiment:"* — no examples, no label set. The completion echoes the prompt and continues with *"a very nice movie review"*: a positive sentiment, but delivered as a continued sentence rather than a tidy *"Positive"* label. A continuation machine completes text; getting a specific output **format** is part of prompt craft.

:::tip[Think It Through]
**Prompt:** The Module 4 sentiment classifier needed labeled data and many gradient updates to learn this task. A zero-shot prompt has neither. Where did the "learning" go — what is the model relying on?

**Answer:** The ability was learned during pre-training: the huge corpus already contained reviews and sentiment language, so the frozen weights already "know" the task. The prompt conditions and elicits that knowledge; it cannot create knowledge that is not there. The learner identified the prompt's conditioning role; the pre-trained origin of the ability completes the picture.
:::

:::tip[Think It Through]
**Prompt:** Predict: will the completion after "Sentiment:" be a clean label like "Positive"? What will a continuation machine tend to produce?

**Answer:** Not necessarily a clean label — more likely a continued sentence such as "a very nice movie review", because the model completes text rather than emitting classifier labels. The learner predicted a longer sentence correctly before seeing the slide.
:::

### Few-Shot: Show Worked Examples

![Few-shot sentiment prompt with two solved examples before the new query](./attachments/NLP%20FFN%20Slide%2074.png)

The prompt now contains two solved examples before the real query: *"I loved this DVD! → Sentiment: Positive"*, then *"I don't like this chair. → Sentiment: Negative"*, then the new case *"This is not great. Sentiment:"*. The completion echoes everything and generates *"Sentiment: Negative"* — the model picks up the pattern from the examples. A single example instead of two is **one-shot**. A pattern example from the companion: *Apple → Fruit, Cow → Mammal, Sparrow →* **Bird**.

The central contrast: fine-tuning and few-shot both "teach" with examples, but **fine-tuning changes the weights permanently via gradient steps; few-shot changes no weights at all**. The examples sit in the input — the spare context-window room — and the model forgets them when the conversation ends.

Examples can teach a **procedure**, not just labels. Worked example: *"I bought 10 eggs, I ate 5, so I have 5 left."* New query: *"I bought 3 watches, I lost 1 — how many do I have?"* The calculation steps transfer because the stories share structure.

:::tip[Think It Through]
**Prompt:** For the watches answer to come out right, what word-to-word mapping must the model make between the two stories — and what does that show about what few-shot examples teach?

**Answer:** "Bought–ate–have" maps to "bought–lost–have": *lost* plays the role of *ate* (removal → subtraction); the mirror case is *gifted* ≈ *bought* (addition). The examples teach the procedure — the steps of the calculation — and similar structure elicits similar steps. The learner identified the mapping and the pattern-elicitation point.
:::

:::tip[Think It Through]
**Prompt:** A colleague says: "Few-shot prompting trains the model on your examples." Correct them precisely.

**Answer:** Few-shot prompting does not train anything: the examples sit in the input alongside the prompt and steer the model as context for the task. No weights change; fine-tuning's changes are permanent, while few-shot examples are forgotten when the conversation ends. The learner stated the correction correctly.
:::

### Chain-of-Thought and Tree-of-Thought

Two further prompt-design varieties extend the spectrum:

- **Chain-of-thought (CoT):** get the model to break the problem up — write out intermediate reasoning steps before the final answer.
- **Tree-of-thought (ToT):** extend that to branches — several separate lines of thinking explored in parallel, like branches of a tree.

CoT exploits the continuation machine's own nature: each generated step becomes part of the context conditioning the next prediction, so correct intermediate work makes the final answer the high-probability continuation. Detailed worked demonstrations of CoT and ToT were deferred in class and are not yet in the module's materials; a further variant listed in the course outline, *generated knowledge prompting*, has not been covered either.

:::tip[Think It Through]
**Prompt:** Why would writing out intermediate steps reduce mistakes in a next-word machine? Think about what each generated step becomes for the prediction that follows it.

**Answer:** Each step is refined context: once the formula and the substitution are in the text, the correct result is the high-probability continuation. Jumping straight to the answer has no such scaffolding. The learner articulated the steps-as-context mechanism correctly.
:::

<details className="alert alert--success">
<summary>From Previous Question Papers</summary>

**Questions**

1. A tutoring system uses an LLM to solve mathematical word problems. A student asks: "A train travels 240 km in 4 hours. What is its average speed?" Why would Chain-of-Thought prompting be useful in this scenario? *(2025–26 Mid-sem Regular Q2(b))*
2. What is the purpose of providing examples in Few-Shot Prompting? *(2025–26 Mid-sem Makeup Q1(b))*
3. Describe the specific technique utilized by Large Language Models (LLMs), like GPT-4, to accomplish Part-of-Speech tagging, and list any one method. *(Dec 2025 Mid-sem Regular Q7, second half)*
4. A student asks an LLM: "Explain machine learning." The response is too technical for a school student. Modify the prompt using one appropriate prompting technique to obtain a simpler explanation. *(Sep 2026 End-sem Regular Q6(b))*

**Answers**

1. With CoT the model writes the steps — distance = 240 km, time = 4 h, $\text{speed} = \text{distance}/\text{time}$, then $240/4 = 60$ km/h. This improves reasoning, reduces calculation mistakes, and gives the student an understandable step-by-step explanation rather than a bare number.
2. A few example input–output pairs help the model understand the task and generate more accurate responses for new inputs. The weights stay frozen; the examples act purely as context.
3. The LLM does the task through **prompting, with no weight updates**. One method: **few-shot prompting** — put a few sentences with their correct tags in the prompt as worked examples, then the new sentence, and the model continues the tagging pattern.
4. Apply the role/context habit: "You are a school teacher. Explain machine learning to a 10-year-old, using simple everyday examples and no technical jargon." The audience and role statements bound the continuations to simple language. (Few-shot with examples of simple explanations would also qualify.)

</details>

<details className="alert alert--info">
<summary>Test Your Understanding</summary>

**Questions**

1. Name the technique: (a) task stated, no examples; (b) one solved example before the query; (c) several solved examples; (d) explicit intermediate reasoning steps before the answer; (e) several branching lines of reasoning explored in parallel.
2. You want an LLM to turn free-text product descriptions into a fixed JSON format. Which prompting approach fits best, and what would the prompt's structure look like?

**Answers**

1. (a) Zero-shot inference; (b) one-shot inference; (c) few-shot inference; (d) chain-of-thought prompting; (e) tree-of-thought prompting.
2. Few-shot prompting, because the examples teach the transformation pattern. Structure: a role/instruction line ("You are a data engineer converting free-text product descriptions into a fixed JSON format", ideally stating the schema), then one or two worked examples pairing a description with its JSON using the fixed field names and data types, then the actual product description. Stating the schema explicitly tightens format control.

</details>

## Discriminative vs Generative Models and Generative AI

Deep learning models come in two kinds: those that learn to tell classes apart, and those that learn the shape of the data well enough to produce more of it. The entire generative-AI wave sits on the second kind, and language models belong to it by definition.

### Two Kinds of Deep Learning Model

![Discriminative decision boundary versus generative ellipses around whole clusters](./attachments/NLP%20FFN%20Slide%2075.png)

The two illustrations encode the difference: the **discriminative** picture shows orange and green points separated by a **dashed decision boundary** — the model learns where one class ends and the other begins. The **generative** picture shows **ellipses wrapping whole clusters** — the model learns the data distribution itself, so it can produce new points that belong to it.

| Feature | Discriminative | Generative |
| --- | --- | --- |
| Goal | Classify existing data | Create new, original data |
| Example task | Is this email spam or not? | Write an email about a topic |
| What it learns | The boundary between classes, $P(\text{label} \mid \text{input})$ | The patterns and distribution of the data itself |
| Typical models | Logistic regression, SVMs | LLMs (GPT, PaLM), image generators |

Discriminative models classify or predict, typically train on **labeled data**, and learn the relationship between features and labels. Generative models produce new data **similar to** their training data, understand the distribution and how likely a given example is, and — for language — predict the next word in a sequence. A language model is generative precisely because it learns $P(\text{next word} \mid \text{history})$ and can sample from it. The generative kind aligns with the decoder-only design: it *extrapolates* the learned distribution.

### What Generative AI Means

![Three defining statements of generative AI](./attachments/NLP%20FFN%20Slide%2076.png)

Three statements define it:

1. **GenAI creates new content based on what it learned from existing content.**
2. **That learning is called training, and it produces a statistical model** — concretely, learned probability distributions.
3. **Given a prompt, GenAI uses the statistical model to predict what an expected response might be — and generates new content.** The response may never have appeared exactly in training; the word **"new"** is what makes it *generative*.

**Image captioning** makes this concrete: train on enough pictures paired with good captions, and a picture the model has never seen still gets a sensible caption. The exact picture–caption pair was never in training, so there is nothing to look up — the learned distributions let the model compose a fitting caption. Generation, not lookup.

### The Application Gallery

![Generative AI application gallery organized by input and output modality](./attachments/NLP%20FFN%20Slide%2077.png)

The chart organizes applications by input/output **modality**:

- **Text:** marketing content, sales emails, support (chat/email), general writing, note-taking; also classroom teaching content, AI voice bots that call customers at a scale no human call centre could match with results back immediately, and voice-based note-taking and summarizing.
- **Code:** generation, documentation, text-to-SQL, web-app builders, and code review. Programming is relatively **unambiguous**, which suits generation well; common templates (read from a UI → store safely in a database → respond) exist in enormous quantity in training code.
- **Image:** generation ("draw a beautiful house and a family"), consumer/social analysis (predicting reactions to an image), media/advertising creation, design from specifications.
- **Speech:** voice synthesis — male or female, youthful or cheerful tones.
- **Video:** editing ("keep only the parts where I appear") and generation.
- **3D:** models and scenes.
- **Other:** gaming, RPA (robotic process automation), music, audio, biology & chemistry — and mathematics, where AI has begun cracking previously unsolved problems. A historical anchor: in 1983, Douglas Lenat's PhD work rediscovered Ramanujan's theorems — generative AI of a kind existed forty years before the current wave, which is history repeating with far more media attention.

The mechanism under every column is the same: trained on a large corpus, the model finds similarity and uses the probability of what should come next to generate.

<details className="alert alert--info">
<summary>Test Your Understanding</summary>

**Questions**

1. A bank builds two systems: (a) one flags fraudulent transactions, (b) one writes synthetic transaction descriptions for training material. Classify each as discriminative or generative, and say what each model learns.
2. In the captioning example, why is a caption for an unseen picture generation rather than lookup? Connect the answer to the "statistical model" statement.
3. Name two non-text modalities where GenAI is applied, with one use case each.

**Answers**

1. (a) Discriminative: it learns the boundary between fraudulent and genuine transactions, $P(\text{label} \mid \text{input})$. (b) Generative: it learns the probability distribution of transaction descriptions and samples new text from it.
2. The exact picture–caption pair never appeared in training, so there is nothing to look up. Training produced a statistical model — learned probability distributions over images and captions — and the model uses it to compose a fitting new caption for the unseen input.
3. For example: speech — synthesizing a youthful, cheerful voice for an assistant; image — "draw a beautiful house and a family", or generating advertising creatives. (Video editing, 3D scene creation, and music generation are equally valid.)

</details>

## AI Assistants: From Notifications to Agentic AI

Assistant products built on LLMs form a capability ladder, from one-way reminders to organizations of cooperating assistants. The ladder is easiest to see through one running example: a fictional company, **ACME Insurance**, whose chat screenshots show the same customer question handled at increasing levels of sophistication. In the screenshots, blue bubbles are the customer and grey bubbles are the ACME assistant.

### The Assistant Ladder

![ACME chat screenshots: notification, FAQ, and contextual assistants](./attachments/NLP%20FFN%20Slide%2078.png)

1. **Notification Assistant** — one-way, no conversation: *"Hi there — just a friendly reminder that your insurance policy expires in a month. Make sure to renew it in our member portal."*
2. **FAQ Assistant** — answers a question, but generically. Asked *"I need to renew my renters insurance. How much will it be?"*, it replies *"You can calculate your renewal price on our website here: xyz.com/renew."* Correct, but it does no work for you.
3. **Contextual Assistant** — a real multi-turn conversation: asked the same question, it says *"Firstly, are you still living in the same apartment?"* → Yes → *"Just confirming it's 980 sq ft?"* → Yes → *"Your new rate from September 1st would be $10/month. Would you like me to renew your policy for you right now?"* → Sure → *"I've sent you a confirmation to your email."* It **remembers** the customer's details — it never asks *which* apartment, only confirms. Today's assistants also proactively suggest what else they can do ("can I do this also for you?").

![Personalized assistant quote and the hub-and-spoke organization of ACME assistants](./attachments/NLP%20FFN%20Slide%2079.png)

4. **Personalized Assistant** — knows the customer in detail and checks only a few final things before a tailored quote: *"Your details are almost the same, except now you might want coverage for your new laptop. Additional coverage is only $4 a month more. Sound ok?"* This works because LLM systems can **store specific information per user**. A standard joke makes the point: Google buys Pizza Hut; next time you order, it combines your medical records and daily exercise data and recommends a pizza based on your health, not just your taste.
5. **Autonomous Organization of Assistants** — the hub-and-spoke diagram: ACME Insurance at the centre, ringed by **Sales, Claims, Finance, Admin, Marketing, HR** assistants that each know every customer personally and together run large parts of company operations, from lead generation through marketing, sales, HR, and finance. This is **agentic AI** at organizational scale — acting across functions, not just answering chats. Jobs get *modified* rather than simply deleted: formerly human-run functions become humans and agent AI working hand in hand. ⚠️ **Emphasized by instructor:** the key takeaway is **efficiency — it improves substantially**.

### Two Product Demos

![PaintBox text-to-image demo producing an imaginary coastal-city subway map](./attachments/NLP%20FFN%20Slide%2080.png)

**PaintBox** — text-to-image generation. The UI asks *"What do you want to create?"*; the user types *"An imaginary subway map in a coastal city."*, optionally sets image dimensions (max 2048), and presses **Generate**; the right panel shows the produced map — pink metro lines over a coastline. The map is *imaginary*: no specific city exists as the source; the model generated it from the description.

![CodeAid completing the binary_search body from the typed function signature](./attachments/NLP%20FFN%20Slide%2081.png)

**CodeAid** — code completion. The programmer types only the signature `def binary_search(arr, x, l, r):`; everything highlighted inside the dashed box is the model's suggested body: compute `mid = l + (r - l) // 2`, return `mid` if `arr[mid] == x`, recurse into the left half if `arr[mid] > x`, else the right half, and `return -1` when the range is empty. The `< 1/2 > Accept Tab` widget offers two alternative suggestions; Tab accepts. Binary search — find the midpoint, compare, search one half — written by the model instead of the student. Code is a particularly good fit because programming is relatively unambiguous and its common templates appear in enormous quantity in training code.

<details className="alert alert--info">
<summary>Test Your Understanding</summary>

**Questions**

1. Place each on the assistant ladder and name the distinguishing capability: (a) a bot that reminds you your policy expires in a month; (b) a bot asked about renewal that replies "calculate your price at xyz.com/renew"; (c) a bot that asks "still the same apartment? 980 sq ft?", quotes \$10/month, and offers to renew; (d) a bot that suggests cover for your new laptop at +\$4/month.
2. What makes the autonomous organization of assistants agentic AI rather than just a smarter chatbot, and what is the key takeaway from it?
3. In CodeAid, what exactly did the human supply, what did the model generate, and why is code a particularly good fit?

**Answers**

1. (a) Notification Assistant — one-way reminder, no conversation. (b) FAQ Assistant — a generic, static answer that does no work for the customer. (c) Contextual Assistant — multi-turn conversation that remembers the customer's details, confirms instead of re-asking, and offers to perform the renewal. (d) Personalized Assistant — knows the customer in detail, checks a few final things, and gives a quote tailored to the actual situation.
2. It is a group of assistants — Sales, Claims, Finance, Admin, Marketing, HR — each knowing every customer personally and together running large parts of company operations. Acting across functions, not just answering chats, is what makes it agentic. The key takeaway is that efficiency improves substantially; jobs are modified into humans and agent AI working hand in hand.
3. The human supplied only the function signature `def binary_search(arr, x, l, r):`; the model generated the entire body — midpoint, comparison, recursion into the correct half, and the −1 base case — offering two alternatives with Tab to accept. Programming is relatively unambiguous, and its common templates appear in enormous quantity in training code.

</details>

## Transfer Learning

Everything before this topic assumed a happy world: train on data, deploy on data of the same kind. Real deployments break that assumption — data is scarce and domains differ. Transfer learning is the systematic answer: start from a model that already knows a lot, and adapt it rather than build from scratch.

### The Real-Life Problem

![Real-life problems: data-hungry methods, distribution mismatch, limited labeled target data](./attachments/NLP%20FFN%20Slide%2082.png)

- **Deep learning methods are data-hungry** — more than 50K data items are needed for training.
- **The distributions of the source and target data must be the same** — the deployment area has to resemble the training area. Train on one kind of text, deploy on a different kind, and it will not match.
- **Labeled data in the target domain may be limited** — you rarely have 50K labeled examples from your own domain.
- This problem is typically addressed with **transfer learning**.

This makes *how you train* a central design decision for an application: full fine-tuning, parameter-efficient fine-tuning, or even changing the corpus are all options to weigh.

:::tip[Think It Through]
**Prompt:** You are building a legal-document classifier and have only 500 labeled examples, not 50K. What is the way out, and what property of a pre-trained model makes it work?

**Answer:** Start from a pre-trained model, which already knows the language, and nudge it toward legal-domain usage with fine-tuning or parameter-efficient fine-tuning. Five hundred examples cannot train a network from scratch, but they can adapt an already-knowing model. The learner identified the pre-trained semantic knowledge as the reusable asset.
:::

:::tip[Think It Through]
**Prompt:** Even with plenty of data, why is "trained on news articles, deployed on medical notes" a problem?

**Answer:** The learned probability distribution is domain-shaped: a model trained on news has learned different probabilities than medical text requires, so source and target distributions mismatch. The learner stated this correctly.
:::

### Transfer Learning: The Umbrella Idea

![Transfer learning: start from a pre-trained model and reuse its general features](./attachments/NLP%20FFN%20Slide%2083.png)

- **Use a pre-trained model as the starting point** for a new task or domain.
- **Leverage knowledge acquired on a large dataset** and apply it to a *related* task with a *smaller* dataset.
- Benefit from the **general features and patterns** already learned — saving time and compute.
- Mechanically: **freeze the pre-trained model's weights and train only the new layers** — the freeze-and-adapt style associated with **LoRA**.
- Example: knowledge gained recognizing **cars** transfers to recognizing **trucks** — similarities carry over, and only the differences must be learned. This is what humans always do: link the new to what we already know, then build up from there.

#### Is fine-tuning the same as transfer learning?

No — **transfer learning is the broader umbrella**; fine-tuning is one option under it. The spectrum of ways to transfer:

1. **Change the core model** — retrain the complete weights.
2. **Parameter-efficient fine-tuning** — update a small subset of parameters.
3. **LoRA (low-rank adaptation)** — train a small adapter in front of the frozen core.
4. **Prompt engineering** — few-shot examples teach the model in-context; this too is a transfer of knowledge, with weights untouched.
5. **Human-in-the-loop / reinforcement learning with human feedback.**

Choosing among them depends on how much of the source knowledge is reusable. The analogy: a hotel-chain executive taking over a **software services** company (services-style like TCS or Infosys, not a product company like Microsoft). Both businesses are service-oriented — customers, employees to train, deliverables (rooms and food vs. functionality and interfaces) — so general management skill transfers while domain specifics must be adapted. The onboarding choice, months of training versus on board from day one, mirrors how much adaptation the transfer needs before deployment.

The gradient of reuse, on three scenarios:

- **Medical model + a new virus (corona, 2020):** same domain, a small amount of new knowledge must enter the weights → **fine-tuning**.
- **Automobile-repair model → airplanes:** related (both vehicles), but genuinely new physics — lift and thrust — that automobiles never involve; understand how the contexts differ, then train substantially → **larger-scope retraining**.
- **Legal model → airplane design:** totally different — "what are you going to reuse over there, if at all anything?" → **core change**, essentially starting over.

:::tip[Think It Through]
**Prompt:** Place the three scenarios — medical + corona, automobiles → airplanes, legal → airplane design — on the transfer spectrum: how much can be reused, and which option fits?

**Answer:** Medical + corona → fine-tuning (same domain, small new knowledge); automobiles → airplanes → much larger-scope training (related, but new physics must be learned); legal → airplane design → core change (almost nothing reusable). The learner's ordering by effort was right, but the anchors were shifted one notch — prompting for corona and light fine-tuning for airplanes understated what each transfer needs.
:::

### Transductive vs Inductive Transfer

![Transductive versus inductive transfer comparison table](./attachments/NLP%20FFN%20Slide%2084.png)

| | Transductive transfer | Inductive transfer |
| --- | --- | --- |
| Task | Same task, new domain/distribution | Different target task |
| Labeled target data | None available | Available |
| Idea | Concept is known; the data differs | Examples are given; learn the concept |
| Examples | Domain adaptation; hotel-service → software-service management | Multi-task joint training; pre-training (e.g., word embeddings) then adapting; army → service industry |

⚠️ **Emphasized by instructor:** in transductive transfer **the task remains the same** — only the domain's data distribution changes; in inductive transfer the target task itself is different. Transductive transfer is the focus of most transfer research in NLP (domain adaptation). Inductive transfer improves the target task by training on other task(s): jointly training on more than one task (multi-task learning), or pre-training (e.g., word embeddings) followed by adaptation. A linking observation: inductive transfer is **never zero-shot — it is always few-shot if not many-shot**, because labeled target examples are what define it.

:::tip[Think It Through]
**Prompt:** Classify each as transductive or inductive, with the reason: (a) a sentiment model trained on movie reviews deployed on restaurant reviews, with no labeled restaurant data; (b) a model pre-trained on next-word prediction then trained with labeled examples for named entity recognition.

**Answer:** (a) Transductive — the sentiment task stays the same, the domain shifts, and no target labels exist. (b) Inductive — a genuinely new task is learned from labeled target examples. The learner classified both correctly.
:::

### Applications

![Transfer learning application areas](./attachments/NLP%20FFN%20Slide%2085.png)

Transfer learning is applied in image classification, named entity recognition, sentiment analysis, cross-lingual learning, gaming, image recognition, and speech recognition.

<details className="alert alert--info">
<summary>Test Your Understanding</summary>

**Questions**

1. List the five ways of transferring knowledge from the transfer spectrum, and mark which ones change the model's weights and which leave them frozen.
2. A colleague proposes "transferring" a legal LLM to airplane design using a few-shot prompt. Why is this unlikely to work?

**Answers**

1. (1) Change the core model — all weights change. (2) Parameter-efficient fine-tuning — a small subset of weights changes. (3) LoRA — only the small adapter trains; the core stays frozen. (4) Prompt engineering — weights frozen; knowledge transfers purely in-context. (5) Human-in-the-loop / reinforcement learning with human feedback — weights change, driven by human feedback.
2. Few-shot prompting changes no weights at all; it can only elicit knowledge already in the weights. A legal model has no airplane-design knowledge to elicit, so no prompt can surface it — the gap lives in the weights, and only training can put it there. This is why the scenario gradient ends at core change for this case.

</details>

## Fine-Tuning and the Pre-training Pipeline

Fine-tuning is the adaptation option that goes furthest: instead of freezing the borrowed model, it lets the pre-trained weights themselves shift toward the new task. That power comes with conditions — and it sits inside a two-stage economics that explains why borrowing works at all.

### What Fine-Tuning Updates, and When It Fits

![Fine-tuning updates the pre-trained layers when the new data is large and similar](./attachments/NLP%20FFN%20Slide%2086.png)

- **Fine-tuning takes it a step further by allowing the pre-trained layers to be updated.** In freeze-and-adapt, the core stayed frozen and only new or adapter layers trained; here the pre-trained weights themselves move.
- **Beneficial when the new dataset is large enough and similar to the original dataset** on which the pre-trained model was trained.

:::tip[Think It Through]
**Prompt:** Why must the fine-tuning dataset be large enough and similar to the original data? What could go wrong if the pre-trained layers are fully fine-tuned on just 500 examples from a very different domain?

**Answer:** The new data should share the distribution the model was tuned on. A small, very different dataset can nudge the weights in a very different direction, disturbing existing understanding — the performance dip taken to its extreme, commonly called catastrophic forgetting. Freeze-and-adapt is the safer choice for small or distant data. The learner reasoned from distribution similarity and named the forgetting risk.
:::

### The Two-Stage Pipeline

![Huge text to pre-training to base model to cheap fine-tuning pipeline](./attachments/NLP%20LLM%20Pretrain%20Finetune%20Pipeline.png)

Left to right: **huge text** (books, web pages, Wikipedia — billions of words) → **pre-training** (predict the next word, again and again) → **base model** (already knows grammar, facts, style) → **fine-tuning** (a little more training on a small, specific set). The economics below the line: pre-training is **expensive, done once, months of compute**; fine-tuning is **cheap, done many times, hours**. Prompting sits outside both stages — it changes no weights at all, only the input.

The small set in the diagram, "Pustak's reviews", comes from a running story: Kavya, a working student, builds *Pustak*, a word-prediction assistant for her family's bookshop website, and specializes a base model on the shop's own reviews.

The analogy: **an MBBS degree is pre-training** — years of broad study; **a six-month cardiology posting is fine-tuning** — a short specialization built on everything already known. Nobody repeats the MBBS to become a cardiologist.

#### Where does LoRA fit — fine-tuning or freeze-and-adapt?

Both labels apply, in different senses; the apparent contradiction is a vocabulary nesting:

- **Broad sense of fine-tuning:** any extra training after pre-training to specialize the model. Fine-tuning "is done in multiple ways" — **supervised fine-tuning**, which trains the parameters themselves, and **low-rank adaptation**, which trains a small adapter while the core stays frozen. In this sense LoRA *is* a fine-tuning technique.
- **Narrow sense (the fine-tuning slide):** updating the pre-trained layers themselves — the SFT-style full fine-tuning contrasted with freeze-and-adapt.

Mechanically, LoRA belongs to the **freeze-and-adapt family**: the original model stays frozen and a small adapter network trains alongside it — matching the statement that transfer learning freezes the pre-trained weights and trains only the new layers, "which is what we call LoRA." So: fine-tuning in the broad sense, freeze-and-adapt in mechanism.

### A Capstone Worked Problem

A 3-mark exam-style problem ties the module together:

> **(a)** Distinguish between pre-training and fine-tuning in the context of large language models. *(1.5 marks)*
> **(b)** In prompt engineering, what is the difference between zero-shot and few-shot inference? Give a brief few-shot example. *(1.5 marks)*

Exam advice: for each pair, give one line per term, then one line on the difference; write the few-shot example as *real prompt lines* with the expected output. Concrete contrasts — data size, cost, task — earn the marks.

**(a) Pre-training vs fine-tuning**

| | Pre-training | Fine-tuning |
| --- | --- | --- |
| Data | Huge, general text (web, books) | Small, task-specific (e.g., medical notes) |
| Task | Next-word prediction | The target task (e.g., diagnosis, sentiment) |
| Learns | General language: grammar, facts | Specialisation for one job |
| Cost | Very high, done once | Low, done per task |

:::tip[Think It Through]
**Prompt:** Attempt part (a) exam-style: distinguish pre-training from fine-tuning in two or three lines, touching data, task, and cost.

**Answer:** Pre-training builds general language knowledge from massive data via next-word prediction, at very high cost, once; fine-tuning trains that model a little more on a small, task-specific dataset to specialise it, cheaply and repeatably.
:::

**(b) Zero-shot vs few-shot**

![Zero-shot translation prompt versus few-shot prompt with solved pairs](./attachments/NLP%20LLM%20Zero-shot%20Fewshot%20Prompting.png)

Zero-shot gives the task with no examples (*Translate "Hello" to French* → *Bonjour*); few-shot puts a few solved input→output pairs before the question. Written as real prompt lines:

```text
Translate English to French.
Hello -> Bonjour
Dog -> Chien
Cat ->
```

The model predicts *Chat*. Zero-shot = no examples; few-shot = a few worked examples in the prompt; **neither changes the model's weights**.

Where marks are lost: saying few-shot "trains" or updates the model — it does not, the weights are frozen; and giving a few-shot "example" that contains no solved examples.

<details className="alert alert--info">
<summary>Test Your Understanding</summary>

**Questions**

1. Two adaptation jobs: (i) 400 labeled examples from a niche domain quite different from the pre-training data; (ii) a large corpus of medical notes close to the model's pre-training text, wanting deep specialization. For each, choose among full fine-tuning, LoRA-style freeze-and-adapt, or prompting only, and justify.
2. Arrange prompting, LoRA, and full fine-tuning on an axis of "how much do the weights change," and say what persists afterwards for each.

**Answers**

1. (i) LoRA-style freeze-and-adapt: 400 examples from a distant domain fail both conditions (large enough, similar), so adapting a small adapter protects the core from being dragged off-distribution. (ii) Full fine-tuning: a large and similar dataset is exactly the stated condition for letting the pre-trained layers update.
2. Prompting — no weights change; the examples are forgotten when the conversation ends. LoRA — only the small adapter's weights train; the adapter persists while the core stays untouched. Full fine-tuning — the core model's weights adjust; the change is permanent in the model.

</details>

## Module Summary

The module's central problem: large language models are too expensive to train, so practical NLP becomes the art of **borrowing and steering** them. An LLM is the Module 4 next-word network scaled up — decoder-only, large, general-purpose — and everything else follows from that one fact. Prompting steers a frozen model through its input (zero/few-shot, chain-of-thought); generative AI builds products on its ability to continue text; and transfer learning adapts its weights when prompting is not enough, along a spectrum from adapters to full retraining. The two-stage economics — pre-train once at great cost, fine-tune cheaply many times — is what makes the whole arrangement work.

```mermaid
flowchart TD
  NW["Next-word network (Module 4)"] -->|"scale + Transformer"| LLM["LLM: decoder-only, large, general-purpose"]
  LLM --> P["Prompting: weights frozen"]
  P --> PS["zero-shot / one-shot / few-shot"]
  P --> CT["chain-of-thought / tree-of-thought"]
  LLM --> G["Generative AI: new content from learned distributions"]
  G --> AS["Assistant ladder: notification to agentic AI"]
  LLM --> T["Transfer learning: reuse pre-trained knowledge"]
  T --> PE["prompt engineering (no weight change)"]
  T --> LO["LoRA / parameter-efficient fine-tuning"]
  T --> FT["full fine-tuning / core change"]
  T --> HF["human feedback (RLHF)"]
  FT --> EC["Pre-train once (costly) then fine-tune cheaply"]
```

The diagram reads top-down: the scaled next-word machine branches into three ways of using it — steer it with prompts, build generative products on it, or adapt its weights — and the adaptation branch ends in the two-stage economics that justify borrowing.

## Quick Reference

### Definitions and Keywords

- **Large language model (LLM):** a large, general-purpose language model — the next-word network scaled to billions of parameters and a huge corpus — that can be pre-trained and then fine-tuned for specific purposes.
- **Decoder-only Transformer:** an LLM architecture with only the generating half — no separate encoder stage — that treats the prompt as text to be continued.
- **Hallucination:** a fluent, confident, but false output, possible because the next-word objective rewards probable continuations, not true ones.
- **Pre-training:** the expensive, done-once stage — next-word prediction on a huge general corpus — producing a base model that knows grammar, facts, and style.
- **Base model:** the pre-trained general model that applications borrow rather than train their own.
- **Fine-tuning:** a short extra round of training on a small, specific dataset; broadly any post-pre-training specialization (including LoRA), narrowly the updating of the pre-trained layers themselves.
- **Supervised fine-tuning (SFT):** fine-tuning that trains the model's parameters themselves on domain data.
- **LoRA (low-rank adaptation):** fine-tuning in which the core stays frozen and only a small adapter layer in front of it trains.
- **Parameter-efficient fine-tuning:** adaptation that updates only a small subset of parameters.
- **General purpose:** exploiting the commonality of human languages — one broad language foundation serving many domains, like school English reused across subjects.
- **Mixture of Experts:** an architecture with significantly fewer parameters yet improved capability, showing that a huge parameter count is a tendency of LLMs, not a law.
- **Prompt:** the input text supplied to an LLM, treated as base text to continue.
- **Completion:** the returned text — the prompt echoed plus the generated continuation.
- **Context window:** the total text an LLM can take in at once, typically a few thousand words; the grown-up sliding window.
- **Prompt engineering:** the skill of designing precise, concise, accurate prompts to steer a frozen model — precision being the most important.
- **In-context learning:** a large model picking up a task from the prompt itself, with no weight change and no backpropagation.
- **Zero-shot inference:** stating the task with no examples.
- **One-shot inference:** giving one solved example before the query.
- **Few-shot inference:** giving a few solved input–output examples before the query; the examples teach the pattern or procedure and are forgotten when the conversation ends.
- **Chain-of-thought (CoT) prompting:** eliciting explicit intermediate reasoning steps before the answer; each step becomes context conditioning the next prediction.
- **Tree-of-thought (ToT) prompting:** exploring several branching lines of reasoning in parallel.
- **Discriminative model:** learns the boundary between classes, $P(\text{label} \mid \text{input})$, to classify or predict; typically trained on labeled data.
- **Generative model:** learns the patterns and distribution of the data itself and can create new, similar data.
- **Generative AI:** AI that creates new content from a statistical model learned from existing content; the response need not have appeared in training.
- **Assistant capability ladder:** notification → FAQ → contextual → personalized → autonomous organization of assistants, increasing in conversation, memory, and initiative.
- **Agentic AI:** LLM plus acting capability — assistants (or organizations of assistants) that carry out tasks and run operations, not just emit text.
- **Transfer learning:** using a pre-trained model as the starting point for a related task or domain, reusing its general features and patterns.
- **Transductive transfer:** same task, new domain/distribution, no labeled target data — e.g., domain adaptation; the focus of most NLP transfer research.
- **Inductive transfer:** a different target task learned from available labeled target data, via multi-task training or pre-training then adaptation; never zero-shot.
- **RLHF / human-in-the-loop:** reinforcement learning with human feedback, another way of adapting a model under the transfer umbrella.
- **Catastrophic forgetting:** the extreme of the fine-tuning dip — new learning disturbing existing understanding, a risk when fully fine-tuning on small, distant data.

### Exam Formulas

This module is conceptual; it introduces no new computational exam formulas. The expressions needed for recall are:

- **What a generative language model learns:**

$$
P(\text{next word} \mid \text{history})
$$

- **What a discriminative model learns:**

$$
P(\text{label} \mid \text{input})
$$

- **The chain-of-thought past-paper calculation** (train problem): $\text{speed} = \dfrac{\text{distance}}{\text{time}} = \dfrac{240 \text{ km}}{4 \text{ h}} = 60 \text{ km/h}$, written out step by step.
