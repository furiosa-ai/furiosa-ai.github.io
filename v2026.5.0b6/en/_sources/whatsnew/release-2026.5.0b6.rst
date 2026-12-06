.. _Release2026_5_0b6:

********************************************
Furiosa SDK Release 2026.5.0b6
********************************************

**Furiosa SDK 2026.5.0b6** is the seventh beta release of 2026.5.0.
The changes since :doc:`2026.5.0b5 <release-2026.5.0b5>` are summarized below.


.. _Release2026_5_0b6_AllChanges:

All Changes
-----------

Furiosa-LLM
^^^^^^^^^^^

Model Support
~~~~~~~~~~~~~

* Added support for ``Qwen/Qwen3-ASR-1.7B`` for multilingual speech recognition.
* Added TP2 support for Gemma 4 31B FP8 with a 65,536-token context window.
* Added contributed support for ``K-intelligence/Midm-2.0-Base-Instruct`` and
  ``ricursiveAI/Ripple-65B-Preview-NVFP4``. Ripple support remains experimental,
  and reasoning parsing is unsupported.
* Added contributed vision-language support for
  ``allenai/olmOCR-2-7B-1025-FP8`` and ``google/medgemma-27b-it``.
* Added text embeddings for ``google/embeddinggemma-2`` through
  ``/v1/embeddings``. Image and audio embeddings are unsupported.


Audio Transcription
~~~~~~~~~~~~~~~~~~~

* Added Qwen3-ASR serving through ``POST /v1/audio/transcriptions``, with
  language and context hints and JSON or plain-text responses. Install
  ``furiosa-llm[audio]`` and FFmpeg shared libraries; see
  :ref:`AudioTranscription`.
* Added automatic splitting of long recordings and the
  ``max_completion_tokens`` request parameter to limit output per audio chunk.
  Chunks that reach the limit return the text generated so far.
* Added the ``--max-audio-upload-size-mb`` server option to change the default
  25 MiB upload limit. Streaming, timestamps, and subtitle formats are
  unsupported.


Engine & Performance
~~~~~~~~~~~~~~~~~~~~

* Improved model weight-loading performance and reduced its host-memory
  overhead. In a local GPT-OSS-120B benchmark, model-loading time decreased
  from 22.3 s to 18.1 s (about 19%).

  .. Performance references: https://github.com/furiosa-ai/furiosa-runtime/pull/4720
     https://github.com/furiosa-ai/furiosa-runtime/pull/4720#issuecomment-7156077241
     Main versus PR: mean RawModel load time across 5 and 7 runs, respectively.
     This measures one loading stage, not full server startup or a release-to-release
     comparison. CPU-constrained environments were not evaluated.

* Reduced unnecessary prefill computation by calculating logits only for
  tokens that need sampling or prompt log probabilities.
* Improved prefill efficiency in disaggregated serving with overlap scheduling.
  In a GPT-OSS-20B benchmark with one prefill worker, one decode worker, and
  16 simultaneous requests with 1K-token inputs and prefix caching disabled,
  mean time to first token decreased by 12.2% (1,106 ms to 971 ms).

  .. Performance references: https://github.com/furiosa-ai/furiosa-runtime/pull/4593
     https://github.com/furiosa-ai/furiosa-runtime/pull/4593#issuecomment-7181023902
     Main versus PR; a burst of 16 requests, not a steady request rate.
     The author confirms mean TTFT and reports no single-request improvement.
     This is not an overall beta.5-versus-beta.6 comparison.

* Refactored request lifecycle management across eager and overlap
  scheduling, including generation, pooling, and cancellation.
* Improved Hugging Face model loading with consistent revisions and offline
  cache reuse.


Bug Fixes
~~~~~~~~~

* Fixed automatic device selection to account for the model's tensor,
  pipeline, and data parallelism, avoiding startup failures on partially
  occupied devices.
* Fixed malformed Gemma 4 tool-call arguments, including invalid JSON in
  streamed responses.
* Fixed a scheduler panic during hierarchical KV-cache eviction when the
  host cache is full or write-back is disabled.
* Fixed overlap-scheduler shutdowns caused by sampling errors in
  disaggregated serving; the affected request now fails individually.
* Improved L3-cache backup transfers to prevent failures under heavy backup
  workloads.


FXB & Compiler Tooling
^^^^^^^^^^^^^^^^^^^^^^

* Added experimental compilation of merged decode kernels through
  ``furiosa-llm fxb build --enable-merged-kernels`` for the supported
  Qwen3-30B-A3B and Qwen3.6-27B presets. This option is disabled by default.


Compatibility
^^^^^^^^^^^^^

* Added a load-time compatibility check for generative FXBs. If an existing
  bundle is rejected as incompatible, rebuild it with this runtime.
* Renamed the experimental serving option
  ``--experimental-enable-mega-kernels`` to
  ``--experimental-enable-merged-kernels``, and the Python ``LLM`` argument
  ``enable_mega_kernels`` to ``enable_merged_kernels``.
* Removed the ``--enable-collective-dq`` FXB build option and CDQ-specific
  artifacts. Use the regular model build without this option.
* Prefill/decode disaggregation now rejects experimental aggressive batching.
  Set ``experimental_aggressive_batching=False`` in the scheduler
  configuration to use disaggregated serving.
