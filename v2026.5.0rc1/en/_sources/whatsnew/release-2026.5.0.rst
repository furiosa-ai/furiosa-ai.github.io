.. _Release2026_5_0:

********************************************
Furiosa SDK Release 2026.5.0
********************************************

**Furiosa SDK 2026.5.0** brings prefix caching and host memory offload to
linear attention models. Furiosa-LLM also adds speech transcription and
video input, finds compiled bundles for original Hugging Face checkpoints,
and uses NPU sampling by default.

This page covers changes since :doc:`2026.4.0 <release-2026.4.0>`.
Before upgrading, review :ref:`Release2026_5_0_BreakingChanges`.


Highlights
----------

Linear Attention with KV and SSM Caching
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Furiosa-LLM can now reuse a prompt prefix across all layers of
**Qwen3.6-27B-FP8**. In each group of four layers, three use Gated DeltaNet
linear attention. As tokens arrive, each of these layers updates a
fixed-size recurrent matrix and a short convolution history. Furiosa-LLM
stores both in its state space model (SSM) cache. The fourth layer uses
full attention, so its KV cache grows by one key and one value per token.

Furiosa-LLM tracks KV blocks and SSM snapshots in the same radix tree.
It can reuse a prefix only up to a point where both are available.
If two prompts share 3,000 tokens and the last matching snapshot is at
token 2,048, the engine recomputes the remaining 952 shared tokens.
By default, the engine saves snapshots after each prefill or extend step
and when generation finishes. A shorter ``--ssm-state-interval`` reduces
recomputation but uses more snapshot slots.

The data-parallel router weighs the prefix each replica can reuse
against its load. HiCache can move both KV blocks and SSM snapshots
between NPU and host memory (L1 and L2). Experimental layerwise reload
lets earlier layers run while later layers' state is still in transit.
SSM models do not yet support L3 caching, disaggregated prefill and
decode, speculative decoding, or experimental aggressive batching.

During decoding, the default eager scheduler updates each request's
private SSM state in place. This leaves room for more concurrent requests
when state memory limits the batch size. On dense Qwen3.5-family models,
experimental **ReplaySSM** reduces memory traffic by buffering updates
and applying them periodically to the recurrent matrix. On two RNGD cards,
Qwen3.6-27B FP8 with ReplaySSM and overlap scheduling delivered **9.2%**
higher output throughput than default eager scheduling at 128 concurrent
requests. Each request had about 1K input and 1K output tokens.
Single-request throughput fell by 5.1%.

.. Performance references: https://app.notion.com/p/429aad725ba181e6a63fc708258b14bc
   https://github.com/furiosa-ai/furiosa-runtime/pull/4642
   E16 compared settings on the same runtime and artifacts, one
   replica, ReplaySSM buffer 16, 1K +/- 64 input tokens, three paired runs.
   Output throughput was 1,554 tokens/s for default eager and 1,696 for
   ReplaySSM with overlap at concurrency 128.


Expanded Model and Modality Support
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

**Qwen3-ASR-1.7B** transcribes multilingual speech on one RNGD card.
The server detects the language, splits long recordings at low-energy
points, and joins the transcripts in order. Install ``furiosa-llm[audio]``
and the FFmpeg shared libraries. The following example sends a recording
to the OpenAI-compatible :ref:`transcription endpoint <AudioTranscription>`
and returns the transcript in the JSON ``text`` field.

.. code-block:: bash

   # Start the server.
   furiosa-llm serve Qwen/Qwen3-ASR-1.7B

   # In a second terminal, upload a local recording.
   curl http://localhost:8000/v1/audio/transcriptions \
     -F 'model=Qwen/Qwen3-ASR-1.7B' \
     -F 'file=@speech.wav'

The new linear attention models include the dense Qwen3.6-27B-FP8 and
Qwen3.8-27B-FP8, the mixture-of-experts Qwen3.6-35B-A3B-FP8, and
Qwen3.5-0.8B, which runs on four processing elements of one RNGD card.
These models have experimental support and accept video, images, and
text. Qwen3-VL also gains video input. It now looks up text embeddings
on the NPU, so the host transfers only the visual embeddings.
New :ref:`contributed models <SupportedModels>` include olmOCR-2 for
document recognition, MedGemma 27B for image and text input, and
EmbeddingGemma-2 for text embeddings.

