# Day 002: How an LLM Processes a Question

## Learning objective

Trace one user message from the browser through tokenization, transformer inference, next-token generation, streaming, validation, and UI rendering.

## What is it?

An LLM request is a distributed application flow, not a direct conversation with a model. The frontend captures text, a backend authenticates and enriches the request, a tokenizer converts text into token IDs, the model computes next-token probabilities, and the application streams selected tokens back while enforcing product and safety rules.

## Why does it exist?

Models operate on numbers and have finite context, while users work with language and expect responsive, secure applications. The request pipeline bridges those worlds. Understanding it helps engineers diagnose latency, token cost, truncated context, incorrect streaming, authorization failures, hallucinations, and unsafe output handling.

## How does it work?

At a high level:

1. The UI sends a user message and conversation identifier.
2. The backend authenticates the user and authorizes required data.
3. A context builder selects system instructions, conversation state, retrieved evidence, and tool definitions.
4. A tokenizer converts the assembled text into token IDs.
5. Embedding lookup converts each token ID into a vector and adds position information.
6. Transformer layers use attention and feed-forward transformations to build contextual representations.
7. The output layer produces logits, which become next-token probabilities.
8. A decoding policy selects a token and repeats the forward pass with the growing sequence.
9. The service streams token fragments or semantic events to the client.
10. The application validates, records, and renders the completed response.

## Internal workings

### Tokenization

The tokenizer breaks text into vocabulary units and maps each unit to an integer ID. Tokens may be words, word pieces, punctuation, or whitespace patterns. Token counts affect context limits, latency, and cost.

### Embeddings and position

An embedding table maps each token ID to a learned vector. Position information lets the model distinguish sequences such as ?dog bites person? and ?person bites dog.? The vectors?not the original strings?enter the transformer.

### Attention and transformation

Each layer derives query, key, and value representations. Attention scores determine how strongly one position should incorporate information from earlier allowed positions. Feed-forward networks transform each position, while residual connections and normalization stabilize deep computation.

### Prediction and decoding

The final representation is projected to one score per vocabulary token. Softmax converts scores into probabilities. Greedy decoding selects the highest-probability token; sampling can introduce controlled variation. The chosen token is appended, and generation repeats until a stop condition is reached.

The model normally generates sequentially, but the application can stream partial output as soon as it arrives. Streaming improves perceived latency; it does not reduce the model's total computation.

## Architecture flow

```mermaid
sequenceDiagram
    participant U as User
    participant UI as Frontend
    participant API as AI API
    participant C as Context builder
    participant M as LLM service
    participant V as Validator

    U->>UI: Submit question
    UI->>API: Authenticated request
    API->>C: Instructions, history, and allowed data
    C->>M: Tokenized model input
    loop Until stop condition
        M-->>API: Next token or event
        API-->>UI: Stream partial response
    end
    API->>V: Validate completed output
    V-->>UI: Final status and metadata
    UI-->>U: Render accessible response
```

The inference core can be viewed as:

```mermaid
flowchart LR
    Text["Input text"] --> Tokenizer["Tokenizer"] --> IDs["Token IDs"]
    IDs --> Embeddings["Token and position vectors"]
    Embeddings --> Transformer["Transformer layers"]
    Transformer --> Logits["Vocabulary logits"] --> Probabilities["Token probabilities"]
    Probabilities --> Decoder["Decoding policy"] --> Token["Selected next token"]
    Token --> Stop{"Stop?"}
    Stop -->|"No"| Transformer
    Stop -->|"Yes"| Output["Completed output"]
```

## Practical Nektaro example

A user asks, ?I slept five hours and feel tired. Suggest a vegetarian lunch.? The API verifies identity, reads permitted preferences and recent wellness signals, retrieves approved nutrition guidance, and constructs bounded context. The LLM produces a structured meal suggestion. The backend validates the schema, checks allergens and prohibited medical claims deterministically, and streams safe display events to the UI. Feedback and latency are logged for later evaluation.

The model proposes language; application code remains responsible for permissions, hard safety constraints, and side effects.

## Hands-on task

Create a TypeScript-oriented request trace for the Nektaro question above. Define event shapes for `response.started`, `response.delta`, `response.completed`, and `response.failed`. Sketch a frontend reducer that handles duplicates, disconnects, completion, and an accessible live region. No provider SDK is required.

Measure three versions of the prompt by estimating or checking token counts: bare question, question plus full history, and question plus selectively retrieved context. Explain which context earns its cost.

## Deliverable

Add `exercises/day-002-llm-request-trace.md` containing:

- A sequence diagram from keystroke to final render.
- TypeScript event interfaces and reducer pseudocode.
- A table of the three prompt variants and token counts.
- Five likely failure points, their observable symptoms, and one mitigation each.

## Five interview questions

1. Why does an LLM use tokens and embeddings instead of raw strings?
2. What happens inside one transformer layer at a conceptual level?
3. How are logits, probabilities, and decoding related?
4. Why does streaming improve perceived latency but not total inference work?
5. Which responsibilities must remain in deterministic application code around an LLM?

## Resources

- [Attention Is All You Need](https://arxiv.org/abs/1706.03762)
- [The Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/)
- [OpenAI Tokenizer](https://platform.openai.com/tokenizer)
- [MDN: Using server-sent events](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events)

## Completion checklist

- [ ] I can trace a request from UI input to tokenized model input and back.
- [ ] I can explain embeddings, attention, logits, probabilities, and decoding in plain language.
- [ ] I can distinguish model latency from perceived streaming latency.
- [ ] I completed the request-trace deliverable.
- [ ] I can identify where authentication, validation, safety, and observability belong.
