(furiosa-llm-model-ricursive)=

# Ricursive

Ripple-65B Preview is a dense language model from Ricursive Intelligence for
reasoning, coding, and tool use. Its Ricursive architecture alternates four
sliding-window attention layers with one full-attention layer, and includes
value residuals, gated attention, and clamped SwiGLU.

Furiosa-LLM runs the NVFP4 checkpoint on [FuriosaAI RNGD](https://furiosa.ai)
using the Furiosa Executable Bundle (FXB) included alongside the model weights
in the FuriosaAI repository linked below. For usage with other
frameworks, see the upstream model card.

## Available Models

| Model | Quantization | RNGD cards | Notes |
| --- | --- | --- | --- |
| [`furiosa-ai/Ripple-65B-Preview-NVFP4`](https://huggingface.co/furiosa-ai/Ripple-65B-Preview-NVFP4) | NVFP4 (W4A16) | 4 | 65B instruction-tuned; tool calling; reasoning not yet supported |

- **Architecture:** Ricursive (dense), `RicursiveForCausalLM`
- **Input / Output:** Text / Text
- **Quantization:** MLP weights use the upstream NVFP4 checkpoint with groups of
  16 values and block and global scales. Attention, embeddings, and the language
  model head retain BF16 weights. Furiosa-LLM uses BF16 activations and a 16-bit
  KV cache; the checkpoint's input activation quantization scales are not used.

## Usage

Follow the
[installation guide](https://developer.furiosa.ai/latest/en/get_started/furiosa_llm.html#installing-furiosa-llm)
and use a Furiosa-LLM build that includes the Ricursive contribution.
The model runs with tensor-parallel size 32 PEs (four RNGD cards), using the
FXB included in the repository automatically.

### Launch the server

Serve the model by passing its repository identifier:

```sh
furiosa-llm serve furiosa-ai/Ripple-65B-Preview-NVFP4
```

To enable tool (function) calling, add the `hermes` tool-call parser:

```sh
furiosa-llm serve furiosa-ai/Ripple-65B-Preview-NVFP4 \
  --enable-auto-tool-choice \
  --tool-call-parser hermes
```

**Reasoning is not yet supported in Furiosa-LLM for this model.**

When the server is ready, you will see:

```sh
INFO:     Started server process [27507]
INFO:     Waiting for application startup.
INFO:     Application startup complete.
INFO:     Uvicorn running on http://0.0.0.0:8000 (Press CTRL+C to quit)
```

### Basic Usage

The server exposes an OpenAI-compatible API. Send a request with `curl`:

```sh
curl http://localhost:8000/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "furiosa-ai/Ripple-65B-Preview-NVFP4",
    "messages": [{"role": "user", "content": "Write a Python binary search function."}],
    "max_tokens": 1024,
    "stream": false
  }'
```

Read `choices[].message.content`. For streaming requests, read
`choices[].delta.content`.

### Advanced Usage

**Tool calling.** With the server launched using
`--enable-auto-tool-choice --tool-call-parser hermes` (see
[Launch the server](#launch-the-server)), pass `tools` in the request. Parsed
calls appear in `choices[].message.tool_calls`. See the
[Tool Calling guide](https://developer.furiosa.ai/latest/en/furiosa_llm/toolcalling.html)
for client examples and how to return tool results to the model.

## Learn more

- [Upstream model card](https://huggingface.co/ricursiveAI/Ripple-65B-Preview-NVFP4)
- [Upstream chat template](https://huggingface.co/ricursiveAI/Ripple-65B-Preview-NVFP4/blob/main/chat_template.jinja)
- [Tool Calling](https://developer.furiosa.ai/latest/en/furiosa_llm/toolcalling.html)
- [Furiosa-LLM Server (`furiosa-llm serve`)](https://developer.furiosa.ai/latest/en/furiosa_llm/furiosa-llm-serve.html)