**Gemma 4 31B FP8** now supports a 65,536-token context on two RNGD
cards with ``--tensor-parallel-size 16``. On four cards
(``--tensor-parallel-size 32``), Furiosa-LLM balances memory between
the global and sliding-window KV caches so the model can use its full
**262,144-token context** when memory permits. Both configurations
default to a BF16 KV cache. On four cards, the experimental
``--kv-cache-dtype fp8`` option selects a contributed FP8 KV cache variant.


Automatic FXB Discovery by Architecture Fingerprint
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

For :ref:`supported models <SupportedModels>`, **use the original Hugging
Face model ID** with ``furiosa-llm serve`` or Python ``LLM``. The server
uses that ID as its default model name, so you can pass it unchanged in
the ``model`` field of OpenAI-compatible requests. The original repository
supplies the weights, tokenizer, and processor even when another repository
provides the :ref:`Furiosa Executable Bundle (FXB) <FXBSelection>`.
If the original repository has no FXB index and the local cache has no
match, Furiosa-LLM searches the SDK catalog by architecture fingerprint.
The fingerprint covers model dimensions, attention settings, and
quantization format, so checkpoints that differ only in weights can
share an FXB. Furiosa-LLM pins each repository to one commit and downloads
only the FXB selected for your tensor parallel size and KV cache dtype.
Once the model files and bundle are cached, you can reuse them with
``HF_HUB_OFFLINE=1``.

.. code-block:: bash

   # Serve Gemma 4 using Red Hat's original model ID.
   furiosa-llm serve RedHatAI/gemma-4-31B-it-FP8-block

.. code-block:: python

   from furiosa_llm import LLM

   # Load the Thinking variant directly from Qwen's repository.
   llm = LLM("Qwen/Qwen3-VL-4B-Thinking")


Serving Performance and Memory Efficiency
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Rebalancing memory between the global and sliding-window KV caches lets
**Gemma 4 31B FP8** process more long prompts concurrently. We tested
32 concurrent requests on four RNGD cards, each request with 8K input
tokens and 1,024 output tokens. The new allocation increased output
throughput by **18.5%**, from 311.1 to 368.7 tokens/s. Median time to
first token fell from **56.2 to 11.1 seconds**. With 8K input tokens
and only 128 output tokens, throughput was essentially unchanged.

.. Performance reference: https://github.com/furiosa-ai/furiosa-runtime/pull/4556
   The figures compare the KV allocation change with its PR base on the
   same four cards and FXB (24131d5836), using default cache settings.
   Throughput is the mean over two to four alternating A/B/B/A pairs.
   The 8K/128 control measured 83.7 tokens/s in both configurations.
   Separate daily runs also showed gains on long prompts. Their settings
   differed from this comparison and their figures are excluded.
   https://furiosa-ai.slack.com/archives/C08GDBTTWKU/p1794191122084169
   https://furiosa-ai.slack.com/archives/C08GDBTTWKU/p1796176794813209

During decoding, experimental **merged decode kernels** let Qwen3 MoE
and Qwen3.5 FP8 dense models run four layers in one kernel launch with a
compatible FXB. **NPU sampling** now runs by default even for requests
that ask for output ``logprobs``. The engine skips transferring the full
vocabulary logits when no request needs them on the host. With 64
concurrent requests (about 1K input and 512 output tokens each), top-k
and top-p sampling on the NPU delivered **15.5%** higher output throughput
than host sampling on both Llama 3.1 8B Instruct FP8 (one RNGD card) and
Gemma 4 31B FP8 (four cards). Single-request greedy decoding took slightly
longer per token.

.. Performance references: https://app.notion.com/p/42aaad725ba181eda8dbcecd122be15b
   https://github.com/furiosa-ai/furiosa-runtime/pull/4475
   E05 compared NPU and host sampling on the same runtime and
   FXBs with eager scheduling. Median paired changes over three runs,
   1K +/- 64 input tokens, 512 output tokens, no prefix reuse. Throughput
   used temperature 1.0, top_p 0.95, and top_k 50. The single-request
   latency comparison used temperature 0.
   Merged decode kernels: https://github.com/furiosa-ai/furiosa-runtime/pull/4564

