# RAG Runtime Integration Prompt Management and Model Serving

## Part 4 chapter and section working draft

Part 2 follows evidence from ingestion through authorized retrieval, prompt assembly, generation, and validated delivery. Part 3 evaluates that path and tests reuse, freshness, and changes. Part 4 follows the application at runtime, applying the approved prompt versions and evaluation decisions established in Part 3.

The guide uses three formal chapters containing 16 numbered sections. Chapters explain why related sections belong together and provide transitions between them. Sections remain the focused teaching units and direct-link targets in Word, HTML, and any later LinkedIn publication.

**Planning assumption:** Part 3 will contain the fuller explanation of registry structure, prompt and rule versioning, compiler and assembler responsibilities, candidate evaluation, promotion criteria, and rollback readiness. That enhancement is assumed for this plan; it is not recorded as completed. Part 4 begins with an approved version and explains its execution, observation, rollout, and recovery.

Before publication, reconcile Part 3's existing pending-research note, which currently assigns the fuller explanation to Part 4. Replace it as part of the planned Part 3 enhancement and add accurate cross-references once its final section numbers are known.

Part 3's 25 numbered sections can remain intact while six chapter headings are added around them. The registry enhancement should fit into that existing sequence and preserve the current visual and numbering pattern.

### Continuity and publishing model

The complete guide and HTML publication will preserve the full technical sequence. Each chapter will open with its purpose and prerequisite, and close with the handoff needed by the next chapter. Each section must connect to the section before and after it. Shared terms, the Team Notes example, version fields, outcomes, and visual symbols should remain consistent across Parts 2, 3, and 4.

LinkedIn publication is a second presentation of the same material. A post or article can discuss one numbered topic, one practical question, or one worked example without changing the architecture of the guide. Each LinkedIn item should include enough context to stand alone, its main illustration, and a pointer to the complete HTML guide. Short publication units must preserve the prerequisites, qualifications, and system boundaries needed to interpret the topic correctly.

The HTML guide is the canonical public narrative. The Word guide is the designed document edition. LinkedIn posts are discovery and teaching entries derived from those sources. Corrections should be made in the canonical draft first and then carried into each published form.

## Chapter 1 Runtime invocation and control

This chapter follows one request from an external interface through shared dispatch and the model boundary. It establishes the runtime path, failure behavior, and control points needed before Part 4 can discuss prompt releases or operational measurements.

### 1 Follow one request across runtime interfaces

A user question enters through a UI, API, CLI, or MCP client. An adapter translates that request into the application's invocation contract. The dispatcher selects the relevant pipeline, which applies the approved scope, retrieves evidence, assembles the prompt, and returns an answer with its validation outcome.

Use the Team Notes authorship question from Part 3 for the first walkthrough. Show UI, API, CLI, and MCP entry paths converging on the same application contract and evidence path. Preserve the approved scope, evidence identifiers, validation outcome, and citation behavior established in Parts 2 and 3.

Research must establish the application's actual entry points and the common request and result fields. Record where an adapter may change streaming, error, or cancellation behavior without changing the underlying RAG pipeline. Section 4 develops the delivery and validation contract for those differences.

**Illustration brief:** two entry paths merging into one dispatcher, followed by retrieval, prompt assembly, and typed delivery. Use the established black pencil outlines, blue and green fills, and yellow emphasis.

### 2 Understand MCP discovery and invocation

Explain initialization, capability negotiation, tool discovery, tool invocation, and results against a named MCP specification revision. Separate these protocol concepts from the application-specific tool registry and handlers. A protocol tool registry and a prompt registry have different responsibilities and must have different labels in the narration and diagrams.

Use one discovered knowledge-base query tool to show the arguments crossing the transport boundary, validation by the server, dispatch into the application, and the result returning to the client. Describe the documented transport in use rather than combining stdio, historical HTTP and SSE, and current Streamable HTTP semantics.

