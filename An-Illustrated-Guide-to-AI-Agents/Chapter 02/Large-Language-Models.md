# **1. What is reasoning in LLM**

Reasoning in LLM is the ability to work thorugh a problem step by step before giving a final answer; rather than jumping straight ti the answer in a single pass.

Normally, an LLM predicts the next token immediately. For ismple questions("What is the capital of Australia?"), that works great. For harder tasks - like debugging code, solving math, or comparing trade-offs - jumping straight to answer may lead to mistakes.

## **A. How It Works Under the Hood

Instead of going directly from Prompt → Answer, a reasoning model does:
Prompt → Internal steps (plan, check assumptions, backtrack if wrong) → Final Answer
This is commonly called Chain-of-Thought (CoT) reasoning. Earlier models only did this when you prompted them ("think step by step"). Modern reasoning models are specifically trained (often with reinforcement learning) to do it automatically, verify their own work, and catch errors before responding.