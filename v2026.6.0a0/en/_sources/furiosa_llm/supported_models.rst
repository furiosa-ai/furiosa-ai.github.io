.. _SupportedModels:
.. _FuriosaLLMModels:

**********************************
Supported Models
**********************************

Furiosa-LLM supports models saved by open-source libraries such as Hugging Face
Transformers and Sentence Transformers. You can load models with the architectures
listed below from local directories or Hugging Face Hub repositories.

To run a supported model on RNGD, pass its Hugging Face repository ID directly
to ``furiosa-llm serve <model-id>``. You can use repositories from any publisher,
including fine-tuned models with a compatible configuration.

Furiosa-LLM runs models using compiled NPU kernels packaged in
**Furiosa Executable Bundles (FXBs)**. FuriosaAI publishes these bundles in its
public `Hugging Face repositories <https://huggingface.co/furiosa-ai>`_. When you
provide a model's Hub ID, Furiosa-LLM uses the model's architecture and
hyperparameters to find a compatible FXB. The model assets, including
weights and tokenizer, come from the repository you specify. See
:ref:`FXBSelection` to learn how Furiosa-LLM finds and selects a bundle.

You can also compile and run other models that use a supported architecture,
even when their hyperparameters differ. For example, a model with a different
number of layers, ``hidden_size``, or ``max_position_embeddings`` needs an FXB
compiled for that configuration. Compilation produces a single ``.fxb`` file
containing the compiled kernels, which you can distribute and deploy alongside
the model weights. See :ref:`FXB` to learn how these bundles work.

The architecture names in the tables below link to guides covering how to
launch each model, which options it needs, and how to use features such as
reasoning, tool calling, and multimodal input, with example requests. Each guide
also notes the quantization and parallelism strategy for reference. Individual
repository-level model cards live on the Hugging Face Hub.

Generative Models
=================

These architectures generate text from the input types listed below.
Rows in each architecture table are sorted lexicographically by architecture name.
See :ref:`VisionLanguageModels` for a guide on launching a VL server
and sending image or video inputs over the OpenAI-compatible Chat Completions API.
See :ref:`AudioTranscription` for audio uploads and transcription options.

.. list-table::
   :align: center
   :class: model-architectures-table
   :header-rows: 1
   :widths: 26 28 12 34

   * - Model Name
     - Architecture
     - Input
     - Example Hugging Face Models
   * - :doc:`EXAONE 4.0 <models/exaone-4.0>`
     - ``Exaone4ForCausalLM``
     - Text
     - ``LGAI-EXAONE/EXAONE-4.0-32B-FP8``, ``LGAI-EXAONE/EXAONE-4.0-32B``
   * - :doc:`EXAONE 4.5 <models/exaone-4.5>`
     - ``Exaone4_5_ForConditionalGeneration``
     - Text, Image
     - ``LGAI-EXAONE/EXAONE-4.5-33B-FP8``
   * - :doc:`K-EXAONE <models/k-exaone>`
     - ``ExaoneMoEForCausalLM``
     - Text
     - ``LGAI-EXAONE/K-EXAONE-236B-A23B``
   * - :doc:`Gemma 3 <models/gemma-3>`
     - ``Gemma3ForConditionalGeneration``
     - Text, Image
     - ``google/medgemma-4b-it``, ``google/medgemma-27b-it``
   * - :doc:`Gemma 4 <models/gemma-4>`
     - ``Gemma4ForConditionalGeneration``
     - Text, Image
     - ``RedHatAI/gemma-4-31B-it-FP8-block``
   * - :doc:`GPT-OSS <models/gpt-oss>`
     - ``GptOssForCausalLM``
     - Text
     - ``openai/gpt-oss-20b``, ``openai/gpt-oss-120b``
   * - :doc:`LFM2.5 <models/lfm2.5>`
     - ``Lfm2MoeForCausalLM``
     - Text
     - ``LiquidAI/LFM2.5-24B-A2B-FP8``
   * - :doc:`Llama 3.1 / Mi:dm 2.0 <models/llama-3.1>`, :doc:`Llama 3.3 <models/llama-3.3>`
     - ``LlamaForCausalLM``
     - Text
     - ``RedHatAI/Meta-Llama-3.1-8B-Instruct-FP8-dynamic``, ``RedHatAI/Llama-3.3-70B-Instruct-FP8-dynamic``, ``K-intelligence/Midm-2.0-Base-Instruct``
   * - :doc:`Mistral NeMo <models/mistral-nemo>`
     - ``MistralForCausalLM``
     - Text
     - ``RedHatAI/Mistral-Nemo-Instruct-2407-FP8``
   * - :doc:`Qwen 2.5 VL <models/qwen2.5-vl>`
     - ``Qwen2_5_VLForConditionalGeneration``
     - Text, Image
     - ``allenai/olmOCR-2-7B-1025-FP8``
   * - :doc:`Qwen3-ASR <models/qwen3-asr>`
     - ``Qwen3ASRForConditionalGeneration``
     - Audio
     - ``Qwen/Qwen3-ASR-1.7B``
   * - :doc:`Qwen 3 <models/qwen3>`
     - ``Qwen3ForCausalLM``
     - Text
     - ``Qwen/Qwen3-4B-FP8``, ``Qwen/Qwen3-8B``, ``Qwen/Qwen3-32B``, ``Qwen/Qwen3-32B-FP8``
   * - :doc:`Qwen 3 MoE <models/qwen3-moe>`
     - ``Qwen3MoeForCausalLM``
     - Text
     - ``Qwen/Qwen3-30B-A3B-Instruct-2507``
   * - :doc:`Qwen 3 VL <models/qwen3-vl>`
     - ``Qwen3VLForConditionalGeneration``
     - Text, Image, Video
     - ``Qwen/Qwen3-VL-32B-Instruct``, ``Qwen/Qwen3-VL-2B-Instruct``
   * - :doc:`Qwen 3.5 / 3.6 / 3.8 (dense) <models/qwen3.5>`
     - ``Qwen3_5ForConditionalGeneration``
     - Text, Image, Video
     - ``Qwen/Qwen3.5-0.8B``, ``Qwen/Qwen3.6-27B-FP8``, ``Qwen/Qwen3.8-27B-FP8``
   * - :doc:`Qwen 3.5 / 3.6 (MoE) <models/qwen3.5>`
     - ``Qwen3_5MoeForConditionalGeneration``
     - Text, Image, Video
     - ``Qwen/Qwen3.6-35B-A3B-FP8``, ``furiosa-ai/Infinity-Parser2-Pro-FP8``
   * - :doc:`Ricursive <models/ricursive>`
     - ``RicursiveForCausalLM``
     - Text
     - ``ricursiveAI/Ripple-65B-Preview-NVFP4``
   * - :doc:`Solar Mini 4 <models/solar-mini4>`
     - ``SolarOpen2ForCausalLM``
     - Text
     - Solar Mini 4
   * - :doc:`Solar Open <models/solar-open>`
     - ``SolarOpenForCausalLM``
     - Text
     - ``upstage/Solar-Open-100B``