Research must establish the deployed protocol version, transport, tool schemas, handler paths, authentication boundary, and streaming behavior. Compare the deployed revision with current specifications before choosing terminology.

**Illustration brief:** client initialization, discovery, invocation, registered tool, and returned result, with the protocol boundary visibly separated from application dispatch.

### 3 Route requests through shared dispatch

Show how MCP, CLI, API, and UI adapters converge on shared dispatch and the same relevant pipeline. Explain which choices are deterministic and which component, if any, uses a model-guided tool loop. A component named agent does not establish autonomous multi-agent orchestration.

Use one request to show routing inputs, selected specialist or pipeline, typed result, and the return path. Research the current call graph, specialist roster, tool loop, and branch-local handler counts before making implementation claims.

**Illustration brief:** several adapters feeding one dispatch switch, followed by clearly bounded specialists and one highlighted loop only if verified.

### 4 Stream answers while preserving validation and outcomes

Token streaming delivers generated content incrementally instead of waiting for the complete answer. It can improve perceived responsiveness, but it does not improve retrieval relevance or guarantee lower completion latency. Explain the complete delivery path: model response events, shared client, application validation and buffering, transport adapter, and the text actually displayed to the user. The following is a proposed runtime design and research plan; implementation claims require code and run evidence.

#### Separate model events from visible text

A provider event, network chunk, generated token, and UI update are different units. A transport chunk can contain part of an event or several events; a text delta need not contain exactly one model token. Parse the documented event framing and accumulate content by the provider's identifiers and ordering rules. Keep text deltas, tool arguments, citations, usage, errors, and terminal status distinct. Partial tool arguments or partial JSON are not yet validated executable inputs. Anthropic's streaming documentation provides one provider-specific event example; use the actual selected endpoint's contract when implementing it.

Choose the application transport explicitly, such as an HTTP event stream where appropriate, and verify proxy buffering, idle timeouts, heartbeats, and disconnect behavior. The WHATWG server-sent events specification defines framing and browser EventSource behavior; it does not define an LLM result contract. Do not equate a provider's SSE stream, browser EventSource, and MCP Streamable HTTP. A transport connection or heartbeat does not establish that answer text has arrived.

#### Decide when generated content may become visible

Apply authorization before restricted evidence enters generation, as established in Parts 2 and 3. Then choose a documented delivery policy appropriate to the answer contract:

- Buffer the whole answer, validate it, and deliver it after acceptance. The provider may still stream internally, while the user receives no incremental answer text.
- Buffer complete sentences or bounded sections, validate their claims and citations against permitted evidence, and release accepted units. Define how later context, corrections, and cross-section consistency are checked.
- Display provisional text as it arrives only when the product explicitly permits that behavior. Mark its provisional status and handle a later failure visibly. Validation after completion cannot prevent exposure of a claim already displayed.

State which checks are deterministic and which use a model judge. Sentence boundaries alone do not prove factual support. Preserve Part 2's typed final outcomes: a partial display must not silently become a validated success. For structured results, keep partial text separate from the final schema-validated object. Apply the stated access-revocation semantics to buffered units and final delivery.

#### Deliver citations and a terminal result

Use Team Notes to follow C1 from permitted evidence through a streamed authorship answer. Resolve a citation marker to its document version and source span before presenting it as a valid citation. If citations arrive separately or at the end, define whether related claims wait in a buffer or appear with a clearly pending citation state. An unresolved marker must not look like a confirmed source.

Define a versioned application event contract that distinguishes text or accepted units, citation updates, errors, and terminal completion. Record request and attempt identifiers and event ordering. These are proposed event categories, not verified API names. The final result carries the assembled answer, resolved citations, validation disposition, finish reason, and usage when available. Missing usage after an interrupted stream is unknown, not zero. A closed connection without the expected terminal result is incomplete.

#### Propagate cancellation and bound recovery

