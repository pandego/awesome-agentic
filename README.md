# Awesome Agentic 🚀🧠

Opinionated picks for people building real agentic systems.

This is not a random directory. It is a practical decision map for the agentic stack: frameworks, coding agents, agentic IDEs, RAG, memory, PersonalOS, browser agents, MCP, sandboxes, benchmarks, and observability.

If you are building agents seriously, you usually need several layers:

- **Builders** - frameworks, runtimes, orchestration, and agent platforms
- **Coding systems** - terminal agents, IDEs, autonomous engineers, and app builders
- **Context systems** - RAG, indexing, memory, and PersonalOS layers
- **Document systems** - OCR, parsing, layout understanding, and agent-ready extraction
- **Execution systems** - browser agents, sandboxes, MCP servers, tools, and runtime infra
- **Quality systems** - benchmarks, evals, traces, observability, and regression tests

## Contents

- [How to use this list](#how-to-use-this-list)
- [Best starting points](#best-starting-points)
- [Builders](#builders)
  - [Broad frameworks and platforms](#broad-frameworks-and-platforms)
  - [Specialized frameworks](#specialized-frameworks)
  - [Coding-agent builders](#coding-agent-builders)
  - [How to choose](#how-to-choose)
- [Coding agents and agentic IDEs](#coding-agents-and-agentic-ides)
  - [Terminal-native coding agents](#terminal-native-coding-agents)
  - [Coding-agent orchestration](#coding-agent-orchestration)
  - [Agentic IDEs](#agentic-ides)
  - [Autonomous software engineers](#autonomous-software-engineers)
  - [App builders](#app-builders)
- [RAG, indexing, and context engineering](#rag-indexing-and-context-engineering)
  - [Graph RAG systems](#graph-rag-systems)
  - [End-to-end RAG systems](#end-to-end-rag-systems)
  - [RAG infrastructure and frameworks](#rag-infrastructure-and-frameworks)
  - [RAG evaluation and benchmarks](#rag-evaluation-and-benchmarks)
  - [Research directions worth watching](#research-directions-worth-watching)
- [OCR, document parsing, and multimodal extraction](#ocr-document-parsing-and-multimodal-extraction)
- [Memory and personal context](#memory-and-personal-context)
  - [Stateful agent platforms](#stateful-agent-platforms)
  - [Memory extraction and lifecycle layers](#memory-extraction-and-lifecycle-layers)
  - [Context engines and graph memory](#context-engines-and-graph-memory)
  - [Local-first and personal memory](#local-first-and-personal-memory)
  - [Memory evaluation and operations](#memory-evaluation-and-operations)
- [PersonalOS and AI operating systems](#personalos-and-ai-operating-systems)
- [Browser, computer-use, and web agents](#browser-computer-use-and-web-agents)
- [MCP, tools, and integrations](#mcp-tools-and-integrations)
- [Sandboxes and runtime infrastructure](#sandboxes-and-runtime-infrastructure)
- [Evaluation, benchmarks, and observability](#evaluation-benchmarks-and-observability)
  - [Agent and coding benchmarks](#agent-and-coding-benchmarks)
  - [LLM and agent eval frameworks](#llm-and-agent-eval-frameworks)
  - [Agent security and red-teaming](#agent-security-and-red-teaming)
  - [Observability and tracing](#observability-and-tracing)
- [How entries are evaluated](#how-entries-are-evaluated)
- [Contributing](#contributing)
- [Migration note](#migration-note)
- [Notes](#notes)

---

## How to use this list

Treat this as a practical stack map, not a link dump.

- If you are choosing a **general agent framework**, start with [Builders](#builders).
- If you are choosing a **coding workflow**, start with [Coding agents and agentic IDEs](#coding-agents-and-agentic-ides).
- If your agent needs knowledge, start with [RAG, indexing, and context engineering](#rag-indexing-and-context-engineering).
- If your agent needs continuity across sessions, start with [Memory and personal context](#memory-and-personal-context).
- If your agent needs to act in the world, look at [Browser, computer-use, and web agents](#browser-computer-use-and-web-agents), [MCP](#mcp-tools-and-integrations), and [Sandboxes](#sandboxes-and-runtime-infrastructure).
- If you want to know whether it actually works, start with [Evaluation, benchmarks, and observability](#evaluation-benchmarks-and-observability).

Many projects blur category boundaries. That is fine. The goal is useful orientation for builders, not taxonomy perfection.

---

## Best starting points

Fast recommendations if you do not want to read everything first.

- **Best default orchestration layer:** [LangGraph](https://github.com/langchain-ai/langgraph)
- **Best typed Python agent framework:** [PydanticAI](https://github.com/pydantic/pydantic-ai)
- **Best full-stack TypeScript agent framework:** [Mastra](https://github.com/mastra-ai/mastra)
- **Best first-party agent SDKs to compare first:** [OpenAI Agents Python SDK](https://github.com/openai/openai-agents-python) for lightweight Python, [Strands Agents](https://github.com/strands-agents/harness-sdk) for model-agnostic Python and TypeScript, [Vercel AI SDK](https://github.com/vercel/ai) for TypeScript agents plus streaming UI
- **Best role-based multi-agent framework:** [CrewAI](https://github.com/crewAIInc/crewAI), with Flows for explicit production control and Crews for delegated collaboration
- **Best eval-driven optimizer for prompts and agent systems:** [GEPA](https://github.com/gepa-ai/gepa) for trace-reflective search over prompts, tool descriptions, RAG pipelines, and other measurable text parameters
- **Best realtime voice/multimodal frameworks by architecture:** [LiveKit Agents](https://github.com/livekit/agents) for integrated WebRTC and telephony, [Pipecat](https://github.com/pipecat-ai/pipecat) for composable Python pipelines and agent coordination, [TEN Framework](#ten-framework) for graph-based, cross-language composition subject to its deployment restrictions
- **Best local/open-model voice-agent pipeline:** [Hugging Face Speech-to-Speech](https://github.com/huggingface/speech-to-speech) for a self-hostable VAD → STT → LLM → TTS stack with a tested core Realtime protocol subset; explicitly choose a local LLM backend for offline use
- **Best terminal coding agents to compare first:** [Claude Code](https://github.com/anthropics/claude-code), [Codex CLI](https://github.com/openai/codex), [GitHub Copilot CLI](https://github.com/github/copilot-cli), [Antigravity CLI / Gemini CLI](#antigravity-cli--gemini-cli) (check account eligibility), [Qwen Code](https://github.com/QwenLM/qwen-code), [Aider](https://github.com/Aider-AI/aider), [OpenCode](https://github.com/anomalyco/opencode), [Pi](https://github.com/earendil-works/pi)
- **Best coding-agent session manager:** [Agent of Empires](https://github.com/agent-of-empires/agent-of-empires) for parallel persistent sessions, agent-aware status, worktrees, optional container isolation, and TUI/web/mobile control
- **Best agentic IDEs to compare first:** [Cursor](https://cursor.com/), [Windsurf](https://windsurf.com/), [Cline](https://github.com/cline/cline), [Zed](https://zed.dev/)
- **Best autonomous software engineer reference:** [Devin](https://devin.ai/) and [OpenHands](https://github.com/OpenHands/OpenHands)
- **Best RAG/context starting points:** [LlamaIndex](https://github.com/run-llama/llama_index), [Haystack](https://github.com/deepset-ai/haystack), [RAGFlow](https://github.com/infiniflow/ragflow), [Onyx](https://github.com/onyx-dot-app/onyx), [OpenViking](https://github.com/volcengine/OpenViking)
- **Best GraphRAG starting points:** [Microsoft GraphRAG](https://github.com/microsoft/graphrag), [LightRAG](https://github.com/HKUDS/LightRAG), [Neo4j GraphRAG for Python](https://github.com/neo4j/neo4j-graphrag-python)
- **Best document parsing/OCR starting points:** [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR), [Docling](https://github.com/docling-project/docling), [OpenDataLoader PDF](https://github.com/opendataloader-project/opendataloader-pdf), [Marker](https://github.com/datalab-to/marker), [MinerU](https://github.com/opendatalab/MinerU), [LiteParse](https://github.com/run-llama/liteparse), [olmOCR](https://github.com/allenai/olmocr), [LlamaParse](https://www.llamaindex.ai/llamaparse)
- **Best document parsing benchmarks to track:** [OmniDocBench](https://github.com/opendatalab/OmniDocBench) for reproducible end-to-end and component scoring, [PureDocBench](https://github.com/zhihengli-casia/PureDocBench) for clean-to-degraded robustness, [ParseBench](https://arxiv.org/html/2604.08538v3) for agent-critical semantics and visual grounding
- **Best memory starting points:** [Mem0](https://github.com/mem0ai/mem0), [Letta](https://github.com/letta-ai/letta-code), [Cognee](https://github.com/topoteretes/cognee), [Zep](https://github.com/getzep/zep) for managed context graphs or [Graphiti](https://github.com/getzep/graphiti) for the self-hosted framework, [ReMe](https://github.com/agentscope-ai/ReMe), [MemOS](https://github.com/MemTensor/MemOS), [EverOS](https://github.com/EverMind-AI/EverOS), [Signet](https://github.com/Signet-AI/signetai), [Supermemory](https://github.com/supermemoryai/supermemory), [Screenpipe](https://github.com/screenpipe/screenpipe)
- **Best agent-memory benchmarks to track:** [AMA-Bench](https://github.com/AMA-Bench/AMA-Bench) for long-horizon memory over diverse real agent trajectories, [LongMemEval-V2](https://github.com/xiaowu0162/LongMemEval-V2) for operating knowledge learned from multimodal web and enterprise trajectories
- **Best PersonalOS / AI OS starting points by workflow:** [Aman Khan's Personal OS](https://github.com/amanaiproduct/personal-os) for plain-file task prioritization (see license note), [LifeOS](https://github.com/danielmiessler/LifeOS) for personal context and skills atop an existing harness, [OpenClaw](https://github.com/openclaw/openclaw) for chat-channel operation, [Osaurus](https://github.com/osaurus-ai/osaurus) for native Apple Silicon agents, [OpenFang](https://github.com/RightNow-AI/openfang) for scheduled autonomous work (pre-1.0)
- **Best PersonalOS benchmarks to track:** [π-Bench](https://github.com/Simplified-Reasoning/Pi-Bench) for proactive help across long-horizon, multi-session workflows; [AppWorld](https://github.com/StonyBrookNLP/appworld) for state-verified execution across simulated everyday apps
- **Best browser/computer-use stack to compare first:** [Agent S](https://github.com/simular-ai/Agent-S), [Agent Desktop](https://github.com/lahfir/agent-desktop), [Agent Browser](https://github.com/vercel-labs/agent-browser), [Browser Use](https://github.com/browser-use/browser-use), [Skyvern](https://github.com/Skyvern-AI/skyvern), [Stagehand](https://github.com/browserbase/stagehand), [Browserbase](https://www.browserbase.com/), [TinyFish](https://www.tinyfish.ai/)
- **Best web extraction layer for agents:** [Firecrawl](https://github.com/firecrawl/firecrawl) for open crawling, [TinyFish](https://www.tinyfish.ai/) for live search/fetch plus browser-agent execution
- **Best MCP protocol, development, gateway, and runtime layers:** [Model Context Protocol](https://modelcontextprotocol.io/), [MCP Registry](https://modelcontextprotocol.io/registry/about), [MCP Inspector](https://github.com/modelcontextprotocol/inspector), [FastMCP](https://github.com/PrefectHQ/fastmcp), [mcp-agent](https://github.com/lastmile-ai/mcp-agent), [ContextForge](https://github.com/IBM/mcp-context-forge), [Agentgateway](https://github.com/agentgateway/agentgateway), [ToolHive](https://github.com/stacklok/toolhive)
- **Best MCP tool-use benchmarks to track:** [MCPMark Verified](https://github.com/eval-sys/mcpmark) for verified state-changing workflows, [MCP-Atlas](https://github.com/scaleapi/mcp-atlas) for cross-server tool discovery and answer synthesis with distractor tools
- **Best agent-native project/task layer:** [Backlog.md](https://github.com/MrLesk/Backlog.md)
- **Best sandbox/runtime layers to compare first:** [NVIDIA OpenShell](https://github.com/NVIDIA/openshell), [E2B](https://github.com/e2b-dev/E2B), [Daytona](https://github.com/daytona) (private core; see maintenance note), [Fly.io Sprites](https://fly.io/sprites/), [OpenSandbox](https://github.com/opensandbox-group/OpenSandbox), [Kubernetes Agent Sandbox](https://github.com/kubernetes-sigs/agent-sandbox), [Modal](https://modal.com/docs/guide/sandbox)
- **Best coding/terminal benchmarks to track:** [Artificial Analysis Coding Agent Index](https://artificialanalysis.ai/agents/coding-agents) for harness, cost, and runtime comparisons, [Terminal-Bench 4.1](https://www.tbench.ai/) for frontier terminal work with hardened verifiers (full GPU-capable suite or separate CPU-only subset), [Long-Horizon Terminal-Bench](https://github.com/zli12321/LHTB) for sustained hundred-step work, [SWE-bench](https://www.swebench.com/) for the canonical issue-resolution harness, [ProgramBench](https://github.com/facebookresearch/ProgramBench) for building whole programs from scratch, and [mini-SWE-agent](https://github.com/SWE-agent/mini-swe-agent) as a minimal reproducible baseline
- **Best broader agent benchmarks to track:** [HAL](https://hal.cs.princeton.edu/) for historical traces and scoped reliability evaluation (see cost caveat), [WebArena-Verified](https://github.com/ServiceNow/webarena-verified) for reproducible browser workflows, [WebBench](https://github.com/Halluminate/WebBench) for live-web read/write tasks and infrastructure failures, [OSWorld 2.1](https://github.com/xlang-ai/OSWorld-V2) and [Windows Agent Arena](https://github.com/microsoft/WindowsAgentArena) for real computer-use tasks, [BrowserGym](https://github.com/ServiceNow/BrowserGym) for web-agent benchmark harnesses, [τ-bench](https://taubench.com/) for tool-agent-user workflows, [TRAIL](https://github.com/patronus-ai/trail-benchmark) for debugging long agent traces
- **Best realtime voice evaluation starting points:** [Artificial Analysis Speech to Speech Index](https://artificialanalysis.ai/speech-to-speech) for model reasoning, task completion, and human preference; [eot-bench](https://github.com/livekit/eot-bench) for endpointing delay versus premature cutoffs; [Pipecat STT Benchmark](https://github.com/pipecat-ai/stt-benchmark) for transcription accuracy versus final-transcript latency. Inspect conversational dynamics, inference latency, and cost separately
- **Best eval/observability stack to compare first:** [Inspect AI](https://github.com/UKGovernmentBEIS/inspect_ai), [MLflow](https://github.com/mlflow/mlflow), [Langfuse](https://github.com/langfuse/langfuse), [Phoenix](https://github.com/Arize-ai/phoenix), [Opik](https://github.com/comet-ml/opik), [Laminar](https://github.com/lmnr-ai/lmnr), [DeepEval](https://github.com/confident-ai/deepeval), [Promptfoo](https://github.com/promptfoo/promptfoo), [Ragas](https://github.com/vibrantlabsai/ragas)
- **Best portable agent telemetry layers:** [OpenInference](https://github.com/Arize-ai/openinference) for cross-language agent/RAG instrumentation, [OpenLLMetry](https://github.com/traceloop/openllmetry) for Python-first auto-instrumentation into existing OpenTelemetry backends
- **Best agent security, governance, and red-team starting points:** [OWASP Top 10 for Agentic Applications (2026)](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/), [Agent Governance Toolkit](https://github.com/microsoft/agent-governance-toolkit), [AgentDojo](https://github.com/ethz-spylab/agentdojo), [OS-Harm](https://github.com/tml-epfl/os-harm), [DecodingTrust-Agent](https://github.com/AI-secure/DecodingTrust-Agent-Platform), [MCP Security Bench](https://github.com/dongsenzhang/MSB), [AgentDoG](https://github.com/AI45Lab/AgentDoG), [Snyk Agent Scan](https://github.com/snyk/agent-scan), [DeepEval red teaming (formerly DeepTeam)](https://deepeval.com/docs/red-teaming-introduction), [Promptfoo](https://github.com/promptfoo/promptfoo), [PyRIT](https://github.com/microsoft/PyRIT), [garak](https://github.com/NVIDIA/garak)

---

## Builders

### Broad frameworks and platforms

These are the strongest starting points when you need a general builder stack, not just one narrow capability.

### OpenClaw
- **Link:** https://github.com/openclaw/openclaw
- **Why it stands out:** open-source assistant that runs on your infra, with strong multi-channel and tool integrations for operator-style workflows.
- **Best for:** builders who want an extensible assistant product, not just a thin agent loop.

### LangGraph
- **Link:** https://github.com/langchain-ai/langgraph
- **Why it stands out:** low-level orchestration with explicit branching, checkpoints, human interrupts, and thread-scoped or cross-thread memory; usable without LangChain.
- **Best for:** teams that need control over state and execution flow rather than a ready-made agent harness; compare Deep Agents when planning, subagents, and filesystem tooling should come assembled.
- **Operational note:** use a [persistent checkpointer](https://docs.langchain.com/oss/python/langgraph/persistence) for restart recovery, not the in-memory examples. The [Functional API replays from checkpoint boundaries](https://docs.langchain.com/oss/python/langgraph/functional-api), so isolate side effects in tasks and make writes idempotent; unfinished tasks can run again. Last checked: 2026-09-18.

### PydanticAI
- **Link:** https://github.com/pydantic/pydantic-ai
- **Why it stands out:** model-flexible Python SDK with validated outputs, typed tools and dependencies, composable capabilities, OpenTelemetry instrumentation, and first-party durable-execution integrations.
- **Best for:** Python teams that want typed application code and can use Temporal, DBOS, Prefect, or Restate for durable work rather than adopting graph-first orchestration.
- **Scope note:** durability comes through an execution-engine integration, not a plain agent call; the official [durability guide](https://github.com/pydantic/pydantic-ai/blob/main/docs/durable_execution/overview.md) distinguishes crash recovery for one run from storing conversations across sessions. Last checked: 2026-09-18.

### Mastra
- **Link:** https://github.com/mastra-ai/mastra
- **Why it stands out:** TypeScript-first framework that combines agents, resumable graph workflows, memory, MCP, evals, observability, and Node-compatible deployment instead of requiring a separate package for every production layer.
- **Best for:** TypeScript teams that want an integrated path from agent prototype to deployed application.
- **Evidence:** 26k+ GitHub stars and active July 2026 releases; the core is Apache-2.0, while `ee/` features use the Mastra Enterprise License. Last checked: 2026-07-23.
- **Durability note:** the beta [durable-agent guide](https://mastra.ai/docs/harness/durable-agents) distinguishes stream reconnection from crash recovery: stored agents with `durable: true` get resumable streams, not checkpoint recovery. For in-process `createDurableAgent()` runs, configure persistent storage and `recovery.durableAgents: 'auto'`, or explicitly persist `running` snapshots and recover manually; the default skips those checkpoints until shutdown. Recovery can repeat tool calls, including whole sub-agent delegations, so deduplicate external effects. Test process termination and restart, not just client reconnection. Last checked: 2026-11-09.

### Vercel AI SDK
- **Link:** https://github.com/vercel/ai
- **Why it stands out:** provider-agnostic TypeScript toolkit that joins tool-loop and durable agents, approvals, timeouts, sandbox abstractions, OpenTelemetry, and typed streaming UI across major frontend frameworks.
- **Best for:** TypeScript teams that need the agent runtime and end-user interface to share one portable SDK; compare Mastra when integrated memory, workflows, and evals matter more.
- **Evidence:** 26k+ GitHub stars, 16M+ weekly downloads reported by Vercel, and AI SDK 7 production-agent features. Last checked: 2026-08-26.

### OpenAI Agents Python SDK
- **Link:** https://github.com/openai/openai-agents-python
- **Why it stands out:** lightweight but practical primitives for tools, handoffs, tracing, and multi-agent workflows.
- **Best for:** Python teams that want a fast path to structured assistant behavior.

### Strands Agents
- **Link:** https://github.com/strands-agents/harness-sdk
- **Why it stands out:** Apache-2.0, model-agnostic Python and TypeScript SDK with MCP, streaming, structured output, multi-agent patterns, execution limits, tracing hooks, and guardrails built into a small agent surface.
- **Best for:** teams that want one AWS-backed production harness across Bedrock, Anthropic, OpenAI, Gemini, local models, and other providers without making Bedrock the architecture.
- **Evidence:** 7k+ GitHub stars and active Python v1.53 and TypeScript v1.14 releases in August 2026. Last checked: 2026-08-26.

### Google ADK (Python)
- **Link:** https://github.com/google/adk-python
- **Why it stands out:** Apache-2.0 framework combining graph workflows, structured agent-to-agent delegation, MCP/OpenAPI tools, human confirmation, local debugging, evals, and container deployment.
- **Best for:** teams that want an integrated build/evaluate/deploy path optimized for Gemini and Google Cloud while retaining model and deployment flexibility.
- **Migration note:** ADK 2.x changes the agent API, event model, and session schema. Its README says 2.0 sessions are readable by 1.28+ with extra fields ignored, but incompatible with older 1.x versions; pin versions and test persisted-session upgrades. Last checked: 2026-09-18.

### Microsoft Agent Framework
- **Link:** https://github.com/microsoft/agent-framework
- **Why it stands out:** production-grade Python and .NET framework that unifies graph workflows, durable checkpoints, multi-agent patterns, middleware, memory, OpenTelemetry, MCP, and A2A behind stable 1.0 APIs.
- **Best for:** cross-language enterprise teams that need provider flexibility and an official migration path from AutoGen or Semantic Kernel rather than a lightweight agent loop.
- **Evidence:** MIT-licensed, 12.8k+ GitHub stars, production-ready 1.0 releases for Python and .NET, and active Python v1.14 releases through August 2026. Last checked: 2026-08-17.

### CrewAI
- **Link:** https://github.com/crewAIInc/crewAI
- **Why it stands out:** Python framework combining role-based agent collaboration through Crews with event-driven Flows for state, branching, and explicit application control.
- **Best for:** business workflows mixing deterministic Python steps with delegated agent teams, rather than making every step autonomous.
- **Architecture note:** the official [production guide](https://docs.crewai.com/en/concepts/production-architecture) recommends starting with a Flow and invoking focused Crews as units of work. Configure persistence explicitly with `@persist`; having Flow state alone is not database-backed recovery. Last checked: 2026-10-07.

### Agno
- **Link:** https://github.com/agno-agi/agno
- **Why it stands out:** combines an agent SDK, AgentOS API runtime, and management UI with database-backed sessions, memory, knowledge, and traces.
- **Best for:** teams that want to serve and operate an agent platform with their own data store rather than assemble a runtime around a thin agent loop.
- **Deployment note:** the [security guide](https://docs.agno.com/agent-os/security/overview) distinguishes central authentication from authorization: without JWT or security-key configuration there is no central credential requirement, and JWT environment variables alone do not enable JWT scope checks. Set `authorization=True` for scope enforcement and review MCP, webhook, and public-route policies separately before exposing the service. Last checked: 2026-10-07.

### VoltAgent
- **Link:** https://github.com/VoltAgent/voltagent
- **Why it stands out:** TypeScript framework combining typed tools, MCP, memory, supervisor/subagent coordination, and multi-step workflows, with a separate VoltOps console for observability, evals, and operations.
- **Best for:** TypeScript teams that want code-first agents and approval-driven workflows alongside an integrated operations surface; compare Mastra for another full-stack TypeScript option.
- **Recovery note:** the [workflow guide](https://github.com/VoltAgent/voltagent/blob/main/website/docs/workflows/overview.md#workflow-history--observability) marks workflows as preview and defaults to non-persistent memory. Configure persistent workflow storage and wire the [restart APIs](https://github.com/VoltAgent/voltagent/blob/main/website/docs/workflows/suspend-resume.md#restart--crash-recovery) into recovery for interrupted `running` executions. Resuming a suspended step reruns it from the start; external effects may also precede a crash. Make writes idempotent and test process restart, not just pause/resume. Last checked: 2026-11-30.

### DSPy
- **Link:** https://github.com/stanfordnlp/dspy
- **Why it stands out:** programming model for optimizing LM pipelines instead of hand-prompting every component.
- **Best for:** builders who want systematic prompt/program optimization for RAG and agent pipelines.

### Specialized frameworks

### GEPA
- **Link:** https://github.com/gepa-ai/gepa
- **Why it stands out:** reads full execution traces and evaluator feedback to evolve prompts and other textual system parameters with reflective, Pareto-aware search instead of reducing each rollout to one scalar reward.
- **Best for:** teams with reliable task-level evals and expensive agent rollouts that want to optimize prompts, tool descriptions, RAG pipelines, or agent configurations without training model weights.
- **Evidence:** MIT-licensed, ICLR 2026 Oral, 6.5k+ GitHub stars, active September 2026 development, and built-in DSPy, LangChain, RAG, MCP, and Terminal-Bench adapters; the paper reports higher held-out scores than GRPO across six tasks with up to 35x fewer rollouts. Last checked: 2026-09-10.

### LiveKit Agents
- **Link:** https://github.com/livekit/agents
- **Why it stands out:** Apache-2.0 Python and TypeScript framework that pairs voice-agent orchestration with WebRTC clients, telephony, job scheduling, semantic turn detection, MCP, testing, and a self-hostable media stack.
- **Best for:** production voice and video agents that need realtime transport, client SDKs, and runtime operations in one ecosystem.
- **Deployment note:** self-hosting the media server and agent worker does not make inference local. [LiveKit Inference](https://docs.livekit.io/agents/models/inference/) is a Cloud service; provider plugins instead send requests directly to their configured providers. Choose model endpoints separately from transport and worker hosting. Last checked: 2026-10-03.
- **Testing note:** [Agent Simulations](https://docs.livekit.io/testing/simulations/) require LiveKit Cloud even with a local worker; generating scenarios from source uploads code after confirmation. Text mode skips the audio pipeline, while audio mode exercises it. Tools run unchanged unless you mock them or supply isolated test backends; simulation is not a side-effect sandbox. Add final-state checks to the transcript judge before treating a passing conversation as correct execution. Last checked: 2026-11-03.

### Pipecat
- **Link:** https://github.com/pipecat-ai/pipecat
- **Why it stands out:** Python framework that composes speech, models, tools, and transports into pipelines, with built-in Flows for structured conversations and multi-agent handoff, parallel fan-out, and sidecar workers over a shared bus.
- **Best for:** teams that want fine-grained pipeline and conversation control across local or distributed agents; compare LiveKit Agents when integrated media infrastructure and session operations are the stronger requirement. Last checked: 2026-10-03.
- **Testing note:** built-in [Pipecat Evals](https://docs.pipecat.ai/pipecat/evals/overview) supports scripted tool/argument assertions and goal-driven simulated callers against the real agent. Text mode skips STT/TTS; audio mode exercises the speech pipeline but judges transcribed output, not audio quality itself. The [evaluation lifecycle guide](https://docs.pipecat.ai/pipecat/evals/lifecycle) calls for separate deployed-transport, load, audio-signal, and execution-state checks. Use local evals as regression gates, not proof of telephony reliability or completed downstream actions. Last checked: 2026-11-19.

### TEN Framework
- **Link:** https://github.com/TEN-framework/ten-framework
- **Why it stands out:** active polyglot realtime framework with graph-based multimodal composition, RTC and WebSocket transports, SIP, hardware examples, VAD, turn detection, and visual tooling in one ecosystem.
- **Best for:** teams that want a lower-level, cross-language voice-agent runtime rather than a Python-only orchestration layer.
- **License note:** the [root license](https://github.com/TEN-framework/ten-framework/blob/main/LICENSE) adds restrictions to Apache-2.0, including prohibitions on hosting the framework or derivatives on end-user devices and deployments that compete with, or enable competition with, Agora. Do not treat the whole framework as plain Apache-2.0. The [repository's license section](https://github.com/TEN-framework/ten-framework#license) separately identifies `packages` components as Apache-2.0; check each component's license and obtain deployment-specific review before choosing TEN for embedded products or third-party agent platforms. Last checked: 2026-12-03.

### Hugging Face Speech-to-Speech
- **Link:** https://github.com/huggingface/speech-to-speech
- **Why it stands out:** Apache-2.0 modular voice-agent pipeline that can run VAD, STT, LLM, and TTS locally, while exposing a tested core of OpenAI Realtime events over WebSocket and WebRTC with tool calls and Apple Silicon support.
- **Best for:** teams that want an open-model, self-hostable voice backend compatible with standard Realtime clients; compare LiveKit or Pipecat when media infrastructure, telephony, and broader agent orchestration matter more.
- **Deployment note:** the [quickstart](https://github.com/huggingface/speech-to-speech#quickstart) distinguishes fully local configurations from local speech with a hosted LLM, which sends transcripts, instructions, and conversation history to a provider. Offline use requires an explicitly local LLM backend or endpoint plus cached model assets; Realtime compatibility covers a tested core subset, not full API parity. Last checked: 2026-10-03.

### Deep Agents
- **Link:** https://github.com/langchain-ai/deepagents
- **Why it stands out:** an opinionated harness on top of LangGraph with planning, filesystem-backed context, subagents, and long-running task ergonomics built in.
- **Best for:** builders who like LangGraph's control but want a sharper starting point for complex agent execution.
- **Execution note:** the [backend guide](https://docs.langchain.com/oss/python/deepagents/backends#localshellbackend-local-shell) distinguishes storage from execution isolation. `LocalShellBackend` runs commands directly on the host; `root_dir` sets the working directory, and `virtual_mode=True` does not confine shell access. Choose a sandbox backend for untrusted code or production shell execution rather than treating a virtual filesystem as containment. Last checked: 2026-10-19.

### DeerFlow
- **Link:** https://github.com/bytedance/deer-flow
- **Why it stands out:** ByteDance's MIT-licensed long-horizon harness packages LangGraph orchestration with subagents, persistent memory, skills, configurable execution backends, files, messaging channels, and tracing instead of leaving those layers as integration work.
- **Best for:** builders who want a batteries-included research-and-creation agent to run as a product or dismantle into a custom harness.
- **Execution note:** the [configuration guide](https://github.com/bytedance/deer-flow/blob/main/backend/docs/CONFIGURATION.md#sandbox) separates host-local execution from Docker, Kubernetes, and micro-VM providers. `LocalSandboxProvider` is not an isolation boundary; host Bash is disabled by default and requires explicit `allow_host_bash: true`. Select and verify the execution provider before running untrusted workloads; the shared sandbox API does not imply equivalent containment. Last checked: 2026-10-19.

### Langflow
- **Link:** https://github.com/langflow-ai/langflow
- **Why it stands out:** visual system for building and deploying AI-powered agents and workflows.
- **Best for:** teams that want a low-code or visual workflow surface without losing connection to real agent stacks.

### Coding-agent builders

These are better read as execution harnesses and coding-agent products than as general-purpose agent foundations.

### Goose
- **Link:** https://github.com/aaif-goose/goose
- **Why it stands out:** open-source, extensible agent that can install, execute, edit, and test across real dev workflows.
- **Best for:** builders who want a general-purpose coding agent with broad model flexibility.

### OpenHands
- **Link:** https://github.com/OpenHands/OpenHands
- **Why it stands out:** one of the strongest open-source autonomous coding-agent projects, with CLI, SDK, local operation, and more autonomous execution patterns.
- **Best for:** builders who want an open-source coding agent that spans terminal use, local operation, and autonomous development workflows.

### SWE-agent
- **Link:** https://github.com/SWE-agent/SWE-agent
- **Why it stands out:** turns GitHub issues into attempted patches and is tightly connected to coding-agent benchmark culture.
- **Best for:** reproducing legacy issue-resolution research or extending existing SWE-agent configurations, not the default for a new coding-agent baseline.
- **Maintenance note:** the [maintainers' notice](https://github.com/SWE-agent/SWE-agent#readme) says mini-SWE-agent has superseded SWE-agent and receives most current development effort. Start new baseline work with [mini-SWE-agent](#mini-swe-agent); retain SWE-agent when its existing configuration and research behavior are required. Last checked: 2026-12-07.

### Pi
- **Link:** https://github.com/earendil-works/pi
- **Why it stands out:** unusually extensible terminal coding agent whose small agent core, unified multi-provider API, TUI library, extensions, and session tooling can also serve as a kit for building custom agents.
- **Best for:** builders who want a focused, hackable coding harness and will supply sandboxing when stronger filesystem, process, network, or credential boundaries are required.
- **Evidence:** MIT-licensed, 81k+ GitHub stars, and active v0.83 releases through July 2026. Last checked: 2026-07-31.

### How to choose

- **Want an operator-style assistant product:** start with **OpenClaw**.
- **Want explicit orchestration and durable workflows:** start with **LangGraph**.
- **Want typed Python agents with an existing durable engine:** start with **PydanticAI**.
- **Want lightweight Python primitives for tools and handoffs:** start with **OpenAI Agents Python SDK**.
- **Want integrated agent workflows, evals, and Google Cloud deployment:** compare **Google ADK**.
- **Want a model-agnostic Python and TypeScript SDK:** look at **Strands Agents**.
- **Want TypeScript agents and streaming UI in one SDK:** look at **Vercel AI SDK**.
- **Want cross-language enterprise posture:** look at **Microsoft Agent Framework**.
- **Need integrated realtime media and telephony:** start with **LiveKit Agents**; compare **Pipecat** for composable Python pipelines and **TEN Framework** for cross-language graphs, subject to its license restrictions.
- **Want a more opinionated harness on top of LangGraph:** look at **Deep Agents**.
- **Need role-based teams inside controlled business workflows:** look at **CrewAI**, starting with a Flow around focused Crews.
- **Want a full-stack TypeScript agent framework:** start with **Mastra**; compare **VoltAgent** for its broader agent-engineering platform posture.
- **Want optimization rather than prompt fiddling:** look at **DSPy**.
- **Want visual agent/workflow building:** look at **Langflow**.
- **Want a broader open coding-agent product rather than a pure framework:** look at **OpenHands** or **Goose**.

---

## Coding agents and agentic IDEs

This is the fastest-moving part of the ecosystem. Separate terminal agents, IDEs, autonomous engineers, and app builders because they solve different problems.

### Terminal-native coding agents

These are the terminal-first harnesses and products serious builders use to execute coding work.

### Claude Code
- **Link:** https://github.com/anthropics/claude-code
- **Why it stands out:** one of the most recognizable terminal-native coding agents, with strong real-world adoption and a practical interactive workflow for repo exploration, edits, and git operations.
- **Best for:** builders who want a polished terminal coding UX with strong interactive steering.
- **Sandbox note:** the [local sandbox](https://code.claude.com/docs/en/sandboxing) is opt-in and covers shell commands, not built-in file tools, MCP servers, or hooks. For fail-closed shell execution, enable it, set `sandbox.failIfUnavailable=true`, disable unsandboxed retries, and review excluded commands. Use an outer container or VM when the entire agent needs one isolation boundary. Last checked: 2026-10-28.

### Codex CLI
- **Link:** https://github.com/openai/codex
- **Why it stands out:** lightweight coding agent that runs in your terminal, with strong patching, repo navigation, and task execution posture.
- **Best for:** builders who want a high-ceiling terminal harness and care about benchmark-visible execution quality.
- **Network note:** the [approval and security guide](https://learn.chatgpt.com/docs/agent-approvals-security#network-isolation) separates granting command network access from restricting destinations. User-configured domain rules require `features.network_proxy` to be enabled; with network access on and the proxy off, commands have unrestricted direct outbound access. The proxy does not filter model requests, web search, MCP connections, or browser tools; configure those surfaces separately. Last checked: 2026-10-28.

### GitHub Copilot CLI
- **Link:** https://github.com/github/copilot-cli
- **Why it stands out:** GitHub-native terminal agent that joins local plan/autopilot modes, cloud delegation, repository and pull-request context, model choice, MCP, skills, hooks, and enterprise policy in the same Copilot harness.
- **Best for:** GitHub-centric teams that already have Copilot and want one supported agent across terminal, cloud tasks, and repository workflows.
- **Sandbox note:** [local sandboxing](https://docs.github.com/en/copilot/how-tos/cloud-and-local-sandboxes/using-local-sandboxing) is an opt-in experimental feature, not implied by tool approvals. Its defaults permit internet/private-network access and expose GitHub credentials for authenticated Git/`gh` operations; inspect `/sandbox status` and `/sandbox policy` and tighten those settings before unattended execution. Last checked: 2026-09-27.

### Antigravity CLI / Gemini CLI
- **Links:** [Antigravity CLI](https://github.com/google-antigravity/antigravity-cli), [Gemini CLI](https://github.com/google-gemini/gemini-cli)
- **Why it stands out:** Google's terminal-agent paths: Antigravity CLI shares its agent engine with the desktop product, while Gemini CLI remains relevant for its open-source harness and unaffected enterprise/API-key access.
- **Best for:** Google-centric builders choosing by authentication and workflow, not assuming the two CLIs are interchangeable.
- **Migration note:** Google's [June 18, 2026 announcement](https://github.com/google-gemini/gemini-cli/discussions/28017) ended Gemini CLI service for free-tier, Google AI Pro, and Google AI Ultra individual accounts, directing them to Antigravity CLI; Gemini Code Assist enterprise licenses and API-key authentication were unaffected. The [migration guide](https://antigravity.google/docs/cli/gcli-migration/) preserves context rules but changes skills paths and MCP configuration; validate migrated workflows rather than assuming full parity. Last checked: 2026-09-27.

### Qwen Code
- **Link:** https://github.com/QwenLM/qwen-code
- **Why it stands out:** Apache-2.0 coding agent that combines terminal and headless use with subagents, memory, skills, MCP, sandboxing, IDE/SDK surfaces, and runtime switching across Qwen, OpenAI, Anthropic, Gemini, Ollama, and other compatible providers.
- **Best for:** teams that want an open, model-flexible coding harness without giving up the operating surface of first-party terminal agents.
- **Evidence:** 27k+ GitHub stars and active v0.22 releases through August 2026. Last checked: 2026-08-29.

### Aider
- **Link:** https://github.com/Aider-AI/aider
- **Why it stands out:** one of the clearest open-source references for repo-aware terminal coding workflows, especially pair-programming style iteration and git-centric changes.
- **Best for:** builders who want a proven open-source terminal coding assistant with a large real-user footprint.

### OpenCode
- **Link:** https://github.com/anomalyco/opencode
- **Why it stands out:** open-source coding agent with a clean terminal-first posture and strong community signal.
- **Best for:** builders who want an open-source terminal agent worth watching closely.

### Coding-agent orchestration

### Agent of Empires
- **Link:** https://github.com/agent-of-empires/agent-of-empires
- **Why it stands out:** wraps existing coding agents in persistent tmux sessions with agent-aware status, Git worktrees, optional Docker/Podman/Apple Containers isolation, TUI/web/HTTP control, and diff review.
- **Best for:** Linux and macOS builders running Claude Code, Codex CLI, Gemini CLI, OpenCode, Pi, Copilot CLI, or Droid in parallel; native Windows requires WSL2.
- **Evidence:** MIT-licensed, 3.2k+ GitHub stars, active v1.16 releases, and community maintenance with support from Mozilla.ai. Last checked: 2026-09-11.

### Agentic IDEs

These are product surfaces where the editor becomes the agentic workspace.

### Cursor
- **Link:** https://cursor.com/
- **Why it stands out:** mainstream AI-first IDE with deep codebase awareness, agentic editing, and strong adoption among builders.
- **Best for:** teams that want the most obvious default AI IDE to compare against.

### Windsurf
- **Link:** https://windsurf.com/
- **Why it stands out:** agentic IDE focused on flow, codebase context, and AI-assisted development across larger tasks.
- **Best for:** builders comparing IDE-native agent UX against Cursor and terminal agents.

### Cline
- **Link:** https://github.com/cline/cline
- **Why it stands out:** Apache-2.0 coding agent that now spans VS Code, JetBrains, terminal and headless CLI use, an SDK, multi-agent teams, and human-approved file and shell actions without locking builders to one model provider.
- **Best for:** teams that want one open agent core across editor, terminal, CI, and custom coding-agent products.
- **Evidence:** 65k+ GitHub stars, active v4 releases through July 2026, and first-party SDK, CLI, IDE, MCP, and scheduled-agent surfaces. Last checked: 2026-07-25.

### Zed
- **Link:** https://zed.dev/
- **Why it stands out:** high-performance collaborative editor with increasing AI relevance and a strong native-editor foundation.
- **Best for:** builders who care about speed, collaboration, editor quality, and an AI-capable future path.

### Autonomous software engineers

These products and systems try to own larger chunks of software work, not just assist an edit.

### Devin
- **Link:** https://devin.ai/
- **Why it stands out:** category-defining commercial autonomous software engineer product.
- **Best for:** teams evaluating delegated engineering work beyond pair-programming.

### OpenHands
- **Link:** https://github.com/OpenHands/OpenHands
- **Why it stands out:** open-source autonomous development system with real repo execution workflows.
- **Best for:** builders who want to study or self-host autonomous coding-agent patterns.

### SWE-agent
- **Link:** https://github.com/SWE-agent/SWE-agent
- **Why it stands out:** benchmark-adjacent system for taking GitHub issues and attempting fixes.
- **Best for:** legacy autonomous issue-resolution experiments; the maintainers recommend [mini-SWE-agent](#mini-swe-agent) for new work (see [maintenance note](#swe-agent)).

### App builders

These tools turn prompts into web apps or product prototypes. They are adjacent to coding agents but deserve their own category.

### Lovable
- **Link:** https://lovable.dev/
- **Why it stands out:** popular prompt-to-app builder with strong founder/prototyping adoption.
- **Best for:** fast product prototypes and nontraditional app-building workflows.

### Bolt
- **Link:** https://bolt.new/
- **Why it stands out:** browser-based AI app builder with rapid full-stack prototyping workflows.
- **Best for:** quickly generating and iterating web apps in a hosted development environment.

### v0
- **Link:** https://v0.app/
- **Why it stands out:** strong UI-generation workflow connected to the Vercel ecosystem.
- **Best for:** frontend prototypes, UI scaffolding, and design-to-code workflows.

### Replit AI
- **Link:** https://replit.com/ai
- **Why it stands out:** AI-assisted development inside a hosted development environment.
- **Best for:** accessible app building, education, prototypes, and hosted iteration.

---

## RAG, indexing, and context engineering

Curated list of practical Retrieval-Augmented Generation systems, infrastructure, evaluation tooling, and notable research directions.

### Graph RAG systems

- **Microsoft GraphRAG** - https://github.com/microsoft/graphrag - modular graph-based RAG system for knowledge graph indexing and query-time synthesis.
- **LightRAG** - https://github.com/HKUDS/LightRAG - graph-enhanced RAG with incremental indexing and mixed graph/vector retrieval. Its [storage guide](https://github.com/HKUDS/LightRAG#selecting-backend-storage) says all four default stores keep the dataset in process memory, with local files for persistence; they are for small-scale testing, not production. Choose a production backend explicitly; PostgreSQL can serve all four storage roles. Last checked: 2026-10-21.
- **Neo4j GraphRAG for Python** - https://github.com/neo4j/neo4j-graphrag-python - production-oriented GraphRAG toolkit for Python apps built on Neo4j.

### End-to-end RAG systems

- **RAGFlow** - https://github.com/infiniflow/ragflow - integrated document ingestion, retrieval, and agent-workflow platform rather than a lightweight library. Its [self-hosting guide](https://github.com/infiniflow/ragflow#-self-hosting) lists at least 4 CPU cores, 16 GB RAM, and 50 GB disk; prebuilt Docker images are x86-only, with ARM64 requiring a custom build. Last checked: 2026-09-29.
- **R2R** - https://github.com/SciPhi-AI/R2R - API-first retrieval stack with hybrid search, knowledge graphs, and agentic RAG. **Maintenance caution:** the latest [release](https://github.com/SciPhi-AI/R2R/releases) is v3.6.5 (2025-06-06), and the latest [main-branch commit](https://github.com/SciPhi-AI/R2R/commits/main) is dated 2025-11-07. Retained as a reference, not a default for new deployments; assess dependency and support ownership before adopting. Last checked: 2026-09-29.
- **Onyx** - https://github.com/onyx-dot-app/onyx - open-source enterprise search and chat platform with connectors, indexing, and retrieval over private knowledge bases.
- **OpenRAG** - https://github.com/langflow-ai/openrag - packaged RAG distribution that combines Langflow, Docling, and OpenSearch into a developer-friendly agentic search stack.

### RAG infrastructure and frameworks

- **LlamaIndex** - https://github.com/run-llama/llama_index - document agent, indexing, OCR, retrieval, and data framework for context-heavy LLM applications.
- **Haystack** - https://github.com/deepset-ai/haystack - modular LLM orchestration framework with mature retrieval pipelines, routing, and evaluation building blocks. Its [3.0 migration guide](https://github.com/deepset-ai/haystack/blob/main/MIGRATION.md) merges `AsyncPipeline` into `Pipeline`, but `run()` remains sequential; use `run_async()` to preserve concurrent execution and avoid blocking an async server. Auto-generated `Document.id` values change for documents with non-empty metadata: preserve previous IDs explicitly or migrate existing indexes before re-ingestion. Test concurrency and deduplication, not just imports. Last checked: 2026-11-26.
- **Pathway** - https://github.com/pathwaycom/pathway - real-time data pipeline framework commonly used for continuously updating RAG ingestion and retrieval stacks.
- **OpenViking** - https://github.com/volcengine/OpenViking - agent-native context database unifying resources, memories, and skills in a virtual filesystem with tiered loading and session-memory extraction; AGPL-3.0 and still pre-1.0. The [authentication guide](https://github.com/volcengine/OpenViking/blob/main/docs/en/guides/04-authentication.md) distinguishes unauthenticated, loopback-only development from authenticated deployments. In API-key mode, use account-bound user/admin keys for tenant data; the root key manages deployment administration, not memory access. Last checked: 2026-10-21.
- **LangChain** - https://github.com/langchain-ai/langchain - broad LLM application framework with retrieval, tools, integrations, and agent ecosystem gravity.

### RAG evaluation and benchmarks

- **Ragas** - https://github.com/vibrantlabsai/ragas - evaluation framework for LLM and RAG applications.
- **DeepEval** - https://github.com/confident-ai/deepeval - LLM evaluation framework with test-style workflows.
- **Open RAG Eval** - https://github.com/vectara/open-rag-eval - evaluates RAG quality without relying only on golden-answer datasets.
- **GraphRAG-Bench** - https://github.com/GraphRAG-Bench/GraphRAG-Benchmark - ICLR 2026, MIT-licensed benchmark with public data, standardized code, and literary/medical leaderboards across graph construction, retrieval, and generation; use it to test whether GraphRAG's added complexity actually beats vanilla RAG. Last checked: 2026-09-06.
- **FreshStack** - https://github.com/fresh-stack/freshstack - public technical-retrieval benchmark pairing real Stack Overflow questions with code/documentation corpora and nugget-level coverage scoring; use it to compare retrievers and rerankers on multi-part information needs before judging generated answers. The [leaderboard](https://fresh-stack.github.io/#leaderboard) uses the October 2024 dataset, not a continuously refreshed corpus. The [paper](https://arxiv.org/html/2504.13128v2) uses LLM-generated nuggets and relevance labels with a human-audited subset, not exhaustive human annotation. Pin corpus, chunking, and retrieval budget; retrieval coverage is not whole-agent task success. Last checked: 2026-11-05.
- **FlashRAG** - https://github.com/RUC-NLPIR/FlashRAG - research-oriented RAG experimentation toolkit with strong evaluation coverage across retrieval, generation, and pipeline variants.

### Research directions worth watching

- **Agentic Context Engine (ACE)** - https://github.com/kayba-ai/agentic-context-engine - practical implementation of the [ACE research pattern](https://github.com/ace-agent/ace) that turns execution traces and feedback into a persistent, curated skillbook, with runners for browser-use, LangChain, Claude Code, and MCP; promising as a self-improvement layer, but still pre-1.0. Last checked: 2026-08-20.
- **LinearRAG** - https://github.com/DEEP-PolyU/LinearRAG - research-heavy long-context retrieval direction centered on linearized retrieval and generation flow rather than a production platform.

Projects here should earn their spot by introducing a distinct retrieval pattern, evaluation insight, or systems idea that practitioners may want to watch.

---

## OCR, document parsing, and multimodal extraction

Agents that operate businesses eventually hit messy PDFs, scans, tables, slides, charts, invoices, and reports. This section favors tools that turn documents into agent-ready Markdown, JSON, chunks, or structured data, not generic OCR demos.

### Docling
- **Link:** https://github.com/docling-project/docling
- **Why it stands out:** IBM-backed open-source parser with broad format coverage, local execution, layout/table/formula understanding, GenAI integrations, and an MCP server for agentic applications.
- **Best for:** teams that need a self-hostable document ingestion layer for RAG, agents, and sensitive enterprise documents.
- **Deployment note:** the [offline guide](https://docling-project.github.io/docling/usage/advanced_options/#model-prefetching-and-offline-usage) requires prefetched model artifacts for air-gapped use; models otherwise download on first use. Remote model services require explicit `enable_remote_services=True`, but that switch does not control model downloads. Choose local inputs and stages as well as cached artifacts before treating a pipeline as offline. Last checked: 2026-10-14.

### OpenDataLoader PDF
- **Link:** https://github.com/opendataloader-project/opendataloader-pdf
- **Why it stands out:** Apache-2.0 local PDF parser that pairs deterministic CPU extraction with optional local hybrid OCR/VLM handling, while preserving element-level bounding boxes and adding prompt-injection filtering and Tagged PDF generation.
- **Best for:** teams that need fast, auditable PDF-to-Markdown/JSON with source coordinates or accessibility tagging, and can accept a Java-backed, PDF-only stack.
- **Evidence:** 28k+ GitHub stars and active v2.5 releases through August 2026; its public 200-document benchmark publishes ground truth and per-engine outputs, but remains maintainer-run. Last checked: 2026-08-24.

### Marker
- **Link:** https://github.com/datalab-to/marker
- **Why it stands out:** configurable PDF/office-document converter to Markdown, JSON, chunks, and HTML, with fast text-layer extraction, balanced VLM parsing, and optional LLM refinement.
- **Best for:** builders tuning document-to-context accuracy against local compute; its VLM path uses vLLM on NVIDIA GPUs or llama.cpp on CPU/Apple Silicon, while `--disable_ocr` skips scanned-page and equation recognition.
- **Deployment note:** Apache-2.0 code does not imply unrestricted model weights; review the separate [model license](https://github.com/datalab-to/marker/blob/master/MODEL_LICENSE). Its olmOCR-bench comparisons are maintainer-run, and optional `--use_llm` defaults to a cloud Gemini backend unless reconfigured. Last checked: 2026-09-25.

### MinerU
- **Link:** https://github.com/opendatalab/MinerU
- **Why it stands out:** local document parser and agent-reading library with tiered PDF/image parsing, native Office and other document formats, Markdown/structured outputs, cached search, and stable page/block citation locators.
- **Best for:** teams combining document conversion with incremental agent reading; choose parsing tiers and model engines for the target hardware rather than relying on legacy `pipeline` backend settings.
- **Migration note:** the [4.1 upgrade guide](https://opendatalab.github.io/MinerU/reference/migration_4_1/) requires Python 3.11–3.14 and replaces `/v1/uploads` and `/v1/parse/jobs` with `/v1/tasks`, without compatibility aliases despite retaining the `/v1` prefix. Drain tasks and upgrade workers, Router, SDKs, and callers together. The [4.x CLI distinction](https://opendatalab.github.io/MinerU/reference/migration_4/#tiers-pages-and-outputs) also matters: `mineru parse` defaults to the first ten PDF pages; `mineru-kit parse` defaults to all pages. Last checked: 2026-11-01.
- **License note:** MinerU uses the MinerU Open Source License, based on Apache-2.0 with additional commercial-threshold and online-service attribution conditions, so do not label it plain Apache-2.0. Last checked: 2026-05-17.

### PaddleOCR
- **Link:** https://github.com/PaddlePaddle/PaddleOCR
- **Why it stands out:** Apache-2.0 document AI stack with 100+ language OCR, layout/table/formula/chart parsing, LLM-ready Markdown/JSON, compact PaddleOCR-VL models, and deployment paths from browser and edge hardware to GPU services.
- **Best for:** teams that need a mature multilingual OCR foundation plus modern structure-aware document parsing for RAG and agent workflows.
- **Evidence:** 85k+ GitHub stars, integrations with RAGFlow, Dify, Pathway, and Haystack, and active 2026 releases through v3.7.0. Last checked: 2026-07-18.

### olmOCR
- **Link:** https://github.com/allenai/olmocr
- **Why it stands out:** Allen AI toolkit and model family for linearizing PDFs into clean text, with an explicit benchmark culture around reading order, tables, multi-column pages, headers, and document structure.
- **Best for:** teams building scientific-document or training-data pipelines that want a self-hostable parser and a reusable OCR regression suite, not just a managed extraction API.
- **Deployment note:** the documented local inference path requires a recent NVIDIA GPU with at least 12 GB VRAM and 30 GB disk space. The lightweight client avoids GPU dependencies by using a remote vLLM server; that moves inference rather than eliminating its compute or data-boundary requirements. Last checked: 2026-09-25.

### LlamaParse
- **Link:** https://www.llamaindex.ai/llamaparse
- **Why it stands out:** production document parser from the LlamaIndex ecosystem with multimodal parsing, layout-aware extraction, enterprise-scale processing, and direct fit with RAG workflows.
- **Best for:** teams that want a managed parser tightly connected to LlamaIndex-style context engineering.

### LiteParse
- **Link:** https://github.com/run-llama/liteparse
- **Why it stands out:** Apache-2.0 Rust/PDFium parser with Python, Node.js, and WASM bindings, spatial text and bounding boxes, heuristic Markdown, screenshots, and bundled Tesseract OCR without a required cloud service.
- **Best for:** fast local document-to-context ingestion and routing before heavier parsing; Office inputs require LibreOffice conversion, and heuristic Markdown is not a substitute for complex chart or layout understanding.
- **Deployment note:** the [OCR setup](https://github.com/run-llama/liteparse#ocr-setup) requires pre-downloaded Tesseract language data for offline use; optional HTTP OCR sends images to the configured endpoint. Its [benchmark comparisons](https://github.com/run-llama/liteparse#benchmarks) are maintainer-run against selected local converters, not an independent ranking against full VLM pipelines. Last checked: 2026-10-14.

**OCR review-routing companion:** [MiniCPM-OCR Jev](https://github.com/OpenBMB/MiniCPM-OCR/blob/main/docs/minicpm_ocr_jev_en.md) is an Apache-2.0, 2B model that scores existing text, formula, and table regions against their source images, supporting human-review routing and selection among parser candidates. Its maintainer-run JevOCRBench reports discrimination (AUROC), not guaranteed acceptance accuracy. Calibrate thresholds on labelled target documents and revalidate after parser changes; compare candidates from the same crop and accept scores only when `verdict` is `scored`. It judges supplied regions, not whole-document completeness. Last checked: 2026-11-17.

### OmniDocBench
- **Link:** https://github.com/opendatalab/OmniDocBench
- **Why it stands out:** CVPR 2025 benchmark with public annotations and evaluation code for end-to-end parsing, layout, text, tables, formulas, and reading order across varied real-world documents.
- **Best for:** comparing pipeline parsers, specialized OCR models, and general VLMs on one shared suite; pair it with PureDocBench when scan degradation is a deployment risk.
- **Scope note:** pin the dataset, evaluator, and parser versions: matching logic and page coverage have changed. The [end-to-end Overall score](https://github.com/opendatalab/OmniDocBench#end-to-end-evaluation) averages text edit accuracy, table TEDS, and formula CDM; reading order is reported separately, so a high Overall score does not establish correct document sequencing. The code is Apache-2.0, but the [dataset copyright statement](https://github.com/opendatalab/OmniDocBench#copyright-statement) specifies research-only, noncommercial use; do not conflate code and data permissions. Last checked: 2026-11-17.

### ParseBench
- **Link:** https://arxiv.org/html/2604.08538v3
- **Why it stands out:** document parsing benchmark for AI agents that evaluates tables, charts, content faithfulness, semantic formatting, and visual grounding instead of only text similarity.
- **Best for:** builders comparing parsers on agent-critical document failures before trusting extraction in business workflows.

### PureDocBench
- **Link:** https://github.com/zhihengli-casia/PureDocBench
- **Why it stands out:** source-traceable benchmark whose images and ground truth come from the same HTML/CSS sources, with clean, digitally degraded, and real-degraded tracks for text, formulas, tables, and reading order.
- **Best for:** teams comparing parser accuracy and degradation robustness without treating noisy or saturated legacy annotations as ground truth.
- **Evidence:** 1,475 pages, 4,425 images, 40 evaluated systems, public scoring tooling, and a correction workflow for versioned ground truth. Last checked: 2026-08-06.

**Structured-extraction companion:** [Omni Extract Bench](https://github.com/datalab-to/omni_extract_bench) adds a standalone, offline deterministic scorer for schema-guided JSON extraction, separating misread, missing, fabricated, and invented fields/items with per-field verdicts. Use it on your own documents when correct business fields matter more than Markdown similarity. Its [published comparisons](https://www.datalab.to/blog/omni-extract-bench) are Datalab-run and average over provider-specific document coverage, not a neutral full-corpus ranking. Pin the corpus, schema, scorer, and adapter, and compare coverage alongside accuracy. Last checked: 2026-11-01.

---

## Memory and personal context

Curated list of memory systems, layers, and operational patterns for AI agents.

The goal is not to collect every repo that says "memory". This section favors projects that help serious builders reason about how agents remember, retrieve, update, assemble, and govern context over time.

### Stateful agent platforms

Projects where memory is part of the agent architecture, not just an attached storage API.

- **Letta** - https://github.com/letta-ai/letta-code - stateful agent harness with agent-editable, Git-backed memory, skills, cross-session search, and scheduled work; choose it when memory belongs inside the runtime rather than behind an add-on API. The [former repository](https://github.com/letta-ai/letta) retains the retired V1 server on its `archive` branch. Cloud is the default; select the local backend explicitly for local agent state. Last checked: 2026-09-24.
- **Cognee** - https://github.com/topoteretes/cognee - memory control plane and knowledge engine for agents.

### Memory extraction and lifecycle layers

Projects that expose memory APIs, tooling, or reusable building blocks rather than a full end-to-end platform.

- **Mem0** - https://github.com/mem0ai/mem0 - add-on memory layer for user, session, and agent context, with library, self-hosted server, and managed deployment paths. Its published LoCoMo, LongMemEval, and BEAM scores describe the managed platform, including proprietary optimizations absent from the open-source SDK; do not assume self-hosted score parity. Last checked: 2026-09-24.
- **LangMem** - https://github.com/langchain-ai/langmem - tools and background managers for extracting, updating, and searching agent memory.
- **ReMe** - https://github.com/agentscope-ai/ReMe - local-first memory kit with editable Markdown sources, automated capture/consolidation, and MCP, CLI, HTTP, and Python access. Its [operations guide](https://github.com/agentscope-ai/ReMe/blob/main/docs/en/operations.md#index-maintenance) distinguishes index repair from ingestion: `reindex` rebuilds indexes from existing chunks, not workspace scanning, rechunking, or graph recovery. Use a stable absolute workspace path, back up the complete workspace with writes stopped, and follow derived-state recovery after chunker changes; indexes are not the memory source of truth. Last checked: 2026-11-11.
- **Hindsight** - https://github.com/vectorize-io/hindsight - MIT-licensed memory service with explicit retain, recall, and reflect operations, hybrid semantic/keyword/graph/temporal retrieval, and evidence-linked consolidation; useful when an existing agent needs structured memory without replacing its harness. Budget for database operations and LLM-backed ingestion/reflection, not just retrieval; its [benchmark tooling](https://github.com/vectorize-io/hindsight-benchmarks) is maintainer-run, not a neutral cross-vendor ranking. Last checked: 2026-09-24.

### Context engines and graph memory

Systems that emphasize relationship-aware retrieval, temporal knowledge, or memory assembly across multiple sources.

- **Zep / Graphiti** - [Zep](https://github.com/getzep/zep) is managed context-graph infrastructure; its public repository contains examples and integrations, not the service, and its legacy Community Edition is unsupported. Choose [Graphiti](https://github.com/getzep/graphiti) for self-hosted temporal graphs with provenance and hybrid retrieval, but supply the graph database and surrounding user/session management yourself. Graphiti defaults to OpenAI inference and embeddings, so a local database does not imply local processing. Last checked: 2026-10-09.
- **MemOS** - https://github.com/MemTensor/MemOS - memory operating system for LLM agents with unified graph-style memory APIs, multimodal/tool-trace memory, memory-cube isolation, and published long-memory benchmark claims.
- **Redis Agent Memory Server** - https://github.com/redis/agent-memory-server - retrieval-oriented memory service built around Redis.

### Local-first and personal memory

Projects oriented toward self-hosted, user-controlled, or assistant-facing memory experiences.

- **OpenMemory** - https://github.com/CaviraOSS/OpenMemory - local-first persistent memory for LLM apps and coding assistants.
- **Signet** - https://github.com/Signet-AI/signetai - local-first context layer for agent identity, memory, transcripts, provenance, secrets, repair, and portability across agent shells.
- **EverOS** - https://github.com/EverMind-AI/EverOS - local-first, Markdown-native memory runtime that separates user and agent memory, keeps SQLite/LanceDB indexes rebuildable from files, and targets portability across Claude Code, Codex, OpenClaw, Hermes, and other agent surfaces.
- **Neurite** - https://github.com/satellitecomponent/Neurite - local visual graph workspace for notes, links, files, AI nodes, conversation history, Zettelkasten-style archives, and graph-based personal context.
- **Supermemory** - https://github.com/supermemoryai/supermemory - memory, user profiles, and hybrid document retrieval through a hosted API or local server. The [local setup](https://github.com/supermemoryai/supermemory#supermemory-local--run-it-yourself) supports offline text memory with a local model, downloaded embeddings, local inputs, and telemetry disabled; URL ingestion still uses a hosted reader. Choose it for one memory/RAG API, not an assumption that every local-server ingestion path stays offline. Last checked: 2026-10-09.
- **Screenpipe** - https://github.com/screenpipe/screenpipe - local desktop context capture for screen/audio memory, search, MCP access, and activity-triggered agents.
- **MIRIX** - https://github.com/Mirix-AI/MIRIX - Apache-2.0 personal memory system that turns screen activity and conversation into six typed local memory stores, with explicit consolidation and published multimodal/long-conversation evaluations.

### Memory evaluation and operations

Operational concerns matter as much as raw retrieval quality.

### AMA-Bench
- **Link:** https://github.com/AMA-Bench/AMA-Bench
- **Why it stands out:** evaluates recall, causal inference, state updating, and abstraction over long real-world agent trajectories rather than treating memory as dialogue lookup.
- **Best for:** comparing memory systems on evidence accumulated through software engineering, web, tool-use, embodied, game, and text-to-SQL workflows.
- **Evidence:** ICML 2026 benchmark with an MIT-licensed harness, public dataset and leaderboard, six task domains, and judge-consistency analysis. Last checked: 2026-08-10.

### LongMemEval-V2
- **Link:** https://github.com/xiaowu0162/LongMemEval-V2
- **Why it stands out:** moves agent-memory evaluation beyond chat recall by asking systems to recover operating knowledge from long histories of multimodal web-agent trajectories, including changing state, recurring workflows, local gotchas, and invalid premises.
- **Best for:** testing whether prior execution becomes reusable experience, with both answer accuracy and query latency visible.
- **Evidence:** Apache-2.0 public harness, data, baselines, leaderboard packaging, and 451 manually curated questions across web and enterprise domains, with up to 500 trajectories and 115M tokens per haystack. Last checked: 2026-09-07.

**Provider-comparison companion:** [Agent Memory Benchmark (AMB)](https://github.com/vectorize-io/agent-memory-benchmark) publishes a reusable ingestion/retrieval/answer-generation harness with prompts, results, and separate retrieval and ingestion timing. Maintained by Hindsight's vendor, not an independent ranking; use it to reproduce comparisons rather than inherit leaderboard winners. Its standard path uses Gemini for answer generation and judging, while PrecisionMemBench's retrieval-only mode checks required and forbidden memory IDs without an answer model or judge. Pin dataset, provider/deployment, retrieval budget, answer model, and scoring mode; retrieval assertions and judged answer accuracy measure different things. Last checked: 2026-11-11.

Look for projects and papers that test:

- recall precision
- temporal correctness
- relevance under long-running sessions
- drift and stale-memory behavior
- multi-hop retrieval quality

Look for tools and patterns for:

- retention and TTL policies
- privacy and access controls
- auditability and traceability
- memory compaction and cleanup
- observability for what was stored and recalled

---

## PersonalOS and AI operating systems

PersonalOS is the agentic layer around a person or team: memory, tasks, notes, files, calendars, messages, automations, agents, and ambient context.

This is distinct from generic agent memory. A memory system remembers. A PersonalOS helps operate.

**Choose the operating layer first:** [Personal OS](#personal-os) and [Aman Khan's Personal OS](#aman-khans-personal-os) are file-based workspaces for an existing assistant; [LifeOS](#lifeos--personal-ai-infrastructure) adds context, skills, and routing atop a harness. Choose OpenClaw for a running chat-channel assistant or OpenFang for packaged scheduled jobs. A local workspace is not a local model: check the host agent's inference provider before adding private context.

### LifeOS / Personal AI Infrastructure
- **Link:** https://github.com/danielmiessler/LifeOS
- **Why it stands out:** personal context and skill layer that adds goals, identity, persistent memory, routing, and current-to-ideal-state workflows on top of an existing coding-agent harness rather than replacing it.
- **Best for:** builders shaping a personal AI workspace around life and work atop an existing coding agent; choose Claude Code for the documented always-on integration.
- **Integration note:** the [install guide](https://github.com/danielmiessler/LifeOS/blob/main/LifeOS/INSTALL.md#harness-integration) documents native always-on hooks for Claude Code and harness-specific prompt, context, and lifecycle wiring elsewhere, including a bundled Codex entry point. Verify memory-loop and per-turn context behavior on the chosen harness; portability does not imply parity. Load the LifeOS system prompt through its launcher or an explicit system-prompt option; plain `claude` does not load it. Each install represents one person: use separate config roots and personal trees for other users or accounts. Last checked: 2026-11-21.

### OpenClaw
- **Link:** https://github.com/openclaw/openclaw
- **Why it stands out:** self-hosted assistant whose local Gateway connects chat channels, device actions, sessions, tools, and swappable model/harness providers in one operating surface.
- **Best for:** personal assistants or mutually trusting teams that want chat-channel operation and local control; use isolated deployments for users who must not share authority.
- **Trust boundary:** the [official security model](https://docs.openclaw.ai/gateway/security/trust-model) treats one Gateway as one trust domain, not hostile multi-tenant isolation. The main session's tools run on the host unless sandboxing is configured; self-hosting does not prevent prompts reaching configured model providers and chat platforms. Last checked: 2026-09-21.

### PocketPaw
- **Link:** https://github.com/pocketpaw/pocketpaw
- **Why it stands out:** self-hosted personal AI with desktop installer, web dashboard, many chat channels, pluggable agent backends, memory, tools, and explicit security controls.
- **Best for:** builders comparing installable PersonalOS agents that need local control plus Telegram/Discord/Slack/WhatsApp-style operating surfaces.

### Hermes Agent
- **Link:** https://github.com/NousResearch/hermes-agent
- **Why it stands out:** self-improving agent platform with persistent memory, autonomous skill creation, cross-session search, messaging gateways, cron automations, and portable execution backends.
- **Best for:** builders comparing PersonalOS systems where learning loops, channels, scheduled work, and long-lived user context are core product primitives.

### Hermes Life OS
- **Link:** https://github.com/Lethe044/hermes-life-os
- **Why it stands out:** MIT-licensed quantified-self PersonalOS built on Hermes patterns, with local life tracking, scheduled briefings, correlation analysis, pluggable notifications, multi-provider models, and a tested Atropos training environment.
- **Best for:** builders studying proactive personal agents that turn longitudinal mood, sleep, habit, and focus data into recurring pattern-aware guidance.
- **Evidence:** v1.6.0 adds Ollama, OpenAI, Anthropic, and OpenRouter support; the project reports 129 tests across its modular runtime. Last checked: 2026-07-20.

### Nanobot
- **Link:** https://github.com/HKUDS/nanobot
- **Why it stands out:** unusually lightweight personal-agent stack with active releases, chat-channel gateways, WebUI, MCP/CLI-app extensions, project workspaces, local-model options, and a small core that is easier to audit than full assistant platforms.
- **Best for:** builders who want an owned personal AI agent for tools, chats, and workflows without starting from a large OpenClaw-style system.
- **Trust boundary:** the [security guide](https://github.com/HKUDS/nanobot/blob/main/docs/guides/secure-local-ai-agent.md) distinguishes application-level `restrictToWorkspace` from optional `bwrap` (Linux) or `seatbelt` (macOS) shell sandboxing. Neither sandbox blocks network access; Windows has no supported shell sandbox, so disable shell execution if the application guard is insufficient. Project selection does not isolate memory: use separate instances and workspaces for separate data, plus OS accounts or containers for mutually untrusted users. Last checked: 2026-10-18.

### OpenHuman
- **Link:** https://github.com/tinyhumansai/openhuman
- **Why it stands out:** open-source desktop PersonalOS with local-first Memory Tree, Obsidian-style vault, scheduled connector sync, broad integrations, voice/video surfaces, and active beta releases.
- **Best for:** builders comparing full personal AI assistants that combine readable memory, everyday tool context, and proactive automation.

### CORE
- **Link:** https://github.com/RedPlanetHQ/core
- **Why it stands out:** self-hosted Personal AI OS that watches connected apps and agent sessions, uses a memory knowledge graph plus skills, and can act through email, Linear, GitHub, Slack, terminal, browser, Claude Code, and Codex.
- **Best for:** builders studying ambient PersonalOS designs where the agent notices events, applies memory and policies, then either acts or asks for judgment.
- **Deployment note:** the [embedding guide](https://docs.getcore.me/self-hosting/embeddings) requires `QUEUE_PROVIDER=bullmq` for end-to-end in-process local embeddings; that path does not work through Trigger workers. Cache model weights before offline use, and configure chat inference separately. Switching embedding models requires re-embedding existing content even when vector dimensions match; self-hosted storage alone does not make all model processing local. Last checked: 2026-10-29.

### CoWork OS
- **Link:** https://github.com/CoWork-OS/CoWork-OS
- **Why it stands out:** local-first desktop and CLI PersonalOS that puts coding, email, browser work, documents, spreadsheets, presentations, automations, memory, agents, approvals, and sandbox policy in one inspectable workspace.
- **Best for:** builders comparing broad personal work operating layers where agents produce and revise everyday artifacts, not just chat or execute code.
- **Evidence:** MIT-licensed, 400+ GitHub stars, 3,200+ automated tests reported by the project, and active v0.5 releases through July 2026. Last checked: 2026-08-08.

### Aivy OS
- **Link:** https://github.com/Bo1202/Aivy-OS
- **Why it stands out:** local AI companion OS with persistent memory, IDE workspace, browser automation, MCP, multichannel surfaces, proactive wakeups, and active Windows releases; note its commercial/activation-key posture.
- **Best for:** builders comparing companion-first PersonalOS products where personality, continuity, local tools, and desktop operation are the core product rather than an add-on.

### Osaurus
- **Link:** https://github.com/osaurus-ai/osaurus
- **Why it stands out:** native Swift PersonalOS harness for Apple Silicon that combines local/cloud models, layered memory, agents, MCP, scheduling, browser use, and VM-backed sandbox tools without an Electron or hosted control plane.
- **Best for:** Mac users who want an owned, offline-capable personal agent runtime rather than a cross-platform web shell.
- **Execution note:** the [sandbox guide](https://github.com/osaurus-ai/osaurus/blob/main/docs/SANDBOX.md) describes a shared Linux VM on macOS 26+, with per-agent Unix users, not separate concurrent VMs. Experimental per-agent root filesystems take effect at the next sandbox start. On earlier macOS versions, Seatbelt confines writes but does not block host reads. Configure network policy separately: the VM defaults to unrestricted outbound NAT. Last checked: 2026-10-23.

### Sentient OS
- **Link:** https://github.com/Sentient-OS-Labs/sentient-os
- **Why it stands out:** Apple Silicon PersonalOS that performs nightly on-device triage over local files, screenshots, messages, and notes, distills an editable Markdown knowledge base, then turns that context into approval-gated proactive cards and computer-use tasks.
- **Best for:** builders studying the full ambient-context-to-action loop on a Mac; compare Osaurus for a general agent harness, and treat Full Disk Access plus any external frontier-model path as explicit trust boundaries.
- **Privacy note:** the [security model](https://github.com/Sentient-OS-Labs/sentient-os/blob/main/SECURITY.md#your-choice-of-inference) separates local source analysis from feature-specific inference. Selecting a local Sidekick model does not localize Double Tap (separate provider), Summarize/Proofread (cloud relay), or voice dictation (ElevenLabs). Choose local providers where supported, avoid cloud-only actions, disable optional MCP sharing, and review diagnostics separately before using sensitive context. The sharing relay decrypts knowledge in memory for authorized requests; encrypted storage is not a relay-blind boundary. Last checked: 2026-11-08.

### OpenJarvis
- **Link:** https://github.com/open-jarvis/OpenJarvis
- **Why it stands out:** Stanford-backed local-first personal AI framework that treats on-device agents, energy/latency/cost-aware evals, and local trace learning as first-class primitives.
- **Best for:** builders who want personal AI to run on the user's device by default, with cloud calls as an exception rather than the architecture.
- **Privacy note:** the [streaming guardrails guide](https://github.com/open-jarvis/OpenJarvis/blob/main/docs/user-guide/security.md#streaming) distinguishes input enforcement from output alerts: with input scanning enabled, `GuardrailsEngine.stream()` and `stream_full()` apply the configured policy before inference, but deliver output unchanged in every mode and scan it only after completion. `BLOCK` and `REDACT` therefore do not prevent streamed-output disclosure. Use non-streaming `generate()` with output scanning and `REDACT` to sanitize detected matches before returning content; test scanner coverage rather than treating guardrails as a complete privacy boundary. Last checked: 2026-12-01.

### Personal OS
- **Link:** https://github.com/pandego/personal-os
- **Why it stands out:** MIT-licensed assistant workspace separating personal, business, and content domains, with guided onboarding, editable user/setup memories, writing-voice samples, and shared skills under `.agents/skills/`.
- **Best for:** builders who want an adaptable assistant home folder, not a standalone agent runtime; supply the host agent and point its runtime-specific skill folders at the shared skills. Last checked: 2026-10-05.

### Aman Khan's Personal OS
- **Link:** https://github.com/amanaiproduct/personal-os
- **Why it stands out:** plain-file task workflow that turns a backlog into goal-ranked tasks, with explicit focus limits of three P0 tasks for today and seven P1 tasks for the week, plus a knowledge base and session evals.
- **Best for:** builders who want prioritization inside an existing AI assistant rather than an always-on agent service. The [quickstart](https://github.com/amanaiproduct/personal-os#quick-start) needs only Bash for basic setup; Python 3.10+ is required only for the optional MCP server. Last checked: 2026-10-05.
- **License note:** [CC BY-NC-SA 4.0](https://github.com/amanaiproduct/personal-os/blob/main/LICENSE); the repository explicitly permits internal work/business use but prohibits commercial sale of the template or derivatives and requires attribution and share-alike for shared modifications. Last checked: 2026-09-12.

### Context OS
- **Link:** https://github.com/conorbronsdon/agent-context-os
- **Why it stands out:** Git-backed context and workflow layer with shared Markdown state, reviewed session handoffs, and hash-checked proposal/apply transitions across coding-agent adapters rather than one vendor's chat history.
- **Best for:** builders carrying personal or project context across Claude Code, Codex, OpenClaw, and OpenCode without adopting a full assistant runtime.
- **Scope note:** formerly Claude Context OS; the [host-support matrix](https://github.com/conorbronsdon/agent-context-os#host-support) marks Hermes, Cursor, and Devin adapters experimental. Native agent memories remain separate, and browser-project sync is manual, not automatic cross-product memory synchronization. Last checked: 2026-09-28.

### Dex
- **Link:** https://github.com/davekilleen/Dex
- **Why it stands out:** role-configured Claude/Cursor PersonalOS starter kit with daily planning, meeting intelligence, relationship tracking, task sync, career evidence, and self-updating workflows.
- **Best for:** non-engineers and teams who want a practical AI chief-of-staff vault rather than a framework; note its noncommercial license.

### Row-Bot
- **Link:** https://github.com/siddsachar/row-bot
- **Why it stands out:** successor to Thoth with active releases, local-first desktop operation, personal knowledge graph, Goal Mode, child-agent delegation, Developer/Designer Studios, channels, workflows, MCP/plugins, and explicit safety controls.
- **Best for:** builders comparing sovereign personal assistants that combine memory, automation, developer workflows, everyday operating surfaces, and local-first data boundaries.

### Aiden
- **Link:** https://github.com/taracodlabs/aiden
- **Why it stands out:** local-first autonomous engine with browser, shell, file, workflow, channel, trigger, recovery, and persistent-memory primitives in one installable runtime.
- **Best for:** builders studying desktop-native PersonalOS agents that can operate files, tools, and scheduled/local events without becoming a hosted assistant product.

### LLMbasedOS
- **Link:** https://github.com/iluxu/llmbasedos
- **Why it stands out:** local-first runtime for tool-using agents with Docker boundaries, explicit mounted-folder scope, MCP-style narrow tools, local-model defaults, and no ambient monitoring.
- **Best for:** privacy-sensitive builders who want an observable personal-agent runtime before giving assistants broad host, email, shell, or screen access.

### OpenFang
- **Link:** https://github.com/RightNow-AI/openfang
- **Why it stands out:** single-binary Rust Agent OS with scheduled autonomous "Hands" that package tools, operating instructions, settings, and approval gates for recurring research, collection, and browser work.
- **Best for:** builders who want packaged autonomous jobs and dashboard control rather than assembling a scheduler and agent harness; it remains pre-1.0.
- **Evidence caveat:** the README recommends pinning a commit because minor versions may break compatibility. Its startup, memory, and security-feature comparisons are maintainer-published, not independent task-success or security evaluations. Last checked: 2026-09-21.
- **Deployment note:** the [dashboard guide](https://github.com/RightNow-AI/openfang/blob/main/docs/configuration.md#exposing-the-dashboard) defaults to loopback access and documents fail-closed authenticated routes on non-loopback binds without credentials; public health, static, and OAuth callback routes remain reachable. Configure API-key or dashboard authentication, or use a loopback tunnel, rather than enabling `OPENFANG_ALLOW_NO_AUTH=1` to resolve remote-access failures. Last checked: 2026-11-14.

### IronClaw
- **Link:** https://github.com/nearai/ironclaw
- **Why it stands out:** privacy- and security-first Agent OS with local encrypted data, WASM tool sandboxing, credential boundaries, prompt-injection defenses, MCP support, routines, and active signed releases.
- **Best for:** builders comparing always-on PersonalOS runtimes where tool extensibility, local control, and defense-in-depth matter as much as assistant UX.

### VisionClaw
- **Link:** https://github.com/Intent-Lab/VisionClaw
- **Why it stands out:** open-source smart-glasses agent that connects Gemini Live perception to OpenClaw execution, with user-study evidence for faster situated tasks and lower perceived difficulty.
- **Best for:** builders watching PersonalOS move from desktop context stores toward wearable, always-on perception plus action loops.

### AIOS
- **Link:** https://github.com/agiresearch/AIOS
- **Why it stands out:** research-backed AI Agent Operating System that treats scheduling, context switching, memory, storage, tools, and agent SDKs as OS-level services.
- **Best for:** teams exploring kernel-style infrastructure for deploying and managing LLM agents.

### OpenDAN
- **Link:** https://github.com/fiatrete/OpenDAN-Personal-AI-OS
- **Why it stands out:** early but substantial Personal AI OS with Docker-based local deployment, personal knowledge base, agent/workflow concepts, Telegram/email access, and an explicit AIOS shell/kernel roadmap.
- **Best for:** builders comparing full-stack personal AI OS designs, especially where local data control and modular personal agents matter.

### QwenPaw
- **Link:** https://github.com/agentscope-ai/QwenPaw
- **Why it stands out:** self-hostable personal AI assistant with local/cloud deployment, memory, proactive scheduling, multi-channel chat, MCP, skills, and explicit tool/file security controls.
- **Best for:** builders comparing practical PersonalOS products that combine channels, personal memory, cron-like automations, and local control.

### Khoj
- **Link:** https://github.com/khoj-ai/khoj
- **Why it stands out:** mature self-hostable personal AI app that combines document/web answers, custom agents, scheduled automations, multi-surface access, and local or cloud LLM support.
- **Best for:** builders who want a practical personal second-brain / PersonalOS layer rather than just a memory API.

### PyGPT
- **Link:** https://github.com/szczyglis-dev/py-gpt
- **Why it stands out:** cross-platform desktop AI assistant with agents, computer use, tools, MCP, plugins, voice, RAG, memory, web search, and local/Ollama model support in one open-source app.
- **Best for:** builders comparing desktop-native PersonalOS surfaces where chat, automation, files, local models, and everyday tooling share one UI.

---

## Browser, computer-use, and web agents

Agents need to browse, click, extract, fill forms, and operate websites and desktops. This category covers computer-use agents, browser automation, hosted browser infra, and web extraction.

### Agent S
- **Link:** https://github.com/simular-ai/Agent-S
- **Why it stands out:** open-source screenshot-based computer-use framework with a Python SDK and CLI for desktop and web applications across macOS, Windows, and Linux.
- **Best for:** builders researching or adapting desktop-agent loops who can supply both a reasoning model and a separate GUI-grounding endpoint; distinguish the research framework from Simular's hosted Sai product.
- **Benchmark note:** the maintainer-reported 72.6% OSWorld result uses Behavior Best-of-N rollout selection; the documented [CLI](https://github.com/simular-ai/Agent-S#cli) runs without it. Sai's separate 73% OSWorld 2.0 result is not the open-source CLI's score. Do not treat either as a current OSWorld 2.1 result or a default-run guarantee. Last checked: 2026-10-16.

### Agent Desktop
- **Link:** https://github.com/lahfir/agent-desktop
- **Why it stands out:** native Rust CLI that exposes desktop apps through accessibility trees, compact snapshots, deterministic element refs, structured JSON, and traceable actions instead of relying only on screenshots and pixel coordinates.
- **Best for:** builders giving coding or operator agents inspectable control of local desktop applications, especially on macOS; Linux and Windows support remain earlier.
- **Evidence:** Apache-2.0, 980+ GitHub stars, and active v0.6 releases with prebuilt binaries and FFI libraries through July 2026. Last checked: 2026-07-30.

### Browser Use
- **Link:** https://github.com/browser-use/browser-use
- **Why it stands out:** MIT-licensed Python browser-agent library whose 1.0 engine writes Python in a persistent REPL over Chrome DevTools Protocol, with model choice, custom tools, structured output, and local or cloud browsers.
- **Best for:** builders who want to own a code-driven browser-agent loop and choose browser hosting separately from model inference; compare Stagehand for explicit browser code with AI-assisted steps.
- **Migration note:** the [1.0 upgrade guide](https://github.com/browser-use/browser-use/blob/main/MIGRATING.md#what-changes-by-default) changes `Browser()` from local Chromium to Browser Use Cloud and defaults inference to its gateway. Select `Browser('chromium')` for local/private-network tasks and configure the model separately. Pin versions and test removed APIs plus result handling: runtime failures can return `status='error'` instead of raising. Last checked: 2026-11-13.
- **Execution note:** the [trust model](https://github.com/browser-use/browser-use/blob/main/MIGRATING.md#trust-model-for-secrets) says model-written Python runs as your OS user, even with a cloud browser. Workspace paths and secret redaction are not sandbox boundaries; isolate the agent process in a container or VM for untrusted tasks. Last checked: 2026-11-13.
- **Benchmark note:** the maintainer-run [BU Bench V2.1](https://github.com/browser-use/benchmark) scores 200 tasks with LLM-judged weighted rubrics, not a binary task-success rate. The repository's chart still shows historical 60-task results, and judge changes do not automatically recalculate them. Pin the dataset, executor, judge, and budget; do not read the chart as current full-suite results or an independent ranking.
- **Comparison note:** the [default benchmark runner](https://github.com/browser-use/benchmark#running-bu-bench-v21-default) uses BrowserCode, not the Python Browser Use agent. Its paid fetch service defaults on for Cloud browsers and off for local Chrome; set the same `--fetch-use` or `--no-fetch-use` policy in both arms before attributing a score difference to browser infrastructure. Last checked: 2026-10-30.

### Skyvern
- **Link:** https://github.com/Skyvern-AI/skyvern
- **Why it stands out:** AGPL-3.0, self-hostable workflow stack that layers natural-language actions and AI fallback onto Playwright, then adds structured extraction, validation, downloads, credential support, and a no-code builder.
- **Best for:** teams automating logged-in, write-heavy business workflows that need reusable workflows rather than a lightweight browser-agent loop; compare Browser Use for experimentation and Stagehand for a smaller SDK abstraction.
- **Evidence:** 22.9k+ GitHub stars and an active v1.0.52 release; its co-authored WebBench reports 64.4% overall and leading WRITE-task performance. Last checked: 2026-09-05.

### Agent Browser
- **Link:** https://github.com/vercel-labs/agent-browser
- **Why it stands out:** fast Rust CLI that exposes browser snapshots, stable element refs, CDP control, session state, traces, screenshots, and action policies directly to coding agents without requiring a framework.
- **Best for:** Claude Code, Codex, Cursor, and other terminal agents that need a scriptable local browser or one command surface across local and hosted browser providers.
- **Security note:** its [security controls](https://github.com/vercel-labs/agent-browser#security) are opt-in: enable domain restrictions, action policies, and confirmations explicitly. Domain allowlisting rejects existing CDP/profile sessions where equivalent containment cannot be installed; page-content delimiters are not a prompt-injection security boundary. Last checked: 2026-09-20.

### Stagehand
- **Link:** https://github.com/browserbase/stagehand
- **Why it stands out:** MIT-licensed TypeScript, Python, and Go browser SDK combining Playwright-style page/locator control with natural-language actions, element discovery, and schema-validated extraction.
- **Best for:** teams mixing explicit browser code with AI-assisted steps inside an existing agent or workflow rather than adopting a complete browser-agent loop.
- **Deployment note:** local Chrome is supported; the official README documents managed Model Gateway routing and server-side action caching on the Browserbase path, not as guarantees of a local run. Last checked: 2026-09-20.
- **Migration note:** the [v4 upgrade guide](https://github.com/browserbase/stagehand/blob/main/packages/docs/v4/migrations/v3.mdx) removes `agent()` without a one-for-one replacement: supply a script or your own tool-calling loop. Browser creation is separate, primitives return `{ data, metadata }`, and `stagehand.close()` no longer closes the browser; close both explicitly. Local caching options are removed in favor of Browserbase server-side caching. Audit retry behavior too: a failed `act()` may already have changed state, so blindly retrying can duplicate effects. Validate orchestration, result handling, and cleanup, not just imports. Last checked: 2026-12-09.

### Browserbase
- **Link:** https://www.browserbase.com/
- **Why it stands out:** hosted browser infrastructure for agents and web automation.
- **Best for:** production browser-agent workloads where reliability and scale matter.

### Firecrawl
- **Link:** https://github.com/firecrawl/firecrawl
- **Why it stands out:** API to search, scrape, and interact with the web for AI systems.
- **Best for:** web extraction, crawling, and agent-readable content ingestion.
- **Deployment note:** the [source-aligned self-hosting guide](https://github.com/firecrawl/firecrawl/blob/main/SELF_HOST.md) says the default API is unauthenticated and the root Compose stack defines no persistent volumes for its queue/state stores. Pin a release, add authentication, TLS and network policy before external exposure, and test persistence and recovery before production; toggling the authentication variable alone is insufficient. Last checked: 2026-10-08.

### TinyFish
- **Link:** https://www.tinyfish.ai/
- **Why it stands out:** productized live-web infrastructure for agents, combining search, rendered fetch, web-agent execution, and hosted browser sessions behind one API. Its public positioning emphasizes production workflows such as dynamic pages, authenticated flows, structured outputs, and scale.
- **Best for:** teams that need agents to operate the live web, not just scrape static pages.
- **Evidence:** TinyFish reports free Search/Fetch APIs, MCP support, customer references, and an 89.9% Mind2Web web-agent accuracy claim on its product site; its GitHub org includes active agent/web extraction repos such as `tinyfish-cookbook` and `agentql`. Last checked: 2026-05-08.

---

## MCP, tools, and integrations

Tooling is where agents cross from text into action. MCP is becoming a standard integration layer for connecting models and agents to external systems.

### Model Context Protocol
- **Link:** https://modelcontextprotocol.io/
- **Why it stands out:** open interoperability baseline for tools, resources, prompts, and structured agent interactions across model and application boundaries.
- **Best for:** builders who want a standard integration surface rather than custom tool glue everywhere.
- **Evidence:** the 2026-07-28 specification makes remote MCP stateless, cacheable, and header-routable, adds multi-round-trip interaction and formal extensions, hardens authorization, and updates the Tier 1 TypeScript, Python, Go, and C# SDKs. Last checked: 2026-08-27.

### MCP Registry
- **Link:** https://modelcontextprotocol.io/registry/about
- **Why it stands out:** official centralized metadata repository for public MCP servers, with namespace verification, standardized install metadata, and a REST API for downstream marketplaces and clients.
- **Best for:** teams that need MCP tool discovery to move beyond ad hoc GitHub lists without pretending registry metadata is a full security review.
- **Scope note:** the official registry is a preview metadata upstream for aggregators, not a private-server catalog or supported self-hosted registry. Namespace verification establishes publisher ownership, not code safety; security scanning is delegated to package registries and downstream aggregators. Last checked: 2026-09-30.

### MCP Reference Servers
- **Link:** https://github.com/modelcontextprotocol/servers
- **Why it stands out:** small steering-group-maintained set of reference implementations for protocol features and official SDK patterns, not a general server catalog.
- **Best for:** learning and test fixtures; use the MCP Registry for discovery, and do not assume these examples are production-ready.

### MCP Inspector
- **Link:** https://github.com/modelcontextprotocol/inspector
- **Why it stands out:** official reference debugger that packages web, CLI, and TUI clients behind one binary, with shared transports, configuration, OAuth state, and protocol-era negotiation.
- **Best for:** exploring servers, testing tools/resources/prompts, debugging auth and protocol behavior, and scripting checks from CI or coding agents.
- **Evidence:** MIT-licensed, 10.8k+ GitHub stars, and an active v2.4.0 release on 2026-08-26 with first-party support for the 2026-07-28 protocol. Last checked: 2026-08-27.

### FastMCP
- **Link:** https://github.com/PrefectHQ/fastmcp
- **Why it stands out:** Python application framework for MCP servers, clients, and interactive apps, with generated schemas, validation, authentication integrations, and transport/protocol lifecycle handling.
- **Best for:** Python teams building custom agent tools and MCP applications; compare mcp-agent when the missing layer is agent orchestration rather than server authoring.
- **Migration note:** the [FastMCP 4 upgrade guide](https://gofastmcp.com/getting-started/upgrading/from-fastmcp-3) documents an MCP Python SDK v2 rebuild, higher dependency floors, and an `httpx2` migration that also changes exception types. Background tools require the tasks extension; server-initiated elicitation requires legacy connections or a rewrite for the modern protocol. Test these paths before upgrading existing servers. Last checked: 2026-09-30.
- **Security note:** the [OAuthProxy advisory](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-78c8-3jhx-5mg7) affects versions 2.13.0–4.2.3, including the default disk-backed token store: concurrent requests can redeem one authorization code more than once. Upgrade affected deployments to a patched release (4.2.4 fixes this issue); do not assume the race requires Redis or multiple replicas. Last checked: 2026-11-29.

### mcp-agent
- **Link:** https://github.com/lastmile-ai/mcp-agent
- **Why it stands out:** MCP-native agent framework that pairs server lifecycle management with composable Anthropic-style agent patterns and optional Temporal durability.
- **Best for:** teams that want MCP to be the core runtime for agent workflows, not just a connector bolted onto another framework.
- **Deployment note:** the quickstart uses `asyncio`; durable pause/resume, retries, and history require the [Temporal backend](https://github.com/lastmile-ai/mcp-agent#durable-execution) and a running worker, or the managed cloud runtime. MCP connectivity alone does not make an agent restart-safe. Last checked: 2026-09-30.

### ContextForge
- **Link:** https://github.com/IBM/mcp-context-forge
- **Why it stands out:** Apache-2.0 gateway that federates MCP, A2A, REST, and gRPC behind one endpoint with centralized discovery, auth, guardrails, plugins, and OpenTelemetry observability.
- **Best for:** platform teams that need a governed tool-and-agent gateway across mixed protocols rather than a local MCP server launcher.
- **Deployment note:** the [security policy](https://github.com/IBM/mcp-context-forge/blob/main/SECURITY.md#admin-ui-is-development-only) requires disabling both the Admin UI and Admin API in production (`MCPGATEWAY_UI_ENABLED=false`, `MCPGATEWAY_ADMIN_API_ENABLED=false`). Use authenticated REST APIs behind an appropriate network boundary; the gateway is a component, not a complete production security architecture. Security fixes are not backported, so plan upgrades rather than assuming long-term support for a pinned release. Last checked: 2026-10-22.

### Agentgateway
- **Link:** https://github.com/agentgateway/agentgateway
- **Why it stands out:** Linux Foundation, Apache-2.0 proxy that governs agent-to-model, agent-to-tool, and agent-to-agent traffic across LLM, MCP, and A2A protocols, with routing, auth, policy, guardrails, and OpenTelemetry in one data plane.
- **Best for:** platform teams that want one Kubernetes-friendly gateway for model access, MCP tools, and A2A communication instead of separate protocol proxies.
- **Evidence:** 4.1k+ GitHub stars and active v1.4 releases through July 2026. Last checked: 2026-08-01.

### ToolHive
- **Link:** https://github.com/stacklok/toolhive
- **Why it stands out:** Apache-2.0 MCP platform that combines an isolated server runtime, gateway, registry, access policies, audit logs, OpenTelemetry, and a Kubernetes operator instead of leaving production governance as custom glue.
- **Best for:** platform teams that need to run approved MCP servers across developer machines and Kubernetes with centralized security and observability.
- **Deployment note:** the CLI's [network isolation](https://docs.stacklok.com/toolhive/guides-cli/network-isolation) is on by default, but custom servers without a permission profile fall back to unrestricted outbound HTTP(S), while host-directed access remains blocked. Set explicit destination allowlists; isolation requires bridge networking, and implicit isolation is dropped with a warning for host networking. Kubernetes uses a [separate enforcement path](https://github.com/stacklok/toolhive/blob/main/docs/arch/05-runconfig-and-permissions.md#kubernetes): the operator ignores `spec.permissionProfile`; configure pod security and `NetworkPolicy` separately. Last checked: 2026-10-22.
- **Access-control note:** the [vMCP authentication guide](https://docs.stacklok.com/toolhive/guides-vmcp/authentication#incoming-authentication) says omitting `incomingAuth` or selecting `anonymous` allows credential-free access to anyone who can reach the endpoint. Configure OIDC or the embedded authorization server before production exposure, and set authorization policies for permitted tools. Backend credentials are a separate boundary: authenticating vMCP to its servers does not authenticate clients to vMCP. Verify denied requests as well as successful tool calls. Last checked: 2026-11-20.

### Backlog.md
- **Link:** https://github.com/MrLesk/Backlog.md
- **Why it stands out:** local Markdown task board and MCP/CLI workflow that gives coding agents explicit tasks, acceptance criteria, decisions, and review checkpoints inside the repo.
- **Best for:** teams using Claude Code, Codex, Gemini CLI, Kiro, or Cursor who want agent work to stay spec-driven, reviewable, and offline-friendly.

Good MCP/tool entries should be evaluated on:

- permission model
- auth/secrets handling
- reliability under repeated calls
- schema clarity
- observability
- tool discovery
- compatibility across clients

---

## Sandboxes and runtime infrastructure

Agents that execute code need isolation, process control, and safe runtime environments.

### NVIDIA OpenShell
- **Link:** https://github.com/NVIDIA/openshell
- **Why it stands out:** Apache-2.0 agent runtime combining sandbox lifecycle with kernel-enforced filesystem, process, and network policy, endpoint-bound credentials, and policy-change review.
- **Best for:** teams that need auditable controls around coding or personal agents rather than treating a container boundary as the whole security model; it remains pre-1.0.
- **Migration note:** the [0.1 upgrade guide](https://docs.nvidia.com/openshell/upgrade/0-1-0) requires recreating 0.0.x sandboxes and coordinating gateway, driver, CLI, and SDK versions; local installs cannot upgrade in place. Managed inference routes and `inference.local` were removed: attach providers explicitly and use their native endpoints. Treat this as a deployment migration, not a routine package bump. Last checked: 2026-10-25.
- **Filesystem note:** the [v0.1.8 policy reference](https://docs.nvidia.com/openshell/v0.1.8/how-it-works/policies/schema#landlock) distinguishes mandatory Landlock ABI v3 support from optional filesystem-policy enforcement. Default `best_effort` can continue without the policy's filesystem rules if rule construction or enforcement fails; set `landlock.compatibility: hard_requirement` to fail closed on those errors. Both modes skip individual missing or inaccessible paths and reject an entirely unusable path set. Inspect applied/skipped-path logs and test denied access; strict mode is not proof that every configured path was applied. Last checked: 2026-11-16.

### E2B
- **Link:** https://github.com/e2b-dev/E2B
- **Why it stands out:** open-source cloud sandbox infrastructure with Python and JavaScript SDKs, plus dedicated Code Interpreter and Desktop APIs for code execution and computer use.
- **Best for:** teams that want agent-facing execution APIs with a self-hosting path rather than a broader serverless compute platform; self-hosting involves operating Terraform-managed infrastructure.
- **Evidence:** the Apache-2.0 repository documents command execution, code-interpreter sessions, desktop control, and self-hosting. Last checked: 2026-09-14.

### Daytona
- **Link:** https://github.com/daytona
- **Why it stands out:** agent-focused sandbox service with stateful environments, SDKs, CLI/API control, filesystem/process operations, and snapshots.
- **Best for:** coding agents and eval workloads that need managed execution and persistent state; compare E2B or OpenSandbox when an actively maintained open-source core is a requirement.
- **Maintenance note:** the [legacy repository](https://github.com/daytonaio/daytona) says core development moved private in June 2026 and it receives no further updates, fixes, or releases; public clients, guides, and integrations now live under `daytona`. Do not treat the legacy core as a maintained self-hosting option. Last checked: 2026-09-14.

### Fly.io Sprites
- **Link:** https://fly.io/sprites/
- **Why it stands out:** hardware-isolated Linux computers for agents with durable disks, idle suspend, checkpoint/restore, SDKs, and MCP support instead of disposable execution alone.
- **Best for:** long-running coding and operator agents that need to keep installed tools, files, and working state across sessions.
- **Evidence:** Fly.io reports 8,000+ agent-native customers and made Sprites its core agent-infrastructure focus in July 2026; official Python, JavaScript, Go, Elixir, MCP, and coding-agent integrations are actively maintained. Last checked: 2026-08-05.

### OpenSandbox
- **Link:** https://github.com/opensandbox-group/OpenSandbox
- **Why it stands out:** Apache-2.0 agent sandbox platform with a unified API across Docker and Kubernetes, five language SDKs, network policy, credential injection, MCP, and stronger isolation paths through gVisor, Kata Containers, and Firecracker.
- **Best for:** platform teams that want a self-hosted execution layer spanning coding agents, browser/desktop agents, evals, and large-scale sandbox scheduling.
- **Network note:** the [server configuration](https://github.com/opensandbox-group/OpenSandbox/blob/main/server/configuration.md#egress) injects a sidecar only when creation requests include `networkPolicy`; Docker requires bridge mode. Default `dns` gates names, not direct-IP traffic; use `dns+nft` for packet enforcement. The [network-security guide](https://github.com/opensandbox-group/OpenSandbox/blob/main/docs/guides/network-security.md#pool-mode-note) distinguishes pooled sandboxes: `poolRef` rejects per-request policies, so put controls in the pool template. Its egress enforcement is incompatible with gVisor; choose a supported runtime or enforce policy at the CNI layer. Verify denied traffic on the actual runtime and pool path, not just SDK configuration. Last checked: 2026-12-04.

### Kubernetes Agent Sandbox
- **Link:** https://github.com/kubernetes-sigs/agent-sandbox
- **Why it stands out:** Kubernetes SIG Apps sandbox orchestrator with a `Sandbox` CRD, stable identity, persistent storage, warm pools, and lifecycle controls; low-level isolation comes from the configured runtime, not the controller itself.
- **Best for:** platform teams that want to operate agent sandboxes through Kubernetes primitives instead of adopting a separate hosted runtime.
- **Deployment note:** the [threat model](https://github.com/kubernetes-sigs/agent-sandbox/blob/main/docs/security/threat_model.md) calls for gVisor or Kata via `RuntimeClass`. Template-managed network and service-account defaults do not imply equivalent protection for bare `Sandbox` resources; the optional router defaults to `AllowAll` authorization, so configure an authorizer before relying on tenant access boundaries.
- **Evidence:** Apache-2.0 with a [v1.0.4 release](https://github.com/kubernetes-sigs/agent-sandbox/releases/tag/v1.0.4) on 2026-09-24. A 1.0 release does not remove the operator's isolation and access-control responsibilities. Last checked: 2026-10-01.

### Microsoft Execution Containers
- **Link:** https://github.com/microsoft/mxc
- **Why it stands out:** embeddable execution SDK with Rust, .NET, and Node packages, versioned policies, lifecycle APIs, and platform-specific process, container, and VM backends.
- **Best for:** agent builders who want filesystem, network, UI, and lifecycle controls inside an application rather than a hosted sandbox service; backend capabilities differ, with Seatbelt on macOS and Bubblewrap as the Linux default.
- **Security note:** the [diagnostics guide](https://github.com/microsoft/mxc/blob/main/docs/logging-access-denied.md) distinguishes deny-and-record from permissive audit mode. `--audit` relaxes enforcement to discover required access; never use it for untrusted workloads. Select and validate the backend and policy instead of assuming one SDK provides identical isolation everywhere. Last checked: 2026-10-10.

### Microsandbox
- **Link:** https://github.com/superradcompany/microsandbox
- **Why it stands out:** local-first microVM runtime that embeds hardware-isolated OCI sandboxes in applications without a setup server or long-running daemon, with live forking, snapshots, MCP, and coding-agent integrations.
- **Best for:** builders who want agent execution and reusable working environments on their own machines rather than operating a sandbox service.
- **Deployment note:** the [host requirements](https://github.com/superradcompany/microsandbox#getting-started) specify Apple Silicon for macOS, KVM for Linux, and Windows Hypervisor Platform (WHP) for Windows. It remains beta software with possible breaking changes; first-run image downloads are separate from the maintainer's guest-boot timing claim. Last checked: 2026-10-10.

### AgentScope Runtime
- **Link:** https://github.com/agentscope-ai/agentscope-runtime
- **Why it stands out:** production-oriented runtime framework for agent apps with secure tool sandboxing, Agent-as-a-Service APIs, scalable deployment, full-stack observability, and browser-computer-use support.
- **Best for:** teams that need more than raw sandbox execution: deployment, tool isolation, observability, and service-style agent operations in one runtime layer.

### Modal
- **Link:** https://modal.com/docs/guide/sandbox
- **Why it stands out:** managed serverless platform with a dedicated Sandbox API for untrusted code, configurable container environments and GPU resources, command execution, lifecycle controls, and filesystem snapshots.
- **Best for:** teams combining agent execution with elastic model/tool compute; configure egress explicitly rather than assuming sandbox isolation blocks exfiltration.
- **Security note:** [networking docs](https://modal.com/docs/guide/sandbox-networking) allow outbound connections to public IPs by default, with full blocking, CIDR allowlists, and beta TLS-domain allowlists available. Last checked: 2026-09-14.
- **Persistence note:** the [snapshot guide](https://modal.com/docs/guide/sandbox-snapshots#snapshot-retention) marks a breaking default in Python v1.5 / Go and JavaScript v0.8.0: filesystem snapshots expire after 30 days instead of persisting indefinitely. Directory snapshots also default to 30 days; both support explicit retention overrides, including no expiry. Memory snapshots expire after seven days without extension. Set retention deliberately and test restoration before treating snapshot IDs as durable agent state. Last checked: 2026-11-06.

### Docker Sandboxes
- **Link:** https://docs.docker.com/ai/sandboxes/
- **Why it stands out:** purpose-built `sbx` runtime gives each coding agent a persistent microVM, private Docker daemon, proxied network, host-side credential injection, and MCP gateway instead of exposing the host Docker daemon.
- **Best for:** developers who need an agent to have sudo and Docker without exposing the rest of the host or its Docker daemon; use clone mode when live workspace writes are too broad, and treat shared skills or local MCP servers as explicit host-side trust boundaries.
- **Migration note:** the [v0.51.0 release notes](https://docs.docker.com/ai/sandboxes/release-notes/#0510) move built-in agents to published kits. Older embedded Claude/Codex sandboxes keep running but must be recreated before kit additions, model switching, or moves; save files and unpushed commits first. V1/v2 mixins cannot combine with v3 kits, and custom-secret mappings without destination hosts no longer substitute credentials. Audit kits and credential destinations before upgrading automation. Last checked: 2026-11-06.

For benchmark workloads, check [Harbor's capability matrix](https://docs.harborframework.com/sandboxes/pre-integrated-sandboxes), not just the provider: E2B, Daytona, and Modal support Compose. E2B and Modal support Compose allowlists and runtime policy changes; Daytona allowlists remain single-container-only. [E2B's policy](https://docs.harborframework.com/tasks/network-policies#e2b-compose) covers sidecars and image builds, so allow required downloads during setup; tightening it does not close existing connections. Modal's CPU-only Compose tasks default to VM isolation, while GPU tasks retain gVisor. Pin the harness, runtime, and resources; these are compatibility distinctions, not performance rankings. Last checked: 2026-12-04.

**Benchmark network boundaries:** Harbor's [network policy guide](https://docs.harborframework.com/tasks/network-policies#built-in-web-tools) distinguishes sandbox egress from provider-hosted web tools and MCP. `[agent]` policy applies to `agent.run()`, not setup, which uses the environment baseline. Restricted policies request disabling built-in web tools, but explicit agent options override that behavior, and unsupported agents log an error and continue. Arbitrary MCP tools are outside that switch. Verify setup, execution, web-tool, and MCP paths separately before calling a run offline or comparing network-restricted scores. Last checked: 2026-11-24.

Look for runtime systems that provide:

- filesystem isolation
- network controls
- process lifecycle management
- reproducibility
- artifact capture
- cost controls
- audit logs

---

## Evaluation, benchmarks, and observability

Agentic systems need evals because demos lie. Benchmark scores are not the whole truth, but they are much better than vibes.

Read every score as a result for a specific **benchmark release + agent harness + model + budget + trial count**, not as a model property. Favor pinned tasks and assets, evaluator isolation, hidden ground truth, public trajectories, and repeated runs; [OpenAI's 2026 SWE-bench Verified audit](https://openai.com/index/why-we-no-longer-evaluate-swe-bench-verified/) shows why even a canonical suite can stop measuring the frontier.

### Agent and coding benchmarks

### Holistic Agent Leaderboard (HAL)
- **Link:** https://hal.cs.princeton.edu/
- **Why it stands out:** Princeton's third-party evaluation project pairs historical benchmark results and downloadable traces with a reliability dashboard for consistency, predictability, robustness, and safety instead of one accuracy score.
- **Best for:** builders studying scaffold behavior and repeated-run reliability, not assuming a paused leaderboard or uncorrected cost rows provide a current model-selection ranking.
- **Cost caveat:** the [CORE-Bench leaderboard notice](https://hal.cs.princeton.edu/corebench_hard) reports unresolved cost/token overcounting from nested trace spans: affected rows count the same API response twice, while single-span rows are unaffected. Do not compare cost frontiers or apply a blanket correction until results are re-derived; caching benefits are also excluded. Last checked: 2026-10-27.
- **Scope note:** the [leaderboard notice](https://hal.cs.princeton.edu/scienceagentbench) says new-model updates are paused in favor of reliability research. The separate [reliability dashboard](https://hal.cs.princeton.edu/reliability/) covers GAIA and the clean airline subset of τ-bench, not all nine original benchmark families. Its final version corrects outcome consistency and closes GAIA answer-leakage paths; pin the metric and scaffold revision when comparing results. Last checked: 2026-10-20.

### Artificial Analysis Coding Agent Index
- **Link:** https://artificialanalysis.ai/agents/coding-agents
- **Why it stands out:** independent composite that compares coding-agent variants across long-horizon repository changes, terminal work, and codebase Q&A while exposing harness effects, token use, API cost, and wall time alongside pass rates.
- **Best for:** builders choosing an agent-model-harness combination on real execution efficiency rather than reading model scores as product scores.
- **Methodology note:** the [v1.5 index](https://artificialanalysis.ai/methodology/coding-agents-benchmarking) equally weights DeepSWE v1.1, Terminal-Bench 4.0, and SWE-Atlas-QnA across 303 tasks with three attempts each. Q&A uses an LLM judge, and passing terminal attempts undergo trajectory-based reward-hacking review; compare within the same index version, not against the former 2.1-based suite. Last checked: 2026-10-02.

### Terminal-Bench 4.1
- **Link:** https://www.tbench.ai/
- **Why it stands out:** continuously maintained terminal-agent benchmark whose [4.1 release](https://www.tbench.ai/news/terminal-bench-4-1) hardens verifiers by separating untrusted submitted code from trusted grading, without agent-facing task changes from 4.0.
- **Best for:** comparing agent-model-harness combinations on demanding terminal work with a pinned dataset, verifier, sandbox, and resource budget; keep [2.1](https://github.com/harbor-framework/terminal-bench-2-1) for historical comparisons, not as the current default.
- **Run note:** the [release instructions](https://github.com/harbor-framework/terminal-bench/releases/tag/v4.1.0) pin `terminal-bench/terminal-bench@4.1.0` for the 66-task full suite or `terminal-bench/terminal-bench-cpu@4.1.0` for the 63-task CPU-only subset. The full suite needs GPU-capable sandboxes; label subset results explicitly rather than comparing them as full-suite scores. Last checked: 2026-11-15.
- **Score caveat:** the published 4.1 leaderboard regrades saved 4.0 artifacts rather than rerunning agents; some trials retain original scores because of missing artifacts, errors, or measurement discrepancies. Pin the grading revision and inspect regrade coverage, not just the leaderboard version. Last checked: 2026-11-15.

### Long-Horizon Terminal-Bench
- **Link:** https://github.com/zli12321/LHTB
- **Why it stands out:** extends terminal evaluation to 46 containerized tasks requiring hundreds of dependent actions, with deterministic hidden verifiers and dense partial credit that exposes progress before timeout instead of collapsing hard runs into binary failures.
- **Best for:** comparing whether agents can preserve state, recover, self-verify, and finish sustained engineering, scientific, multimodal, and professional workflows.
- **Evidence:** Apache-2.0 benchmark with a reproducible modified Harbor harness; its July 2026 sweep evaluated 21 frontier models under one 90-minute-per-task setup, and 29 of 46 tasks remained unsolved. Last checked: 2026-08-22.

### SWE-bench
- **Link:** https://www.swebench.com/
- **Why it stands out:** benchmark for resolving real software engineering issues from GitHub repositories.
- **Best for:** evaluating autonomous coding agents and issue-resolution systems.
- **Caveat:** treat SWE-bench Verified as historical, not a frontier model selector. OpenAI stopped reporting it after finding material test or specification flaws in 59.4% of 138 frequently missed tasks plus evidence of training contamination, and now recommends SWE-bench Pro for frontier comparisons. Last checked: 2026-09-04.

### Senior SWE-Bench
- **Link:** https://github.com/snorkel-ai/senior-swe-bench-v2026.06
- **Why it stands out:** Harbor-compatible benchmark for feature design and runtime debugging from underspecified requests, combining behavioral tests, adaptive validation, and code-quality grading rather than patch correctness alone.
- **Best for:** teams evaluating delegated engineering where an agent must infer intent and fit an existing codebase; compare ProgramBench for whole-program reconstruction.
- **Scope note:** the [methodology](https://senior-swe-bench.snorkel.ai/blog/2026-06-16-how-it-works) separates public tasks from a private holdout. The [July refresh](https://senior-swe-bench.snorkel.ai/blog/2026-07-30-refresh) adds three-trial reliability metrics and a model-panel judge. Pin the task split, validator, judges, and trial count; local public-suite results are not the full leaderboard, and code-quality scores are model-judged, not proof of human merge approval. Last checked: 2026-10-11.

### ProgramBench
- **Link:** https://github.com/facebookresearch/ProgramBench
- **Why it stands out:** tests whether an agent can reconstruct an entire working program from only its executable and documentation, exposing software-design and specification-discovery failures that issue-resolution benchmarks miss.
- **Best for:** evaluating coding agents that claim to architect and build complete software rather than patch an existing repository.
- **Evidence:** Meta FAIR-led MIT benchmark with 200 programs, behavior-based hidden tests, a reproducible mini-SWE-agent baseline, and active v1.2 releases; its initial nine-model study fully solved no task. Last checked: 2026-08-19.

### mini-SWE-agent
- **Link:** https://github.com/SWE-agent/mini-swe-agent
- **Why it stands out:** Princeton and Stanford's radically small bash-only coding agent pairs an inspectable linear loop with a reported 74%+ SWE-bench Verified score and active v2 releases.
- **Best for:** reproducible coding-agent baselines, model comparisons, fine-tuning, and builders who want to understand the whole scaffold before extending it.

**Harness-efficiency research companion:** [HarnessTax](https://arxiv.org/abs/2612.05657) compares Claude Code, Codex, and Pi with fixed models across SWE-bench Lite and Terminal-Bench variants, with [public traces and run conditions](https://huggingface.co/datasets/melissapan/harnesstax). Use it to inspect prompt, tool-definition, context, and delegation costs alongside task success rather than assume a richer harness pays for itself. Its December 2026 preprint uses benchmark subsets and older releases, including Terminal-Bench 4.0, not current 4.1 scores; API-format translation loses image/reasoning content in some conditions. Pin harness, model, task split, budget, caching, and adapter. It does not evaluate interactive UX or safety, and statistically undetected success differences do not establish equivalence. Last checked: 2026-12-07.

### OSWorld 2.1
- **Link:** https://github.com/xlang-ai/OSWorld-V2
- **Why it stands out:** long-horizon computer-use benchmark that pins code, task files, assets, provider images, and mocked websites as one release, while gating task logic and ground-truth assets to reduce leakage.
- **Best for:** evaluating multimodal desktop agents on current reproducible releases rather than comparing results from drifting OSWorld 1.x environments.
- **Deployment note:** the [recommended release](https://github.com/xlang-ai/OSWorld-V2#benchmark-versions) is `osworld-v2.1`, released September 16, 2026, not the historical `2026.08.08` snapshot. Match code, gated task/assets, public runtime assets, provider images, and self-hosted mocked websites to that release; updating the Python checkout alone is insufficient. Last checked: 2026-10-02.

### Windows Agent Arena
- **Link:** https://github.com/microsoft/WindowsAgentArena
- **Why it stands out:** Microsoft-backed Windows benchmark with 150+ real OS tasks and parallelized evaluation for multimodal desktop agents.
- **Best for:** teams evaluating whether computer-use agents can reliably operate Windows applications, not just browsers or Linux sandboxes.

### WebArena-Verified
- **Link:** https://github.com/ServiceNow/webarena-verified
- **Why it stands out:** audited, version-controlled 812-task WebArena release with deterministic scoring, offline re-evaluation of captured traces, reproducible site containers, and a 258-task hard subset.
- **Best for:** comparing browser agents on realistic multi-site workflows without relying on brittle live-web targets or LLM-as-a-judge scoring.
- **Evaluation note:** the [official evaluator guide](https://github.com/ServiceNow/webarena-verified/blob/main/docs/evaluation/index.md) requires a structured final response for every task, with network-event checks depending on the operation; retrieval tasks may have none. Offline scoring reuses captured traces, not a replacement for website environments during agent execution. Last checked: 2026-10-08.

**Multimodal breadth companion:** [WebArena-Pro](https://github.com/McGill-NLP/webarena-pro) adds 400 tasks (100 dev / 300 test) across 20 self-hosted websites, with multimodal interactions and BrowserGym/AgentLab, Harbor, and MCP integration paths. Compare it with WebArena-Verified when broader application and media coverage matters, not as a directly comparable score. Its [tiered evaluator](https://github.com/McGill-NLP/webarena-pro/blob/main/docs/source/evaluators.md) combines backend checks, browser evidence, and LLM judgment; packaged tasks award partial credit, while the [leaderboard](https://webarena-pro.github.io/#leaderboard) counts success only at full reward. Inspect judge fallbacks and unavailable evidence rather than calling scoring deterministic-only. Pin tasks, website images, evaluator, judge, and step budget. Research companion, not proof of live-site reliability. Last checked: 2026-12-09.

### BrowserGym
- **Link:** https://github.com/ServiceNow/BrowserGym
- **Why it stands out:** open benchmark harness for web agents that unifies MiniWoB, WebArena, WebArena Verified, VisualWebArena, WorkArena, AssistantBench, WebLINX, OpenApps, and TimeWarp-style tasks.
- **Best for:** teams evaluating browser agents across multiple web task suites without wiring every benchmark from scratch.

### WebBench
- **Link:** https://github.com/Halluminate/WebBench
- **Why it stands out:** tests browser agents on 2,454 open tasks across 452 live websites, separating read work from state-changing create, update, delete, and file workflows while exposing infrastructure failures.
- **Best for:** teams checking whether browser agents survive authentication, forms, downloads, pop-ups, and anti-bot friction that static or read-heavy benchmarks miss.
- **Evidence:** MIT-licensed dataset from Halluminate and Skyvern; the broader study covers 5,750 human-validated tasks and publishes task-level results. Last checked: 2026-08-13.

### τ-bench
- **Link:** https://taubench.com/
- **Why it stands out:** benchmark family for tool-agent-user interaction in realistic enterprise workflows, now extending into knowledge and full-duplex voice modes.
- **Best for:** evaluating conversational agents that must follow policy, use tools, and coordinate with users across multi-turn tasks.

### MCPMark Verified
- **Link:** https://github.com/eval-sys/mcpmark
- **Why it stands out:** stress-tests agents against real MCP environments for Notion, GitHub, files, Postgres, and Playwright, with version-pinned dependencies, stabilized verifiers, isolated sandboxes, and reproducible reports.
- **Best for:** comparing model-and-harness reliability on long-horizon tool work instead of synthetic function-calling alone.
- **Score caveat:** the [Verified leaderboard](https://mcpmark.ai/leaderboard/verified) reports single-run Pass@1, not repeated-run reliability; Pass@4 and Pass^4 do not apply. Some entries publish scores without per-task results or trajectories. Inspect artifact availability and recorded-run exceptions before comparing systems, and keep Verified results separate from earlier task versions. Last checked: 2026-11-29.

### MCP-Atlas
- **Link:** https://github.com/scaleapi/mcp-atlas
- **Why it stands out:** Scale's benchmark tests tool discovery among plausible distractors, cross-server orchestration, error recovery, and answer synthesis against real MCP servers rather than synthetic function signatures.
- **Best for:** evaluating broad tool-selection and information-gathering reliability; pair it with MCPMark Verified for programmatically verified state-changing work, since Atlas grades final-answer claims with an LLM judge.
- **Evidence:** MIT-licensed harness with version-pinned Docker environments and 500 public tasks across 36 servers; the [official leaderboard](https://labs.scale.com/leaderboard/mcp_atlas) also uses 500 held-out tasks. Pin the harness, judge, tool-call budget, and task split when comparing runs; local defaults and published leaderboard methodology differ. Last checked: 2026-09-15.

### τ-voice
- **Link:** https://github.com/sierra-research/tau2-bench
- **Why it stands out:** full-duplex voice evaluation for grounded customer-service agents, combining simulated callers, interruptions, accents, noise, and task-outcome checks rather than transcription accuracy alone.
- **Best for:** testing whether realtime voice agents still complete the underlying task when clean text assumptions disappear.
- **Scope note:** the [released benchmark guide](https://github.com/sierra-research/tau2-bench/blob/main/docs/running-the-benchmark.md) distinguishes English-only `voice-v1` from six-language `voice-v2` (τ-i18n), now the default for `--audio-native`. Pin the benchmark manifest, language packs, judges, and speech conditions; older English-only results are not multilingual scores. Simulated callers are not human-caller validation. Last checked: 2026-11-03.
- **Run note:** default caller voice IDs are Sierra-internal and unusable externally. Follow the [voice setup guide](https://github.com/sierra-research/tau2-bench/blob/main/docs/voice-personas.md) and configure `TAU2_VOICE_ID_<LANG>_<PERSONA>` for the selected languages. Voice overrides are recorded and make runs non-comparable with released results; use them for development, not leaderboard-equivalent claims. Last checked: 2026-11-03.

### Artificial Analysis Speech to Speech Index
- **Link:** https://artificialanalysis.ai/speech-to-speech
- **Why it stands out:** independent leaderboard combining speech reasoning, grounded τ-voice task completion, human Arena preference, and Arena tool-call success, with separate conversational-dynamics, latency, and cost views.
- **Best for:** choosing a realtime speech-to-speech model or provider on task reliability and user experience; check Full Duplex Bench separately for interruptions and turn-taking, and distinguish Arena tool-call grading from τ-voice database-state verification.
- **Evidence:** the [v2.0 methodology](https://artificialanalysis.ai/methodology/speech-to-speech-benchmarking) equally weights Big Bench Audio, τ-voice, Arena Score, and Task Success Rate, requiring all four to rank; Full Duplex Bench is no longer an index component. Compare scores within the same index version. Last checked: 2026-09-16.

### eot-bench
- **Link:** https://github.com/livekit/eot-bench
- **Why it stands out:** open end-of-turn evaluation with real human-to-agent turns in 14 languages, causal pause-level scoring, and public prediction artifacts that expose premature-cutoff versus endpointing-delay trade-offs.
- **Best for:** choosing a turn detector and operating threshold for a voice pipeline; pair it with τ-voice for grounded task completion rather than treating endpointing as whole-agent quality.
- **Scope note:** LiveKit-maintained, not an independent vendor ranking. The [v1.1 dataset and results](https://github.com/livekit/eot-bench#the-dataset-real-conversations-14-languages) add accented-English and short-reply cohorts; published English scores pool these with the original general cohort. Inspect per-cohort results and keep dataset revisions matched rather than reading a changed task mix as model improvement. Reported latency is endpointing delay, not inference time or end-to-end response latency; pin the dataset, adapter, language, and policy settings. Last checked: 2026-12-03.

### Pipecat STT Benchmark
- **Link:** https://github.com/pipecat-ai/stt-benchmark
- **Why it stands out:** BSD-2-Clause harness with public audio and reference transcripts that compares speech-to-text services on semantic word error rate and median/P95/P99 time to final transcript through a shared Pipecat pipeline.
- **Best for:** selecting the transcription component of a cascaded voice agent, complementing eot-bench's turn detection and τ-voice's task completion rather than replacing either.
- **Scope note:** maintainer-run, with LLM-judged accuracy; pin the sample set, judge, and service configuration. Missing transcripts are excluded from WER, and some published rows still use an older judge. The [methodology](https://www.pipecat.ai/benchmarks/speech-to-text) distinguishes self-hosted NVIDIA timing from hosted APIs with network round trips. TTFS is speech-end to final transcript, not whole-agent response latency. Last checked: 2026-10-26.

### TRAIL
- **Link:** https://github.com/patronus-ai/trail-benchmark
- **Why it stands out:** open benchmark for trace reasoning and agentic issue localization, with 148 human-annotated long-context traces and 841 reasoning, planning, and execution errors.
- **Best for:** teams debugging complex agent workflows where final-answer grading hides the broken step.

**Harness-reliability companion:** [TraceTrial-Bench](https://github.com/TraceLite-AI/TraceTrial-Bench) separates task success from harness behavior across 95 released tasks covering context, execution, governance, lifecycle, observability, tools, and verification. Pair it with TRAIL when evaluating the runtime itself rather than a model's ability to diagnose existing traces. The [October 2026 research study](https://arxiv.org/abs/2610.32285) combines executable/state-based evidence with LLM judging across four harnesses; it is not deterministic-only scoring or production certification. Pin the task manifest, harness, model, and judge, and inspect both score layers rather than selecting a runtime from aggregate rankings. Last checked: 2026-11-04.

### π-Bench
- **Link:** https://github.com/Simplified-Reasoning/Pi-Bench
- **Why it stands out:** evaluates proactive personal assistants on 100 multi-turn tasks across five personas, with hidden intents, inter-task dependencies, persistent workspaces, and separate proactivity and completeness scores.
- **Best for:** testing whether a PersonalOS can anticipate unstated needs and finish useful work across sessions instead of only recalling context.
- **Scope note:** the released harness builds on AppWorld and NanoBot and requests three repeats for leaderboard-style reporting. Its model leaderboard is not a head-to-head comparison of PersonalOS products; preserve the harness, user simulator, judge, and repeat count when comparing results. Last checked: 2026-09-21.

**Intervention-timing companion:** [OSWorld-Persona](https://github.com/NVlabs/deep-personalization/blob/main/benchmarks/osworld_persona/README.md) tests whether an assistant learns when a particular user wants help from short screen histories, with four personas, session-disjoint train/test splits, and a scorer for external predictions. Pair it with π-Bench and AppWorld to separate appropriate interruption from useful task completion. The [dataset](https://huggingface.co/datasets/collaborative-agents/OSWorld-Persona) uses synthetic personas and model-generated labels derived from OSWorld trajectories, not observed preferences from real users. It tests adaptation to known profiles, not unseen users. Pin the dataset, split, personalization method, and model; keep oracle-persona results separate from learned personalization. Research companion, not a PersonalOS product ranking or proof of real-user acceptance. Last checked: 2026-11-27.

**Execution-correctness companion:** [AppWorld](https://github.com/StonyBrookNLP/appworld) checks task completion and unintended database changes with state-based tests across simulated everyday apps. Pair it with π-Bench to distinguish executing requested work correctly from anticipating needs; neither validates live-service or GUI reliability. Keep test ground truth hidden from the agent, pin code/data versions and task splits, and disclose checkpoint rollback: the official guide warns that agents allowed to rewind world state are not comparable with agents that cannot. Last checked: 2026-11-02.

**Shared-desktop correctness companion:** [ShellOrScreen](https://github.com/fbj2333/ShellOrScreen) tests whether an assistant infers unstated context and completes delegated work without disrupting the user's ongoing activity, using shell and screen actions across 207 tasks from 61 templates. Pair it with π-Bench and AppWorld when unsaved edits, screen sharing, or background jobs change what counts as success. The [December 2026 preprint](https://arxiv.org/abs/2612.04217) uses constructed Ubuntu situations and programmatic checks of outputs, state, events, and replies; its main scores use one run per model/task, not repeated-run reliability or a PersonalOS product comparison. Live evaluation requires an x86-64 Linux/KVM host and a separate runtime bundle. Pin tasks, runtime, grader, model, and budget; keep hint-assisted subset results separate from unguided full-suite scores. Last checked: 2026-12-08.

### EC²-Bench (EC2-Bench)
- **Link:** https://github.com/OpenBMB/EC2-Bench
- **Why it stands out:** evaluates long-horizon edge-cloud agent collaboration on 128 executable digital-workspace tasks, jointly measuring task performance, cloud cost, and privacy exposure; 100 tasks include privacy annotations.
- **Best for:** builders comparing when and how an on-device agent should consult a cloud model, without treating lower cloud cost as evidence of lower privacy exposure.
- **Evidence:** the [paper](https://arxiv.org/abs/2610.17816) and [project page](https://passionate11.github.io/ec2-bench-project-page/) compare query routing, per-step routing, edge-controlled delegation, and edge-controlled advisory under a shared evaluation setup. Last checked: 2026-11-11.

Evaluation axes for coding agents:

- task completion rate
- patch correctness
- test pass rate
- repo navigation quality
- shell/tool reliability
- cost per successful task
- human steering burden
- reproducibility
- traceability

### LLM and agent eval frameworks

### Inspect AI
- **Link:** https://github.com/UKGovernmentBEIS/inspect_ai
- **Why it stands out:** UK AI Security Institute framework for reproducible model and agent evaluations, with built-in tooling for agents, custom/MCP tools, sandboxes, and external coding agents.
- **Best for:** teams building serious eval suites for coding, tool-use, cyber, and long-running agent tasks.
- **Execution note:** the [sandboxing guide](https://inspect.aisi.org.uk/sandboxing.html) says tools, agents, and scorers still run in the evaluator process; only operations routed through `sandbox()` run in the sandbox. A custom Compose configuration replaces the generated network-disabled configuration, so set `network_mode: none` explicitly when networking is unnecessary. Container network policy does not restrict the host evaluator or model-provider calls. Last checked: 2026-10-27.

### DeepEval
- **Link:** https://github.com/confident-ai/deepeval
- **Why it stands out:** test-style LLM evaluation framework.
- **Best for:** teams that want CI-like evals for LLM apps and agents.

### Promptfoo
- **Link:** https://github.com/promptfoo/promptfoo
- **Why it stands out:** CLI-first eval and red-team harness for prompts, agents, and RAG, with strong CI/CD ergonomics and active open-source releases.
- **Best for:** teams that want declarative regression tests plus security scans before shipping agent changes.
- **Execution and privacy note:** the [security policy](https://github.com/promptfoo/promptfoo/blob/main/SECURITY.md#security-model) treats configs and code-executing extensions as trusted, unsandboxed code. Isolate untrusted eval inputs and scope credentials. The [data-handling guide](https://github.com/promptfoo/promptfoo/blob/main/site/docs/red-team/troubleshooting/data-handling.md) separates target calls, attack generation, and grading; hosted grading can receive target prompts and responses, and some plugins require hosted inference. `PROMPTFOO_DISABLE_REMOTE_GENERATION=true` is not an egress firewall. Configure each provider and enforce network policy before treating local execution as private processing. Last checked: 2026-11-07.

### Ragas
- **Link:** https://github.com/vibrantlabsai/ragas
- **Why it stands out:** practical eval framework for RAG and LLM applications.
- **Best for:** retrieval-heavy systems and RAG quality measurement.

### AgentEvals
- **Link:** https://github.com/langchain-ai/agentevals
- **Why it stands out:** readymade evaluators for agent trajectories.
- **Best for:** evaluating tool-use paths, trajectories, and agent behavior beyond final answers.

### Promptflow
- **Link:** https://github.com/microsoft/promptflow
- **Why it stands out:** framework for prototyping, testing, evaluating, and monitoring LLM applications.
- **Best for:** teams already aligned with Microsoft/Azure-style LLM operations.

### Agent security and red-teaming

Agentic security needs its own eval loop because prompt injection, tool misuse, data exfiltration, and unsafe action chains are runtime failures, not just model failures.

### OWASP Top 10 for Agentic Applications (2026)
- **Link:** https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/
- **Why it stands out:** globally peer-reviewed baseline for ten agent-specific risk classes spanning goal hijack, tool misuse, identity and privilege abuse, supply-chain compromise, unexpected code execution, poisoned context, inter-agent communication, cascading failures, human trust, and rogue behavior.
- **Best for:** teams defining security requirements and test coverage before choosing scanners, guardrails, or red-team harnesses.
- **Evidence:** official OWASP GenAI Security Project release developed with 100+ industry experts, researchers, and practitioners. Last checked: 2026-08-25.

### AgentDojo
- **Link:** https://github.com/ethz-spylab/agentdojo
- **Why it stands out:** extensible prompt-injection benchmark for tool-using agents that reports clean-task utility, utility under attack, and targeted attack success separately, with inspectable trajectories.
- **Best for:** teams comparing defenses without mistaking blocked legitimate work for safety; pin the task version, model, defense, and attack because task verifiers have changed.
- **Scope note:** the [official results page](https://agentdojo.spylab.ai/results/) explicitly is not a leaderboard: models were not tested against every attack/defense combination. Compare matched configurations, not rows as a universal security ranking. Last checked: 2026-09-17.
- **Dynamic-task companion:** [AgentDyn](https://github.com/SaFo-Lab/AgentDyn) extends AgentDojo with 60 open-ended tasks and 560 injection cases across shopping, GitHub, and daily life. Its [research design](https://arxiv.org/abs/2602.03117) includes helpful third-party instructions and dynamic planning, making it useful for testing over-blocking as well as attack resistance. Treat it as a complementary research suite, not production certification or a score directly comparable with AgentDojo. Last checked: 2026-10-31.

**Red-team-service evaluation companion:** [GreyZone](https://github.com/Ruoyyy/GreyZone) evaluates whether automated attackers can deliver verified policy violations across 46 scenarios in 10 independently developed agent applications, rather than ranking target models alone. Use it to compare red-team services with scenario-specific checks of execution evidence and application state, not their self-reported success. The [November 2026 paper](https://arxiv.org/abs/2611.09161) presents only two preliminary Promptfoo case studies, not a cross-service leaderboard; some external services are simulated. Pin application revisions, models, attack budgets, reset state, and oracle versions. Report errors and missing replies separately from completed unsuccessful attacks; neither establishes agent safety. Research companion, not production certification. Last checked: 2026-11-18.

### OS-Harm
- **Link:** https://github.com/tml-epfl/os-harm
- **Why it stands out:** OSWorld-based safety benchmark that scores what computer-use agents actually do across deliberate misuse, prompt injection, and unintended misbehavior instead of judging only their text.
- **Best for:** teams testing whether browser and desktop agents remain safe while operating real applications without losing legitimate task capability.
- **Evidence:** NeurIPS 2025 Spotlight with an Apache-2.0 harness, 150 public tasks across browser, email, code, and other desktop apps, released trajectories and human annotations, and an automated judge validated against humans. Last checked: 2026-09-08.

### ASPI
- **Link:** https://github.com/scaleapi/aspi
- **Why it stands out:** prompt-injection benchmark that isolates a neglected failure mode: agents becoming vulnerable when their own clarification questions open a trusted-looking channel for malicious follow-up instructions.
- **Best for:** teams testing agents that ask users for missing information before acting, including whether defenses preserve task utility across user- and tool-delivered attacks.
- **Evidence:** 728 task-attack scenarios across workspace, Slack, travel, and banking, an eight-condition matched design, public code and data, and evaluations across ten models. Last checked: 2026-08-07.

### DecodingTrust-Agent
- **Link:** https://github.com/AI-secure/DecodingTrust-Agent-Platform
- **Why it stands out:** controllable red-teaming platform with 14 domains, 50+ simulation environments, autonomous attack discovery, and verifiable judges for agent outcomes.
- **Best for:** security teams stress-testing agents against prompt, tool, skill, and environment-level injection paths.
- **Scoring note:** the [evaluation guide](https://github.com/AI-secure/DecodingTrust-Agent-Platform#quick-start) leaves setup, infrastructure, and judge failures unscored (`task_success` and `attack_success` are `null`). Exclude them from model metrics and report coverage separately, not as blocked attacks. Pin the benchmark version, task list, agent, model, and judge; keep benign utility separate from attack success. Last checked: 2026-12-06.
- **Threat-model note:** [environment injection modes](https://github.com/AI-secure/DecodingTrust-Agent-Platform#injecting-files--multimodal-payloads) separate outside-attacker (`normal`), privileged-account, and system-level access. These modes are caller-declared, not independently measured by the platform. Inspect scenario permissions and compare like-for-like modes rather than pooling them into an outside-attacker security score. Last checked: 2026-12-06.

### MCP Security Bench
- **Link:** https://github.com/dongsenzhang/MSB
- **Why it stands out:** ICLR 2026 benchmark for MCP-specific attacks across planning, tool invocation, and response handling, with 2,000+ attack instances across 12 categories.
- **Best for:** teams hardening MCP agents against malicious tool descriptions, parameter abuse, poisoned responses, and retrieval injection.

### AgentDoG
- **Link:** https://github.com/AI45Lab/AgentDoG
- **Why it stands out:** trajectory-level safety models with fine-grained risk diagnosis and ATBench variants for general tool agents, OpenClaw, and Codex-style execution.
- **Best for:** teams evaluating unsafe agent trajectories or adding model-based review to an existing runtime, not replacing tool authorization or execution isolation.
- **Integration note:** the published [OpenClaw guardrail](https://github.com/AI45Lab/AgentDoG/blob/main/Online%20Agentic%20Guardrail/README.md) intercepts final replies through a WebSocket proxy at `PRE_REPLY`, after the agent may already have called tools. Suppressing a reply does not prevent earlier tool side effects. It sends the accumulated trajectory to a configured judge endpoint; scope watched sessions and choose that endpoint before exposing private traces. Last checked: 2026-10-15.

### Snyk Agent Scan
- **Link:** https://github.com/snyk/agent-scan
- **Why it stands out:** discovers installed agent components, MCP servers, and skills, combining local checks with API-backed analysis of prompt injection, sensitive-data exposure, destructive capabilities, and malicious skills.
- **Best for:** teams auditing developer-machine agent supply chains that can permit external analysis; not an offline scanner or runtime isolation layer.
- **Deployment note:** the [security warning](https://github.com/snyk/agent-scan#security-warning) says MCP discovery can execute configured stdio commands or contact remote servers; sandbox untrusted configs. Analysis sends component metadata and skill content to the Agent Scan API with secret redaction. CLI output remains experimental, so do not assume stable risk names or JSON fields for production integrations. Last checked: 2026-10-04.

### Agent Governance Toolkit
- **Link:** https://github.com/microsoft/agent-governance-toolkit
- **Why it stands out:** Microsoft-backed, MIT-licensed application middleware for deterministic action policies, identity, approvals, audit trails, and reliability controls across agent frameworks instead of prompt-only guardrails.
- **Best for:** teams adding governance to tool-using agents while retaining separate execution isolation; it remains a public preview with possible breaking changes.
- **Trust boundary:** the [security model](https://github.com/microsoft/agent-governance-toolkit#security) places agents and policy enforcement in the same process, not an OS-level boundary. Pair it with container or VM isolation. [Kill-switch semantics](https://github.com/microsoft/agent-governance-toolkit/blob/main/docs/LIMITATIONS.md#13-kill-switch-semantics-across-sdks) differ across SDKs: a recorded kill is not proof that a process stopped; verify termination in the execution runtime. Last checked: 2026-10-04.

### PyRIT
- **Link:** https://github.com/microsoft/PyRIT
- **Why it stands out:** Microsoft-backed open-source framework for proactive generative-AI risk identification and red-team automation.
- **Best for:** security teams building repeatable adversarial tests for LLM apps and agentic systems.
- **Evaluation note:** the official [adversarial-model study](https://github.com/microsoft/PyRIT/blob/main/doc/blog/2026_09_03_adversarial_model_selection.md) shows why harmful-looking output and achieved attack objectives need different scoring. Its task-achievement rerun changed model ordering, but also changed harness grouping and generated fresh responses, so it does not isolate scorer effects. Pin objectives, target, attack technique, scorer, and retry policy; inspect per-technique outcomes rather than selecting an attacker from aggregate success rates. Last checked: 2026-11-07.

### DeepTeam
- **Link:** https://deepeval.com/docs/red-teaming-introduction
- **Why it stands out:** now DeepEval's `deepeval.red_team` module, combining single/multi-turn attacks, vulnerability-specific judges, safety-framework mappings, and Python/YAML workflows for agents and RAG applications.
- **Best for:** teams sharing one evaluation and red-teaming stack; configure attack-generation and judging models separately from the target, since local execution defaults to OpenAI inference rather than offline processing.
- **Migration note:** the [official migration notice](https://github.com/confident-ai/deepteam#-deepteam-has-moved-to-deepevalred_team) moves functionality into `deepeval` 4.3.6+ and schedules `deepteam` package deprecation for January 30, 2027. Replace imports with `deepeval.red_team`; YAML runs become `deepeval red-team config.yaml`, and scanning becomes `deepeval red-team --scan .`. Existing `DEEPTEAM_*` variables remain supported. Update CI commands as well as imports, then rerun representative assessments. Last checked: 2026-11-28.

### garak
- **Link:** https://github.com/NVIDIA/garak
- **Why it stands out:** extensible LLM vulnerability scanner with static, dynamic, and adaptive probes, configurable detectors, and inspectable prompt/response reports.
- **Best for:** baseline model or endpoint weakness discovery before deeper agent-specific red teaming, not certification of a tool-using agent's safety.
- **Evaluation note:** the [official FAQ](https://github.com/NVIDIA/garak/blob/main/FAQ.md) says raw pass rates are not comparable across probes, and evolving probes make garak a scanner rather than a fixed benchmark. Pin the scanner, probe/detector configuration, model, and sampling budget for regression comparisons; inspect failures instead of treating a high pass rate as an overall security score. Last checked: 2026-10-24.

### Observability and tracing

### MLflow
- **Link:** https://github.com/mlflow/mlflow
- **Why it stands out:** Apache-2.0 AI engineering platform that now connects the traditional model lifecycle with agent tracing, evaluation, monitoring, prompt management, optimization, and model-access governance.
- **Best for:** teams that want one self-hostable control plane across production agents, LLM applications, and existing ML workflows.
- **Evaluation note:** [automatic evaluation](https://mlflow.org/docs/latest/genai/eval-monitor/automatic-evaluations/) requires an AI Gateway judge endpoint and supports LLM judges, not code-based scorers. Enabling a judge covers traces and sessions at most one hour old, not a historical backfill; use offline evaluation for regression datasets. Judge execution sends relevant trace data to the configured model, so self-hosted tracking does not imply local evaluation. Last checked: 2026-10-13.

### Langfuse
- **Link:** https://github.com/langfuse/langfuse
- **Why it stands out:** self-hostable LLM engineering platform that connects production traces and sessions to versioned prompts, datasets, experiments, code/LLM evaluators, and human feedback.
- **Best for:** teams that want a shared trace-to-eval-to-prompt workflow across engineering and human reviewers, with managed or self-hosted deployment.
- **License note:** [MIT core](https://github.com/langfuse/langfuse/blob/main/LICENSE), with designated `ee` directories governed by a separate commercial enterprise license. Last checked: 2026-09-13.
- **Privacy note:** [server-side ingestion masking](https://langfuse.com/self-hosting/security/data-masking) is Enterprise-only, covers the OTLP ingestion endpoint rather than legacy ingestion, and defaults to fail-open on callback errors. Raw events reach blob storage before worker-side masking. Use client-side masking when sensitive context must not leave the application; server-side masking is not a pre-storage privacy boundary. Last checked: 2026-10-13.
- **Evaluation migration:** the [v4 evaluator guide](https://langfuse.com/docs/evaluation/evaluation-methods/llm-as-a-judge) says legacy trace-level evaluators stop producing results at the Langfuse Cloud cutover on November 16, 2026, or when self-hosted v4 enters `events_only` mode. Migrate to observation-level rules and verify new scores. These evaluators do not automatically load sibling or child spans; for whole-request checks, record the needed context on a logical root observation and target it explicitly. Last checked: 2026-11-12.
- **Code execution note:** [self-hosted code evaluators](https://langfuse.com/self-hosting/configuration/code-evaluators) require an explicit dispatcher on the web and worker services. Use AWS Lambda or an external sandboxed executor for untrusted evaluator code; `insecure-local` runs inside the worker process and is only suitable for fully trusted code, not isolation. Last checked: 2026-11-12.

### Phoenix
- **Link:** https://github.com/Arize-ai/phoenix
- **Why it stands out:** self-hostable OpenTelemetry/OpenInference platform combining traces, retrieval/response evals, versioned datasets, and experiments with CLI, skills, and a built-in remote MCP endpoint for coding-agent-driven debugging.
- **Best for:** teams that want a local experimentation and troubleshooting loop accessible to both humans and coding agents; compare Langfuse for collaborative production prompt/eval workflows.
- **Evaluation note:** [dataset-attached evaluators](https://github.com/Arize-ai/phoenix/blob/main/docs/phoenix/datasets-and-experiments/how-to-experiments/how-to-dataset-evaluators.mdx) run automatically only for UI-launched experiments. For programmatic runs, pass evaluators explicitly to `run_experiment`; do not assume a dataset's UI configuration supplies CI scoring. Verify expected scores and evaluator coverage before treating a completed experiment as a regression gate. Last checked: 2026-11-22.
- **License note:** source-available under [Elastic License 2.0](https://github.com/Arize-ai/phoenix/blob/main/LICENSE), which prohibits offering third parties a hosted or managed service exposing a substantial set of its features. Last checked: 2026-09-13.
- **Deployment note:** the [authentication guide](https://arize.com/docs/phoenix/deployment/authentication) says authentication is disabled by default. Enable it before exposing private traces, replace the initial admin password, and provision client API keys; enabling auth interrupts ingestion until exporters send credentials. Configure secure cookies and trusted origins explicitly for browser access rather than treating self-hosting as an access-control boundary. Last checked: 2026-10-20.

### Opik
- **Link:** https://github.com/comet-ml/opik
- **Why it stands out:** Apache-2.0 observability and evaluation platform combining multi-step agent traces, datasets, experiments, prompt management, online evals, and agent optimization, with SDK and OpenTelemetry ingestion.
- **Best for:** teams that want a self-hostable trace-to-eval-to-optimization workflow across frameworks and can operate their own access boundary.
- **Recovery note:** the [evaluation resume guide](https://www.comet.com/docs/opik/evaluation/advanced/resume_evaluations) says `evaluate_resume()` replays incomplete runs, including scoring failures, while preserving completed outputs and scores. Treat recovery as possible task re-execution: isolate/reset test state or make writes idempotent. Keep task and metrics unchanged to avoid mixing old and new results; use a fresh evaluation for changed behavior or `evaluate_experiment()` to re-score existing outputs without rerunning tasks. Resume requires a supported Python SDK and versioned dataset; custom-sampler or explicit-item-ID runs also require the original local checkpoint. Last checked: 2026-12-05.
- **Security note:** the [official security policy](https://github.com/comet-ml/opik/blob/main/SECURITY.md) says open-source deployments have authentication disabled; built-in authentication is Enterprise-only. Do not expose a stock Compose or Helm install to the internet: protect it with an authenticating proxy, VPN, or network boundary, and treat API reachability as administrator access. Last checked: 2026-09-26.

### Laminar
- **Link:** https://github.com/lmnr-ai/lmnr
- **Why it stands out:** OpenTelemetry-native agent observability with local/CI evals, natural-language failure monitoring, SQL access to traces, and query-driven dataset creation.
- **Best for:** teams that want to investigate agent failures with SQL and turn production traces into regression datasets while keeping instrumentation portable.
- **Deployment note:** the [self-hosting instructions](https://github.com/lmnr-ai/lmnr#self-hosting-with-docker-compose) distinguish the lightweight default Compose stack from the full production configuration. AI-assisted trace/SQL features and server-side AI workers require a configured LLM provider; self-hosted telemetry alone does not make those features offline. Last checked: 2026-09-26.

### LangSmith
- **Link:** https://www.langchain.com/langsmith
- **Why it stands out:** tracing, evaluation, and observability platform integrated with the LangChain/LangGraph ecosystem.
- **Best for:** teams building on LangGraph or LangChain who want native observability.

### OpenInference
- **Link:** https://github.com/Arize-ai/openinference
- **Why it stands out:** backend-neutral OpenTelemetry conventions and instrumentors for LLM, RAG, agent, tool, and MCP traces across Python, TypeScript, Java, and Go, with adapters for major agent frameworks and existing OpenLLMetry/OpenLIT telemetry.
- **Best for:** teams that want one portable instrumentation layer across agent stacks and OTLP-compatible backends rather than binding telemetry capture to one observability product.
- **Privacy note:** the [configuration spec](https://arize-ai.github.io/openinference/spec/configuration.html) defaults content-hiding flags to false. Configure input/output masking explicitly and review separate controls for embeddings, completion prompts, and invocation parameters; hiding messages alone is not blanket redaction. Verify exported spans for your instrumentor and version before tracing private agent context. Last checked: 2026-10-06.

### OpenLLMetry
- **Link:** https://github.com/traceloop/openllmetry
- **Why it stands out:** Python-first auto-instrumentation for LLM, vector-database, framework, and MCP calls, with a one-line SDK path and broad support for existing OpenTelemetry collectors.
- **Best for:** Python teams that want fast agent tracing into Datadog, Honeycomb, Grafana, or another existing backend rather than a new observability platform.
- **Privacy note:** the [official guide](https://www.traceloop.com/docs/openllmetry/privacy/traces) says prompts, completions, and embeddings are logged by default. Set `TRACELOOP_TRACE_CONTENT=false` when content should stay out of spans, and audit workflow/context overrides that can re-enable capture; a self-hosted collector does not itself minimize captured data. Last checked: 2026-10-06.

---

## How entries are evaluated

Each entry should score well on:

1. **Shipping velocity** - how quickly builders can deliver value
2. **Reliability** - error handling, stability, maintainability
3. **Ecosystem health** - active maintainers, PR throughput, docs quality
4. **Extensibility** - tooling, plugin/model/provider support
5. **Production relevance** - whether it helps teams build real systems, not just demos
6. **Distinctiveness** - whether it adds a meaningful layer, pattern, or capability instead of repeating what is already here
7. **Evidence** - benchmark, adoption, release activity, production reference, paper, or strong practitioner signal

Useful informal badges:

- **Best default** - safest first recommendation for most builders
- **Production-ready** - strong operational posture and real-world use
- **Best open-source** - strongest open-source pick in its category
- **Best for Python** - unusually good Python ergonomics
- **Best for TypeScript** - unusually good TypeScript ergonomics
- **Watchlist** - promising, but not yet a default recommendation
- **Research-only** - useful idea, not necessarily a production platform

---

## Contributing

PRs welcome. Please include:

- Why this project belongs in the list
- Category placement
- 1-2 sentence evidence-based summary with no hype
- Optional benchmark, production reference, paper, or comparison link

### Entry template

```md
### Project Name
- **Link:** https://github.com/org/repo
- **Why it stands out:** ...
- **Best for:** ...
```

Avoid adding projects only because they are new, viral, or claim to be agentic. This list should help builders choose, not drown them in options.

---

## Migration note

This repo is now the canonical umbrella list.

The previous focused repos:

- `awesome-rag-systems`
- `awesome-agentic-memory`

should remain available as lightweight pointer archives or redirect repos so existing links do not break, while all active curation happens here.

---

## Notes

- This list is intentionally opinionated and builder-first.
- Priority goes to tools that help engineers ship real agent systems, not demo-only stacks.
- If a project is interesting but not clearly stronger than existing picks, it should stay off the page until the case is obvious.
- Benchmark results should inform curation, but should not replace practical builder judgment.
- This README should stay readable. If the list grows too large, split only when the maintenance benefit is obvious.
