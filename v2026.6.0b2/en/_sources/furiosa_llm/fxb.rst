.. _FXB:

****************************************************
Furiosa Executable Bundles (FXB)
****************************************************

A model served by Furiosa-LLM consists of two parts: the model assets in Hugging Face
format and the compiled program that runs those assets on the Furiosa NPU. The model assets
provide the configuration, tokenizer, and weights, while a **Furiosa Executable Bundle
(FXB)** provides the compiled kernels. A runnable deployment needs both parts.

Furiosa-LLM needs an FXB because the code executed on the NPU is compiled ahead of time for
the model architecture and execution configuration. The resulting ``.fxb`` file is a single
archive containing the compiled binaries and the metadata needed to load and run them.

Keeping the compiled program separate from the model assets has several benefits:

* A model can start without compiling kernels on the serving host.
* The FXB can be copied, cached, or published with a model.
* Compatible models can reuse the same FXB when only their weights change.

An FXB does not contain the model weights and does not replace the Hugging Face model
directory. Furiosa-LLM still reads the configuration, tokenizer, and weights from that
directory or repository.

This page explains how Furiosa-LLM selects an FXB, how to build and manage bundles, and how
to reuse them with compatible models.

.. _FXBSelection:

How Furiosa-LLM finds an FXB
============================

You can pass a Hugging Face repository ID to ``furiosa-llm serve`` or the Python ``LLM`` API:

.. code-block:: console

  furiosa-llm serve RedHatAI/gemma-4-31B-it-FP8-block

.. code-block:: python

  from furiosa_llm import LLM

  llm = LLM("RedHatAI/gemma-4-31B-it-FP8-block")

Furiosa-LLM loads the model assets from the specified repository and finds an FXB in this order:

1. **Explicit FXB:** Use the local file specified by ``--fxb`` or ``LLM(..., fxb=...)``.
2. **Model repository:** If no FXB is specified, select a compatible bundle from the
   repository's ``fxb-index.json``, when present.
3. **Local FXB cache:** If the repository has no index, search the cache managed by the
   ``fxb`` CLI for a compatible bundle that fits the devices.
4. **FuriosaAI repositories:** If no cached bundle fits, use the FXB catalog included with
   the SDK release, when available, to find compatible FXBs published by the
   `FuriosaAI organization on Hugging Face <https://huggingface.co/furiosa-ai>`_.
   Download only the selected bundle. The input repository does not need to belong to
   ``furiosa-ai``.

The specified model repository continues to supply the weights, tokenizer, and processor,
even when the FXB comes from another repository. It also remains the default served model name.

Automatic selection prefers the largest tensor parallel (TP) size that fits the devices.
Use ``--tensor-parallel-size`` or ``LLM(..., tensor_parallel_size=...)`` to require a specific TP.
If no usable FXB is found, add a compatible bundle with ``fxb add`` or specify it with ``--fxb``.
An invalid explicit FXB, an index with no usable candidate, or a file or download error stops
initialization instead of continuing to another source.

You can replace the default catalog with ``--fxb-catalog /path/to/fxb-catalog.json`` or
``LLM(..., fxb_catalog="/path/to/fxb-catalog.json")``. This does not change the priority above.
Local model directories use the first three sources; catalog discovery applies only to Hub models.


Using the FXB CLI
=================

To build, download, or manage FXBs yourself, use the ``fxb`` CLI included with Furiosa-LLM.
If you have not installed Furiosa-LLM yet, follow :ref:`InstallingFuriosaLLM`.

Verify that the CLI is available:

.. code-block::

  fxb --help

The ``fxb`` CLI covers the whole FXB lifecycle: building, downloading, caching, compatibility
checking, and inspection. Its local cache also supplies compatible bundles when
``furiosa-llm serve`` receives a model without an FXB index.


.. _BuildingFXB:

Building an FXB for a model
===========================

Prerequisites
-------------

To serve a model with a precompiled FXB, install ``furiosa-llm``.
To build an FXB or preview the build plan, install ``furiosa-llm[build]``
with Python 3.12 or later.

.. code-block:: sh

  python -m pip install 'furiosa-llm[build]'

Building an FXB requires the AArch64 GNU C cross-compiler and target C library headers.
On Debian or Ubuntu, install the required packages with:

.. code-block:: sh

  sudo apt-get update
  sudo apt-get install --no-install-recommends gcc-aarch64-linux-gnu libc6-dev-arm64-cross

.. note::

  Building FXBs is not currently supported on RHEL or other RPM-based distributions.
  The EPEL cross-compiler does not provide the AArch64 glibc userspace sysroot required
  by ``furiosa-tcc``.

