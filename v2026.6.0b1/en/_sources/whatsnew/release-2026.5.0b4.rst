.. _Release2026_5_0b4:

********************************************
Furiosa SDK Release 2026.5.0b4
********************************************

**Furiosa SDK 2026.5.0b4** is the fifth beta release of 2026.5.0.
The changes since :doc:`2026.5.0b3 <release-2026.5.0b3>` are summarized below.


.. _Release2026_5_0b4_AllChanges:

All Changes
-----------

Furiosa-LLM
^^^^^^^^^^^

Engine & Performance
~~~~~~~~~~~~~~~~~~~~

* Improved KV-cache allocation for models combining global and sliding-window
  attention, allowing Gemma 4 31B to use its 262,144-token context when enough
  memory is available.
* Improved Gemma 4 31B output throughput by about 21% over beta.3 on four RNGD
  cards with 8K input tokens, 1K output tokens, and 32 concurrent requests.
  Median time to first token decreased from 49.8 s to 9.9 s, while median
  time per output token increased from 45 ms to 60 ms.

  .. Performance references: https://app.notion.com/p/42aaad725ba181fa8feac7bd42595b5d
     https://github.com/furiosa-ai/furiosa-runtime/pull/4556
     E03: beta.3 versus beta.4, 96 requests, 2 paired runs, cache hit rate 0%.
     Reported throughput: 346 to 418 tokens/s; reported paired range +20.3% to
     +21.0%. Do not combine these results with the separate PR-base benchmark.

* Added an explicit startup error when ``--max-model-len`` exceeds the available
  KV-cache capacity, with guidance on the supported length. If the model's
  default length does not fit, serving starts with a warning and a shorter
  context limit.


API & Usability Improvements
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

* Added ``return_prompt_text`` to Chat Completions for inspecting the rendered
  model prompt. Streaming responses include ``prompt_text`` in the first chunk.
* Added support for passing assistant-message reasoning back into chat templates
  for interleaved thinking, using ``reasoning`` or the legacy
  ``reasoning_content`` field where the model's template supports it.
* Improved Solar Open2 35B structured-output prompting by passing non-text
  ``response_format`` settings to its chat template.


Bug Fixes
~~~~~~~~~

* Fixed compact JSON generation with XGrammar when whitespace is disabled,
  including required or named tool calls.
* Fixed reasoning parsing for multi-turn conversations that retain earlier
  reasoning and begin a new thinking block.
* Fixed sampled-token and vision buffer allocation failures under CPU
  contention, including eager scheduling with NPU sampling.
* Fixed excessive buffer retention during NPU profiling.


FXB & Compiler Tooling
^^^^^^^^^^^^^^^^^^^^^^

* Added initial ``fxb build`` support for merged four-layer decode kernels for
  Qwen3-30B-A3B and Qwen3.6-27B. This is a build-only capability: the default
  configurations do not enable it, and execution is not supported in this beta.


Compatibility & Security
^^^^^^^^^^^^^^^^^^^^^^^^

* Allowed ``--experimental-kv-offload-overlap-l2-reload`` with prefill/decode
  disaggregation. Combining this option with speculative decoding remains
  unsupported.
* Raised Python dependency security minimums, including
  ``certifi >= 2026.10.23``, in response to the eMudhra certificate incident and
  dependency advisories. Python 3.10 remains supported with a separate Pillow
  version requirement.