The same request can fail before retrieval, during generation, during validation, or after text becomes visible. Record the last completed stage, delivered content, and terminal disposition. Distinguish protocol errors, tool execution errors, provider failures, and business outcomes using Part 2's established terminology.

Propagate a user's cancellation through the adapter, application, shared client, and provider where supported. Stop further delivery and release local buffers; record whether upstream cancellation was acknowledged. A disconnected client does not prove generation stopped or that no further usage accrued. Set bounded queues and an explicit slow-consumer policy so backpressure cannot create unlimited buffered output. Record dropped connections and resource cleanup.

Retry only under a bounded policy. Before any visible output, a fresh attempt may be acceptable under that policy. After output is visible, do not append a new attempt as if it continued the original: explicitly replace, restart, or mark the partial answer failed. Reconnection is not model-generation resumption. Replay requires a supported application event history, ordering and duplicate protection, and current access checks; otherwise start a clearly identified new attempt.

#### Measure the experience at defined boundaries

Record both provider/client observations and user-visible observations. Define each timer's start and end, whether it includes retrieval, queueing, buffering, and validation, and which clock supplies it:

- End-to-end first visible text latency runs from application request acceptance to the first answer text rendered by the client. Exclude progress messages and heartbeats. If rendering telemetry is unavailable, label server first-flush latency as a proxy.
- Provider or inference TTFT measures the first generated output token at that boundary under the selected tool's definition. Keep it separate from first visible text latency. If only text events are observable, report first text-event latency rather than inventing token timestamps.
- Inter-token latency describes token-generation cadence when token timing exists. Report inter-event or inter-display gaps separately when those are what the application observes; include stalls and sample counts.
- Completion latency ends at a defined terminal result. Record generation completion, validation completion, and final display separately where available. Keep cancelled and failed requests visible rather than hiding them in successful-request averages.

Compare streaming and buffered delivery on the same representative questions, evidence, model configuration, concurrency, and quality requirements from Part 3. Report latency percentiles, throughput with a stated unit, output-token counts, stream completion and interruption rates, cancellation propagation, queue or buffer use, validation failures, citation correctness, and total cost. Faster first text is acceptable only when the chosen delivery policy and supported-answer requirements still pass.

**Research and handoff:** inspect the actual event handlers, client and proxy configuration, buffering, validators, citation resolver, retry and cancellation paths, and telemetry. Test an empty response, split events, delayed first text, mid-stream provider error, unresolved citation, slow consumer, disconnect, cancellation, and missing terminal event. Verify only the event types and recovery behavior supported by the chosen provider and adapter. Sections 8 and 11 carry the trace and display mapping; Sections 15 and 16 connect these measurements to scheduling, capacity, and the deployment decision.

**Illustration brief:** a Team Notes request timeline showing retrieval, prefill, generated deltas, validation buffers, citation resolution, first visible text, and final disposition. Mark cancellation and interruption boundaries. Place provider first output and user first visible text on separate markers; include a failed partial stream whose connection close is not labelled success.

### 5 Centralize model access

The shared model client is where provider selection, timeouts, concurrency limits, retry policy, usage reporting, and telemetry can be applied consistently. Carry Section 4's event ordering, cancellation, buffering limits, and terminal-result semantics across provider adapters. Explain how the caller supplies a rendered request and receives response events. Keep authorization, schema validation, citation resolution, and evidence support visible as separate checks.

Research must identify the client call sites, effective provider settings, resilience controls, and validation boundaries. A planned control should remain a design recommendation until code or runtime evidence confirms it.

**Illustration brief:** a shared client between application pipelines and provider adapters, with clearly labelled control points.

The shared client is the handoff into Chapter 2. It gives approved prompt versions one controlled invocation path and one place to capture the operational evidence needed to understand their behavior.

## Chapter 2 Prompt execution and operational evidence

Part 3 defines and evaluates the prompt release. This chapter begins with that approved release, follows the exact version combination used at runtime, and explains rollout, recovery, compilation, telemetry delivery, and provider prompt caching.

