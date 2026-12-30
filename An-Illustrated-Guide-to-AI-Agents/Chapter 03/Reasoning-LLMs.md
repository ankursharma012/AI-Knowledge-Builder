# **1. Some concepts in LLMs**

## **A. Model Size**

Think of **model size as the learning capacity of a human brain**.

In an LLM, model size refers to the number of **parameters** (adjustable numerical values) that the model learns during training.

### **Simple example**

Imagine teaching two students to understand English:

- **Student A (smaller model):** Can learn basic grammar, common words and simple sentence structures.
- **Student B (larger model):** Has greater capacity to learn more complex grammar, subtle language patterns, relationships between concepts and different contexts.

Similarly, consider these two hypothetical LLMs:

| Smaller LLM                         | Larger LLM                                  |
| ----------------------------------- | ------------------------------------------- |
| Fewer parameters                    | More parameters                             |
| Learns simpler patterns             | Can learn more complex patterns             |
| May struggle with complex reasoning | Has greater potential for complex reasoning |
| Lower learning capacity             | Higher learning capacity                    |

### **What exactly are parameters?**

Think of parameters as thousands or millions of tiny adjustable knobs inside the model.

During training, the model adjusts these knobs to learn patterns from the training data.

For example, when learning the relationship:

*The capital of Australia is Canberra.*

The model adjusts its parameters to learn associations between Australia, capital and Canberra.

A larger model has more parameters available to capture complex relationships and patterns.

**Remember:**

Model size does not mean the model has more information stored like a hard drive. It means it has greater capacity to learn and represent patterns from information.

One important distinction: A larger model doesn't automatically perform better. It also needs sufficient quality training data and computing resources to make effective use of its additional parameters.

## **B. Train Time Compute vs Test Time Compute
The easiest way to understand the difference is:

- **Train-time compute:** Computing power used to teach the LLM.
- **Test-time compute (inference-time compute):** Computing power used when the trained LLM is answering a user's question.

Let's understand with an example.

### **Train-time compute**

Imagine you are teaching a student mathematics.

You give the student thousands of maths problems, explanations and examples. The student practises repeatedly and adjusts their understanding until they learn the concepts.

Similarly, during LLM training:

- The model processes enormous amounts of training data.
- It performs calculations to predict the next token.
- It compares predictions against the expected answers.
- It adjusts its parameters to reduce prediction errors.

**Objective:** Make the model smarter by improving its learned parameters.

### **Test-time compute**

Now imagine the student has completed their education and is sitting for an exam.

When given a difficult question, the student might:

- Spend more time thinking.
- Break the problem into smaller steps.
- Explore different possible solutions.
- Check their answer before submitting it.

Similarly, during LLM inference:

- The model receives a user prompt.
- It performs additional reasoning calculations.
- It may generate intermediate reasoning steps.
- It may evaluate and refine possible answers before responding.

**Objective:** Improve the quality of the answer without necessarily changing the model's parameters.

### **Side-by-side comparison**

| Aspect     | Train-time compute | Test-time compute                         |
| ---------- | ------------------ | ----------------------------------------- |
| When?      | Before deployment  | When answering questions                  |
| Purpose    | Teach the model    | Improve its response                      |
| Parameters | Updated            | Generally unchanged                       |
| Data       | Training dataset   | User's prompt and available context       |
| Compute    | Used for learning  | Used for reasoning and generating answers |

![](images/test-time-train-llm.png)

### **Practical example**

Suppose you ask an LLM:

**"What is 17 × 24?"**

**Without additional test-time reasoning**

The model generates an answer directly based on patterns learned during training.

**408**

**With additional test-time reasoning**

The model spends additional computation breaking down the problem:

- 17 × 20 = 340
- 17 × 4 = 68
- 340 + 68 = 408

**408**

The second approach uses more computation at inference time to improve the reliability of the answer.

### **Why is test-time compute becoming important?**

Traditionally, improving LLM performance focused heavily on making models bigger and training them with more data.

However, researchers have found that giving models more computational resources *while answering questions* can also improve performance, particularly for complex reasoning tasks.

For example, models can spend more time exploring solutions to:

- Mathematical problems.
- Complex coding challenges.
- Logical reasoning.
- Multi-step problem solving.

So in summary,
- **Train-time compute = Learn better.**
- **Test-time compute = Think harder.**

One important distinction: test-time compute doesn't automatically make every answer better. It provides the model with more opportunities to reason, verify and improve its response.

## **C. Techniques to improve LLM performance using test-time compute
These are two techniques used to improve LLM performance using **test-time compute**. Both aim to improve the quality of the answer by allowing the model to do more than simply generate one response.

Let's understand them with simple examples.

### **Search against verifiers**

**Meaning:** Generate multiple possible answers, evaluate them using a verifier, and select the best answer.

Think of it like a student solving a maths problem multiple times and then checking which solution is correct.

**Example:**

Question: What is 17 × 24?

The LLM generates three possible answers:

**Possible answers generated by the LLM**

Answer A: 398

Incorrect

Answer B: 408

Correct

Answer C: 418

Incorrect

**Verifier checks the answers**

The verifier evaluates the generated answers and identifies Answer B as correct.

Selected answer: 408

A verifier could be:

- A separate AI model trained to evaluate answers.
- A mathematical calculation or code execution.
- A rule-based checking mechanism.

**Key idea:** Generate multiple answers → Verify → Select the best answer.

### **Modifying proposal distribution**

**Meaning:** Train the model's thinking process so that it becomes better at generating useful reasoning paths and finding correct answers.

Let's understand the terminology first.

- **Proposal:** A possible answer or reasoning path generated by the model.
- **Distribution:** The probability of generating different possible answers or reasoning paths.

An LLM generates tokens based on probability distributions. By changing how it generates responses, we can encourage it to explore more useful reasoning paths.

**Example:**

Question: A shop sells an item for $100 after a 20% discount. What was its original price?

Imagine two approaches:

**Before improving the thinking process**

The model might generate an incorrect reasoning path:

- Original price = $100 - 20%
- Answer = $80

Incorrect reasoning

**After improving the thinking process**

The model has been trained to reason more effectively:

- $100 represents 80% of the original price.
- Original price = $100 ÷ 0.8
- Answer = $125

Correct reasoning

The important distinction is that the model's generation process has been trained to favour more effective reasoning paths rather than simply generating an answer based on its initial instinct.

### **What's the difference?**

| Aspect     | Search against verifiers                    | Modifying proposal distribution                 |
| ---------- | ------------------------------------------- | ----------------------------------------------- |
| Approach   | Generate multiple answers and evaluate them | Improve how the model generates reasoning paths |
| Main focus | Selecting the best answer                   | Generating better candidate answers             |
| Analogy    | Solve multiple times and check the answers  | Learn a better problem-solving approach         |

### **Remember this for your AI notes**

- **Search against verifiers:** Generate several solutions and use a verifier to identify the best one.
- **Modifying proposal distribution:** Train the model's thinking process to generate better reasoning paths and solutions.

**The bigger picture:** Both techniques aim to improve LLM reasoning by allocating additional computation during inference, rather than relying entirely on the knowledge and patterns learned during pre-training.

![](images/reasoning10.png))

## **D.Zero shot vs few shot**
**Zero-shot** and **few-shot** describe how many **examples** you include in your prompt to show the LLM what you want before asking your real question.