Use ``fxb build`` to compile a model into an ``.fxb`` bundle:

.. code-block::

  fxb build Qwen/Qwen3-8B-FP8 qwen3-8b-fp8

The first argument is a Hugging Face model ID or a local path (a path must start with ``.`` or
``/``). The second is the output path; the ``.fxb`` extension is appended automatically when the
path has none, so the command above writes ``qwen3-8b-fp8.fxb``.

Use ``--dry-run`` to print the resolved configuration and bucket plan to standard output.
The preview checks the same dependencies as a full build, including ``furiosa-tcc``.
It does not run the compiler or write an FXB.

.. code-block::

  fxb build Qwen/Qwen3-8B-FP8 qwen3-8b-fp8 --dry-run

Common options:

* ``-tp/--tensor-parallel-size`` — number of PEs per tensor-parallel group (default: the model
  preset).
* ``-pp/--pipeline-parallel-size`` — pipeline-parallel size (default: ``1``).
* ``--max-model-len`` — override the model's maximum context length for bucket selection. This
  shapes what gets compiled into the bundle; ``furiosa-llm serve`` takes an option of the same
  name that only caps admission at serve time (see :ref:`ServeMaxModelLen`).
* ``-O/--optim-level`` — bucket-filtering optimization level: ``O0`` (minimal), ``O1`` (half),
  ``O2`` (quarter), ``O3`` (full, the default).
* ``--convert`` — task override for models with an ambiguous architecture: ``embed`` rewrites
  ``*ForCausalLM`` → ``*Model``; ``score``/``classify`` → ``*ForSequenceClassification``
  (default: ``auto``, i.e. keep the architecture from ``config.json``).

After building, register the bundle in the cache so ``fxb check`` can find it:

.. code-block::

  fxb add ./qwen3-8b-fp8.fxb

For production build recommendations, see :ref:`FXBBestPractices`.

Models runnable with Furiosa-LLM
================================

Furiosa-LLM loads the model assets and the FXB together. The model assets must follow the
Hugging Face Hub directory format and include files such as ``config.json``, tokenizer files,
and model weights. See :ref:`FXBSelection` for the selection order. The following sections
describe explicit bundles, model indexes, and the local cache in more detail.

Every rule also follows ``--enable-moe-w4a8``: with the flag, only a bundle built with
``fxb build --enable-moe-w4a8`` qualifies; without it, only a bundle built without that option.
An explicit ``--fxb`` runs as built without the flag, and fails with the flag unless it was built
with that option.

Specifying an FXB directly
--------------------------

Use ``--fxb`` to select a local bundle with either a Hub model or a local model directory:

.. code-block:: console

  furiosa-llm serve Qwen/Qwen3-8B-FP8 --fxb ./qwen3-8b-fp8.fxb
  furiosa-llm serve ./my-model --fxb ./qwen3-8b-fp8.fxb

The first argument identifies the Hugging Face model repository or local directory from
which Furiosa-LLM loads the configuration, tokenizer, and weights. ``--fxb`` selects only the
compiled bundle. This form is useful for testing a newly built FXB, pinning a specific bundle,
or reusing one FXB with multiple compatible models.

An explicit ``--fxb`` bypasses index selection, cache search, and remote FXB downloads. If you
also specify ``--tensor-parallel-size`` or ``--kv-cache-dtype``, the bundle must match those values.

The Python API provides the same separation:

.. code-block:: python

  from furiosa_llm import LLM

  llm = LLM("Qwen/Qwen3-8B-FP8", fxb="./qwen3-8b-fp8.fxb")

Models with an FXB index
------------------------

FuriosaAI publishes FXB indexes and bundles in its ``furiosa-ai/`` Hub repositories.
When ``--fxb`` is omitted, Furiosa-LLM reads ``fxb-index.json`` from the model directory or Hub
repository. The index records each variant's path relative to the model directory and its
metadata, along with the default variant. Published FXBs, including the default variant,
live directly under ``fxbs/`` without per-variant subdirectories:

.. code-block:: text

  my-model/
    config.json
    tokenizer.json
    model.safetensors
    fxb-index.json
    fxbs/
      my-model-tp32.fxb
      my-model-tp16.fxb

The same index works for both model sources:

.. code-block:: console

  furiosa-llm serve furiosa-ai/Qwen3-8B-FP8
  furiosa-llm serve ./my-model

For a Hub model, Furiosa-LLM downloads only the selected bundle from the same commit as the
model assets. For a local model, it opens the selected file from the model directory.