The server renders chat templates and tokenizes prompts in a dedicated
thread pool. During prefill, even a 4,096-token prompt needs just one
vocabulary projection unless the request asks for prompt log probabilities.
In disaggregated serving, the overlap scheduler skips a redundant decode
step on the prefill worker. In a GPT-OSS-20B test with one prefill worker,
one decode worker, and prefix caching off, skipping this step reduced mean
time to first token by **12.2%** for a burst of 16 requests with 1K-token
prompts. A single request saw no improvement.

.. Performance references: https://github.com/furiosa-ai/furiosa-runtime/pull/4593
   https://github.com/furiosa-ai/furiosa-runtime/pull/4593#issuecomment-7181023902
   Main versus the prefill optimization with overlap scheduling and prefix
   caching off. Mean TTFT fell from 1,106 to 971 ms at 1K input tokens.
   All 16 requests arrived together.
   The 4,096-token example illustrates a separate projection optimization.
   https://github.com/furiosa-ai/furiosa-runtime/pull/4887

In a GPT-OSS-120B benchmark on four RNGD cards, an optimization to
weight loading cut the time from process start to a successful
``/health`` check from **97.3 to 30.2 seconds**. The server's resident
host memory after a 256-token generation request fell from **72 GB
to 6.6 GB**.

.. Performance reference: https://github.com/furiosa-ai/furiosa-runtime/pull/4633
   PR comparison on npu0-3. Startup measures process start to /health
   readiness. Post-request RSS follows greedy 256-token generation.
   Source units are GB. Each figure compares the same workload before
   and after the optimization. RSS was sampled after the request.


OpenAI API and Structured Output Improvements
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Control how much reasoning a model performs with ``reasoning_effort`` in
Chat Completions or ``reasoning.effort`` in the
:ref:`Responses API <ResponsesAPIReference>`. Supported values depend on
the model. The :ref:`GPT-OSS example <furiosa-llm-model-gpt-oss-reasoning-effort>`
shows how to request high reasoning effort. For interleaved thinking,
pass the assistant's :ref:`reasoning field <Reasoning>` back on the next
turn if the template supports it. Set ``return_prompt_text`` to ``true``
in Chat Completions to :ref:`inspect the rendered prompt <ChatTemplates>`.

To receive at most one tool call per turn in either API, set
``parallel_tool_calls`` to ``false``. See the
:ref:`tool calling example <ToolCallingServer>` for server setup and a
Python client request. With XGrammar, you can
:ref:`limit consecutive whitespace <MaxWhitespaceCnt>` in JSON output,
including tool arguments. For example, setting
``"structured_outputs": {"max_whitespace_cnt": 2}`` allows up to two
whitespace characters between JSON tokens. In Completions and Chat
Completions, use ``repetition_detection`` to stop repeated token sequences.
The :ref:`repetition detection example <RepetitionDetection>` shows how
to set the pattern length and repeat count, then check the stop reason.


Python 3.11 Is Now the Minimum Version
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Furiosa-LLM drops support for Python 3.10, which has reached end of life.
A recent `FastAPI vulnerability
<https://github.com/fastapi/fastapi/security/advisories/GHSA-f56c-v883-vx8r>`_
could let requests with many parameters block a server worker. To ship
the fix without delay, we upgraded to FastAPI 0.163.2, which requires
Python 3.11 or later. Inference supports Python 3.11 through 3.14.
Compiling FXBs with TCL requires Python 3.12 or later.


.. _Release2026_5_0_AllChanges:

All Changes
-----------

Furiosa-LLM
^^^^^^^^^^^

Model Support
~~~~~~~~~~~~~

* Added image-and-text serving, reasoning, and tool calling for
  Qwen3.5-0.8B, Qwen3.6-27B-FP8, Qwen3.6-35B-A3B-FP8, and
  Qwen3.8-27B-FP8. Support remains experimental; the 0.8B model runs in BF16
  using four processing elements of a single RNGD NPU.
* Added image-and-text serving for MedGemma 4B and support for the licensed
  Solar Mini 4 checkpoint with reasoning and tool calling.
* Added support for Mistral NeMo checkpoints with ModelOpt static FP8
  quantization. For per-tensor FP8 checkpoints, the experimental
  ``--experimental-enable-fp8-max-scale-requant`` option or Python
  ``LLM(fp8_max_scale_requant=True)`` applies vLLM-style requantization
  to fused projections. This can slightly reduce precision and is off by
  default.
