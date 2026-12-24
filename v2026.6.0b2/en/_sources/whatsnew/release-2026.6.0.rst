.. _Release2026_6_0:

********************************************
Furiosa SDK Release 2026.6.0
********************************************

This page records the 2026.6.0 beta releases, newest first.

.. contents:: Beta Releases
   :local:
   :depth: 1


.. _Release2026_6_0b2:

2026.6.0b2
----------

**Release date:** December 24, 2026

**Furiosa SDK 2026.6.0b2** adds automatic FXB discovery for original
Hugging Face model IDs, transcription streaming, and serving improvements.
This section covers changes since :ref:`2026.6.0b1 <Release2026_6_0b1>`.


All Changes
^^^^^^^^^^^

Model Support
~~~~~~~~~~~~~

* Added experimental support for **LFM2.5-24B-A2B-FP8** on two RNGD cards.
* Added experimental support for **Infinity-Parser2-Pro-FP8** for document
  parsing with image and text input on two RNGD cards. Disable thinking for
  document-parsing requests.
* Added contributed **Gemma 4 12B** support for text, image, and audio input
  on one RNGD card. This model requires a local FXB build; a prebuilt bundle
  is not provided.
* Added an experimental FP8 KV-cache variant for **Gemma 4 31B FP8** on
  four RNGD cards, selected with ``--kv-cache-dtype fp8``. BF16 remains the
  default KV-cache dtype.
* Added four-PE builds for **Qwen3-Embedding-0.6B** and
  **harrier-oss-v1-0.6b**, allowing each model to use half an RNGD card.
  These variants require a local FXB build.


API & Usability
~~~~~~~~~~~~~~~

* Added streaming to ``/v1/audio/transcriptions`` with ``stream=true``.
  The server sends text as server-sent events in recording order, including
  for recordings split into multiple audio chunks.
* Added ``max_whitespace_cnt`` to request ``structured_outputs`` and Python
  ``StructuredOutputsParams`` to limit whitespace between JSON tokens,
  including in tool-call arguments. This option applies to XGrammar;
  the default remains unlimited.


Engine & Performance
~~~~~~~~~~~~~~~~~~~~

* Reduced chat-request overhead by reusing tokenizer vocabularies. In a
  patch comparison on two RNGD cards, Gemma 4 31B FP8 tool-enabled chat
  reduced median time to first token from **0.568 s to 0.086 s** with a
  cached prompt prefix and one request at a time.

  .. Performance reference: https://github.com/furiosa-ai/furiosa-runtime/pull/5014
     Compared 2026.6.0b0 with and without the vocabulary-cache patch, not
     b1 against b2. Median of 20 requests after two warmups; 4,008 input
     tokens, 3,978 cached tokens, 14 tools, max_tokens=30, stream=true,
     temperature=0, thinking disabled, prefix caching and overlap enabled.
     TTFT ends at the first chunk containing content or a tool call.

* Improved server responsiveness by moving prompt rendering and tokenization
  to worker threads.
* Reduced CPU work for JSON encoding of non-streaming chat, completion,
  and embedding responses, especially large token-ID and embedding lists.
* Extended ReplaySSM to use the model's full supported context length.


FXB & Compiler Tooling
~~~~~~~~~~~~~~~~~~~~~~

* Added automatic discovery of compatible FXBs for supported original
  Hugging Face model IDs using the SDK catalog. Override the catalog with
  ``--fxb-catalog`` or Python ``LLM(fxb_catalog=...)``.
* Added selection among multiple FXBs with ``--tensor-parallel-size`` and
  experimental ``--kv-cache-dtype``, or Python
  ``LLM(tensor_parallel_size=..., kv_cache_dtype=...)``. These settings select
  an existing compatible bundle; they do not repartition or convert it.
* Added experimental GPT-OSS-120B W4A8 MoE compilation with
  ``fxb build --enable-moe-w4a8``. Build a compatible FXB and select it with
  the serving option ``--enable-moe-w4a8`` or Python
  ``LLM(enable_moe_w4a8=True)``; the option is disabled by default.


Bug Fixes
~~~~~~~~~

* Fixed streaming failures with byte-fallback tokenizers when generation
  ends with an incomplete character.
* Fixed request lists being consumed during validation, which could lose
  messages or tool definitions when the server read them again.
