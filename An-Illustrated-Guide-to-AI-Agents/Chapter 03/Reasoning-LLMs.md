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

