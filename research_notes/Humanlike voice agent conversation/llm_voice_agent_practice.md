# Engineering practice for natural-feeling LLM real-time voice agents (2024–2026)

Research date: 2026-11-30. All documentation pages were fetched on that date; most carry no publication date, so "as fetched 2026-11-30" is the version stamp unless stated. Vendor-published numbers are marked "vendor claim". Field names are quoted only where a fetched source showed them; anything else is listed under Gaps as "not found".

## 1. What does Vapi document for conversation flow?

### Takeaway
Vapi exposes turn-taking through `startSpeakingPlan` (default `waitSeconds` 0.4, optional smart endpointing by LiveKit, Vapi, Deepgram Flux or a custom model) and `stopSpeakingPlan` (defaults `numWords` 0, `voiceSeconds` 0.2, `backoffSeconds` 1, plus acknowledgement and interruption phrase lists). Backchanneling is no longer a configurable assistant field (removed October 2024), idle prompts are now documented as `customer.speech.timeout` hooks, and tool "thinking" speech is driven by per-tool `messages` such as `request-start`.

### Cited Findings

**startSpeakingPlan (when the assistant starts talking)**
- `startSpeakingPlan.waitSeconds`: type double, default 0.4; "how long assistant waits before speaking". — [Vapi API reference, Create Assistant](https://docs.vapi.ai/api-reference/assistants/create)
- Vapi's guidance example: set `waitSeconds` above 1.0 for tech-support calls so customers can pause mid-thought. — [Vapi speech configuration](https://docs.vapi.ai/customization/speech-configuration)
- Endpointing precedence: `customEndpointingRules` (default `[]`, regex-based timeouts), then `smartEndpointingPlan`, then `transcriptionEndpointingPlan`. `transcriptionEndpointingPlan` is used only if `smartEndpointingPlan` is unset and the transcriber lacks built-in endpointing. `smartEndpointingEnabled` is deprecated. — [Vapi API reference, Create Assistant](https://docs.vapi.ai/api-reference/assistants/create)
- `smartEndpointingPlan.provider` options described: LiveKit ("recommended for English"), Vapi ("recommended for non-English"), Deepgram Flux (`flux-general-en`, `flux-general-multi`), `custom-endpointing-model` (your server returns `timeoutSeconds` from 0 to 15; server falls back to `assistant.server` then `org.server`), and Off (the default). With Assembly as transcriber there is no separate plan; Vapi uses Assembly's `end_of_turn` flag. — [Vapi speech configuration](https://docs.vapi.ai/customization/speech-configuration)
- When smart endpointing is Off, Vapi uses the transcriber's own end-of-turn detection if available, otherwise LiveKit for English or Vapi's standard endpointing. — [Vapi speech configuration](https://docs.vapi.ai/customization/speech-configuration)
- LiveKit provider takes a `waitFunction`; documented example `"200 + 8000 * x"` maps end-of-turn probability 0–1 to a 200 ms–8200 ms wait. The Dashboard starts LiveKit on the "Aggressive" preset. — [Vapi speech configuration](https://docs.vapi.ai/customization/speech-configuration)
- Transcription-based detection: example value 0.5 s wait when punctuation is present and `onNoPunctuationSeconds` example 1.5 s. `onPunctuationSeconds` is named but no default is given on the page. — [Vapi speech configuration](https://docs.vapi.ai/customization/speech-configuration)

**stopSpeakingPlan (barge-in)**
- `numWords`: double, default 0; words the customer must say before the assistant stops. When 0, `voiceSeconds` is used. — [Vapi API reference, Create Assistant](https://docs.vapi.ai/api-reference/assistants/create)
- `voiceSeconds`: double, default 0.2; speech duration before stopping, used only when `numWords` is 0. — [Vapi API reference, Create Assistant](https://docs.vapi.ai/api-reference/assistants/create)
- `backoffSeconds`: double, default 1; wait before the assistant talks again after being interrupted. — [Vapi API reference, Create Assistant](https://docs.vapi.ai/api-reference/assistants/create)
- `acknowledgementPhrases`: default list (examples "okay", "yeah", "got it") that never interrupts. `interruptionPhrases`: default list (examples "stop", "wait", "no") that always interrupts. — [Vapi API reference, Create Assistant](https://docs.vapi.ai/api-reference/assistants/create)
- Vapi's worked recommendations: `numWords` 0 for immediate reaction; 2–3 for clinic scheduling so brief clarifications do not interrupt; raise `voiceSeconds` for banking call centres to cut false triggers from background sound; `backoffSeconds` 1 for quick queries. — [Vapi speech configuration](https://docs.vapi.ai/customization/speech-configuration)

**First message**
- `firstMessageMode` default `assistant-speaks-first`; other values `assistant-speaks-first-with-model-generated-message`, `assistant-waits-for-user`. `firstMessageInterruptionsEnabled` boolean, default false. `maxDurationSeconds` default 600. — [Vapi API reference, Create Assistant](https://docs.vapi.ai/api-reference/assistants/create)

**Backchanneling**
- `backchannelingEnabled` was removed from assistant and override create/update payloads in the 25 October 2024 changelog; it is not a current assistant setting. — [Vapi changelog 2024-10-25](https://docs.vapi.ai/whats-new/2024/10/25)
- Before removal, users reported the agent backchanneling while a function tool ran, and that the API rejected the property ("property backchannelingEnabled should not exist"). — [Vapi support thread](https://support.vapi.ai/t/18811225/agent-runs-back-channeling-when-running-a-function-tool); [Vapi support thread](https://support.vapi.ai/t/18774199/property-backchannelingenabled-should-not-exist)

**Background sound and denoising**
- `backgroundSound` enum: `off`, `office`, `white-noise`, `city`, `crowd`, `farm`, or a custom audio URL. Default `office` for phone calls and `off` for web calls. — [Vapi API reference, Create Assistant](https://docs.vapi.ai/api-reference/assistants/create)
- Denoising is `backgroundSpeechDenoisingPlan` with `smartDenoisingPlan` (Krisp-based) and `fourierDenoisingPlan` (experimental; runs after smart denoising if both are on). — [Vapi API reference, Create Assistant](https://docs.vapi.ai/api-reference/assistants/create)

**Idle / silence messages**
- The current idle-messages page configures these as hooks: `hooks[].on: "customer.speech.timeout"` with `options.timeoutSeconds` (range 1–1000, default 7.5), `options.triggerMaxCount` (1–10, default 3), `options.triggerResetMode` (`never` default, or `onUserSpeech`), and a `do: [{ "type": "say", "exact": [...] }]` action (or `prompt` for a model-generated line). Documented example uses `timeoutSeconds` 10 with "Are you still there?" and "I'm here whenever you're ready to continue." — [Vapi idle messages](https://docs.vapi.ai/assistants/idle-messages)

**Tool-call messages**
- Tool `messages` have four stages: Request Start (`request-start`), Request Complete, Request Failed (`request-failed`), Request Delayed. All are optional; `content` set to an empty string keeps the assistant silent for that stage. — [Vapi custom tools](https://docs.vapi.ai/tools/custom-tools)
- If a function tool has no `request-start` message, the assistant speaks a default filler such as "One moment" or "Hold on a sec". — [Vapi custom tools](https://docs.vapi.ai/tools/custom-tools)
- The failed message is spoken when the server result includes an `error` field; the server should still return HTTP 200. Async mode and a timeout are advanced tool settings. — [Vapi custom tools](https://docs.vapi.ai/tools/custom-tools)
- Vapi's prompting guide recommends `request-start` messages on slow tools, e.g. "Let me look that up for you." — [Vapi prompting guide](https://docs.vapi.ai/prompting-guide)

**Voice chunking and formatting**
- `voice.chunkPlan.enabled` false sends raw LLM output to TTS; formatting is on by default. `voice.chunkPlan.formatPlan.enabled` default true. — [Vapi voice formatting plan](https://docs.vapi.ai/assistants/voice-formatting-plan)
- Number-to-digits cutoff default 2100: numbers at or below are read as words, larger ones digit by digit. — [Vapi voice formatting plan](https://docs.vapi.ai/assistants/voice-formatting-plan)
- `replacements` accept `{ type: 'exact', key, value }` or `{ type: 'regex', regex, value }`. — [Vapi voice formatting plan](https://docs.vapi.ai/assistants/voice-formatting-plan)
- Built-in formatters in order: `removeAngleBracketContent`, `removeMarkdownSymbols`, `removePhrasesInAsterisks` (off by default), `replaceNewLinesWithPeriods`, `replaceColonsWithPeriods`, `formatAcronyms`, `formatDollarAmounts`, `formatEmails`, `formatDates`, `formatTimes`, `formatDistances`, `formatUnits`, `formatPercentages`, `formatPhoneNumbers`, `formatNumbers`, `removeAsterisks`, then user replacements. — [Vapi voice formatting plan](https://docs.vapi.ai/assistants/voice-formatting-plan)
- Unverified, from support-forum search summaries only (threads not opened): `minCharacters` tunable 1–80 with 30 as an example; fewer `punctuationBoundaries` favours quality, more favours latency; raising `minCharacters` to 60 improved quality but raised initial latency; disabling `chunkPlan.enabled` caused problems for non-English replies. — [Vapi support: TTS buffer increase](https://support.vapi.ai/t/33241901/tts-elevenlabs-buffer-increase); [Vapi support: tokenization issue](https://support.vapi.ai/t/27009418/very-strange-tokenization-issue-in-non-english-replies)

**Custom LLM**
- Vapi POSTs to `/chat/completions` on your base URL with "conversation context and metadata". URL must be public `https://` with no credentials, query string or fragment. Vapi limits in-progress custom-LLM requests per organisation and refuses excess ones. Auth can be a static key in the Authorization header or OAuth2 client credentials. — [Vapi custom LLM, using your server](https://docs.vapi.ai/customization/custom-llm/using-your-server)
- Responses stream as OpenAI-style Server-Sent Events (`data: {json}` then blank line, terminated by `data: [DONE]`); tool-call deltas arrive in `delta.tool_calls`. — [Vapi custom LLM tool calling](https://docs.vapi.ai/customization/tool-calling-integration)
- Three tool paths: (a) "native" tools your server runs itself inside the completion (accumulate `function.arguments`, run on `finish_reason: "tool_calls"`, then stream a follow-up completion); (b) Vapi-attached tools such as `transferCall`, which your server emits into the stream for Vapi to execute; (c) custom tools configured on the assistant with `server.url`, where Vapi sends `message.toolCallList` and expects `results: [{ toolCallId, result }]`. — [Vapi custom LLM tool calling](https://docs.vapi.ai/customization/tool-calling-integration)

### Inferences
- For Marie (helmet headset, wind noise, Krisp on), the Vapi defaults `numWords: 0` and `voiceSeconds: 0.2` are the most barge-in-sensitive settings available; Vapi's own advice to raise `voiceSeconds` or use `numWords` 2–3 in noisy settings applies directly. This is inference from the banking and clinic examples, not a Vapi recommendation for vehicles.
- Because Marie's tools can run inside the custom-LLM server (path a), Vapi never sees a tool call and so cannot play `request-start` or default fillers. Any pre-tool acknowledgement must be streamed as ordinary text content by the custom-LLM endpoint before the tool executes. If instead tools are attached to the Vapi assistant (path c), the per-tool `messages` apply, and an empty `request-start` content is needed to suppress the default "One moment" filler.
- With Soniox as transcriber and smart endpointing Off, behaviour depends on whether Vapi treats Soniox as having built-in end-of-turn detection; setting `smartEndpointingPlan` explicitly removes that ambiguity.
- `backoffSeconds` 1 plus `waitSeconds` 0.4 sets a floor on how quickly Marie re-engages after a rider interrupts.

### Gaps
- `messagePlan`, `idleMessages`, `idleTimeoutSeconds`, `idleMessageMaxSpokenCount`, `silenceTimeoutMessage` and assistant-level `silenceTimeoutSeconds`: not found in the portions fetched. The API reference page is about 748,000 characters and only the first 100,000 were read; the idle-messages guide now documents hooks instead. Whether `messagePlan` still exists or is deprecated was not confirmed.
- `request-response-delayed` and `timingMilliseconds`: not found. The custom-tools page shows a "Request Delayed" stage but does not give its API type string or timing field.
- Defaults for `chunkPlan.minCharacters` and `chunkPlan.punctuationBoundaries`, and the exact name `numberToDigitsCutoff`: not confirmed from official docs.
- Default contents of `acknowledgementPhrases` and `interruptionPhrases` beyond the three examples each: not retrieved.
- Soniox-specific endpointing behaviour inside Vapi, Deepgram fallback configuration, and the list of Vapi-native voices: not researched or not found.
- The metadata fields Vapi includes in the custom-LLM request body are not listed on the pages fetched.
- Whether interrupted assistant text is truncated in the messages sent to a custom LLM: not found.

## 2. What do comparable stacks do for turn detection, interruptions and expressive speech?

### Takeaway
Every major stack has moved from silence-timer VAD to a learned end-of-turn model, usually combined with a short VAD trigger and a hard silence timeout as backstop. Interruption handling is moving the same way, from "any speech stops the agent" to classifiers that distinguish backchannels from real barge-ins and can resume after false interruptions.

### Cited Findings

**LiveKit Agents (as fetched 2026-11-30; `livekit-agents` 1.8.12+ Python, `@livekit/agents` 1.10.0+ Node)**
- Current "multimodal" turn detector has two versions: `v1` (hosted on LiveKit Inference) and `v1-mini` (local CPU, about 310–340 MB per loaded copy). Parameters: `version`, `unlikely_threshold` (scalar or per-language), `local_fallback` (default True). 14 languages. — [LiveKit turn detector docs](https://docs.livekit.io/agents/build/turns/turn-detector/)
- Endpointing defaults: `min_delay` 0.5 s and `max_delay` 3.0 s standard; 0.3 s and 2.5 s with the multimodal detector. Prediction timeout about 1 s, then fallback to `v1-mini`. — [LiveKit turn detector docs](https://docs.livekit.io/agents/build/turns/turn-detector/)
- The older text-only detector (`MultilingualModel`, based on Qwen2.5-0.5B-Instruct, 396 MB, about 50–160 ms per turn on CPU) is deprecated and slated for removal in SDK 2.0. Vendor claim for English: 99.3% true-positive rate, 87.0% true-negative rate; Hindi best at 96.3% TNR. — [LiveKit turn detector docs](https://docs.livekit.io/agents/build/turns/turn-detector/)
- Interruptions: `turn_handling.interruption` with `enabled`, `mode` (`"adaptive"` or `"vad"`), `min_duration`, `min_words`, `false_interruption_timeout` (example 2.0 s), `resume_false_interruption` (agent resumes from where it left off by default). Adaptive mode gates VAD just after the agent starts speaking and re-enables it when the detector identifies a real interruption rather than a backchannel; it is the default on LiveKit Cloud. — [LiveKit turns overview](https://docs.livekit.io/agents/build/turns/)

**Pipecat / Daily Smart Turn**
- Smart Turn v3 is an open-source native-audio turn model; vendor claim of 12 ms inference on modern CPUs and 60 ms on a low-cost AWS instance, no GPU needed, 23 languages. — [Daily blog: Smart Turn v3](https://www.daily.co/blog/announcing-smart-turn-v3-with-cpu-inference-in-just-12ms/)
- README states about 65 ms on a standard instance via `LocalSmartTurnAnalyzerV3`; CPU build is int8-quantised, GPU build about 1% more accurate. v3.1 and v3.2 were accuracy releases. — [pipecat-ai/smart-turn](https://github.com/pipecat-ai/smart-turn); [Daily blog: Smart Turn v3.1](https://www.daily.co/blog/improved-accuracy-in-smart-turn-v3-1/)
- Pipecat's default VAD values: stop 0.8 s, start 0.2 s, confidence 0.7, minimum volume 0.6. The primer's recommended stack is a short VAD trigger (200 ms) plus Smart Turn (about 30 ms on a cloud vCPU, roughly 250 ms total decision after a pause) plus LLM single-token tagging. — [Voice AI & Voice Agents primer, June 2026 update](https://voiceaiandvoiceagents.com/)
- LLM tagging scheme in the primer: the LLM emits a marker meaning respond now, wait 5 seconds, or wait 10 seconds. — [Voice AI & Voice Agents primer](https://voiceaiandvoiceagents.com/)

**OpenAI Realtime**
- `server_vad` parameters: `threshold` (0–1; higher suits noisy environments), `prefix_padding_ms`, `silence_duration_ms`, `create_response`, `interrupt_response`; documented example values 0.5, 300, 500, true, true. — [OpenAI Realtime VAD guide](https://developers.openai.com/api/docs/guides/realtime-vad)
- `semantic_vad` has `eagerness`: `low`, `high`, or `auto` (default, equivalent to medium). Low lets the user take their time; high responds as soon as possible. — [OpenAI Realtime VAD guide](https://developers.openai.com/api/docs/guides/realtime-vad)

**Deepgram Flux (conversational STT with built-in turn detection)**
- `eot_threshold` range 0.5–1.0, default 0.7 (0.8 in Voice Agent API). `eager_eot_threshold` range 0.3–0.9, unset by default, must be at or below `eot_threshold`. `eot_timeout_ms` range 500–60000, default 5000. — [Deepgram Flux configuration](https://developers.deepgram.com/docs/flux/configuration)
- Events: `EndOfTurn`, `EagerEndOfTurn` (start LLM generation speculatively), `TurnResumed` (cancel speculative work). — [Deepgram Flux configuration](https://developers.deepgram.com/docs/flux/configuration)
- Vendor-recommended presets: low-latency `eager_eot_threshold` 0.4 / `eot_threshold` 0.7 / `eot_timeout_ms` 6000; high-reliability 0.85 / 8000; RAG and tool-calling agents eager 0.4 / 0.85 / 7000; use 7000–10000 ms timeouts for users who pause often and 3000–4000 ms for rapid response. — [Deepgram Flux configuration](https://developers.deepgram.com/docs/flux/configuration)

**AssemblyAI streaming**
- `mode` presets `min_latency`, `balanced`, `max_accuracy`. `min_turn_silence` 128 / 128 / 512 ms; `max_turn_silence` 640 / 1280 / 2560 ms; `vad_threshold` 0.2; `interruption_delay` 0–1000 ms. Models named: `universal-3-6-pro`, `assemblyai-stt-3-7-realtime-agent`. — [AssemblyAI turn detection](https://www.assemblyai.com/docs/universal-streaming/turn-detection)
- Vendor claim: entity-aware endpointing cut phone-number entity error rate from 7.0% to 2.2% with unchanged median end-of-turn latency, but p90 end-of-turn latency rose from 0.83 s to 1.64 s (about one turn in ten is held). — [AssemblyAI turn detection](https://www.assemblyai.com/docs/universal-streaming/turn-detection)

**ElevenLabs Agents**
- `turn.turn_timeout` 1–30 s; `turn.turn_eagerness` eager / normal / patient; `turn.soft_timeout_config.timeout_seconds` default -1 (disabled), range 0.5–8.0 s, recommended 3.0 s, with static filler default "Hhmmmm...yeah." or `use_llm_generated_message`; soft timeout triggers once per turn. `turn.noisy_environment_detection` (Enterprise) speaks a message at most once per conversation. — [ElevenLabs conversation flow](https://elevenlabs.io/docs/agents-platform/customization/conversation-flow)

**Google Gemini Live**
- Automatic activity detection is on by default, with start and end-of-speech sensitivity settings; it can be disabled in favour of manual `activityStart` / `activityEnd`. — [Gemini Live capabilities guide](https://ai.google.dev/gemini-api/docs/live-guide)
- Unconfirmed user reports: `silenceDurationMs: 3000` appeared to be ignored on `gemini-3.1-flash-live-preview` from about June 2026, and two official pages define `prefixPaddingMs` differently. — [google-gemini/cookbook issue 1262](https://github.com/google-gemini/cookbook/issues/1262); [Google AI forum](https://discuss.ai.google.dev/t/conflicting-definitions-of-prefixpaddingms-in-the-gemini-live-api-documentation/179129)

### Inferences
- The common architecture is three layers: fast VAD trigger (about 200 ms), semantic end-of-turn score mapped to a variable wait, and a hard timeout. Vapi's LiveKit `waitFunction` is the same idea expressed as one formula.
- Eager end-of-turn (Flux) and LiveKit `preemptive_generation` trade extra LLM calls for lower latency; with a custom-LLM endpoint this cost and the cancellation handling fall on Marie's own server.
- Holding turns for entities (numbers, addresses) costs tail latency; AssemblyAI's p90 doubling is the clearest published illustration of the patience-versus-speed trade-off.
- ElevenLabs' soft-timeout filler and LiveKit's false-interruption resume have no direct equivalent among the Vapi fields found in this research.

### Gaps
- Hume EVI and Sesame (CSM): no sources retrieved; one combined search returned nothing on them. No findings to report.
- Gemini Live proactive audio and affective dialog: not retrieved.
- OpenAI semantic VAD maximum-wait timeouts per eagerness level and `idle_timeout_ms`: not stated on the page fetched.
- LiveKit multimodal detector accuracy numbers: the docs point to an "eot-bench" leaderboard that was not fetched. Defaults for LiveKit `min_duration` / `min_words`: not stated.
- No independent head-to-head benchmark of end-of-turn models was found; all accuracy and latency numbers above are vendor claims on vendor test sets.
- The Pipecat docs URL for Smart Turn parameters (`stop_secs` and similar) returned 404; parameter names were not confirmed.

## 3. What latency budget do practitioners target, and which techniques cut perceived latency?

### Takeaway
The most-cited practitioner budget is under about 1,500 ms voice-to-voice, with a worked breakdown near 1,200–1,300 ms in which LLM time-to-first-token (about 650 ms) dominates. Tool calls roughly double model latency, so the standard mitigation is to speak before or during slow tools.

### Cited Findings
- "1,500 ms voice-to-voice latency is an important target to aim for"; users are reported comfortable with agents responding within that. — [Voice AI & Voice Agents primer, June 2026 update](https://voiceaiandvoiceagents.com/)
- Example budget totalling 1,293 ms: mic input 40; Opus encode 21, network 10, packet handling 2, jitter buffer 40, Opus decode 1 (each incurred twice); transcription and endpointing 300; LLM time to first byte 650; sentence aggregation 20; TTS time to first byte 120; speaker output 15. — [Voice AI & Voice Agents primer](https://voiceaiandvoiceagents.com/)
- Rule of thumb: LLM time-to-first-token of 600 ms or less is fast enough for most uses; for reasoning models the first non-thinking token should arrive within 700 ms. Track p95, not only medians. — [Voice AI & Voice Agents primer](https://voiceaiandvoiceagents.com/)
- Demonstrated agents reach about 500 ms by co-locating all models on one GPU cluster. — [Voice AI & Voice Agents primer](https://voiceaiandvoiceagents.com/)
- Function calls need two inference calls; the primer's example gives 1,450 ms to first token for a tool turn, excluding execution time. Recommended: say something before running a slow function, or set a watchdog timer that speaks only if the call runs long; background music is another option. Disable parallel function calling unless needed. — [Voice AI & Voice Agents primer](https://voiceaiandvoiceagents.com/)
- Measure voice-to-voice latency by hand from a recording and test under simulated packet loss and jitter. — [Voice AI & Voice Agents primer](https://voiceaiandvoiceagents.com/)
- TTS example: Cartesia Sonic 3.5 listed at 195 ms median time to first audio (figures labelled June 2025 in the primer). — [Voice AI & Voice Agents primer](https://voiceaiandvoiceagents.com/)
- Speculative generation: Deepgram's `EagerEndOfTurn` "reduces E2E agent latency" at the cost of more LLM calls (vendor claim, unquantified). — [Deepgram Flux configuration](https://developers.deepgram.com/docs/flux/configuration)
- Vapi's own floor: `startSpeakingPlan.waitSeconds` default 0.4 s is added before the assistant speaks. — [Vapi API reference, Create Assistant](https://docs.vapi.ai/api-reference/assistants/create)
- Interrupt hygiene that affects perceived quality: keep every pipeline stage cancellable, flush playout buffers on interrupt, use word-level timestamps so context holds only what the user actually heard, and keep tool request/response pairs in context even for cancelled calls. — [Voice AI & Voice Agents primer](https://voiceaiandvoiceagents.com/)

### Inferences
- For Marie, the controllable parts of the budget are endpointing wait (Vapi `waitSeconds` and smart-endpointing wait), Claude time-to-first-token from the custom-LLM server, and the TTS chunking threshold. A short first sentence shortens time to first audio because Vapi chunks on punctuation before sending to TTS.
- The watchdog pattern (speak only if a tool exceeds a threshold) avoids filler on fast tools; in a custom-LLM server this can be implemented by streaming an acknowledgement only when the tool has not returned within a set time.
- Prompt caching on the Claude call would reduce time-to-first-token for a long static system prompt; this was not confirmed against a source in this research.

### Gaps
- No source fetched gave measured Vapi end-to-end latency, or Soniox / Claude-specific time-to-first-token figures.
- Prompt caching as a voice-latency technique: no source retrieved in this pass; treat as unverified.
- Human conversational gap norms (often cited as about 200 ms) were not sourced here.
- "Under 500 ms turn-taking" appeared only in a search summary of practitioner sources and was not traced to a primary source.

## 4. What prompt patterns do practitioners recommend for spoken output?

### Takeaway
Guidance converges on short turns (one or two sentences), no formatting, numbers and dates written in spoken form, one question at a time, read-back of exact data, and explicit variety rules. Sources disagree on fillers: Vapi's guide prescribes deliberate disfluencies, the Pipecat-authored primer says to prompt for no filler.

### Cited Findings
- Vapi's recommended system-prompt sections: Identity & Personality, Response Guidelines, Guardrails, Context, Workflow / Use Cases, Examples. — [Vapi prompting guide](https://docs.vapi.ai/prompting-guide)
- Length: "Keep responses to one or two sentences maximum." "Never list more than three options at a time." Offer two items, then ask if the caller wants more. — [Vapi prompting guide](https://docs.vapi.ai/prompting-guide)
- Numbers and dates in spoken form: "five five five, two three nine, eight one two three"; "March fourth, twenty twenty-five"; "forty-two dollars and fifty cents"; "two fifteen in the afternoon". — [Vapi prompting guide](https://docs.vapi.ai/prompting-guide)
- Prosody through punctuation (commas, semicolons, periods in prompt examples); avoid em-dashes and SSML break tags, which "can behave inconsistently". — [Vapi prompting guide](https://docs.vapi.ai/prompting-guide)
- "Ask only one question at a time"; collect one field, confirm, move on; read back exact data (times, names, emails) but skip read-backs for soft data. — [Vapi prompting guide](https://docs.vapi.ai/prompting-guide)
- Transcription errors: "Voice transcription is imperfect on proper nouns"; spell back names ("That's S-M-Y-T-H, correct?"). — [Vapi prompting guide](https://docs.vapi.ai/prompting-guide)
- Disfluency: Vapi suggests defining a filler vocabulary, targeting 2–4 disfluencies per turn, matching to persona (lighter for clinical roles), and limiting laughter to about one turn in four or five. — [Vapi prompting guide](https://docs.vapi.ai/prompting-guide); contradicted by the primer, which advises plain text with no formatting, bullet points or filler, and short answers unless asked for detail — [Voice AI & Voice Agents primer](https://voiceaiandvoiceagents.com/)
- Tools: describe tools by function, not ID; tell the caller before acting; keep tool responses short and instruct the agent to "Read tool responses in natural, friendly language"; transfers should be silent with no text response. — [Vapi prompting guide](https://docs.vapi.ai/prompting-guide)
- Pronunciation can be steered through spelling in the output, for example "in vidia" for NVIDIA. — [Voice AI & Voice Agents primer](https://voiceaiandvoiceagents.com/)
- OpenAI's realtime prompting guide (for `gpt-realtime`): add a "Variety" rule to reduce robotic phrasing; the model closely follows sample phrases, so examples shape output more than abstract rules; wording matters for bad audio (the authors found "unintelligible" worked better than "inaudible"); pin the output language; use short bullets, capitalised key rules and no conflicting instructions; sections include Conversation Flow, Tools (with preambles) and Safety & Escalation. — [OpenAI realtime prompting guide](https://developers.openai.com/cookbook/examples/realtime_prompting_guide)
- Long scripted flows degrade as context grows; the primer recommends a state machine with a short prompt and tool list per state. — [Voice AI & Voice Agents primer](https://voiceaiandvoiceagents.com/)
- Vapi's formatter already strips markdown and converts numbers, dates, units and distances before TTS, so prompt rules and platform formatting overlap. — [Vapi voice formatting plan](https://docs.vapi.ai/assistants/voice-formatting-plan)

### Inferences
- The filler disagreement likely reflects use case: scripted disfluency suits sales or social personas, while for a rider with limited attention shorter, clean output is the lower-risk default. This is a judgement, not a sourced finding.
- Sample phrases anchor strongly, so a list of varied acknowledgements needs an explicit "do not repeat" rule or the model will reuse them verbatim (OpenAI's observation concerns its speech-to-speech model; applicability to Claude via text is assumed).
- For units and distances relevant to riding, check whether Vapi's `formatDistances` / `formatUnits` output matches what the prompt asks Claude to write, to avoid double conversion.

### Gaps
- No Anthropic-published guidance specific to Claude in voice pipelines was retrieved.
- The OpenAI guide was truncated at the first 100,000 characters; its sections on pacing, tool-preamble sample phrases and alphanumeric read-back were not read. Publication date not visible.
- No controlled study comparing prompted disfluency versus clean output on user ratings was found.
- Discourse-marker guidance ("so", "well", "right") as a distinct recommendation: not found in fetched sources.

## 5. How do teams evaluate conversational naturalness and comfort?

### Takeaway
Practice is simulated-caller conversations run many times, scored on latency percentiles, interruption behaviour, task and tool success, and LLM-judged conversation quality. Academic benchmarks from 2026 show no current system scores well on both accuracy and experience at once, and that noise and accents cause large drops.

### Cited Findings
- Evals must be probabilistic: run cases many times; acceptable pass rates differ by case ("8/10" for some, "9.99/10" for others). Start with a spreadsheet of prompts and test cases and use an LLM judge. — [Voice AI & Voice Agents primer, June 2026 update](https://voiceaiandvoiceagents.com/)
- Failure areas to test: time to first speech and time to agent response; transcription errors; understanding and speaking addresses, emails, names and phone numbers; interruptions. — [Voice AI & Voice Agents primer](https://voiceaiandvoiceagents.com/)
- Metric categories used by eval platforms: audio, workflow, function calling, semantic evaluation. Vendors named: Cekura, Coval, Bluejay. Example judgments: was the request fulfilled, did the agent interrupt the user, did it go off topic. — [Voice AI & Voice Agents primer](https://voiceaiandvoiceagents.com/)
- EVA-Bench (arXiv 2605.13841, submitted 13 May 2026, v3 9 Sep 2026): bot-to-bot audio simulations over 213 scenarios in three enterprise domains, with validation and regeneration of faulty simulated-user runs; composite scores EVA-A (accuracy) and EVA-X (experience); pass@1 versus pass^k. Across 12 systems, none exceeds 0.5 on both EVA-A and EVA-X pass@1; median pass@k to pass^k gap on EVA-A is 0.44; accent and noise perturbations cause mean drops up to 0.314. — [EVA-Bench, arXiv](https://arxiv.org/abs/2605.13841)
- NVIDIA's NeMo voice-agent harness measures per-turn latency from user stop to agent start and reports mean, p50, p95, min and max. — [NVIDIA NeMo voice agent evaluation](https://docs.nvidia.com/nemo/labs-voice-agent/evaluate-voice-agents/overview)
- OpenAI's cookbook frames response rate, latency and interruptions as the core responsiveness signals in multi-turn simulated-caller tests (from search summary; page not opened). — [OpenAI voice agent evaluation cookbook](https://developers.openai.com/cookbook/examples/audio/voice_agent_evaluation)
- A 2026 comparison reported GPT-Realtime leading on interruption avoidance (13.5%) and Gemini Live 3.1 fastest but with the lowest turn-take rate (78.0%); from a search summary, source paper and metric definitions not verified. — [arXiv 2604.04847](https://arxiv.org/html/2604.04847v1)
- Simulator validity is its own problem: a simulated user that drifts from its scenario or varies across runs can be mistaken for agent variance. — [EVA-Bench, arXiv](https://arxiv.org/abs/2605.13841)
- Platform-level signals available for instrumentation: LiveKit emits `agent_false_interruption` after `false_interruption_timeout`; AssemblyAI reports median and p90 end-of-turn latency. — [LiveKit turns overview](https://docs.livekit.io/agents/build/turns/); [AssemblyAI turn detection](https://www.assemblyai.com/docs/universal-streaming/turn-detection)

### Inferences
- A workable metric set for Marie: voice-to-voice latency p50 and p95 per turn; agent-cut-off-user rate (premature end-of-turn); false barge-in rate (agent stopped by noise or a backchannel); tool-turn latency; task success; and a short user rating. The first four map onto failures named in the primer and on signals other stacks expose.
- EVA-Bench's noise result implies that tests on clean audio will overstate Marie's quality; test audio should include wind and engine noise passed through the same Krisp path.
- Reliability across repeats (pass^k) matters more than best-case runs for a hands-free rider context.

### Gaps
- No published industry thresholds for acceptable interruption rate or false barge-in rate were found.
- Hamming, Coval and Cekura product metric definitions were not retrieved; Vapi's own test or eval tooling was not researched.
- The 13.5% and 78.0% figures could not be verified against the paper text, and their attribution to arXiv 2604.04847 is uncertain (taken from a multi-source search summary).
- No evaluation work specific to in-vehicle, helmet or high-noise voice agents was found.
- No source connecting subjective comfort ratings (MOS-style) to specific turn-taking settings was found.