### 6 Receive an approved prompt release from Part 3

Open with a short reference to Part 3's registry explanation. Carry forward an approved prompt version, its compatible rule and compiler versions, input and output contracts, model assumptions, evaluation record, rollout constraints, and compatible recovery version. Use the agreed Part 3 record rather than introducing a second registry schema or lifecycle here.

For the running example, assume Part 3 has evaluated and approved a candidate. Label that status as a teaching assumption unless a real approval record exists. The first Part 4 question is which exact version a request executes and how that choice can be observed.

**Handoff check:** confirm that the runtime can read the approved record, resolve its dependencies, enforce its rollout constraints, and record the immutable version actually selected. Registry storage design, candidate scoring, and promotion criteria remain in Part 3.

**Illustration brief:** one approved release record crossing from Part 3 into a runtime request, with its version references carried into the execution trace. Reuse Part 3's component names and visual symbols.

### 7 Select prompt and rule versions at runtime

Explain the runtime sequence: resolve an eligible template version, select compatible rules, compile for required capabilities, assemble the authorized context, invoke the model, validate output, and record versions and outcomes. Telemetry should make it possible to relate a regression to the version combination actually used.

Resolve an alias consistently for each request and record the immutable version it selected. Research behavior when the registry is unavailable, an alias changes during an in-flight request, dependencies are incompatible, or the selected version is unavailable. Apply the approved failure or fallback policy without silently substituting an unapproved version.

Fallback requires an explicit policy. Restoring a fuller instruction set when capability detection is uncertain differs from bypassing authorization or validation. Verify the compiler's documented fail-open behavior and use precise wording about which boundary it affects.

**Illustration brief:** the approved release resolving to an immutable prompt, rule, compiler, and output-contract combination for one request.

### 8 Trace the executed version combination

Record the selected prompt, rules, compiler, output contract, model, retrieval configuration, evidence identifiers, input and output token counts, validation outcome, and request outcome. For streamed requests, include the delivery policy, attempt IDs, first provider text, first server flush, first client render when observed, terminal event, interruption stage, and cancellation disposition from Section 4. The trace must identify what executed without exposing protected prompt content or retrieved evidence in an unsafe telemetry destination.

Use one request to connect the approved Part 3 release record to the rendered request and runtime result. Research which fields exist today, where they are recorded, how sampling affects their availability, and which details belong in a controlled run artifact instead of metric labels.

**Illustration brief:** an execution trace with version references attached to retrieval, assembly, model invocation, and validation spans.

### 9 Roll out and recover from prompt regressions

Rollback must restore a compatible combination of prompt, rules, compiler, and output contract. Review cache compatibility and in-flight requests as part of that decision. Reuse Part 3's release criteria; develop the execution and recovery steps here.

For a limited rollout, record which requests receive each approved version, compare operational results against Part 3's agreed thresholds, and execute the established stop or rollback action when those thresholds are crossed. Demonstrate the recovery with version traces and a post-rollback check; do not redefine promotion policy in this chapter.

**Illustration brief:** a limited rollout comparing two approved versions, followed by a controlled stop and rollback to a compatible snapshot.

### 10 Operate section aware prompt compilation

The existing draft reports reduced prompt characters for one template and a capability-detection weakness for another template. Retain this as an attributed case until the compiler, templates, and run artifacts are inspected. Character savings alone do not establish token savings, output quality, latency, or cost improvements.

Use Part 3's expected-capability checks and full-versus-compiled quality results as prerequisites. Here, inspect the compiled request actually sent and measure selected variant, retained rules, fallback events, input tokens, latency, cache usage, and cost. If a runtime observation exposes a capability mismatch, return it to Part 3's evaluation process before another promotion. Explicit capability metadata remains a candidate design to evaluate, not an implemented fix.

**Illustration brief:** two template structures passing through capability detection, showing the required instructions that survive or disappear.

### 11 Connect evaluation results to operational displays