* **Zero-shot:** Give **0 examples**—just the instruction and your query. You rely on the model's existing pre-training and instruction tuning.
* **Few-shot:** Give **2 or more examples** (input + desired output) in the prompt—often using `user`/`assistant` pairs—to demonstrate the exact format, tone, or logic before your real query. *(With exactly 1 example, like your flamingo snippet earlier, it's called **one-shot**.)*

## **E. Reinforcement Learning**

Reinforcement learning (RL) is a way of training an AI through trial, error, and feedback. Instead of giving the model a textbook of exact answers to copy, you let it try actions, score the result with a reward (or penalty), and adjust it to chase higher scores over time.
**The Core Loop**
1. State: The current situation (for an LLM, the prompt and any conversation/tool history so far).
2. Action: What the model chooses to do (generate the next token, reply, or emit a tool call).
3. Reward: A score telling it how well that action turned out (e.g., +1 for a correct result, 0 or -1 for a failure).
4. Update: Nudge the model's parameters so actions that led to higher rewards become more likely next time.

**Reinforcement learning (RL)** is a way of training a model by **trial, error, and rewards**—you score its attempts and adjust it to chase higher scores. 
**SFT (Supervised Fine-Tuning)** trains by **imitation**—you feed exact `(input, ideal output)` pairs and teach it to copy them.

* **SFT example:** Show the model a CVE alert and the exact 3-bullet triage summary you want; it learns the template.
* **RL example:** Have the model draft a triage summary, run an automated check/grader (`+1` pass, `0` fail), and push it toward whatever earns the highest score.

## **F. Cold Start problem**
"Cold start" problem happens when you send an AI straight into reinforcement learning(RL) without first giving it a few examples of how to behave(supervised fine-tuning SFT).

The issue is that RL only grades the final outcome. If you skip the "show me how" step first, the model will figure out how to get the right answer-in whatever messy way works for it.
So to prevent cold start problem, you fine tune(SFT) the AI model first; then apply reinforcement learning.

## **G. What is Latent Space ?**
Understand these two words:

+ Latent: Hidden or not directly observable
+ Space: A mathematical environment where information is represented

Therefore, Latent Space is a hidden mathematical representation where an AI model organises and captures information it has learned. You can't read it like a document, but need mathematical techniques to interpret it.
It is not a physical storage location; but a mathematical representation learned and used by the neural network.

**How does this work in an LLM ?**
Consider the sentence:

"The dog is playing in the garden."

An LLM processes the text and converts tokens into numerical representations.

These representations are processed through the neural network, allowing the model to capture relationships and contextual meaning.

For example, it can learn that:
- Dog refers to an animal.
- Playing describes an activity.
- Garden is a location.
- The words have a particular contextual relationship.
The model uses these learned representations to predict what token should come next.

## **H. How an LLM processes input ?**
This paragraph is explaining **how an LLM generates a step-by-step reasoning response (Chain-of-Thought) and how it processes each newly generated token.**

There are a few technical terms here, so let's break them down using an example.

**1. First, understand the basic idea**

Suppose you ask an LLM:

**"What is 15 × 12? Explain your reasoning."**

The model doesn't necessarily generate the entire answer at once. It generates the response one token at a time.

For example:

**Step-by-step token generation**

1. **Initial input**

   What is 15 × 12? Explain your reasoning.
2. **Generate token 1**

   "15"
3. **Generate next token**

   " × "
4. **Generate next token**

   "12"
5. **Continue generating**

   "= 180"
6. **Continue generating**

   "Therefore, the answer is 180."

Each newly generated token becomes part of the input for generating the next token.

This process is called **autoregressive generation**.

**2. What happens internally?**

Let's understand the technical terms in your paragraph.

**A. Input is processed**

The LLM receives your question and converts the tokens into numerical representations (embeddings).

These are processed through the neural network, particularly its Transformer layers.

**B. Last hidden state**

This is an important concept.

As the input passes through the Transformer layers, the model produces hidden-state representations.

Think of a hidden state as a numerical representation containing contextual information about the input.

The **last hidden state** refers to the representation at the final input position, after processing through the model's layers.

For example, after processing:

"What is 15 × 12?"

The last hidden state contains contextual information that the model uses to predict what token should come next.

**C. Sampling the next token**

The model uses the last hidden state to calculate probabilities for possible next tokens.

For example:

| Possible next token | Probability |
| ------------------- | ----------- |
| 180                 | 60%         |
| Let's               | 20%         |
| The                 | 15%         |
| Other               | 5%          |

These probabilities are illustrative.

The model selects a token based on its generation strategy (sampling or greedy selection).

**D. The generated token becomes part of the input**

Suppose the model generates:

"180"

The input is now effectively:

"What is 15 × 12? Explain your reasoning. 180"

The model processes the updated sequence to predict the next token.

This continues until the response is complete.

**3. Understanding the complete process visually**

**Original input**

"What is 15 × 12?"

**Transformer processes input**

Produces hidden states

**Last hidden state**

Used to calculate next-token probabilities

**Next token generated**

"180"

**Updated input**

Original input + "180"

Repeat the process to generate the next token.

**4. What does the last sentence mean?**

Your book says:

*"In other words, the last hidden state is only used to generate the next token."*

This means:

The model doesn't generate the entire response from one hidden state.

Instead:

1. The last hidden state is used to predict the next token.
2. The next token is added to the input.
3. The model processes the updated sequence.
4. A new last hidden state is produced.
5. That new hidden state is used to predict the following token.

This is repeated throughout generation.

Technically, the model can also retain and reuse previous key-value representations through a KV cache, rather than recomputing everything from scratch.

Latent space reasoning explores a different approach: allowing the model to perform intermediate reasoning in its internal numerical representations, without necessarily converting every reasoning step into visible text tokens.

This can potentially make reasoning more efficient.

**Key takeaways**

- **Chain-of-Thought:** The LLM reasons by generating a sequence of text tokens, one at a time.
- **Autoregressive generation:** Each newly generated token is appended to the input to predict the next token.
- **Hidden state:** An internal numerical representation of the input after processing through the neural network.
- **Last hidden state:** The representation at the final sequence position, used to predict the next token.
- **Latent space reasoning:** Reasoning using internal numerical representations rather than relying entirely on explicitly generated text.

**The fundamental difference to remember:** Traditional CoT makes intermediate reasoning explicit in text, whereas latent reasoning can perform intermediate computation in the model's hidden representations.


# **2. Reasoning in LLMs**

Reasoning in LLMs attempt to mimic human thoughts by generating thoughts through tokens before giving a final answer. These tokens explain LLM;s chain-of-thought and allow reasoning LLMs to break down a problem into smaller steps(often called reasoning steps or thought process)

![](images/reasvsnonreas.png)

Non-reasoning LLMs generate responses quickly based on patterns learned during training and without explicit thinking.
Reasoning LLMs inside AI Agent is crucial because it help them generate more deliberate step-by-step analyses, explicitly work through problems and catch errors that non-reasoning LLMs might miss.

![](images/reasoning2.png)

AI agents need reasoning to devise a plan, decide on the actions they take, and reflect on the results. This is especially true for planning out actions and reflecting on them. For instance, in typical AI-assisted coding environments, such as Cursor and Cline, the agents might create special Markdown files to track their plan and revise when necessary.


## **A.Paradign shift from Train-Time compute to Test-Time Compute**

To improve performance of LLMs during pre-training, developers used to focus on three main factors:

+ Increasing the model size (number of parameters) - A larger model has more parameters (adjustable numerical values), giving it greater capacity to learn and represent complex information, patterns and relationships from training data. This helps the model better understand context and generate more relevant and accurate tokens.
+ Increasing the dataset size (number of tokens) - More training tokens → Bigger Dataset size → More learning examples that model is exposed to → Broader knowledge and pattern recognition → Better generalisation → More relevant and accurate responses.
+ Increasing compute (number of floating point operations per second [FLOPs]) - More compute allows the model to perform more mathematical operations during training. This enables it to process larger datasets, train larger models or perform additional training iterations. Through repeated prediction and error correction, the model improves its parameters and becomes better at recognising patterns and predicting the next token.

![](images/reasoning5.png)

Train-time compute means a focus on increasing pre-training and post-training resources, and little attention is spent on inference. This generally applies to non-reasoning LLMs

![](images/reasoning6.png)

In contrast, test-time compute focuses more on scaling inference; and allows reasoning LLMs to think longer i.e. they will use more tokens(thinking tokens) to derive their answers

![](images/reasoning7.png)

![](images/reasoning8.png)

![](images/reasoning9.png)

### **1.Categories of Test-Time Compute**

Two categores:
1. Search against verifiers - Sampling many answers and selecting best one.
2. Modifying proposal distribution - Tuning the mdoel in a way that it outputs improved reasoning step.

Due to its focus on sampling generations, search against verifiers is output-focused, whereas modifying the proposal distribution is input-focused since it focuses on either training or prompting the model.

![](images/reasoning11.png)

Search against verifiers uses two types of reward models or verifiers:
+ Outcome Reward Model(ORM)
+ Process Reward Model(PRM)

![](images/reasoning12.png)

each Process Reward Model scores a specific part of these reasoning steps and aggregates the scores. Although it starts out strong, reasoning step 2 makes a mistake and is scored low by the PRM. However, the very next reasoning step corrects its mistakes, which is scored highly by the PRM.

![](images/reasoning13.png)

## **B.Prompt Engineering**

Non-reasoning LLMs are able to output reaosning traces using a technique called Chain-of-Thought(CoT). CoT prompting requires the model to explain its reasoning process by specifying that in the prompt and are referred to as one-shot prompting or few-shot prompting. One-shot prompting uses a single example to demonstrate a task or targeted behavior while few-shot prompting uses two or more examples, which tends to result in higher accuracy as it helps the model recognize patterns.

![](images/reasoning14.png)

You can also update the LLM code in the tiny-agent for this. First example is without asking LLM to reason

![](images/reasoning15.png)
![](images/reasoning16.png)
![](images/reasoning17.png)

## **C.Native Reasoning in LLMs**
## **Native Reasoning – Summary for AI Notes**

**Native Reasoning** means an LLM has been specifically trained to perform reasoning, rather than relying on prompting techniques (such as asking it to think step by step) to encourage reasoning.

### **1. Role of Chat Templates**

A chat template provides a structured format that helps the model distinguish between:

- System instructions
- User messages
- Model responses

It uses special tokens to identify different roles and control the conversation.

### **2. Important special tokens (Gemma 4 example)**

| Special token     | Purpose                                                              |
| ----------------- | -------------------------------------------------------------------- |
| `<bos>`           | Marks the beginning of a sequence.                                   |
| `<\\|turn>system` | Marks the beginning of system instructions.                          |
| `<\\|turn>user`   | Marks the beginning of a user message.                               |
| `<\\|turn>model`  | Marks the beginning of the model's response.                         |
| `<turn\\|>`       | Marks the end of a turn.                                             |
| `<\\|think\\|>`   | Enables the model's reasoning mode when included in the system turn. |

### **3. How Native Reasoning works**

- The model is trained using reasoning examples through techniques such as supervised fine-tuning (SFT) and reinforcement learning (RL).
- Special tokens and chat templates help the model identify when to reason and when to respond.
- Including `<|think|>` in the system turn enables reasoning in the Gemma 4 example.
- Removing it disables the reasoning mode.

### **4. Practical example**

**User question:**

"I saw 6 flamingos. 2 flew away. 1 hid behind a tree. How many can I see?"

**Model's internal reasoning:**

- Started with 6 flamingos.
- 2 flew away, leaving 4.
- 1 is hiding behind a tree.
- Therefore, only 3 are visible.

**Final answer:** You can see 3 flamingos.

### **5. Key takeaway**

Traditional prompting techniques encourage an LLM to reason by explicitly asking it to think step by step (Chain-of-Thought).

With Native Reasoning, the model has already been trained on reasoning examples using SFT and RL. Its chat template and special tokens help activate the appropriate reasoning behaviour.

**Remember:**

- Chat template = Defines the structure of the conversation.
- Special tokens = Tell the model which role or behaviour is expected.
- Native reasoning = Reasoning capability learned during model training, rather than relying entirely on prompting tricks.

# **3. Emerging directions in Reasoning Research**

LLM reasoning is evolving beyond text-based reasoning. Three important research directions are:

1. Multi-modal reasoning
2. Efficient reasoning
3. Latent space reasoning

## **1. Reasoning in Multi-Modal LLMs**

**Meaning:** Enabling LLMs to reason using different types of input, such as text, images, audio and video, rather than just text.

**Key techniques:**

- **Multi-modal Chain-of-Thought (MCoT):** Uses a two-stage process:
  1. Combines text and visual inputs to generate an explicit reasoning process.
  2. Uses that reasoning together with the original inputs to generate the final answer.
- **Llava-Chain-of-Thought:** Uses four stages of reasoning data: summary, caption, reasoning and answer. This data is used to fine-tune vision LLMs.
- **Reason-RFT:** Uses two stages:
  1. Supervised fine-tuning (SFT) to activate reasoning capabilities.
  2. Reinforcement learning (RL) to improve reasoning and generalisation.

Reason-RFT uses three types of rewards:

- Mathematical: Rewards numerical accuracy.
- Function-based: Rewards correct transformation steps.
- Discrete-valued: Rewards exact categorical or integer answers.

**Key takeaway:** Multi-modal LLMs need reasoning training adapted to images, audio and other modalities, not just text-based reasoning examples.

## **2. Efficient Reasoning**

**Meaning:** Improving LLM reasoning while reducing the amount of computation required during inference (test-time compute).

Generating long reasoning traces or exploring multiple solutions can be computationally expensive.

**Key techniques:**

**A. Chain-of-Draft (CoD)**

- Instead of generating lengthy Chain-of-Thought (CoT) explanations, the model generates short intermediate reasoning steps.
- Each reasoning step is kept concise (the paper suggests five words as a guideline).
- Aims to maintain similar performance while reducing token usage and computation.

**B. Token-budget-aware LLMs**

- Models are trained to adjust the length of their reasoning based on problem complexity.
- Simple problems require shorter reasoning; complex problems can use longer reasoning.

![](images/reasoning19.png)
![](images/reasoning20.png)

**C. Length rewards through reinforcement learning**

- Models receive rewards for producing short, correct answers.
- Lengthy or incorrect reasoning can receive penalties.
- The goal is to balance accuracy with reasoning efficiency.

**D. Hybrid reasoning**

- Introduces thinking and non-thinking modes.
- Example: Qwen3 uses `/think` and `/no_think`
- Thinking mode enables additional reasoning, while non-thinking mode generates answers without extended reasoning.

**Key takeaway:** Efficient reasoning aims to achieve accurate answers using fewer reasoning tokens and less computation.

## **3. Reasoning in Latent Space**

**Meaning:** Instead of generating visible text for every reasoning step, the model performs intermediate reasoning using internal numerical representations (hidden states).

Traditional Chain-of-Thought makes reasoning explicit, whereas latent reasoning performs it internally.

**Key techniques:**

**A. Chain-of-Continuous-Thought**

- Traditional CoT generates one text token at a time.
- Chain-of-Continuous-Thought uses the last hidden state directly as the next input instead of generating and embedding a new text token.
- Special tokens distinguish the beginning and end of internal reasoning:
  - `<bot>` = Beginning of thought.
  - `<eot>` = End of thought.
- The model can then generate its final answer.

**B. Continuous Chain-of-Thought via Self-Distillation (CODI)**

Uses two models:

- **Teacher model:** Learns explicit reasoning using Chain-of-Thought training data.
- **Student model:** Learns implicit reasoning using hidden representations rather than visible reasoning tokens.

The teacher's answers and the student's answers are compared during training, using an additional loss to transfer the teacher's reasoning capabilities to the student.

**Key takeaway:** Latent reasoning allows models to perform intermediate reasoning internally without generating lengthy visible reasoning traces.

## **4. Quick comparison**

| Research direction     | Main objective                      | Approach                                              |
| ---------------------- | ----------------------------------- | ----------------------------------------------------- |
| Multi-modal reasoning  | Reason across different input types | Combine text, images, audio and video with reasoning. |
| Efficient reasoning    | Reduce inference cost               | Generate shorter, more adaptive reasoning traces.     |
| Latent space reasoning | Reason without explicit text tokens | Use internal hidden representations.                  |

## **5. Important concepts to remember**

- **MCoT:** Combines visual and textual information to generate reasoning.
- **CoD:** Uses short reasoning steps instead of lengthy explanations.
- **Token-budget-aware LLM:** Adjusts reasoning length based on problem complexity.
- **Hybrid reasoning:** Allows thinking to be switched on or off.
- **Latent space reasoning:** Performs reasoning using internal numerical representations.
- **Chain-of-Continuous-Thought:** Uses hidden states directly instead of generating intermediate text tokens.
- **CODI:** Transfers explicit reasoning from a teacher model to a student model through self-distillation.

**Overall takeaway:** The future of LLM reasoning is focused on three things: reasoning across different modalities, reasoning more efficiently, and reasoning internally without necessarily generating visible text for every thought.