Use ``--tensor-parallel-size`` or ``--kv-cache-dtype`` to select a bundle with the requested
TP size or KV cache dtype. Automatic selection requires a matching model fingerprint and
FuriosaIR compiler revision, then chooses the largest TP that fits the devices. At that TP,
it prefers the default variant; otherwise, it prefers ``bfloat16`` before ``fp8_e4m3`` when
those dtypes are recorded in the bundle metadata.

An invalid or unsupported index, or an index with no compatible candidate, produces an
error instead of a cache search.

Models without an FXB index
---------------------------

When both ``--fxb`` and ``fxb-index.json`` are absent, Furiosa-LLM searches the local cache
managed by the ``fxb`` CLI. Add a compatible bundle to the cache, then serve either a Hub
model or a local model directory:

.. code-block:: console

  fxb add ./qwen3-8b-fp8.fxb
  furiosa-llm serve Qwen/Qwen3-8B-FP8
  furiosa-llm serve ./my-model

Cached candidates must match the model fingerprint, FuriosaIR compiler revision, and any
requested TP size or KV cache dtype. Furiosa-LLM chooses the largest TP that fits the devices,
then prefers ``bfloat16`` before ``fp8_e4m3``. Candidates with the same TP and dtype follow
the cache's recommendation order.

For local models, specify ``--fxb`` explicitly if no cached bundle fits. Furiosa-LLM does
not scan the model directory for ``.fxb`` files. For the cache workflow, see
:ref:`ServingFromCachedFXB`.

FXB compatibility
=================

FXB compatibility is determined by an **architecture fingerprint**. The fingerprint includes
the model architecture and the ``config.json`` fields that affect kernel generation, such as
hidden dimensions, attention configuration, mixture-of-experts settings, and quantization
format. Model weights themselves are not part of the fingerprint.

As a result, an existing FXB can usually be reused when:

* a model is fine-tuned without changing its kernel-affecting configuration;
* weights are updated while the architecture and fingerprint fields remain the same; or
* another model repository has the same architecture fingerprint.

A new FXB is required when a change affects the compiled kernels. Examples include changing
the architecture, model dimensions, attention or expert configuration, quantization format,
or another fingerprint field. Compatibility matching is strict; a fine-tuned model is not
automatically compatible if its configuration also changes.

Architecture compatibility is not the only deployment constraint. The FXB must also be
suitable for the installed Furiosa software version and the intended tensor-parallel and
context-length configuration. See :ref:`FXBFingerprint` for the exact matching rules and
compatibility limitations.

.. _ServingFromCachedFXB:

Serving a model with a compatible cached FXB
============================================
When a model directory or Hub repository has no ``fxb-index.json``, Furiosa-LLM searches
its local cache for a **fingerprint-compatible** bundle with a matching
FuriosaIR revision and any requested TP size or KV cache dtype
(see :ref:`FXBFingerprint` for how compatibility is determined). This is especially useful
when the model weights are updated, or when you serve a fine-tuned model or a variation of a
supported model: as long as the architecture fingerprint is unchanged, you can reuse an existing
FXB instead of compiling a new one for every weight update or variant. The workflow is:

#. Get a compatible FXB into the cache — either download one from the Hub, or add one you already
   have on disk.
#. Check that the cached bundle is compatible with the model you want to serve.
#. Serve the model using automatic cache selection, or pass a specific cached bundle to ``--fxb``.

The example below loads model assets from the original ``Qwen/Qwen3-8B-FP8`` repository,
which has no FXB index. The compatible FXB comes from ``furiosa-ai/Qwen3-8B-FP8``, where
FuriosaAI publishes the bundles and their index.

Step 1 — Get a compatible FXB into the cache
--------------------------------------------
Download a published bundle from the Hub:

.. code-block::

  fxb download furiosa-ai/Qwen3-8B-FP8

This fetches every ``.fxb`` in the repository, including all variants under ``fxbs/``, into
the cache and prints where each was stored. Restrict the download to a single file with
``--file fxbs/<filename>.fxb``, pick a branch/tag/commit with
``--revision``, and re-fetch a cached bundle with ``--force``.

Alternatively, register an ``.fxb`` you already have on disk — for example one you just built (see
:ref:`BuildingFXB`) or copied from another machine:

.. code-block::

  fxb add ./qwen3-8b-fp8.fxb

``add`` copies the file into the cache and standardizes its name from the bundle's manifest, so a
bare ``out.fxb`` becomes consistent with downloaded bundles.

Step 2 — Check compatibility
----------------------------
First, confirm the bundle landed in the cache with ``fxb cache ls``:

.. code-block::

  fxb cache ls

.. code-block:: text

  REPO ID                  ARCH               SIZE     FuriosaIR           FURIOSA-LLM         FXB FILE
  -----------------------  -----------------  -------  ------------------  ------------------  -----------------------------------
  furiosa-ai/Qwen3-8B-FP8  Qwen3ForCausalLM   4.1 GiB  2026.3.0 (a1b2c3)   2026.3.0 (d4e5f6)   fxbs/Qwen3-8B-FP8-<npu>-<rt>-<ts>.fxb

  1 file(s), 4.1 GiB

A bundle added with ``fxb add`` appears here under the ``local`` repo id. Now confirm it is
compatible with the target model. ``check`` reads the target repository's model configuration and
lists every cached FXB whose fingerprint matches:

.. code-block::

  fxb check Qwen/Qwen3-8B-FP8

.. code-block:: text

  Target: Qwen/Qwen3-8B-FP8  (Qwen3ForCausalLM)
    hidden_size=4096 intermediate_size=12288 num_attention_heads=32 vocab_size=151936 quant_method=fp8

  Compatible cached FXB (1):
       REPO ID                  SIZE       FuriosaIR              FXB FILE
  ---  -----------------------  ---------  ---------------------  -----------------------------------------------
  ✔    furiosa-ai/Qwen3-8B-FP8  4.1 GiB    2026.3.0 (a1b2c3) — match  fxbs/Qwen3-8B-FP8-<npu>-<rt>-<ts>.fxb

  Recommended: /root/.cache/furiosa/llm/fxb/models--furiosa-ai--Qwen3-8B-FP8/snapshots/<sha>/fxbs/Qwen3-8B-FP8-<npu>-<rt>-<ts>.fxb

The bundle marked ``✔`` is the **recommended** one. The ``FuriosaIR`` column is annotated with the
build-match status:

* ``— match`` — the bundle's FuriosaIR (compiler) revision matches your running build.
* ``— stale`` — the bundle is fingerprint-compatible but was built with a *different* FuriosaIR
  revision. Prefer a matching bundle or rebuild it with the installed SDK.

If no compatible bundle is cached, ``check`` prints a message and exits with a non-zero status.

Step 3 — Serve the model
------------------------
Serve the original ``Qwen/Qwen3-8B-FP8`` repository. Furiosa-LLM loads its model assets and
selects a compatible FXB from the cache populated in Step 1:

.. code-block::

  furiosa-llm serve Qwen/Qwen3-8B-FP8

To choose a specific cached bundle, pass its path from ``fxb check`` to ``--fxb``:

.. code-block::

  furiosa-llm serve Qwen/Qwen3-8B-FP8 --fxb /path/from/fxb-check.fxb

The Python API accepts the same path:

.. code-block:: python

  llm = LLM("Qwen/Qwen3-8B-FP8", fxb="/path/from/fxb-check.fxb")

.. note::

  The cache lives at ``~/.cache/furiosa/llm/fxb`` by default
  (``$XDG_CACHE_HOME/furiosa/llm/fxb`` when ``XDG_CACHE_HOME`` is set). Every ``fxb`` cache
  subcommand accepts ``--cache-dir`` to use a different location.

.. tip::

  Some repositories are gated. Authorize the Hugging Face Hub before downloading or checking them,
  the same way as in :ref:`AuthorizingHuggingFaceHub`:

  .. code-block::

    hf auth login --token $HF_TOKEN


.. _FXBCLIReference:

Command reference
=================
Every subcommand that touches the cache accepts ``--cache-dir`` (default:
``~/.cache/furiosa/llm/fxb``).

``fxb build``
-------------
Build an FXB artifact from a model.

.. code-block::

  fxb build <model> <output_path> [options]

* ``model`` — a Hugging Face model id or a local path (a path starts with ``.`` or ``/``).
* ``output_path`` — where to write the ``.fxb`` (``.fxb`` appended when missing).
* ``-tp/--tensor-parallel-size N`` — PEs per tensor-parallel group (default: model preset).
* ``-pp/--pipeline-parallel-size N`` — pipeline-parallel size (default: ``1``).
* ``--max-model-len N`` — maximum context length used for bucket filtering.
* ``--kv-cache-dtype {auto,bfloat16,fp8,fp8_e4m3}`` selects the build's KV cache dtype
  (default: ``auto``). Automatic selection tries registered bfloat16 builds, then fp8_e4m3
  builds. ``fp8`` is an alias for ``fp8_e4m3``. An explicit dtype requires a matching build.