* Added two-card support for Gemma 4 31B FP8 with a 65,536-token context,
  and a contributed four-card FP8 KV-cache variant of
  ``RedHatAI/gemma-4-31B-it-FP8-block``.
* Added contributed language models ``Qwen/Qwen3-4B-FP8``,
  ``K-intelligence/Midm-2.0-Base-Instruct``, and
  ``LiquidAI/LFM2.5-24B-A2B-FP8``. Contributed support for
  ``ricursiveAI/Ripple-65B-Preview-NVFP4`` remains experimental and does not
  include reasoning parsing.
* Added contributed vision-language models
  ``allenai/olmOCR-2-7B-1025-FP8`` and ``google/medgemma-27b-it``.
* Added document parsing with ``furiosa-ai/Infinity-Parser2-Pro-FP8``.
  Use this ID to load Infinity's weights and its own FXB index.
* Added text embeddings for ``google/embeddinggemma-2`` through
  ``/v1/embeddings``. Image and audio embeddings are unsupported.


Audio and Video
~~~~~~~~~~~~~~~

* Added multilingual speech recognition with ``Qwen/Qwen3-ASR-1.7B`` through
  ``POST /v1/audio/transcriptions``, including language and context hints and
  JSON or plain-text responses. Install ``furiosa-llm[audio]`` and FFmpeg
  shared libraries; see :ref:`AudioTranscription`.
* Added automatic splitting of long recordings. ``max_completion_tokens``
  limits the output for each chunk. When a chunk reaches the limit, the
  server returns the text generated for that chunk so far.
* Added ``--max-audio-upload-size-mb`` to change the default 25 MiB upload
  limit. Streaming, timestamps, and subtitle formats are unsupported.
* Added video input through the server and Python APIs for Qwen3-VL and
  models using the Qwen3.5 dense and MoE architectures. Frame-sampling
  controls and preprocessing caching include reuse through UUID references.
  Decoding video URLs requires ``furiosa-llm[video]`` and FFmpeg shared
  libraries. See the :ref:`video input examples <VisionLanguageModels>`.


Engine and Performance
~~~~~~~~~~~~~~~~~~~~~~

* Enabled NPU sampling by default for generative models and added output
  token log-probability reporting. Speculative decoding automatically uses
  host sampling. See :ref:`Release2026_5_0_BreakingChanges` for configuration.
* Added overlap scheduling for vision-language models. Looking up text
  embeddings on the NPU lets Qwen3-VL prefetch inputs when using overlap
  scheduling with NPU sampling.
* Reduced mean GPT-OSS-120B model loading time from 22.3 s to 18.1 s in a
  separate benchmark by arranging weights for contiguous transfers to
  each NPU. This measurement covers only the weight-loading stage.

  .. Performance references: https://github.com/furiosa-ai/furiosa-runtime/pull/4720
     https://github.com/furiosa-ai/furiosa-runtime/pull/4720#issuecomment-7156077241
     Mean RawModel load time over five baseline runs and seven runs with
     the change. This excludes the rest of server startup.

* Reduced prefill computation by calculating logits only for tokens that
  need sampling or prompt log probabilities. Improved profile-guided
  scheduling for linear attention and different batch and context sizes.
* Improved prefill efficiency in disaggregated serving with overlap
  scheduling. In a GPT-OSS-20B benchmark with one prefill worker, one decode
  worker, and 16 simultaneous requests with 1K-token inputs and prefix
  caching disabled, mean time to first token decreased by 12.2%
  (1,106 ms to 971 ms).

  .. Performance references: https://github.com/furiosa-ai/furiosa-runtime/pull/4593
     https://github.com/furiosa-ai/furiosa-runtime/pull/4593#issuecomment-7181023902
     Main-versus-PR comparison, not a release-to-release result. The workload
     is a burst of 16 requests, not a steady request rate. The author confirms
     mean TTFT and reports no single-request improvement.

* Reduced request-processing overhead by reusing tokenizer vocabularies
  across requests. Set ``--prompt-processing-threads`` to size the dedicated
  thread pool for prompt rendering and tokenization (default 2).
