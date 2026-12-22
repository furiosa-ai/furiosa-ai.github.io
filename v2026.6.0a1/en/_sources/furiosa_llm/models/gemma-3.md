(furiosa-llm-model-gemma-3)=

# Gemma 3

Gemma 3 is Google's family of dense transformer models. The supported MedGemma
instruction-tuned models combine a Gemma 3 text decoder with a SigLIP vision
encoder trained on medical images. They accept text and images and generate text.

FuriosaAI packages the model weights with a Furiosa Executable Bundle (FXB) for
running on RNGD with Furiosa-LLM. The same model also runs on other frameworks
(such as vLLM, SGLang, and Transformers); for usage with those and the model's
intended use, see the upstream
[google/medgemma-4b-it](https://huggingface.co/google/medgemma-4b-it) model card.
For Gemma 4 models, see {doc}`gemma-4`.

## Available Models

| Model | Quantization | RNGD cards | Notes |
| --- | --- | --- | --- |
| [`google/medgemma-4b-it`](https://huggingface.co/google/medgemma-4b-it) | None (BF16) | 1 | 4B dense; instruction-tuned for medical text and images |
| [`google/medgemma-27b-it`](https://huggingface.co/google/medgemma-27b-it) | None (BF16) | 4 | 27B dense; instruction-tuned for medical text and images |

- **Architecture:** Gemma 3 (dense), `Gemma3ForConditionalGeneration`
- **Input / Output:** Image + Text / Text
- **Quantization:** No quantization. Weights and activations use BF16.

## Usage

To run these models with Furiosa-LLM, follow the example commands below after
[installing Furiosa-LLM and its prerequisites](https://developer.furiosa.ai/latest/en/get_started/furiosa_llm.html#installing-furiosa-llm).
The examples use MedGemma 4B. Replace its model ID with `google/medgemma-27b-it`
to run the 27B model on four RNGD cards.

### Launch the server

Serve the model by passing its Hugging Face repository ID:

```sh
# Single RNGD card; listens on port 8000 by default
furiosa-llm serve google/medgemma-4b-it
```

When the server is ready, you will see:

```sh
INFO:     Started server process [27507]
INFO:     Waiting for application startup.
INFO:     Application startup complete.
INFO:     Uvicorn running on http://0.0.0.0:8000 (Press CTRL+C to quit)
```

### Basic Usage

The server exposes an OpenAI-compatible API. You can send a text-only request
with `curl`:

```sh
curl http://localhost:8000/v1/chat/completions \
    -H "Content-Type: application/json" \
    -d '{
    "model": "google/medgemma-4b-it",
    "messages": [{"role": "user", "content": "What does radiology study?"}]
    }' \
    | python -m json.tool
```

To ask about an image, pass an `image_url` content part in the message:

```sh
curl http://localhost:8000/v1/chat/completions \
    -H "Content-Type: application/json" \
    -d '{
    "model": "google/medgemma-4b-it",
    "messages": [{
        "role": "user",
        "content": [
            {"type": "image_url", "image_url": {"url": "https://upload.wikimedia.org/wikipedia/commons/c/c8/Chest_Xray_PA_3-8-2010.png"}},
            {"type": "text", "text": "Describe this X-ray."}
        ]
    }]
    }' \
    | python -m json.tool
```

The example image is by Stillwaterising (CC0), via Wikimedia Commons, and also
appears in the upstream model card.

The `image_url.url` field accepts a remote `http://`/`https://` URL, an inline
base64 `data:` URL, or a local `file://` path. Local paths require the
`--allowed-local-media-path` flag described under [Advanced Usage](#advanced-usage).

### Advanced Usage

**Multimodal serving options.** This example allows local images under
`/srv/media`, restricts remote image fetches to `upload.wikimedia.org`, and limits
each request to four images:

```sh
furiosa-llm serve google/medgemma-4b-it \
  --allowed-local-media-path /srv/media \
  --allowed-media-domains upload.wikimedia.org \
  --image-limit-per-prompt 4
```

See [Server Options](https://developer.furiosa.ai/latest/en/furiosa_llm/vision-language.html#server-options)
in the Vision-Language Models guide for the full option reference and defaults.

**Image processing.** Furiosa-LLM processes one 896×896 crop per image for this
family. Pan-and-scan cropping is unsupported; omit `do_pan_and_scan` or keep it
`false` when setting image processor options.

## Learn more

* [Vision-Language Models](https://developer.furiosa.ai/latest/en/furiosa_llm/vision-language.html): image input formats, multimodal server options, and caching
* [Tool Calling](https://developer.furiosa.ai/latest/en/furiosa_llm/toolcalling.html): supported models and parsers
* [Furiosa-LLM Server (`furiosa-llm serve`)](https://developer.furiosa.ai/latest/en/furiosa_llm/furiosa-llm-serve.html): API reference and serving options
* Upstream MedGemma model cards: [4B](https://huggingface.co/google/medgemma-4b-it), [27B](https://huggingface.co/google/medgemma-27b-it): intended use, limitations, and license