* ``-O/--optim-level {O0,O1,O2,O3}`` — bucket-filtering level (default: ``O3``).
* ``--convert {auto,embed,score,classify}`` — task override (default: ``auto``).
* ``--dry-run`` — resolve config and buckets and print the build summary without compiling.
* ``--build-report`` — print a compilation timing report after the build, listing the stage1
  dependency compiles and the kernel compiles.
* ``--slow-kernel-threshold DURATION`` — log running compiles exceeding this duration every
  five seconds, with their labels (``<kernel>/<bucket>`` for a kernel compile, the dependency
  name for a stage1 dependency compile) and elapsed times, longest-running first. Accepts a
  non-negative integer in seconds or with an ``s``, ``m``, or ``h`` suffix (default: ``15m``;
  ``0`` disables slow-kernel reporting).
* ``--concurrency N`` — maximum ``furiosa-tcc`` processes to run in parallel, in both phases:
  the stage1 dependency compiles and the kernel compiles (default: ``1``).
* ``--dump-tc DIR`` — dump the generated TC/DSL files to ``DIR`` for debugging. Each kernel is
  written to ``DIR/<kernel>__<bucket-hash>.tc`` holding its script (if any), preceded by the
  ``# kernel_type:`` and ``# buckets:`` header lines. ``<bucket-hash>`` is the same
  ``bucket_hash`` component the kernel's EDF filename carries, so a dumped ``.tc`` and the EDF it
  compiles to are named for the same bucket set.

  Each kernel's ``.tc`` additionally carries either one ``# link: deps/<file>`` line per stage1
  dependency (a composed megakernel, linked against each dependency's compiled IR), or one
  ``# bypass: deps/<file>`` line and no script body (the kernel's own stage1 dependency is
  compiled on its own, with no ``--link``). Either way, each distinct stage1 dependency is
  written once to ``DIR/deps/NNN_<root>.tc``, preceded by a ``# stage1 dependency: <name>`` line
  and one ``# required by: <kernel>/<bucket>`` line per requester.

  Reproducing a linked kernel by hand is two commands — compile the dependency, then link it in
  with one ``--link IR`` per ``# link:`` line:

  .. code-block::

    furiosa-tcc --target-npu renegade-8pe --target-ir pcg --output dep.pcg DIR/deps/NNN_<root>.tc
    furiosa-tcc --target-npu renegade-8pe --link dep.pcg \
        --output kernel.edf DIR/<kernel>__<bucket-hash>.tc

  Reproducing a bypassed kernel is also two commands — compile its ``# bypass:`` dependency to a
  stage1 IR, then lower that IR on its own (no ``--link``):

  .. code-block::

    furiosa-tcc --target-npu renegade-8pe --target-ir pcg --output dep.pcg DIR/deps/NNN_<root>.tc
    furiosa-tcc --target-npu renegade-8pe --output kernel.edf dep.pcg

  The dumped dependency files carry header lines the build's own inputs do not, so a repro's
  stage1 dependency compile run against the build's compiler cache directory writes its own entry
  rather than reusing the build's. A linked kernel file compiled without its ``--link`` inputs
  fails on the unresolved ``extern`` (``Compilation failed: DFG contains unresolved Stub
  operators``).
* ``--compiler-cache-dir DIR`` — override the compiler cache directory (default:
  ``~/.cache/furiosa/compiler``).
* ``--no-compiler-cache`` — compile every kernel fresh and write no cache.

Advanced options (leave unset unless you know you need them):

* ``--no-fast-fail`` — keep running the remaining compiles of the current phase after a
  compilation failure. A failed dependency phase stops the build before any kernel EDF compile
  either way.
* ``--skip-bucket-validation`` — skip the prefill/decode attention-size check (bring-up only).
* ``--enable-merged-kernels`` — experimentally compile merged decode kernels from the model bucket
  preset. Disabled by default.
* ``--enable-moe-w4a8`` — build the MXFP4 MoE prefill kernels with FP8 activations
  (gpt-oss-120b only). Serve the bundle with ``furiosa-llm serve --enable-moe-w4a8``.
* ``--tokenwise-buckets 1,2,4,8`` / ``--attention-buckets '(1,128,128),(1,1024,1)'`` — override the bucket plan.

Compiler cache
~~~~~~~~~~~~~~

A stage1 dependency compile the build spawns caches its result under ``<dir>/<key>/``, keyed on
the dependency's source text, the target IR, the target NPU and the compiler revision. A
kernel's EDF compile is not cached in this version (a later one may cache it): a composed
megakernel links caller-supplied IR and a bypassed kernel lowers its own stage1 IR
on its own, and both run fresh every build, so only the stage1 dependency compiles produce
entries.