* Refactored multimodal preprocessing and generation, request lifecycle
  management, and cache transfers across eager and overlap scheduling.
* Added CPU pinning for NPU I/O threads through ``--npu-io-cpus`` and the
  Python ``LLM(npu_io_cpus=...)`` argument.


Caching and Experimental Decoding
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

* Added prefix caching, configurable state snapshots, and cache-aware
  data-parallel routing for SSM models. Set ``--ssm-state-interval`` or
  Python ``PrefixCacheConfig.ssm_state_interval`` to a positive multiple
  of the model's SSM chunk size to save intermediate snapshots.
* Added ``--ssm-full-memory-ratio`` to split cache memory between SSM
  snapshots and KV blocks. The default value of ``1.0`` targets an even
  split. Use ``--ssm-state-cache-size`` instead to set a fixed slot count.
* Reduced SSM state memory use during eager decoding by reusing each
  request's state slot after the first decode step.
* Added SSM-state offload and reload through HiCache's host-memory tier,
  including layerwise reload with
  ``--experimental-kv-offload-overlap-l2-reload``. SSM models do not support
  L3 caching, prefill/decode disaggregation, or speculative decoding.
* Added L3 backup and prefetch with overlap scheduling and preserved
  generated answers for prefix reuse in later conversation turns.
  Improved cache-transfer memory use and reduced redundant transfers.
* Added experimental ReplaySSM decoding for Qwen3.5-family dense models
  with eager and overlap scheduling. Use ``--experimental-use-replayssm``
  or Python ``SchedulerConfig.replayssm_config`` with a compatible FXB.
  ReplaySSM cannot run with speculative decoding or merged kernels.
* Added experimental merged decode-kernel execution for Qwen3 MoE and
  Qwen3.5 FP8 dense models through ``--experimental-enable-merged-kernels``
  and Python ``LLM(enable_merged_kernels=True)``. A compatible FXB is required;
  this option is disabled by default.
* Added image input for EXAONE 4.5 MTP decoding. With a multimodal
  draft model, the target and draft must use the same FXB and matching
  input layouts. Qwen vision-language models do not support MTP.
* Added overlap scheduling for speculative decoding with an independent
  draft model and a text-only target. Multimodal speculation and embedded
  MTP still require eager scheduling.


API and Usability
~~~~~~~~~~~~~~~~~

* Expanded reasoning-effort control through ``reasoning_effort`` in Chat
  Completions and ``reasoning.effort`` in the Responses API. Support and
  accepted values depend on the model's chat template.
* Added support for ``parallel_tool_calls=False`` to return at most one
  tool call in Chat Completions and the Responses API. Token usage can still
  include generated calls omitted from automatically parsed responses.
* Added ``return_prompt_text`` to Chat Completions for inspecting rendered
  prompts, including ``prompt_text`` in the first streaming chunk.
  Assistant-message ``reasoning`` and legacy ``reasoning_content`` can also
  be passed back to chat templates that support interleaved thinking.
* Added ``repetition_detection`` to Completions, Chat Completions, and Python
  ``SamplingParams`` to stop repeated token patterns. Detection returns
  ``finish_reason="repetition"`` and ``stop_reason="repetition_detected"``.
* Added ``StructuredOutputsParams.max_whitespace_cnt`` to limit consecutive
  whitespace in XGrammar JSON output, including tool calls. Set a server
  default with ``--structured-outputs-config '{"max_whitespace_cnt": 2}'``;
  whitespace remains unbounded when the setting is omitted.
* Added ``--no-enable-output-refiner`` to disable model-specific output-format
  constraints. Disabling the refiner can reduce overhead for complex tool
  schemas but may produce malformed reasoning or tool-call output.
* Added time-per-output-token monitoring and expanded the histogram
  ranges for time to first token, inter-token latency, and end-to-end
  latency to capture longer requests.
* Added ``furiosa_llm_max_pool_usage_percent`` for the busiest cache pool.
* Added profiling for KV cache offload, reload, and promotion. With the
  runtime profiler active, set ``FURIOSA_PROFILER_DMA_DETAIL=true`` to
  trace individual DMA transfers.
* Improved NPU-fault diagnostics with the failing kernel launch, bucket,
  and pipeline stage when available.


Bug Fixes
~~~~~~~~~

