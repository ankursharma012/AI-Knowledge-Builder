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

### **Important concepts to remember**

1. **Parametric memory:** Knowledge encoded in the LLM's model parameters. It can contribute to procedural and semantic memory.
2. **Context window:** The information currently available to the LLM during inference. It is commonly used for working memory.
3. **External memory:** Information stored outside the LLM, such as databases, files and vector databases.
4. **Retrieval:** The process of fetching relevant external information and bringing it into the LLM's context.

Remember the four categories using this simple distinction:

- Procedural = How
- Semantic = What
- Episodic = Past
- Working = Now

# **2. Memory in detail

## **A. Short-Term or Working Memory

Short-term memory in agents is the information it has about recent interactions, typically the ongoing conversations with the user or the behavior of the LLM. Without short-term memory, the LLM or agent does not know what was said before and therefore does not retain any information.

**Conversation Memory**
The most fundamental way of adding memory to the messages is tracking the conversation history, which acts as a context for generating responses. The conversation is generally formatted as messages demonstrating the differences between system prompts, the user's query and the LLM's answer.

![](images/conversation-history.png)

As seen above, the query (“What is my favorite animal?”) does not trigger the LLM to recall the past on its own. Rather, it is provided with the entire conversation history, which contains the relevant information, namely that the user loves flamingos. 

![](images/conversationhist2.png)
Thus every query has conversation history which helps LLM understand the context fully.

However, most LLMs have limited context window, which is the number of tokens(both th einput and output tokens) that the LLM can process. As the conversation history grows, the number of token grows and if the conversation history gets too large, it will not fit with in the context window - which might cut the answer short or even prevent the LLM from processing the prompt at all. 

To avoid this, several techniques are used to provide the conversation history without filling up the context window.

### **1. Trimming**
Trim the messages as they grow. Whenever number of messages grow too large for LLM's context wondow to handle, simply remove the first few interactions until it fits that window.
But this may also remove information which may or may not be relevant to the future queries.

![](images/Trimming.png)


### **2. Summarisation**

Another technique is to employ another LLM to summarise the conversation history. After each conversation turn, he same or another LLM will summarize. it and add it to the full summary of the conversation.

![](images/summarise1.png)

As shown below created summary can be then given to LLM along with the query to get answer from LLM. Though this may save some context window space, this is much slower.

![](images/summar2.png)

Stacking summaries is not the only method of summarization. Instead of adding a summary of the most recent query/answer pair each time, you can instead summarize the conversation history of the last five conversations. Likewise, you can decide to maintain one summary and ask the LLM to update it after each conversation. Below figure illustrates such a method where conservation turns 1 through 5 are summarized but not turn 6.

![](images/summar3.png)


Maintaining the conversation history can be a difficult task and requires understanding what is important: the entire history, the recent history, or a summarized variant. Any summarised approach may result in loosing important information.