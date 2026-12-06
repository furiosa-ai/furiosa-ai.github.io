(furiosa-llm-model-qwen2-5-vl)=

# Qwen2.5-VL

Qwen2.5-VL is a dense vision-language architecture with a windowed-attention
vision encoder and a Qwen2 text decoder using multimodal rotary position
embeddings (M-RoPE). Furiosa-LLM supports the **olmOCR-2-7B-1025-FP8** document
OCR model, which Ai2 fine-tuned from Qwen2.5-VL-7B-Instruct. It converts a
rendered document page into Markdown with YAML front matter, including equations
and tables.

The model weights and a Furiosa Executable Bundle (FXB) are available under the
[`furiosa-ai` organization on the Hugging Face Hub](https://huggingface.co/furiosa-ai).
Furiosa-LLM automatically uses the included FXB to run the model on
[FuriosaAI RNGD](https://furiosa.ai). The same weights
also run on other frameworks, such as vLLM and Transformers; see the upstream
[olmOCR model card](https://huggingface.co/allenai/olmOCR-2-7B-1025-FP8)
for those workflows.

For the Qwen3-VL models, see {doc}`qwen3-vl`.

## Available Models

| Model | Quantization | RNGD cards | Notes |
| --- | --- | --- | --- |
| [`furiosa-ai/olmOCR-2-7B-1025-FP8`](https://huggingface.co/furiosa-ai/olmOCR-2-7B-1025-FP8) | FP8 text decoder; BF16 vision encoder | 1 | 7B dense; document OCR with one page image per request |

- **Architecture:** Qwen2.5-VL (dense), `Qwen2_5_VLForConditionalGeneration`
- **Input / Output:** Image + Text / Text
- **Quantization:** The text decoder's linear layers use static FP8 weights with one scale per output channel and dynamic per-token FP8 activation quantization at runtime. The q/k/v biases, vision encoder, and LM head stay in BF16; the KV cache stays in 16-bit precision.

## Usage

Follow the examples after
[installing Furiosa-LLM and its prerequisites](https://developer.furiosa.ai/latest/en/get_started/furiosa_llm.html#installing-furiosa-llm).

### Launch the server

olmOCR-2-7B-1025-FP8 runs on one RNGD card (tensor-parallel size 8 PEs).
The image processor setting below caps each page at approximately 1,560 image
tokens (1,560 × 28 × 28 pixels), matching the model's OCR serving configuration:

```sh
furiosa-llm serve furiosa-ai/olmOCR-2-7B-1025-FP8 \
  --mm-processor-kwargs '{"image": {"max_pixels": 1223040}}'
```

When the server is ready, you will see:

```sh
INFO:     Started server process [27507]
INFO:     Waiting for application startup.
INFO:     Application startup complete.
INFO:     Uvicorn running on http://0.0.0.0:8000 (Press CTRL+C to quit)
```

### Basic Usage

Send one rendered page using the OpenAI-compatible chat API. This example uses
the olmOCR prompt from the existing model card and an inline base64 image:

```python
import base64

from openai import OpenAI

PROMPT = (
    "Attached is one page of a document that you must process. "
    "Just return the plain text representation of this document as if you were reading it naturally. "
    "Convert equations to LateX and tables to HTML.\n"
    "If there are any figures or charts, label them with the following markdown syntax "
    "![Alt text describing the contents of the figure](page_startx_starty_width_height.png)\n"
    "Return your output as markdown, with a front matter section on top specifying values for the "
    "primary_language, is_rotation_valid, rotation_correction, is_table, and is_diagram parameters."
)

client = OpenAI(base_url="http://localhost:8000/v1", api_key="EMPTY")

with open("page.png", "rb") as f:
    image_url = "data:image/png;base64," + base64.b64encode(f.read()).decode()

response = client.chat.completions.create(
    model="furiosa-ai/olmOCR-2-7B-1025-FP8",
    messages=[{
        "role": "user",
        "content": [
            {"type": "text", "text": PROMPT},
            {"type": "image_url", "image_url": {"url": image_url}},
        ],
    }],
    temperature=0,
    max_tokens=4096,
)
print(response.choices[0].message.content)
```

The `image_url.url` field also accepts an HTTP or HTTPS URL, or a local `file://`
path when the server enables local media access (see
[Advanced Usage](#advanced-usage)). For PDF inputs, first render each page to an
image using the [olmOCR toolkit](https://github.com/allenai/olmocr).

### Advanced Usage

**Multimodal serving options.** To allow local page images under `/srv/media`
and enforce the model's one-page-per-request workflow, launch with:

```sh
furiosa-llm serve furiosa-ai/olmOCR-2-7B-1025-FP8 \
  --mm-processor-kwargs '{"image": {"max_pixels": 1223040}}' \
  --allowed-local-media-path /srv/media \
  --image-limit-per-prompt 1
```

The `max_pixels` setting bounds image resizing and must fit the included FXB's
vision buckets. Furiosa-LLM currently supports image input for this architecture.
See the
[Vision-Language Models guide](https://developer.furiosa.ai/latest/en/furiosa_llm/vision-language.html#multimodal-options)
for image processing options and per-request overrides.

## Learn more

* [Furiosa-LLM Server (`furiosa-llm serve`)](https://developer.furiosa.ai/latest/en/furiosa_llm/furiosa-llm-serve.html) — API reference and serving options
* [Vision-Language Models](https://developer.furiosa.ai/latest/en/furiosa_llm/vision-language.html) — image input formats and multimodal options
* [allenai/olmOCR-2-7B-1025-FP8](https://huggingface.co/allenai/olmOCR-2-7B-1025-FP8) — upstream model card
* [olmOCR toolkit](https://github.com/allenai/olmocr) — PDF rendering and document processing