* Fixed automatic device selection for models with tensor, pipeline, and
  data parallelism, avoiding startup failures on partially occupied devices.
* Fixed hybrid global/sliding-window KV-cache sizing, including support for
  Gemma 4 31B's 262,144-token context when memory permits. Explicit
  ``--max-model-len`` values that exceed capacity now fail with guidance;
  an oversized model default produces a warning and a shorter context limit.
* Fixed KV cache allocation for data-parallel replicas sharing an RNGD
  chip. Each replica now receives the same cache budget, preventing
  startup failures caused by one replica reserving too much memory.
* Fixed request stalls and engine shutdowns when
  ``EXPECTED_AVERAGE_SEQ_LENGTH`` left too little KV cache for
  sliding-window attention.
* Fixed sliding-window prefix-cache corruption that could produce incorrect
  output or NPU sampling failures after a disaggregated worker switched
  from decoding to prefilling.
* Fixed a scheduler panic during host-cache eviction and transfer failures
  under heavy L3 backup workloads.
* Fixed overlap-scheduler shutdowns caused by sampling errors in
  disaggregated serving; the affected request now fails individually.
* Improved image-cache reuse with equivalent preprocessing settings.
  Fixed vision-encoder failures on padded image batches and Gemma 3 image
  preprocessing with Transformers 5.23.0.
* Fixed malformed Gemma 4 tool arguments and empty thought markers, Qwen XML
  argument type conversion, and Solar Mini 4 required or named tool calls.
* Fixed multi-turn reasoning parsing and compact JSON output when whitespace
  is disabled.
* Fixed streaming failures with byte-fallback tokenizers and trailing
  replacement characters when generation ends with an incomplete character.


FXB and Compiler Tooling
^^^^^^^^^^^^^^^^^^^^^^^^

* Added multiple FXBs per model repository, selectable with
  ``--tensor-parallel-size`` and experimental ``--kv-cache-dtype``, or Python
  ``LLM(tensor_parallel_size=..., kv_cache_dtype=...)``. These settings select
  an existing compatible bundle; they do not repartition or convert it.
* Added automatic discovery of compatible FXBs for supported original
  Hugging Face model IDs using the catalog included with the SDK. Override
  the catalog with ``--fxb-catalog`` or Python ``LLM(fxb_catalog=...)``.
* Improved Hugging Face downloads by using a single revision per repository
  and fetching only the selected FXB. Cached model files and the matching
  bundle can be reused offline with ``HF_HUB_OFFLINE=1``.
* Added ``fxb build --kv-cache-dtype`` to compile registered KV-cache
  precision variants, including Gemma 4 FP8 caching. The selected model must
  provide a build configuration for the requested dtype.
* Added experimental merged-kernel compilation through
  ``furiosa-llm fxb build --enable-merged-kernels`` for the supported
  Qwen3-30B-A3B and Qwen3.6-27B presets. The option is disabled by default.
* Added separate compilation and linking of TCL kernels with
  ``furiosa-tcc --target-ir pcg`` and ``--link``.
* Added a load-time compatibility check for generative FXBs. Rebuild bundles
  with this runtime if they are rejected as incompatible.


Device Runtime
^^^^^^^^^^^^^^

* Fixed NPU out-of-memory failures from runtime I/O fragmentation and
  reduced excess weight-memory allocation in multi-chip models.
* Fixed K-EXAONE startup failures with two pipeline stages across eight
  RNGD chips by reducing shared memory use for runtime I/O.
* Fixed sampled-token and vision-buffer allocation failures under CPU
  contention and excessive buffer retention during NPU profiling.
* Fixed device stalls during hardware timer rollover and improved DMA-fault
  reporting with ``PXI-608`` diagnostics.
* Improved multi-chip synchronization and timeout diagnostics. Reduced the
  default IPC timeout from 60 to 50 seconds so firmware errors can be
  reported before driver timeouts.


.. _Release2026_5_0_BreakingChanges:

Breaking Changes and Compatibility
----------------------------------

* **Python and NumPy:** inference now supports Python 3.11 through 3.14;
  Python 3.10 is no longer supported. NumPy now requires ``numpy >= 2, < 3``.
  FXB compilation with TCL requires Python 3.12 or later and the
  ``furiosa-llm[kernel]`` extra; inference with precompiled FXBs does not
  require TCL.