* Fixed FXB builds at optimization levels O0 through O2 omitting required
  kernels for linear attention and models with multiple prefill paths.
* Fixed excessive host staging-memory allocation for L3 caching and
  prefill/decode disaggregation. Explicit
  ``--experimental-kv-offload-staging-memory-gb`` budgets are now respected;
  disaggregated prompts that exceed the budget are rejected, and the router
  cancels the peer request when either worker rejects a prompt.


Compatibility
~~~~~~~~~~~~~

* Inference now supports Python 3.11 through 3.14; Python 3.10 is no longer
  supported.
* FXB compilation dependencies are optional. Install ``furiosa-llm[build]``
  with Python 3.12 or later to compile bundles; inference with precompiled
  FXBs uses the base package.
* Automatic FXB selection now uses ``fxb-index.json``. Register older
  unindexed bundles with ``fxb add`` or supply ``--fxb`` / Python
  ``LLM(fxb=...)`` explicitly.
* For the five models below, replace the ``furiosa-ai/`` model-ID prefix
  with ``Qwen/``. New release bundles are no longer published to the old
  repositories; the SDK finds the shared compatible FXB automatically.

  * ``Qwen3-30B-A3B-Thinking-2507-FP8``
  * ``Qwen3-Coder-30B-A3B-Instruct-FP8``
  * ``Qwen3-VL-2B-Thinking``
  * ``Qwen3-VL-4B-Thinking``
  * ``Qwen3-VL-32B-Thinking``

* L3 caching with local model weights now requires an explicit
  ``L3_NAMESPACE``. Use the same namespace only for workers serving
  identical weights.
* Deprecated ``--structured-outputs-backend``. Use
  ``--structured-outputs-config '{"backend": "xgrammar"}'`` instead.
* Updated dependencies to address known security advisories, including
  ``python-multipart >= 0.0.31, < 0.1`` and ``transformers >= 5.10.0``.
  The OpenAI client dependency now requires ``openai >= 3.70.0, < 4``.


.. _Release2026_6_0b1:

2026.6.0b1
----------

**Release date:** December 10, 2026

**Furiosa SDK 2026.6.0b1** adds audio transcription and host-cache offload
for linear attention models. This section covers changes since
:ref:`2026.6.0b0 <Release2026_6_0b0>`.


.. _Release2026_6_0b1_AllChanges:

All Changes
^^^^^^^^^^^

Model Support
~~~~~~~~~~~~~

* Added text embeddings for ``google/embeddinggemma-2`` through
  ``/v1/embeddings``. Image and audio embeddings are unsupported.
* Added contributed vision-language support for ``google/medgemma-27b-it``
  on four RNGD cards. A custom FXB build is required in this beta.


Audio Transcription
~~~~~~~~~~~~~~~~~~~

* Added Qwen3-ASR-1.7B serving through ``POST /v1/audio/transcriptions``, with
  language and context hints and JSON or plain-text responses. Install
  ``furiosa-llm[audio]`` and FFmpeg shared libraries.
* Added automatic splitting of long recordings and the
  ``max_completion_tokens`` request parameter to limit output per audio chunk.
  Chunks that reach the limit return the text generated so far.
* Added the ``--max-audio-upload-size-mb`` server option to change the default
  25 MiB upload limit. Streaming, timestamps, and subtitle formats are
  unsupported.


Engine & Performance
~~~~~~~~~~~~~~~~~~~~

* Added L2 HiCache offload and reload for hybrid models with SSM state,
  including layer-wise reload with
  ``--experimental-kv-offload-overlap-l2-reload``. L3 caching and
  prefill/decode disaggregation remain unsupported for these models.
* Reduced unnecessary prefill computation by calculating logits only for
  tokens that need sampling or prompt log probabilities.
* Refactored request lifecycle management across eager and overlap
  scheduling, including generation, pooling, and cancellation.
* Improved L3-cache backup and fetch reliability under heavy workloads,
  including cache reuse for models with sliding-window attention.
* Added L3 backup of generated responses so later conversation turns can
  reuse the preceding prompt and response.


Bug Fixes
~~~~~~~~~

* Fixed automatic device selection to account for the model's tensor,
  pipeline, and data parallelism, avoiding startup failures on partially
  occupied devices.
* Fixed a scheduler panic during hierarchical KV-cache eviction when the
  host cache is full or write-back is disabled.