Part 3 teaches diagnosis. Here, follow where events and measurements are produced, exported, stored, and displayed. Explain trace sampling and distinguish an absent exported trace from an unexecuted operation. Avoid using per-request identifiers as indiscriminate metric labels; retain detailed version and request context in controlled traces or run artifacts.

The reported evaluation cutoffs of 3 and 5 and telemetry names referring to 8 need a code-to-display mapping. Record the evaluator, cutoff, denominator, aggregation, enabled state, and display label. A defined judge axis does not prove that an answer judge executed. Reported BLEU non-use still requires a scoped repository check before treating it as a current implementation finding.

**Illustration brief:** evaluator result to run artifact, optional emission, exporter, backend, and display. Mark unverified transitions explicitly.

### 12 Measure provider prompt caching

Apply Part 3's experimental method to the real client. Record exact serialized requests, eligible matching prefixes, provider usage fields, request timings, and billing evidence. Verify the selected model and platform's retention, thresholds, and cache configuration immediately before publication.

Keep provider prefix reuse, application answer caching, and inference-runtime KV allocation distinct. Explain how prompt and rule changes alter the rendered prefix and why registry versions help interpret those changes.

**Illustration brief:** two requests with a shared prefix and changing evidence, alongside measured usage fields.

The runtime measurements establish the workload and service behavior that Chapter 3 must explain. They also show which serving decisions the application controls directly and which belong to a hosted provider.

## Chapter 3 Model serving and capacity

This chapter connects RAG prompt size and concurrency to model-serving work. It separates hosted and self-hosted responsibilities, estimates KV-cache capacity, explains block allocation and batching, and ends with an evidence-based runtime decision.

### 13 Separate hosted and self hosted responsibilities

Begin this group by explaining which controls belong to the application and which belong to the serving operator. Hosted APIs leave much of scheduling and accelerator management with the provider. Self-hosting adds responsibility for the model runtime, capacity, scheduling, and accelerator operation. The following serving concepts are educational unless deployment evidence establishes their use in this system.

**Illustration brief:** a responsibility comparison that places request construction and validation alongside serving and hardware ownership.

### 14 Estimate KV cache capacity

Give a short prefill and decode refresher, then advance to concurrent requests, growing sequence lengths, and the memory available after model weights and runtime overhead. Explain the approximate dense-decoder KV sizing formula and qualify it for model architecture, KV heads, precision, parallelism, and allocator behavior. Recalculate any worked example and label hypothetical inputs.

**Illustration brief:** one request growing into several concurrent requests sharing a finite memory budget.

### 15 Manage KV blocks and continuous batching

Use PagedAttention to explain logical token blocks, physical KV blocks, allocation, reclamation, and sharing. Then connect memory availability to continuous batching and the balance between new prefill work and ongoing decode work. Keep historical experimental speedups tied to their original workloads and baselines.

Measure queue time, time to first token, inter-token latency, total latency, throughput, memory use, cancellations, and preemption where available. Use Section 4's boundary definitions: inference token timing differs from application event timing and user-visible delivery after buffering and validation. Evaluate quality and cost alongside service targets. Do not claim the system runs vLLM or PagedAttention without configuration and runtime evidence.

**Illustration brief:** two requests growing and finishing, with reusable blocks and a scheduler admitting another request.

### 16 Make the runtime and serving decision

End the guide by combining application evidence and serving evidence into a deployment decision. For a hosted provider, record the selected service and model, application limits, observed latency and cost, provider usage fields, failure behavior, and contractual responsibilities. For self-hosting, add model placement, runtime configuration, accelerator capacity, queueing, scaling, recovery, and operational ownership.

Compare candidate choices using the same representative request mix and quality requirements established in Part 3. Record time to first token, inter-token latency, total latency, throughput, queue time, errors, cancellations, token usage, cache behavior, cost, and supported-answer quality. A capacity improvement is acceptable only when the answer and evidence requirements still pass.