Pooling Models
================================

Embedding Models
----------------

.. list-table::
   :align: center
   :class: model-architectures-table pooling-models-table
   :header-rows: 1
   :widths: 26 28 10 36

   * - Model Name
     - Architecture
     - Input
     - HF Models
   * - :doc:`EmbeddingGemma-2 <models/embeddinggemma-2>`
     - ``EmbeddingGemma2Model``
     - Text
     - ``google/embeddinggemma-2``
   * - :doc:`E5-Mistral <models/e5-mistral>`
     - ``MistralModel``
     - Text
     - ``intfloat/e5-mistral-7b-instruct``
   * - :doc:`Harrier OSS v1 <models/harrier-oss-v1>`
     - ``Qwen3Model``
     - Text
     - ``microsoft/harrier-oss-v1-0.6b``
   * - :doc:`Qwen 3 Embedding <models/qwen3-embedding>`
     - ``Qwen3Model``
     - Text
     - ``Qwen/Qwen3-Embedding-8B``, ``Qwen/Qwen3-Embedding-4B``
   * - :doc:`BGE-M3 <models/bge-m3>`
     - ``XLMRobertaModel``
     - Text
     - ``furiosa-ai/bge-m3``

Cross-Encoder Models
--------------------

.. list-table::
   :align: center
   :class: model-architectures-table pooling-models-table
   :header-rows: 1
   :widths: 26 27 8 23 16

   * - Model Name
     - Architecture
     - Input
     - HF Models
     - Score Template
   * - :doc:`Qwen 3 Reranker <models/qwen3-reranker>`
     - ``Qwen3ForSequenceClassification``
     - Text
     - ``Qwen/Qwen3-Reranker-8B``, ``Qwen/Qwen3-Reranker-4B``
     - Built-in Qwen3-Reranker template
   * - :doc:`BGE Reranker v2 M3 <models/bge-reranker-v2-m3>`
     - ``XLMRobertaForSequenceClassification``
     - Text
     - ``BAAI/bge-reranker-v2-m3``
     - N/A

Status of Models
================

You can compile and run the architectures listed above on RNGD yourself. The table below
records validation progress across three checks: does the model run (**Function**), does
it produce correct results (**Correctness**), and has its performance been tuned
(**Performance**)? Contributed models have contributor-run validation and do not receive
the same ongoing runtime CI coverage as core models.

The status of each check uses the following scale:

.. list-table::
   :align: center
   :header-rows: 1
   :widths: 130 370

   * - Status
     - Meaning
   * - ✅ Passed
     - Verified and working as expected.
   * - 🟡 Experimental
     - Works, but not yet fully validated or tuned.
   * - ⛔️ Unplanned
     - Not planned for this model.

.. list-table::
   :align: center
   :header-rows: 1
   :widths: 320 130 90 110 120

   * - Model
     - Type
     - Function
     - Correctness
     - Performance
   * - `bge-m3 <https://huggingface.co/furiosa-ai/bge-m3>`_
     - Embedding
     - ✅
     - ✅
     - 🟡
   * - `e5-mistral-7b-instruct <https://huggingface.co/intfloat/e5-mistral-7b-instruct>`_
     - Embedding
     - ✅
     - ✅
     - 🟡
   * - `embeddinggemma-2 <https://huggingface.co/google/embeddinggemma-2>`_
     - Embedding
     - ✅
     - ✅
     - 🟡
   * - `EXAONE-4.0-32B-FP8 <https://huggingface.co/LGAI-EXAONE/EXAONE-4.0-32B-FP8>`_
     - Text
     - ✅
     - ✅
     - ✅
   * - `EXAONE-4.5-33B-FP8 <https://huggingface.co/LGAI-EXAONE/EXAONE-4.5-33B-FP8>`_
     - Multimodal
     - ✅
     - ✅
     - 🟡
   * - `gemma-4-31B-it-FP8-block <https://huggingface.co/RedHatAI/gemma-4-31B-it-FP8-block>`_
     - Multimodal
     - ✅
     - ✅
     - 🟡
   * - `Infinity-Parser2-Pro-FP8 <https://huggingface.co/furiosa-ai/Infinity-Parser2-Pro-FP8>`_
     - Multimodal (MoE)
     - ✅
     - ✅
     - 🟡
   * - `K-EXAONE-236B-A23B-NVFP4A16 <https://huggingface.co/furiosa-ai/K-EXAONE-236B-A23B-NVFP4A16>`_
     - Text (MoE)
     - ✅
     - ✅
     - 🟡
   * - `LFM2.5-24B-A2B-FP8 <https://huggingface.co/LiquidAI/LFM2.5-24B-A2B-FP8>`_
     - Text (MoE)
     - ✅
     - ✅
     - 🟡
   * - `medgemma-27b-it <https://huggingface.co/google/medgemma-27b-it>`_
     - Multimodal
     - ✅
     - ✅
     - 🟡
   * - `medgemma-4b-it <https://huggingface.co/google/medgemma-4b-it>`_
     - Multimodal
     - ✅
     - ✅
     - 🟡
   * - `Meta-Llama-3.1-8B-Instruct-FP8-dynamic <https://huggingface.co/RedHatAI/Meta-Llama-3.1-8B-Instruct-FP8-dynamic>`_
     - Text
     - ✅
     - ✅
     - ✅
   * - `Llama-3.3-70B-Instruct-FP8-dynamic <https://huggingface.co/RedHatAI/Llama-3.3-70B-Instruct-FP8-dynamic>`_
     - Text
     - ✅
     - ✅
     - ✅
   * - `Midm-2.0-Base-Instruct <https://huggingface.co/K-intelligence/Midm-2.0-Base-Instruct>`_
     - Text
     - ✅
     - ✅
     - 🟡
   * - `Mistral-Nemo-Instruct-2407-FP8 <https://huggingface.co/RedHatAI/Mistral-Nemo-Instruct-2407-FP8>`_
     - Text
     - ✅
     - ✅
     - ✅
   * - `olmOCR-2-7B-1025-FP8 <https://huggingface.co/allenai/olmOCR-2-7B-1025-FP8>`_
     - Multimodal
     - ✅
     - ✅
     - 🟡
   * - `Qwen3-30B-A3B-FP8 <https://huggingface.co/Qwen/Qwen3-30B-A3B-FP8>`_
     - Text (MoE)
     - ✅
     - ✅
     - ✅
   * - `Qwen3-30B-A3B-Instruct-2507-FP8 <https://huggingface.co/Qwen/Qwen3-30B-A3B-Instruct-2507-FP8>`_
     - Text (MoE)
     - ✅
     - ✅
     - ✅
   * - `Qwen3-30B-A3B-Thinking-2507-FP8 <https://huggingface.co/Qwen/Qwen3-30B-A3B-Thinking-2507-FP8>`_
     - Text (MoE)
     - ✅
     - ✅
     - ✅
   * - `Qwen3-32B-FP8 <https://huggingface.co/Qwen/Qwen3-32B-FP8>`_
     - Text
     - ✅
     - ✅
     - ✅
   * - `Qwen3-4B-FP8 <https://huggingface.co/Qwen/Qwen3-4B-FP8>`_
     - Text
     - ✅
     - ✅
     - ✅
   * - `Qwen3-8B-FP8 <https://huggingface.co/Qwen/Qwen3-8B-FP8>`_
     - Text
     - ✅
     - ✅
     - ✅
   * - `Qwen3-ASR-1.7B <https://huggingface.co/Qwen/Qwen3-ASR-1.7B>`_
     - Audio
     - ✅
     - ✅
     - 🟡
   * - `Qwen3-Coder-30B-A3B-Instruct-FP8 <https://huggingface.co/Qwen/Qwen3-Coder-30B-A3B-Instruct-FP8>`_
     - Text (MoE)
     - ✅
     - ✅
     - ✅
   * - `Qwen3-Embedding-0.6B <https://huggingface.co/Qwen/Qwen3-Embedding-0.6B>`_
     - Embedding
     - ✅
     - ✅
     - 🟡
   * - `Qwen3-Embedding-4B <https://huggingface.co/Qwen/Qwen3-Embedding-4B>`_
     - Embedding
     - ✅
     - ✅
     - 🟡
   * - `Qwen3-Embedding-8B <https://huggingface.co/Qwen/Qwen3-Embedding-8B>`_
     - Embedding
     - ✅
     - ✅
     - 🟡
   * - `Qwen3-Reranker-0.6B <https://huggingface.co/Qwen/Qwen3-Reranker-0.6B>`_
     - Reranking
     - ✅
     - ✅
     - 🟡
   * - `Qwen3-Reranker-4B <https://huggingface.co/Qwen/Qwen3-Reranker-4B>`_
     - Reranking
     - ✅
     - ✅
     - 🟡
   * - `Qwen3-Reranker-8B <https://huggingface.co/Qwen/Qwen3-Reranker-8B>`_
     - Reranking
     - ✅
     - ✅
     - 🟡
   * - `Qwen3-VL-2B-Instruct <https://huggingface.co/Qwen/Qwen3-VL-2B-Instruct>`_
     - Multimodal
     - ✅
     - ✅
     - 🟡
   * - `Qwen3-VL-32B-Instruct <https://huggingface.co/Qwen/Qwen3-VL-32B-Instruct>`_
     - Multimodal
     - ✅
     - ✅
     - ✅
   * - `Qwen3-VL-4B-Instruct <https://huggingface.co/Qwen/Qwen3-VL-4B-Instruct>`_
     - Multimodal
     - ✅
     - ✅
     - 🟡
   * - `Qwen3.5-0.8B <https://huggingface.co/Qwen/Qwen3.5-0.8B>`_
     - Multimodal
     - ✅
     - ✅
     - 🟡
   * - `Qwen3.6-27B-FP8 <https://huggingface.co/Qwen/Qwen3.6-27B-FP8>`_
     - Multimodal
     - 🟡
     - 🟡
     - 🟡
   * - `Qwen3.6-35B-A3B-FP8 <https://huggingface.co/Qwen/Qwen3.6-35B-A3B-FP8>`_
     - Multimodal (MoE)
     - ✅
     - 🟡
     - 🟡
   * - `Ripple-65B-Preview-NVFP4 <https://huggingface.co/ricursiveAI/Ripple-65B-Preview-NVFP4>`_
     - Text
     - 🟡
     - ✅
     - 🟡
   * - Solar Mini 4
     - Text (MoE)
     - ✅
     - ✅
     - 🟡
   * - `Solar-Open-100B-NVFP4A16 <https://huggingface.co/furiosa-ai/Solar-Open-100B-NVFP4A16>`_
     - Text (MoE)
     - ✅
     - ✅
     - 🟡
   * - `gpt-oss-120b <https://huggingface.co/openai/gpt-oss-120b>`_
     - Text (MoE)
     - ✅
     - ✅
     - ✅
   * - `gpt-oss-20b <https://huggingface.co/openai/gpt-oss-20b>`_
     - Text (MoE)
     - ✅
     - ✅
     - ✅
   * - `harrier-oss-v1-0.6b <https://huggingface.co/microsoft/harrier-oss-v1-0.6b>`_
     - Embedding
     - ✅
     - ✅
     - 🟡

For models planned for future releases, see the :ref:`Roadmap`.

.. toctree::
   :maxdepth: 1
   :hidden:

   models/qwen3
   models/qwen3-moe
   models/qwen3-asr
   models/bge-m3
   models/e5-mistral
   models/embeddinggemma-2
   models/bge-reranker-v2-m3
   models/harrier-oss-v1
   models/qwen3-embedding
   models/qwen3-reranker
   models/qwen2.5-vl
   models/qwen3-vl
   models/qwen3.5
   models/gemma-3
   models/gemma-4
   models/llama-3.1
   models/llama-3.3
   models/lfm2.5
   models/mistral-nemo
   models/ricursive
   models/gpt-oss
   models/exaone-4.0
   models/exaone-4.5
   models/k-exaone
   models/solar-open
   models/solar-mini4
