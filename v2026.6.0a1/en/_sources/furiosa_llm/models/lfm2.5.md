(furiosa-llm-model-lfm2.5)=

# LFM2.5

[LFM2.5-24B-A2B](https://huggingface.co/LiquidAI/LFM2.5-24B-A2B-FP8) is Liquid AI's
Mixture-of-Experts (MoE) language model with 24B total parameters and about 2B
active per token. Its LFM2-MoE architecture combines gated short convolutions
with grouped-query attention. The chat template opens a `<think>` block for
each response.

FuriosaAI packages the model weights with a Furiosa Executable Bundle (FXB) for
running on RNGD with Furiosa-LLM. The same model also runs on other frameworks
(such as vLLM, SGLang, and Transformers); for usage with those and the model's
intended use, see the upstream
[LiquidAI/LFM2.5-24B-A2B-FP8](https://huggingface.co/LiquidAI/LFM2.5-24B-A2B-FP8) model card.

## Available Models

| Model | Quantization | RNGD cards | Notes |
| --- | --- | --- | --- |
| [`LiquidAI/LFM2.5-24B-A2B-FP8`](https://huggingface.co/LiquidAI/LFM2.5-24B-A2B-FP8) | FP8 block | 2 | 24B MoE, about 2B active; always reasons |

- **Architecture:** LFM2-MoE, `Lfm2MoeForCausalLM`
- **Input / Output:** Text / Text
- **Quantization:** Attention and feed-forward weights use static FP8 quantization in 128×128 blocks. Their activations use dynamic FP8 quantization per token and 128-channel group at runtime. Convolutions, the router, embeddings, the LM head, and the KV cache stay in 16-bit precision.

## Usage

To run this model with Furiosa-LLM, follow the example commands below after
[installing Furiosa-LLM and its prerequisites](https://developer.furiosa.ai/latest/en/get_started/furiosa_llm.html#installing-furiosa-llm).

### Launch the server

Serve the model with the `qwen3` reasoning parser so the reasoning is returned in a separate field:

```sh
furiosa-llm serve LiquidAI/LFM2.5-24B-A2B-FP8 \
  --reasoning-parser qwen3
```

When the server is ready, you will see:

```sh
INFO:     Started server process [27507]
INFO:     Waiting for application startup.
INFO:     Application startup complete.
INFO:     Uvicorn running on http://0.0.0.0:8000 (Press CTRL+C to quit)
```

### Basic Usage

The server exposes an OpenAI-compatible API. You can send a request with `curl`:

```sh
curl http://localhost:8000/v1/chat/completions \
    -H "Content-Type: application/json" \
    -d '{
    "model": "LiquidAI/LFM2.5-24B-A2B-FP8",
    "messages": [{"role": "user", "content": "What is the capital of France?"}]
    }' \
    | python -m json.tool
```

The model returns its reasoning separately from the final answer:

* `response.choices[].message.reasoning` (non-streaming)
* `response.choices[].delta.reasoning` (streaming)

```python
from openai import OpenAI

client = OpenAI(base_url="http://localhost:8000/v1", api_key="EMPTY")

response = client.chat.completions.create(
    model="LiquidAI/LFM2.5-24B-A2B-FP8",
    messages=[{"role": "user", "content": "How many r's are in 'strawberry'?"}],
)

print("Reasoning:", response.choices[0].message.reasoning)
print("Answer:", response.choices[0].message.content)
```

> **Note:** The `reasoning` field is not part of the OpenAI API specification but
> is a widely followed convention (the OpenAI Agents SDK, vLLM, and others). It
> appears only in responses that contain reasoning content; accessing it otherwise
> raises an `AttributeError`.

### Advanced Usage

**Context length.** Pass `--max-model-len` to set a lower context limit:

```sh
furiosa-llm serve LiquidAI/LFM2.5-24B-A2B-FP8 \
  --reasoning-parser qwen3 \
  --max-model-len 32768
```

**Overlap scheduling.** For concurrent requests, add `--enable-overlap-scheduling`
so the scheduler prepares the next batch while the NPUs run the current one:

```sh
furiosa-llm serve LiquidAI/LFM2.5-24B-A2B-FP8 \
  --reasoning-parser qwen3 \
  --enable-overlap-scheduling
```

**Tool calling limitation.** The model emits Pythonic tool calls between
`<|tool_call_start|>` and `<|tool_call_end|>`. Furiosa-LLM has no parser for this
format, so these calls are not returned as structured `tool_calls`.

## Learn more

- [Tool Calling guide](https://developer.furiosa.ai/latest/en/furiosa_llm/toolcalling.html): supported models and parsers
- [Furiosa-LLM Server guide](https://developer.furiosa.ai/latest/en/furiosa_llm/furiosa-llm-serve.html)
- [Upstream model card](https://huggingface.co/LiquidAI/LFM2.5-24B-A2B-FP8)
