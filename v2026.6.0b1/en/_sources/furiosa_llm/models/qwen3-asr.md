(furiosa-llm-model-qwen3-asr)=

# Qwen3-ASR

The [Qwen3-ASR](https://huggingface.co/Qwen/Qwen3-ASR-1.7B) family combines an
audio encoder with a Qwen3 dense text decoder for automatic speech recognition
(ASR). The upstream models support multilingual transcription and automatic
language identification.

FuriosaAI provides Qwen3-ASR-1.7B under the
[`furiosa-ai` organization on the Hugging Face Hub](https://huggingface.co/furiosa-ai),
with a Furiosa Executable Bundle (FXB) for running it on
[FuriosaAI RNGD](https://furiosa.ai) with Furiosa-LLM. The same upstream weights
also run with the upstream project's Transformers and vLLM backends; see the
upstream model card for their usage.

For the related Qwen3 text-generation models, see {doc}`qwen3`.

## Available Models

| Model | Quantization | RNGD cards | Notes |
| --- | --- | --- | --- |
| [`furiosa-ai/Qwen3-ASR-1.7B`](https://huggingface.co/furiosa-ai/Qwen3-ASR-1.7B) | None (BF16) | 1 | Multilingual speech recognition |

- **Architecture:** Audio encoder and Qwen3 dense text decoder, `Qwen3ASRForConditionalGeneration`
- **Input / Output:** Audio / Text
- **Quantization:** No quantization — upstream BF16 weights with 16-bit weight and activation kernels (W16A16).

## Usage

To run this model with Furiosa-LLM, follow the examples below after
[installing Furiosa-LLM and its prerequisites](https://developer.furiosa.ai/latest/en/get_started/furiosa_llm.html#installing-furiosa-llm).
Install Furiosa-LLM with the `audio` extra (`furiosa-llm[audio]`) and the FFmpeg
shared libraries on the server.

### Launch the server

Pass the model's `furiosa-ai/<repo>` identifier. Qwen3-ASR-1.7B uses one RNGD card
(tensor-parallel size 8 PEs):

```sh
furiosa-llm serve furiosa-ai/Qwen3-ASR-1.7B
```

When the server is ready, you will see:

```sh
INFO:     Started server process [27507]
INFO:     Waiting for application startup.
INFO:     Application startup complete.
INFO:     Uvicorn running on http://0.0.0.0:8000 (Press CTRL+C to quit)
```

### Basic Usage

The server exposes the OpenAI-compatible `/v1/audio/transcriptions` endpoint.
From a second terminal, upload a local recording named `speech.wav` as multipart
form data:

```sh
curl http://localhost:8000/v1/audio/transcriptions \
  -F 'model=furiosa-ai/Qwen3-ASR-1.7B' \
  -F 'file=@speech.wav'
```

The default JSON response contains the transcript in its `text` field. Omit
`language` to let the model identify the spoken language automatically.

### Advanced Usage

**Language and context.** Specify the spoken language with a supported code,
such as `en` or `ko`, and use `prompt` to supply context such as names in the
recording. Set `response_format=text` for a plain-text transcript:

```sh
curl http://localhost:8000/v1/audio/transcriptions \
  -F 'model=furiosa-ai/Qwen3-ASR-1.7B' \
  -F 'file=@speech.wav' \
  -F 'language=en' \
  -F 'prompt=Names used in this recording: FuriosaAI, RNGD.' \
  -F 'response_format=text' \
  -F 'max_completion_tokens=1024'
```

**Long recordings.** The server splits long audio into chunks and joins their
transcripts in recording order. `max_completion_tokens` limits the output for
each chunk; the available model context can impose a smaller limit. If a chunk
reaches its limit, the response includes the text generated so far.

**Upload size.** The encoded audio file size limit defaults to 25 MiB. To accept
files up to 50 MiB, start the server with:

```sh
furiosa-llm serve furiosa-ai/Qwen3-ASR-1.7B \
  --max-audio-upload-size-mb 50
```

Furiosa-LLM currently returns completed transcripts in `json` or `text` format.
Streaming transcription, timestamps, and subtitle formats are not supported.

## Learn more

* [Audio Transcription](https://developer.furiosa.ai/latest/en/furiosa_llm/furiosa-llm-serve.html#transcription) — request fields and supported response formats
* [Furiosa-LLM Server (`furiosa-llm serve`)](https://developer.furiosa.ai/latest/en/furiosa_llm/furiosa-llm-serve.html) — API reference and serving options
* [Qwen/Qwen3-ASR-1.7B](https://huggingface.co/Qwen/Qwen3-ASR-1.7B) — upstream model card