The entries live directly under ``<dir>``, so ``rm -rf <dir>`` clears everything. Nothing
evicts. ``--no-compiler-cache`` (or no directory) persists nothing, while the build still hands
each dependency's IR to the kernel compiles through its per-build temporary directory.

A compile failure is cached too, with the exception of ``CommandErr`` and ``PanicErr``, which are
not cacheable and so always recompile. After fixing an environment-caused failure, the affected
entries must be deleted before rebuilding.

On success (non-dry-run) it prints ``Artifact Build Completed``.

Slow-kernel reporting is enabled by default, including in FXB build CI. Elapsed
compilation time excludes time spent waiting for a concurrency slot. Each update
adds new log lines instead of rewriting terminal output, making slow kernels
visible in CI logs while the build is running. Reporting does not stop or time
out a compilation. FXB build CI uses the CLI default without additional configuration.

To investigate shorter stalls, lower the threshold:

.. code-block::

  fxb build Qwen/Qwen3-8B-FP8 qwen3-8b-fp8 \
      --concurrency 8 --slow-kernel-threshold 2m

``fxb download``
----------------
Download an FXB bundle from a Hugging Face repository into the cache.

.. code-block::

  fxb download <repo_id> [--file F] [--revision R] [--force] [--cache-dir D]

* ``repo_id`` — the Hugging Face repository id.
* ``--file F`` — restrict the download to a single ``.fxb`` by its exact repository-relative
  path, such as ``fxbs/my-model-tp16.fxb``.
* ``--revision R`` — repository revision (branch, tag, or commit).
* ``--force`` — re-download even if the bundle is already cached.

Without ``--file``, this command downloads all variants. It does not select a variant using
the repository's default or TP size.

``fxb add``
-----------
Add local ``.fxb`` files to the cache. Like ``download``, it fills the cache — from files on disk
rather than from the Hub. The stored filename is standardized from each bundle's manifest, and the
files are copied (the originals are left in place). Multiple paths are accepted, so a shell glob such
as ``fxb add *.fxb`` adds every matching bundle; an invalid bundle is reported without aborting the
rest, and the command exits non-zero if any failed.

.. code-block::

  fxb add <path>... [--cache-dir D]

``fxb check``
-------------
Find cached FXBs compatible with a Hugging Face repository's model config (see
:ref:`FXBFingerprint` for how compatibility is determined).

.. code-block::

  fxb check <repo_id> [--cache-dir D]