* **NPU sampling:** use ``--no-enable-npu-sampling`` or Python
  ``SchedulerConfig(enable_npu_sampling=False)`` for host sampling, including
  when loading a bundle without sampling kernels. The previous
  ``--experimental-enable-npu-sampling`` flag remains accepted.
* **Multimodal processor options:** ``mm_processor_kwargs`` now groups options
  by modality. Replace ``{"min_pixels": 1024}`` with
  ``{"image": {"min_pixels": 1024}}`` in CLI, Python, and request settings.
  Request options override defaults within each modality.
* **Structured-output configuration:** ``--structured-outputs-backend`` is
  deprecated. Use ``--structured-outputs-config '{"backend": "xgrammar"}'``
  to select the backend, or set ``backend`` in each request's
  ``structured_outputs``.
* **Cache metrics:** usage now excludes evictable cached entries and reports
  only pools used by the model. ``furiosa_llm_kv_cache_usage_percent`` reports
  global-attention usage; use ``furiosa_llm_swa_kv_cache_usage_percent`` and
  ``furiosa_llm_state_cache_usage_percent`` for sliding-window and SSM-state
  usage, respectively.
* **Mooncake L3 cache:** 2026.5.0 uses a new storage layout. During a
  rolling upgrade, workers running 2026.4.0 and 2026.5.0 cannot reuse
  each other's L3 entries. Plan for a cold L3 cache on upgraded workers.
  Each scheduler with L3 enabled also allocates a host transfer buffer
  of 1 GiB by default, in addition to the host KV cache. Set
  ``L3_TRANSFER_BUFFER_SIZE`` in bytes to adjust it. See the
  :ref:`Mooncake deployment guide <K8sMooncakeDeployment>`.
* **Prefill/decode disaggregation:** L3 caching and experimental aggressive
  batching are rejected. Unset ``L3_ENABLED`` and set
  ``experimental_aggressive_batching=False`` in scheduler configuration.
  Layerwise L2 reload is now supported, but remains incompatible with
  speculative decoding.
* **FXB selection:** automatic repository selection now uses
  ``fxb-index.json``. Register older unindexed bundles with ``fxb add`` or
  supply ``--fxb`` / Python ``LLM(fxb=...)`` explicitly; an index without a
  compatible candidate does not fall back to other sources.
* **FXB builds:** removed ``--enable-collective-dq``, CDQ-specific artifacts,
  and ``--enable-sampler`` / ``--no-enable-sampler``. Remove these build
  arguments; sampling kernels are compiled automatically when the model
  provides them.
* **Security dependencies:** raised Python dependency minimums, including
  ``certifi >= 2026.10.23``, and updated Rust certificate-validation and
  trust-store dependencies.

Existing launch scripts can keep using the ``furiosa-ai`` IDs below in
2026.5.0. This is the last release that publishes FXBs and indexes to
these five repositories.

Before your next upgrade, switch to the original Hugging Face model ID
in the right column for ``furiosa-llm serve`` or Python ``LLM``.
Furiosa-LLM loads the weights from that repository and
:ref:`automatically finds the shared FXB <FXBSelection>`. The catalog
lists one FXB repository per architecture fingerprint, so Thinking and
Coder models can use the corresponding Instruct FXB with their own weights.

.. list-table:: Model ID migration
   :header-rows: 1
   :widths: 50 50

   * - Model ID supported through 2026.5.0
     - Recommended model ID
   * - ``furiosa-ai/Qwen3-30B-A3B-Thinking-2507-FP8``
     - ``Qwen/Qwen3-30B-A3B-Thinking-2507-FP8``
   * - ``furiosa-ai/Qwen3-Coder-30B-A3B-Instruct-FP8``
     - ``Qwen/Qwen3-Coder-30B-A3B-Instruct-FP8``
   * - ``furiosa-ai/Qwen3-VL-2B-Thinking``
     - ``Qwen/Qwen3-VL-2B-Thinking``
   * - ``furiosa-ai/Qwen3-VL-4B-Thinking``
     - ``Qwen/Qwen3-VL-4B-Thinking``
   * - ``furiosa-ai/Qwen3-VL-32B-Thinking``
     - ``Qwen/Qwen3-VL-32B-Thinking``
