# **1. Memory in Agents**

## **A. Introduction**

As such LLMs are stateless and information is not persisted across calls. The interactions that you have with hosted LLMs like ChatGPT etc. are not regular LLMs, but they are augmented with modules like memory and tools.

![](images/LLMsNoMemory.png)

Without memory, a personal assistant agent wouldn’t be able to remember past conversations. Without memory, a coding agent wouldn’t understand your entire codebase. Without memory, an agent would forget that it has already taken an action and keep on repeating it.

What information to store and what to delete has important implication on behaviour of an agent. Memory allows agents to learn from past experiences and enables agents to learn and evolve by interacting with environmenta nd storing the feedback.

## **B. Types of Memory in AI Agents**

Memory for LLMs tend to follow human memory types as the agents that we attempt to create are modelled after human behavior.

Memory allows an AI agent to retain information, learn from past interactions, and use relevant knowledge when performing tasks.

There are four commonly discussed types of memory:

### **1. Procedural Memory – How to do things**

Stores knowledge about procedures, skills, workflows and patterns for performing tasks.

- **Examples:** Writing Python code, following coding standards, using APIs, executing workflows.
- **Where stored:** LLM parameters (weights), system prompts, external instructions or reusable skills.
- **Purpose:** Helps an agent understand how to perform a task.

### **2. Semantic Memory – What you know**

Stores factual knowledge, concepts and information about the world.

- **Examples:** Python syntax, company policies, product documentation, technical concepts.
- **Where stored:** LLM parameters, knowledge bases, databases, vector databases.
- **Purpose:** Helps an agent retrieve and use relevant knowledge.

### **3. Episodic Memory – What happened**

Stores information about past experiences, interactions and events. Its a persistent records of past interactions and experiences that can be retrieved when relevant.

- **Examples:** Previous conversations, tasks completed, user preferences expressed during interactions, outcomes of previous actions.
- **Where stored:** Conversation history, databases, memory stores or logs.
- **Purpose:** Helps an agent learn from previous experiences and maintain continuity.

### **4. Working Memory(short term memory) – What you are doing now**

Information available to the agents to complete the current tasks, including recent conversation history. An agent can therefore use working memory to maintain a conversation and episodic memory to recall previous conversations, even after the original context window is gone.

- **Examples:** Current user request, intermediate results, tool outputs, current task status and reasoning context.
- **Where stored:** LLM context window, agent state or temporary storage.
- **Purpose:** Helps an agent maintain context and manage multi-step tasks.

### **Comparison of memory types**

| Memory type | Key question         | Example                          |
| ----------- | -------------------- | -------------------------------- |
| Procedural  | How do I do it?      | How to write Python code         |
| Semantic    | What do I know?      | Python is a programming language |
| Episodic    | What happened?       | Previously fixed a Python error  |
| Working     | What am I doing now? | Currently debugging Python code  |

### **How they work together**

Imagine you ask an AI coding agent to develop a Python application.

![](images/memory2.png)

## **Important concepts to remember**

1. **Parametric memory:** Knowledge encoded in the LLM's model parameters. It can contribute to procedural and semantic memory.
2. **Context window:** The information currently available to the LLM during inference. It is commonly used for working memory.
3. **External memory:** Information stored outside the LLM, such as databases, files and vector databases.
4. **Retrieval:** The process of fetching relevant external information and bringing it into the LLM's context.

Remember the four categories using this simple distinction:

- Procedural = How
- Semantic = What
- Episodic = Past
- Working = Now