Prints the target fingerprint, a table of compatible cached bundles (recommended one marked ``✔``,
with each bundle's FuriosaIR revision annotated ``— match`` or ``— stale``), and the recommended
path. Exits with a non-zero status when no compatible bundle is cached.

``check`` compares model fingerprints and reports compiler compatibility for all cached
variants. Its recommendation does not consider the repository's default variant, TP size,
or available devices. Serving selects the largest compatible TP that fits the devices,
using the model's FXB index when present or the local cache otherwise.

``fxb cache``
-------------
Inspect and prune what is already cached. Adding to the cache lives at the top level
(``fxb download`` / ``fxb add``); ``fxb cache`` is purely the inventory-management group, with the
subcommands ``ls``, ``rm``, and ``prune``.

``fxb cache ls``
----------------
List cached FXB bundles.

.. code-block::

  fxb cache ls [-q/--quiet] [--cache-dir D]

* ``-q/--quiet`` — print only the ``.fxb`` paths (useful for scripting).

.. code-block:: text

  REPO ID                  ARCH               SIZE     FuriosaIR           FURIOSA-LLM         FXB FILE
  -----------------------  -----------------  -------  ------------------  ------------------  -----------------------------------
  furiosa-ai/Qwen3-8B-FP8  Qwen3ForCausalLM   4.1 GiB  2026.3.0 (a1b2c3)   2026.3.0 (d4e5f6)   fxbs/Qwen3-8B-FP8-<npu>-<rt>-<ts>.fxb

  1 file(s), 4.1 GiB

``fxb cache rm``
----------------
Remove cached FXB bundles. Requires at least one selector (a repo id or ``.fxb`` filename) or
``--all``. Without ``-y/--yes`` it shows what will be removed and prompts for confirmation.

.. code-block::

  fxb cache rm [<selector>...] [--all] [--dry-run] [-y/--yes] [--cache-dir D]

* ``selectors`` — repo ids or repository-relative ``.fxb`` paths to remove. Use the full path
  shown by ``fxb cache ls``, such as ``fxbs/my-model-tp16.fxb``.
* ``--all`` — remove everything in the cache.
* ``--dry-run`` — show what would be removed without deleting anything.
* ``-y/--yes`` — do not prompt for confirmation (required when stdin is not interactive).

``fxb cache prune``
-------------------
Remove cached bundles by FuriosaIR version. By default it removes bundles that are *stale* for the
running build: those whose FuriosaIR (compiler) revision does not match the running build, or whose
revision is unknown. With ``--older-than`` it
instead removes bundles whose FuriosaIR version is below a given semantic version. Like ``rm``, it
previews and prompts unless ``-y/--yes`` is given.

.. code-block::

  fxb cache prune [--older-than IR_VERSION] [--dry-run] [-y/--yes] [--cache-dir D]

* ``--older-than IR_VERSION`` — remove bundles whose FuriosaIR version is older than ``IR_VERSION``,
  e.g. ``2026.3.0``, ``<2026.3.0``, or ``<=2026.2.0`` (a bare version means ``<``). Bundles with no
  recorded FuriosaIR version are kept. When omitted, prune targets the running build's stale bundles.
* ``--dry-run`` — show what would be removed without deleting anything.
* ``-y/--yes`` — do not prompt for confirmation (required when stdin is not interactive).

``fxb show``
------------
Show bundle metadata: general info (format version, UUID, ``created_at``, tool versions), the model
fingerprint, the parallel configuration, and the kernel/bucket summary (each kernel with the
per-category bucket counts it requires).

.. code-block::

  fxb show <path>

``path`` may be an ``.fxb`` file or an extracted artifact directory.

.. code-block:: text

  ──────────────────────────────────────────────────────────────────────────
  FXB Bundle — qwen3-8b-fp8.fxb
  ──────────────────────────────────────────────────────────────────────────

  ── General ──────────────────────────────────────────────────────────────
    - format_version       3
    - uuid                 fd0348f5-6361-4586-8013-4d4ba4f70171
    - created_at           2026-06-16T19:49:52.720726644+00:00
    - furiosa_llm          2026.3.0-dev (7a9d13150)
    - furiosa_compiler     0.11.0-dev (795da8b53a)

  ── Model ────────────────────────────────────────────────────────────────
    - architecture         Qwen3ForCausalLM
    - hub_repo_id          Qwen/Qwen3-8B-FP8
    - hidden_size          4096
    - intermediate_size    12288
    - num_attention_heads  32
    - vocab_size           151936
    - num_key_value_heads  8
    - head_dim             128
    - quant_method         fp8

  ── Parallelism ──────────────────────────────────────────────────────────
    - tensor_parallel_size 8
    - pipeline_parallel_size 1

  ── Kernels (151 entries, 4 kernels) ─────────────────────────────────────
    - mid_tokenwise                    {"tokenwise":1}
    - first_tokenwise                  {"tokenwise":1}
    - last_tokenwise                   {"tokenwise":1}
    - full_attention                   {"attention":1}

  ── Buckets (133) ────────────────────────────────────────────────────────
    - tokenwise            [1, 4, 8, 16, 32, 64, 128, 256, 1024]
    - prefill (7):
        - batch=1    attn=128      input_ids=128
        ...

``fxb inspect``
---------------
Inspect the per-kernel input/output signatures recorded in the bundle. For each kernel and bucket,
it prints the size, shape, and dtype of every input and output tensor.

.. code-block::

  fxb inspect <path>

``path`` may be an ``.fxb`` file or an extracted artifact directory. The output lists one block per
kernel/bucket; the excerpt below shows the first entry:

.. code-block:: text

  first_tokenwise ({"tokenwise":[1]}):
    Inputs:
      [0] size=4         shape=[Broadcast=1]|[0_1=1:1]  dtype=raw_i32
      [1] size=4         shape=[Broadcast=1]|[0_1=1:1]  dtype=raw_i32
      [2] size=16777216  shape=[Broadcast=1]|[0_1=8192:1024, 1_1=1:1024, 2_1=8:128, 3_1=128:1]  dtype=bf16
      [3] size=16777216  shape=[Broadcast=1]|[0_1=8192:1024, 1_1=1:1024, 2_1=8:128, 3_1=128:1]  dtype=bf16
      [4] size=4         shape=[Broadcast=1]|[0_1=1:1, 1_1=1:1]  dtype=raw_i32
      [5] size=1244659712  shape=[Broadcast=1]|[0_1=151936:4096, 1_1=4096:1]  dtype=bf16
      ...
    Outputs:
      [0] size=8192      shape=[Broadcast=1]|[0_1=1:4096, 1_1=4096:1]  dtype=bf16
      [1] size=8192      shape=[Broadcast=1]|[0_1=1:4096, 1_1=4096:1]  dtype=bf16


.. _FXBFingerprint:

Fingerprint and Compatibility
=============================
The key property of an FXB is its **architecture fingerprint** — the value Furiosa-LLM uses to
decide whether a bundle is compatible with a given model. The manifest records the model's
architecture and the configuration fields that determine the compiled kernels, and a bundle is
considered compatible with a model when their fingerprints match. A single FXB is therefore
reusable across *any* Hugging Face model that shares the same fingerprint, not just the one it was
built from — which is what makes it possible to serve a model whose own repository ships no ``.fxb``
by passing a compatible bundle from your local cache to ``--fxb``.

The fingerprint is built from the model architecture plus the ``config.json`` fields that affect
kernel generation — the dimensions, attention and mixture-of-experts settings, and quantization
that **furiosa-kernels reads at build time**. Representative examples are ``hidden_size``,
``num_attention_heads``, ``sliding_window``, the expert counts for MoE models, and the quantization
``format``. Two repositories that differ in any of these compile to different kernels and must not
share an FXB; fields used only at load time are not part of the fingerprint.

Matching is **strict**: two models are compatible only if their architecture and all
fingerprint fields are equal. Use ``fxb check`` to verify a match before reusing a bundle.

.. _FXBBestPractices:

Best Practices
==============
``fxb build`` trades build time against the runtime coverage and performance of the resulting
bundle. The right options depend on what you are building for. The scenarios below cover the common
cases; FuriosaAI's own per-model production configurations live in the build matrix at
``.github/fxb-artifacts.yaml``.

Quick test build
----------------
When you just want a runnable bundle as fast as possible — bring-up, a smoke test, or checking that
a model compiles at all — minimize the number of kernels that get compiled and parallelize the
build:

* ``-O O0`` — the minimal bucket set, so far fewer kernels are compiled. This is the single biggest
  lever on build time.
* ``--max-model-len`` — cap the context length to something small so fewer and smaller buckets are
  generated.
* ``--concurrency`` — raise above the default of ``1`` to compile kernels in parallel and use the
  available cores on the build host.
* ``--dry-run`` — resolve the config and bucket plan and print the build summary *without*
  compiling, so you can confirm the plan before spending any compile time.

.. code-block::

  # Preview the plan first, then build a minimal bundle quickly
  fxb build Qwen/Qwen3-8B-FP8 qwen3-8b-test.fxb --max-model-len 4096 --dry-run
  fxb build Qwen/Qwen3-8B-FP8 qwen3-8b-test.fxb -O O0 --max-model-len 4096 --concurrency 8

A bundle built with ``-O O0`` runs, but it only covers a minimal set of buckets; expect reduced
performance and coverage compared with a full build. Do not serve it in production.

Production build
----------------
For the bundle you actually serve, favor full bucket coverage and a configuration that matches the
deployment, accepting a longer build:

* ``-O O3`` — the full bucket set (this is the default; set it explicitly to make the intent clear).
* ``-tp/--tensor-parallel-size`` — match the serving topology (8 PEs per card — e.g. ``8`` for a
  single card, ``32`` for four).
* ``--max-model-len`` — set to the maximum context length you actually serve, so buckets are sized
  for the real workload rather than over-built.
* ``--concurrency`` — set high to saturate the build host and shorten the (longer) full build.
* ``--build-report`` — print per-kernel compilation timing to spot unexpectedly slow kernels.

.. code-block::

  fxb build openai/gpt-oss-120b gpt-oss-120b.fxb \
      -O O3 -tp 32 --max-model-len 32768 --concurrency 24 --build-report

Deployment topology
-------------------

**Tensor parallelism is fixed at build time**, while **pipeline and data parallelism are set when
you serve.** A bundle's ``-tp/--tensor-parallel-size`` shapes the compiled kernels (each kernel is
sharded for that tensor-parallel degree), so it is part of the FXB and cannot be changed
afterward — build with the ``-tp`` you intend to deploy. Pipeline and data parallelism, by
contrast, replicate and stage the already-compiled bundle across more PEs without recompiling, so
they are chosen at ``furiosa-llm serve`` time via ``-pp/--pipeline-parallel-size`` and
``-dp/--data-parallel-size``:

.. code-block::

  # Built once for tensor-parallel size 8; deployed with pipeline and data parallelism
  furiosa-llm serve Qwen/Qwen3-8B-FP8 --fxb ./qwen3-8b-fp8.fxb -pp 2 -dp 4
