# Day 001: The AI Family Tree

## Learning objective

Explain where machine learning, deep learning, generative AI, LLMs, RAG, tools, and agents fit?and select the simplest suitable technique for a business problem.

## What is it?

Artificial intelligence is the broad goal of making machines perform tasks associated with intelligent behavior. Machine learning is one way to reach that goal by learning patterns from examples. Deep learning is machine learning based on multilayer neural networks. Generative AI produces new content, and an LLM is a generative deep-learning model specialized in sequences such as text and code.

RAG, tool calling, and agents are application patterns built around models; they are not larger model categories. RAG supplies retrieved knowledge. Tools let an application read data or perform actions. An agent adds a goal-directed control loop around a model and tools.

## Why does it exist?

The family tree prevents technology-first design. A fixed allergen rule needs deterministic code. Churn prediction from tabular history may need traditional ML. A conversational explanation may need an LLM. Knowing the boundaries improves reliability, cost, latency, explainability, and maintainability.

Tinglish shortcut: **Prathi problem ki LLM avasaram ledu**?not every problem needs an LLM. Start with the problem and evidence, then choose the technique.

## How does it work?

Different approaches obtain behavior differently:

- Rules encode human decisions directly.
- Traditional ML estimates a function from labeled or unlabeled data.
- Deep learning learns layered representations from large or complex inputs.
- Generative models learn a data distribution and produce new samples.
- LLM applications combine a language model with context, code, data, and controls.
- Agents repeat model-driven decisions and tool actions until a bounded goal is met.

## Internal workings

Traditional software maps rules and data to outputs. Supervised ML uses historical inputs and correct outputs to optimize model parameters; inference applies the learned parameters to new inputs. Deep networks learn intermediate representations?for example, image edges, shapes, and food categories?rather than requiring every feature to be handwritten.

An LLM converts input into tokens, maps tokens to vectors, transforms those vectors through attention-based layers, and predicts a probability distribution for the next token. A production application wraps that probabilistic engine with deterministic concerns such as authentication, authorization, retrieval, validation, retries, audit logs, and human approval.

## Architecture flow

```mermaid
flowchart TD
    AI["Artificial intelligence"] --> Rules["Rule-based systems"]
    AI --> ML["Machine learning"]
    ML --> Traditional["Traditional ML"]
    ML --> DL["Deep learning"]
    DL --> GenAI["Generative AI"]
    GenAI --> LLM["Large language models"]
    LLM --> App["LLM application"]
    App --> RAG["Retrieval-augmented generation"]
    App --> Tools["Tool-using workflow"]
    App --> Agent["Goal-directed agent"]
```

The end-to-end production view is wider:

```mermaid
flowchart LR
    User["User"] --> UI["Web or mobile UI"] --> API["Authenticated API"]
    API --> Orchestrator["AI orchestration"]
    Orchestrator --> Models["Rules, ML, or LLM"]
    Orchestrator --> Data["Retrieval and tools"]
    Models --> Guardrails["Validation and safety"]
    Data --> Guardrails
    Guardrails --> UI
    Orchestrator --> Observe["Evaluation and observability"]
    UI --> Outcome["Business outcome"]
```

## Practical Nektaro example

| Approach | Nektaro use case | Why it fits |
|---|---|---|
| Rule | Block a meal containing a known allergen | The constraint must be deterministic |
| Traditional ML | Predict subscription cancellation risk | Historical tabular signals drive a probability |
| Deep learning | Recognize food in a photo | The image contains complex learned features |
| Generative AI | Create a personalized meal explanation | The output is new natural language |
| LLM + RAG | Answer from approved nutrition content | Retrieved evidence grounds the response |
| Tool calling | Read the user's current streak | The answer requires live private data |
| Agent | Prepare a retention plan for review | The goal needs several bounded steps and tools |

## Hands-on task

Draw **My End-to-End AI System Map** without copying the diagrams above. Include user, frontend, API, database, rules, ML model, LLM, RAG, tools, agent loop, safety, monitoring, and business outcome. Mark each connection as data flow, control flow, or feedback.

Then choose three Nektaro problems and justify why each should use rules, traditional ML, or an LLM-based application. Include one rejected alternative per problem.

## Deliverable

Add `exercises/day-001-ai-system-map.md` containing:

- Your Mermaid system map.
- A one-sentence responsibility for every component.
- The three technique-selection decisions and rejected alternatives.
- A 150-word explanation written without AI assistance, followed by an AI-reviewed revision.

## Five interview questions

1. How do AI, machine learning, and deep learning differ?
2. Why might traditional ML outperform an LLM for a structured prediction problem?
3. Is RAG a type of model training? Explain the difference.
4. What turns an LLM call into a production AI application?
5. What makes an agent different from a chatbot or a single tool call?

## Resources

- [Google Machine Learning Glossary](https://developers.google.com/machine-learning/glossary)
- [Attention Is All You Need](https://arxiv.org/abs/1706.03762)
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)

## Completion checklist

- [ ] I can draw the AI family tree without notes.
- [ ] I can distinguish a model, an application pattern, and a production system.
- [ ] I can choose between a rule, traditional ML, and an LLM for a given problem.
- [ ] I completed the system-map deliverable.
- [ ] I can answer all five interview questions with trade-offs and examples.
