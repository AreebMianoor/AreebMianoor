# Areeb Mianoor

Product leader working on **agent infrastructure, distributed execution and inference economics**.

I build systems that have to recover when a model times out, a connection drops or a user interrupts a task. My favorite test is to stop an agent immediately after a tool changes something, then ask it to resume. What does it do twice?

## [AgentReliabilityBench](https://github.com/AreebMianoor/AgentReliabilityBench)

**[What Happens When an AI Agent Stops Waiting? →](https://github.com/AreebMianoor/AgentReliabilityBench/blob/main/research/when-an-agent-stops-waiting.md)**

A runner returned at 10.390 seconds. Its tool finished at 28.028 seconds. In between, a gateway reported that a plugin reload had succeeded. I built a set of experiments to find out what an operator can safely infer from events like these.

The public archive covers nine projects, with 182 records across 11 datasets. It includes synthetic tools, controls, raw event sequences and an [offline audit](https://github.com/AreebMianoor/AgentReliabilityBench/blob/main/audit.py).

| Research question | Selected evidence |
|---|---|
| When can a retry repeat a business action? | [LangGraph cancellation barriers](https://github.com/langchain-ai/langgraph/issues/10358#issuecomment-8238764781) · [OpenClaw timeout traces](https://github.com/openclaw/openclaw/issues/235659#issuecomment-8238765072) |
| Did a tool run twice, or did its output appear twice? | [OpenAI Agents SDK checkpoint reproduction](https://github.com/openai/openai-agents-python/issues/7096#issuecomment-8195550113) |
| Where should an inference budget be enforced? | [LangChain attempt accounting](https://github.com/langchain-ai/langchain/issues/42603#issuecomment-8238769436) · [Concurrent admission test](https://github.com/AreebMianoor/AgentReliabilityBench/blob/main/wave2/budget.py) |

## Selected upstream patches

- **[OpenCode](https://github.com/anomalyco/opencode/pull/77066)** · Make compaction retry on the model selected by the retry hook while preserving the retry limit.
- **[Pipecat](https://github.com/pipecat-ai/pipecat/pull/7754)** · Prevent a reconnect from replaying partial text into a voice pipeline.
- **[CodeWiki](https://github.com/FSoft-AI4Code/CodeWiki/pull/174)** · Reuse reverse edges for incremental indexing. Median report construction fell from 325 ms to 9.7 ms in a synthetic 10,000-node benchmark.
- **[LlamaIndex](https://github.com/run-llama/llama_index/pull/25241)** · Document and test how to recover refreshed evidence when a retriever holds old node IDs.

[Full contribution index and test evidence](https://github.com/AreebMianoor/AgentReliabilityBench/blob/main/UPSTREAM.md) · [Live PR status](https://github.com/pulls?q=is%3Apr+author%3AAreebMianoor+is%3Apublic)

## Collaborate

If you maintain an agent runtime, I’m interested in small, reproducible failures at the boundary between a checkpoint and an external action. [Share a synthetic case](https://github.com/AreebMianoor/AgentReliabilityBench/issues) or [connect on LinkedIn](https://www.linkedin.com/in/areebmianoor/).
