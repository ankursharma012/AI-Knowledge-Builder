

![Anatomy of an AI Agent](images/Anatomy-of-an-agent.png)

The diagram above is a great starting point because it explains the fundamental architecture of an AI agent, even before introducing concepts such as LLMs, reasoning, memory, and tools.
Reasoning is the process of analysing information, connecting facts and thinking through a problem to arrive at a logical conclusion or decision. In AI terms, it is the model's ability to work through a problem using its learned knowledge(pre-training) and the information provided.


# **1. Understanding the overall diagram**

The diagram describes an agent as a system that:

1. Observes its environment.
2. Processes what it observes.
3. Decides what action to take.
4. Executes that action.
5. Observes the result and decides what to do next.

This creates a continuous feedback loop.

Now let's break down each component in the diagram.

# **2. Anatomy of an AI agent**

There are four main components in the diagram:

- Environment
- Sensors
- Agent program
- Actuators

## **A. Environment – Where the agent operates**

The environment is everything outside the agent that it needs to interact with.

For example, imagine that you want to build an AI agent that scans your GitHub repository for security vulnerabilities.

In this case, the environment includes:

- Your GitHub repository.
- Python source code.
- Dependency files.
- Security scanning results.
- Build and test results.

The environment is essentially the world in which the agent operates.

**Think of it this way:** If the agent is an employee, the environment is the workplace and everything happening around them.

## **B. Sensors – How the agent observes its environment**

Sensors allow an agent to collect information from its environment.

In the physical world, sensors could be:

- A camera.
- A microphone.
- Temperature sensors.

But what about an AI software agent?

Its sensors could be:

- GitHub API to read source code.
- A file-reading tool to inspect files.
- An API to retrieve security scan results.
- Logs to understand application behaviour.

For example:

Your agent needs to scan a Python repository.

It uses its GitHub integration to retrieve:

```python
import sqlite3

def get_user(user_id):
    connection = sqlite3.connect("users.db")
    query = "SELECT * FROM users WHERE id = " + user_id
    return connection.execute(query).fetchall()
```

The agent has now received information from its environment.

In the diagram, this information is called **Percepts**.

### **What are Percepts?**

A percept is simply the information an agent receives from its environment through its sensors.

In our example, the Python source code is a percept.

Other examples include:

- Security scan results.
- Error messages.
- Application logs.
- User instructions.

## **C. Agent Program – The brain of the agent**

Most important component

This is where the decision-making happens.

The agent program receives information from sensors and determines what action should be taken.

In modern LLM-based agents, the LLM often acts as the reasoning engine inside the agent program.

Let's continue our example.

The agent receives the Python code and analyses it.

It recognises that:

```python
query = "SELECT * FROM users WHERE id = " + user_id
```

could be vulnerable to SQL injection.

Now the agent needs to decide what to do.

It might reason:

1. This code constructs an SQL query using string concatenation.
2. User-controlled input could potentially manipulate the query.
3. I should verify this vulnerability.
4. I can use an available security scanning tool.
5. Based on the results, I should recommend parameterised queries.

Notice something important here:

The agent program isn't necessarily following a developer-defined sequence of steps.

The developer provides the LLM, available tools, instructions and boundaries. The LLM helps determine the next action based on the information it receives.

## **D. Actuators – How the agent takes action**

Actuators allow an agent to interact with and change its environment.

In physical systems, actuators could be:

- Motors.
- Robotic arms.
- Mechanical switches.

In AI software agents, actuators are generally implemented through tools, APIs or other mechanisms that execute actions.

For our security agent, actuators could include:

- Calling Snyk to scan dependencies.
- Creating a GitHub issue.
- Editing a Python file.
- Running automated tests.
- Creating a pull request.

For example, after identifying the SQL injection vulnerability, the agent might decide to suggest this fix:

```python
def get_user(user_id):
    connection = sqlite3.connect("users.db")
    query = "SELECT * FROM users WHERE id = ?"
    return connection.execute(query, (user_id,)).fetchall()
```

It could then use its file-editing tool to apply the fix, if it has permission.

The action it performs is sent back to the environment.

In the diagram, these are called **Actions**.

# **3. How all four components work together**

Let's put everything together using our security scanning agent.

Imagine you give it this instruction:

*"Scan my GitHub repository for security vulnerabilities, fix the issues where possible, and report the results."*

Here is how the agent operates:

## **AI security agent: Complete workflow**

1. **Environment**

   The GitHub repository contains Python source code and dependencies.
2. **Sensors – Observe**

   The agent retrieves source code and dependency information from GitHub.

   Percepts: Source code and dependencies
3. **Agent program – Think and decide**

   The LLM analyses the code, identifies a potential SQL injection vulnerability and decides to investigate further.
4. **Actuators – Take action**

   The agent calls a security scanner and potentially edits the vulnerable code.

   Action: Scan and fix code
5. **Environment – Changes**

   The repository now contains updated code and possibly a new pull request.
6. **Sensors – Observe again**

   The agent retrieves the test results and checks whether the fix worked.
7. **Agent program – Decide again**

   If tests fail, it investigates and decides what to do next. If they pass, it can prepare its final report.

This is important: **The agent doesn't necessarily stop after taking one action. It observes the outcome and can decide its next action.**

This is what creates the feedback loop.

# **4. How does this relate to LLMs?**

You might be wondering where the LLM fits into this architecture.

Let's map the concepts:

| Diagram component | Modern AI agent implementation                    |
| ----------------- | ------------------------------------------------- |
| Agent program     | LLM + instructions + decision-making logic        |
| Sensors           | APIs, data retrieval, file readers, logs          |
| Actuators         | Tools, APIs, code execution                       |
| Environment       | GitHub, applications, databases, external systems |
| Percepts          | Information received from the environment         |
| Actions           | Operations performed by the agent                 |

One important distinction: sensors and actuators are conceptual roles. In software agents, the same API or integration can sometimes support both reading information and performing actions.

# **5. Three important concepts to remember**

Remember, you will encounter these concepts repeatedly.

**1. Perception**

The ability to observe and collect information from the environment.

**2. Reasoning and decision-making**

The ability to analyse the information and determine what to do next.

**3. Action**

The ability to interact with the environment to achieve the objective.

These three concepts form the foundation of an AI agent.

# **6. Agents in practice along with User

![How the AI Agent operates with user](images/Agents-in-operation.png)

# **7. What is a Harness ?

AI Agent = AI Model + Harness
Thus Harness is the software that wraps around AI Model

AI Agent
   |
   |--- AI Model (GPT)
   |
   |--- Harness
          |--- Instructions
          |--- Tools (GitHub, Snyk)
          |--- Memory
          |--- Planning / execution loop
          |--- Guardrails