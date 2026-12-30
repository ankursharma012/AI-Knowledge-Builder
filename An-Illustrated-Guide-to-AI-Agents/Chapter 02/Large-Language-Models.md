# **1. What is reasoning in LLM**

Reasoning in LLM is the ability to work through a problem step by step before giving a final answer; rather than jumping straight to the answer in a single pass.

Normally, an LLM predicts the next token immediately. For simple questions("What is the capital of Australia?"), that works great. For harder tasks - like debugging code, solving math, or comparing trade-offs - jumping straight to answer may lead to mistakes.

## **A. How It Works Under the Hood**

Instead of going directly from Prompt → Answer, a reasoning model does:
Prompt → Internal steps (plan, check assumptions, backtrack if wrong) → Final Answer
This is commonly called Chain-of-Thought (CoT) reasoning. Earlier models only did this when you prompted them ("think step by step"). Modern reasoning models are specifically trained (often with reinforcement learning) to do it automatically, verify their own work, and catch errors before responding.

# **2 Large Language Models**
LLM powers agents to go from observations to actions.

![Agent acts as a bridge between user and environment](images/Agents-bridge.png)

Unrollling the above loop with an example:

1. The user asks the agent a question.
2. The agent uses a web search tool, effectively pulling in information from the environment.
3. The retrieved information is presented to the agent, which decides that it now has enough information to answer the user’s question.
4. The agent prints out its answer to the user.

![Agent acts as a bridge between user and environment](images/Agents-Bridge2.png)

In LLM-backed agents, the LLM is tasked with processing the user query, choosing the right action, processing the feedback or observation resulting from the action, and communicating back to the user.

## **A. What you should know about LLMs**
Language models are systems trained to predict and generate text sequences. Their inputs and outputs are best understood initially as sequences of words, or more precisely, tokens—which can be words, parts of words, numbers, or punctuation.

This one step of generating this output text is actually a loop where the model generates a token, adds it to the input, and then processes this new input again to generate the next token. 

## **B. From Language Modeling to Powering Agents**
LLMs that power agents start out as a general language models, called base language model. These are then subsequently trained, called post-training, to support agents.

## **C. System prompt**

Language models are most often deployed by one entity, say a company, to serve a set of users, say the employees of the company. The party that deploys the model needs a way to describe the expected behavior of the model in a way that takes precedence over what the end users ask of the model.

This is the role of the system prompt: a privileged input that shapes model behavior before the model sees a single token from the user. Because it’s baked into how the model is used rather than how it’s trained, system prompts let deployers customize behavior without touching the underlying model.

Below example shows how a system prompt is added to the beginning of a user message. We also see a simple example of a formatting style that identifies the various parts of the input and output.

![](images/system-prompt.png)

## **D. Multi-Turn Conversations**
Popular LLM systems like ChatGPT are modeled as a conversation between a user and an AI chatbot. This way, the LLM can keep track of a longer conversation and identify who said what in the history of the conversation.

The conversation formats define a specific way for a language model to take an action. The LLM outputs a specific format, choosing a software function to invoke. The agentic software wrapper around the language model looks for these patterns and calls the functions that the LLM is trying to invoke. These functions are usually listed in the system prompt telling the LLM what actions are available to it.

Below is an example of a message passed to an LLM. It has a system prompt, multiple turns in the chat history, and a final question asked by the user. The LLM responds by choosing to call a web search tool to retrieve the information required to answer the question.

![](images/conversations-llm.png)

## **E. Training an LLM**

LLMs go through two major phases of training: pre-training and post-training. Pre-training is where they get their name from, because they are trained on a language processing task called language modeling.

### **Pre-training: language modeling**

Language modeling is the task of presenting a model with a sequence of words (or more precisely, tokens) and asking it to predict the next word that is most likely to appear. This phase requires vast amounts of data and it takes a major part of the computing done during the training process.

![](images/pre-training.png)

At the start, the model under training would almost always guess incorrectly, which is part of the process. Now that we have its wrong prediction and the correct word, we plug them both in our loss calculation and update the weights of the model so that next time it has a better chance of making the right prediction. This is done billions of times and in the end results in a base model.
![](images/pre-training2.png)

### **Post-training: supervised fine-tuning**

Base models have strong latent capabilities, including reasoning, summarization, translation, and code generation, that often require heavy prompt engineering to unlock. Post-training helps polish these model behaviors using a much smaller set of training examples.

The first step of post-training is called supervised fine-tuning (SFT). It is also sometimes referred to as instruction-tuning because it’s where a model is trained to follow instructions we give it in prompts.

Post trianing also included reinforcement learning - details of whihc are not documented here.
