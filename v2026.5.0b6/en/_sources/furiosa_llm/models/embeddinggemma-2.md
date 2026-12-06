(furiosa-llm-model-embeddinggemma-2)=

# EmbeddingGemma-2

[EmbeddingGemma-2](https://huggingface.co/google/embeddinggemma-2) is Google's
embedding model built on the Gemma 4 architecture. Furiosa-LLM supports its
24-layer bidirectional text encoder for semantic search and similarity matching.
The encoder combines sliding-window and full attention, then applies mean pooling
and L2 normalization to produce 768-dimensional embeddings.

The model weights and a Furiosa Executable Bundle (FXB) are available at
[`furiosa-ai/embeddinggemma-2`](https://huggingface.co/furiosa-ai/embeddinggemma-2)
for running on [FuriosaAI RNGD](https://furiosa.ai) with Furiosa-LLM.
For usage with other frameworks,
including Sentence Transformers and Transformers, see the upstream model card.

For the Gemma 4 generative models see {doc}`gemma-4`; for Qwen3 embedding models
see {doc}`qwen3-embedding`.

## Available Models

| Model | Quantization | RNGD cards | Notes |
| --- | --- | --- | --- |
| [`furiosa-ai/embeddinggemma-2`](https://huggingface.co/furiosa-ai/embeddinggemma-2) | None (BF16) | 1 | Text embedding; uses 4 of the card's 8 PEs |

- **Architecture:** EmbeddingGemma-2 (dense bidirectional encoder), `EmbeddingGemma2Model`
- **Task:** Embedding
- **Input / Output:** Text / Embeddings (vector). Furiosa-LLM serves the text encoder; image, audio, and video inputs are not supported.
- **Quantization:** No quantization — weights and activations use BF16 precision.

## Usage

Follow the examples below after
[installing Furiosa-LLM and its prerequisites](https://developer.furiosa.ai/latest/en/get_started/furiosa_llm.html#installing-furiosa-llm).
Furiosa-LLM automatically uses the FXB included in the model repository,
compiled for tensor-parallel size 4 PEs.

### Launch the server

Serve the model on four PEs of one RNGD card:

```sh
furiosa-llm serve furiosa-ai/embeddinggemma-2 \
  --devices npu:0:0-3
```

When the server is ready, you will see:

```sh
INFO:     Started server process [27507]
INFO:     Waiting for application startup.
INFO:     Application startup complete.
INFO:     Uvicorn running on http://0.0.0.0:8000 (Press CTRL+C to quit)
```

### Basic Usage

The server exposes an OpenAI-compatible `/v1/embeddings` endpoint. Include the
model's task prefix in each input: search queries use
`task: search result | query: `, and documents use `title: <title> | text: `.
Use `none` for documents without a title.

```sh
curl http://localhost:8000/v1/embeddings \
    -H "Content-Type: application/json" \
    -d '{
    "model": "furiosa-ai/embeddinggemma-2",
    "input": [
      "task: search result | query: Which planet is known as the Red Planet?",
      "title: none | text: Mars is often called the Red Planet."
    ],
    "dimensions": 768
    }' \
    | python -m json.tool
```

The model supports Matryoshka embeddings: set `dimensions` to `512`, `256`, or
`128` to truncate the vector and normalize it again. See the upstream card for
prefixes for other tasks.

### Advanced Usage

For offline use, load the model with `LLM` and call `embed`. `PoolingParams`
selects the output dimension; normalization is enabled by default:

```python
from furiosa_llm import LLM, PoolingParams

with LLM(
    "furiosa-ai/embeddinggemma-2",
    devices="npu:0:0-3",
) as llm:
    outputs = llm.embed(
        [
            "task: search result | query: Which planet is known as the Red Planet?",
            "title: none | text: Mars is often called the Red Planet.",
        ],
        pooling_params=PoolingParams(dimensions=256),
    )
    for output in outputs:
        print(f"{len(output.outputs.embedding)} dimensions")
```

Two independent instances can share one RNGD card. While the first server uses
`npu:0:0-3`, start a second server on the other four PEs and a different port:

```sh
furiosa-llm serve furiosa-ai/embeddinggemma-2 \
  --devices npu:0:4-7 \
  --port 8001
```

## Learn more

* [Furiosa-LLM Server (`furiosa-llm serve`)](https://developer.furiosa.ai/latest/en/furiosa_llm/furiosa-llm-serve.html) — serving options and the Embeddings API
* [Furiosa-LLM](https://developer.furiosa.ai/latest/en/furiosa_llm/intro.html) — documentation and Python API reference
* [google/embeddinggemma-2](https://huggingface.co/google/embeddinggemma-2) — upstream model card, task prefixes, and other-framework examples
