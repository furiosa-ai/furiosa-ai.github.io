.. _Release2026_5_0b5:

********************************************
Furiosa SDK Release 2026.5.0b5
********************************************

**Furiosa SDK 2026.5.0b5** is the sixth beta release of 2026.5.0.
The changes since :doc:`2026.5.0b4 <release-2026.5.0b4>` are summarized below.


.. _Release2026_5_0b5_AllChanges:

All Changes
-----------

Furiosa-LLM
^^^^^^^^^^^

Engine Core & Performance
~~~~~~~~~~~~~~~~~~~~~~~~~

* Added experimental ReplaySSM decoding for the Qwen3.5 dense model family
  with eager and overlap scheduling, reducing SSM-state memory traffic.
  Enable it with ``--experimental-use-replayssm`` or the Python
  ``SchedulerConfig.replayssm_config`` setting; an FXB with ReplaySSM kernels
  is required, and speculative decoding and mega kernels cannot be combined
  with ReplaySSM.
* Improved Qwen3.6-27B FP8 output throughput by 9.2% over default eager
  scheduling with ReplaySSM and overlap scheduling on two RNGD cards,
  with approximately 1K input tokens, 1K output tokens, and 128 concurrent
  requests. Single-request throughput was 5.1% lower than default eager
  scheduling.

  .. Performance references: https://app.notion.com/p/429aad725ba181e6a63fc708258b14bc
     https://github.com/furiosa-ai/furiosa-runtime/pull/4642
     E16: beta.5 runtime and artifacts, one replica, ReplaySSM buffer 16,
     input length 1K +/- 64 tokens, 3 paired runs. Output throughput was
     1,554 tokens/s for default eager and 1,696 for ReplaySSM with overlap.
     The separate +39.6% comparison uses overlap alone (1,214 tokens/s) as
     its baseline. This is a feature-toggle comparison, not beta.4 versus beta.5.
     Pre-release validation context (a separate benchmark from E16):
     https://furiosa-ai.slack.com/archives/C07SP1PKCL9/p1795591069229639

* Added experimental merged decode-kernel execution for Qwen3 MoE and
  Qwen3.5 FP8 dense models through ``--experimental-enable-mega-kernels``
  and ``enable_mega_kernels=True`` in the Python ``LLM`` API. This requires
  an FXB containing the corresponding kernels and is disabled by default.
* Improved scheduling for linear-attention models by accounting for their
  measured execution costs.
* Reduced GPT-OSS-120B startup time from 97.3 s to 30.2 s (about 69%) in a
  four-card benchmark. Resident host memory after request processing
  decreased from 72 GB to 6.6 GB.

  .. Performance reference: https://github.com/furiosa-ai/furiosa-runtime/pull/4633
     PR comparison; startup is process start to the /health endpoint becoming
     ready. Post-request RSS follows a greedy 256-token generation check.
     Source units are GB; this is not peak RSS or a release-to-release comparison.

* Refactored multimodal generation into a unified execution path and separated
  modality encoders from text decoding.
* Refactored KV-cache allocation and host transfers, and bounded host-memory
  staging for prefill/decode-disaggregated serving.


API & Usability Improvements
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

* Added ``--no-enable-output-refiner`` to disable model-specific output-format
  constraints. Disabling the refiner can reduce overhead for complex tool
  schemas, but may produce malformed reasoning or tool-call output.
* Added ``furiosa_llm_max_pool_usage_percent`` to report the busiest cache pool.
* Added reasoning-token budgets for Solar Open2 35B that follow the requested
  ``reasoning_effort``.


Bug Fixes
~~~~~~~~~

* Fixed Solar Open2 35B tool calling with required or named tool choices by
  preserving the model's expected output format.
* Fixed Qwen XML tool-call parsing that could return objects and other typed
  arguments as strings.
* Fixed Gemma 4 responses containing empty thought-channel markers when
  thinking is disabled.
* Fixed vision-encoder failures caused by invalid position IDs in padded
  image batches.
* Fixed device stalls during hardware timer rollover.
* Improved DMA-failure diagnostics by reporting ``PXI-608`` for data-memory
  and HBM tensor-transfer faults.


Compatibility
^^^^^^^^^^^^^

* Improved inference compatibility with Python 3.10 through 3.14 and migrated
  to ``numpy >= 2, < 3``. Compiling FXBs with TCL requires Python 3.12 or later;
  inference with precompiled FXBs does not require TCL.
* Fixed Gemma 3 image preprocessing with Transformers 5.23.0 while preserving
  compatibility with earlier supported Transformers versions.
* Renamed the Solar Open2 35B reasoning and tool-call parser selection from
  ``solar_open2`` to ``solar_mini4``. Update ``--reasoning-parser`` and
  ``--tool-call-parser`` accordingly.
* Changed cache-usage metrics to exclude evictable cached entries and report
  only pools used by the model. ``furiosa_llm_kv_cache_usage_percent`` now
  reports only global-attention usage; use
  ``furiosa_llm_swa_kv_cache_usage_percent`` and
  ``furiosa_llm_state_cache_usage_percent`` for sliding-window and SSM-state
  usage, respectively.