The decision record should name the selected deployment, configuration versions, evidence used, unresolved limits, owners, rollout scope, monitoring signals, and recovery action. Keep provider-managed behavior and directly operated behavior visibly separate.

**Illustration brief:** hosted and self-hosted options feeding one evidence-based decision record with quality, service, cost, ownership, and recovery fields.

## Research sources and evidence status

The following sources are starting points already identified for research, not a completed verification of this draft:

- [MCP tools specification](https://modelcontextprotocol.io/specification/2025-06-18/server/tools) and [transport specification](https://modelcontextprotocol.io/specification/2025-06-18/basic/transports). These are explicitly versioned references; compare the deployed version with current revisions before authoring protocol details.
- [OpenTelemetry signals](https://opentelemetry.io/docs/concepts/signals/) and [sampling](https://opentelemetry.io/docs/concepts/sampling/).
- [Claude prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching), if applicable to the deployed provider. Add official documentation for any other actual provider and endpoint.
- [Anthropic streaming messages](https://platform.claude.com/docs/en/build-with-claude/streaming). Provider-specific reference for incremental content and terminal/error events; it does not establish the application's provider or delivery behavior.
- [WHATWG server-sent events](https://html.spec.whatwg.org/multipage/server-sent-events.html). Primary specification for SSE framing and browser EventSource behavior; application replay and model resumption require separate contracts.
- [PagedAttention primary paper](https://arxiv.org/abs/2309.06180) and [vLLM documentation](https://docs.vllm.ai/).

Part 3 owns research into registry structure, versioning, evaluation linkage, and promotion criteria. Part 4 must verify runtime lookup, dependency resolution, alias consistency, release routing, trace fields, fallback, and rollback execution against the actual implementation. Identify official documentation for the deployed tooling and inspect custom call paths. Internet sources support mechanisms and documented capabilities; application code, configuration, and run artifacts establish implementation claims. Assuming Part 3's explanatory coverage does not establish that these runtime features are implemented.

## Production sequence

1. Compare Part 3's v104 architectural baseline with the current Part 2 v114 and preserve authorization, prompt assembly, and exception terminology. Confirm the enhanced Part 3 registry chapter and correct its old pending-work cross-reference before final publication.
2. Inventory registry, compiler, dispatcher, model-client, and telemetry evidence. Create a claim register with verified, reported, proposed, illustrative, and pending statuses.
3. Research runtime registry access, rollout and recovery behavior, protocol versions, telemetry delivery, stream framing, validation buffers, citation events, cancellation, backpressure, interrupted-attempt recovery, and serving configuration. Reuse Part 3's registry and evaluation references; pin new sources to operational claims and record verification dates in the separate report.
4. Draft the three chapter openings, 16 numbered sections, and two chapter handoffs in order. Use Team Notes for the continuous teaching example and clearly introduce the separate compiler case study. Develop Section 4's streaming walkthrough and preserve its timing and final-outcome distinctions in the serving chapter.
5. Create figure storyboards after narration and labels stabilize. Match Parts 1 through 3 with pencil outlines, blue and green fills, yellow emphasis, and off-white backgrounds. Use exact diagrams or plotted figures where numerical accuracy matters.
6. Build the illustrated Word guide, complete HTML guide, and separate verification report from the same approved narration. Keep the main guides free of document and verification dates. Render and inspect every Word page, review the complete HTML flow, check citations, and verify all numerical examples before publication.
7. Prepare optional LinkedIn treatments after the complete topic has passed review. Preserve the question, required context, main illustration, evidence boundary, and link to the complete HTML guide. Keep the Word and HTML editions complete and aligned.

Part 4 is ready for narration when the approved-version handoff is clear, operational research questions are assigned, and the illustrations continue the earlier parts without reteaching their foundations. Final publication requires the assumed Part 3 registry coverage and corrected cross-reference, verified or qualified implementation claims, and reviewed figures and Word pages.
