# Inside the Context Window: How LLMs Actually "Remember"

## A systems constraint, not true memory

Large language models (LLMs) do not "remember" in the human sense. For a given request, a model can only use the tokens that are present in its current context. If important information is not included in that context, the model cannot reason over it for that response.

This is why context windows matter. They shape:

- how much of a conversation the model can use at once
- how much of a document can be analyzed in one pass
- how much code or tool output can be considered together
- how much prior state an agent can carry into the next step

## What a context window is

A context window is the maximum amount of tokenized input a model can process for a request. Depending on the system, that input may include:

- the current user message
- system or developer instructions
- earlier conversation history that the application chooses to resend
- retrieved documents or tool results
- in some APIs, the model's own earlier outputs if they are included in the next request

Roughly speaking, 1,000 tokens is often around 700 to 800 English words, but the exact ratio varies by language, formatting, and tokenizer.

## Why LLMs can feel forgetful

LLMs are typically used through stateless request/response APIs. In practice, the application must decide what prior content to send again on each new turn. If earlier information is omitted, summarized, or trimmed to stay within token limits, the model will no longer be able to use it directly.

That is the key idea: models do not automatically maintain a full, persistent long-term memory across requests.

## What happens when you hit the limit

The important constraint is simple: the total tokens sent to the model must fit within the model's allowed context length.

What happens next depends on the product or API:

- some APIs reject requests that exceed the limit
- some chat systems trim or summarize older content before sending the next request
- some agent frameworks retrieve only the most relevant past information instead of resending everything

So the failure mode is real, but it is not always a literal token-by-token FIFO deletion performed by the model itself. Often, the surrounding application is doing the truncation, summarization, or retrieval.

## Context engineering around the limit

Modern AI systems often add a memory layer around the base model. Common strategies include:

- summarization of earlier turns into a shorter recap
- retrieval-augmented generation (RAG), where relevant external information is fetched only when needed
- context pruning, where low-value text is removed before inference
- structured memory layers that store durable facts outside the model and re-inject them later

This "intelligence" usually lives in the system design around the model rather than in the raw context-window mechanism itself.

## Bigger windows help, but do not solve everything

A larger context window allows more information to fit into a single request, but it does not guarantee perfect recall or reasoning quality.

One important limitation is the "lost in the middle" effect: long-context models often use information near the beginning or end of a prompt more reliably than equally important information placed in the middle.

Larger windows also come with tradeoffs:

- more tokens usually mean higher inference cost
- longer inputs can increase latency
- model quality over long inputs may still degrade even when the input fits

So increasing context length is useful, but it is not a universal fix.

## What to do in real systems

If you want an LLM system to stay accurate over long interactions, the goal is usually not to make the model remember everything. The goal is to control what the model sees at the right moment.

Useful techniques include:

- keeping instructions short and stable
- summarizing long histories
- retrieving only relevant documents or memories
- pruning redundant tool output
- breaking large tasks into smaller steps with focused context

## Bottom line

The context window is not true memory. It is a bounded working set for the current request. When LLM systems appear inconsistent, forgetful, or confused, the root cause is often not just "model quality" but how context was selected, compressed, or dropped before inference.

Understanding that boundary is foundational to building reliable LLM applications.

## Validation notes

The original draft was directionally right, but a few points needed correction or narrowing:

- "LLMs don't remember" is broadly correct for request-time reasoning, but applications can simulate memory by resending summaries, retrieved facts, or prior turns.
- "Oldest tokens are always dropped in strict FIFO order" was too absolute. In practice, over-limit behavior depends on the application or API; some systems reject the request, while others trim or summarize history.
- "Lost in the middle" is supported by research, but the explanation for why it happens should be stated cautiously. The effect is observed empirically; strong claims about exact causes are more speculative.
- Claims about positional encodings being "stronger at the edges" and training data being optimized mainly for beginning/end placement were too confident without a clear primary source, so they were removed.

## Sources

- OpenAI model documentation, including published context-window sizes  
  https://platform.openai.com/docs/models
- Anthropic documentation on context windows and long-context prompting  
  https://docs.anthropic.com/en/docs/build-with-claude/context-windows
- Liu et al., "Lost in the Middle: How Language Models Use Long Contexts"  
  https://arxiv.org/abs/2307.03172