* Fixed overlap-scheduler shutdowns caused by sampling errors in
  disaggregated serving; the affected request now fails individually.


Compatibility
~~~~~~~~~~~~~

* Generative FXBs built without the separate LM-head kernel are no longer
  compatible. Rebuild rejected bundles with this runtime.
* Removed the ``--enable-collective-dq`` FXB build option and the Python
  ``build_fxb(enable_collective_dq=...)`` argument. Remove these options from
  existing build commands and API calls.
* Changed the L3 storage format. Cached entries from the previous format
  are not reused after upgrading.
* Added a separate L3 transfer buffer that defaults to 1 GiB per scheduler,
  in addition to the host KV-cache budget. Configure its size with
  ``L3_TRANSFER_BUFFER_SIZE`` in bytes.


.. _Release2026_6_0b0:

2026.6.0b0
----------

**Release date:** December 2, 2026

**Furiosa SDK 2026.6.0b0** expands model support and improves model loading
and disaggregated serving. This section covers changes since **2026.5.0b5**,
published on November 25, 2026, the last release before this beta.


All Changes
^^^^^^^^^^^

Model Support
~~~~~~~~~~~~~

* Added contributed support for **Mi:dm 2.0 Base Instruct** on one RNGD
  card and **Ripple-65B-Preview-NVFP4** on four cards. Both require a
  locally built FXB.
* Added **olmOCR-2-7B-1025-FP8** for document OCR on one RNGD card with a
  locally built FXB. Use one page image per request and set
  ``--mm-processor-kwargs '{"image": {"max_pixels": 1223040}}'``.
* Added a prebuilt two-card configuration for **Gemma 4 31B FP8** with a
  65,536-token context. Select
  ``furiosa-ai/gemma-4-31B-it-FP8-block-2chips`` in this beta.


Engine & Performance
~~~~~~~~~~~~~~~~~~~~

* Improved GPT-OSS-120B model loading. In a local PR comparison, average
  model-loading time fell by **19%**, from **22.3 s to 18.1 s**.

  .. Performance reference: https://github.com/furiosa-ai/furiosa-runtime/pull/4720
     RawModel loading, not full server startup; arithmetic means of five
     main runs and seven PR-branch runs. This is a PR comparison, not a
     release-to-release benchmark. The measurement does not separately
     specify hardware details or report peak or resident memory use.

* Reduced prefill memory use and unnecessary computation in disaggregated
  prefill/decode serving.
* Improved Hugging Face downloads and cached model loading by resolving
  each repository to a single commit. Cached snapshots can be reused with
  ``HF_HUB_OFFLINE=1``.


API & Usability
~~~~~~~~~~~~~~~

* Added audio-input handling for Qwen3-ASR, including ``input_audio`` and
  ``audio_url`` message content and Python ``(waveform, sample_rate)`` inputs. Install
  ``furiosa-llm[audio]`` and FFmpeg shared libraries; the dedicated
  transcription endpoint is added in :ref:`2026.6.0b1 <Release2026_6_0b1>`.


FXB & Compiler Tooling
~~~~~~~~~~~~~~~~~~~~~~

* Added experimental merged-kernel compilation for Qwen3-30B-A3B and
  Qwen3.6-27B with ``fxb build --enable-merged-kernels``. To use the result,
  set ``--experimental-enable-merged-kernels`` when serving or Python
  ``LLM(enable_merged_kernels=True)``; both build and runtime options are
  disabled by default.


Bug Fixes
~~~~~~~~~

* Fixed malformed Gemma 4 tool-call arguments and invalid JSON in streamed
  tool calls, including incorrect parsing of scalar argument values.


Compatibility
~~~~~~~~~~~~~

* Renamed ``--experimental-enable-mega-kernels`` to
  ``--experimental-enable-merged-kernels`` and Python ``enable_mega_kernels``
  to ``enable_merged_kernels``. Update existing launch commands and API calls.
* Existing FXBs that lack cache-layout metadata are rejected with rebuild
  guidance. Rebuild affected bundles with this runtime.
* Disaggregated prefill/decode serving now rejects experimental aggressive
  batching. Set ``experimental_aggressive_batching=False`` in scheduler
  configuration.
* Updated Mooncake integration to 0.3.14. Custom shared-library installations
  must provide both ``libmooncake_store.so`` and ``libtransfer_engine.so``.
