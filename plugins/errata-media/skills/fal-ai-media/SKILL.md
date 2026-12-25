---
name: fal-ai-media
description: Use when generating images, video, or audio via the fal.ai MCP server. Covers MCP config, the tool set, model app_ids with per-model parameter schemas (Nano Banana, Seedance, Kling, Veo 3, ElevenLabs TTS, MMAudio), and cost-estimate call shapes.
---

# fal.ai Media Generation

## MCP Setup

Add to `~/.claude.json` (API key from fal.ai):

```json
"fal-ai": {
  "command": "npx",
  "args": ["-y", "fal-ai-mcp-server"],
  "env": { "FAL_KEY": "YOUR_FAL_KEY_HERE" }
}
```

MCP tools: `search` (find models by keyword), `find` (model details/parameters), `generate` (run a model), `result` / `status` (async job state), `cancel`, `estimate_cost`, `models` (list popular), `upload` (upload local files for use as inputs).

## Image Models

> fal.ai's model catalog churns fast — verify any app_id below via the MCP `search`/`find` tools at runtime before hardcoding it.

| app_id | Use for |
|--------|---------|
| `fal-ai/nano-banana-2` | fast iteration, drafts, image editing |
| `fal-ai/nano-banana-pro` | production quality, realism, typography |

```
generate(
  app_id: "fal-ai/nano-banana-2",
  input_data: {
    "prompt": "a futuristic cityscape at sunset, cyberpunk style",
    "aspect_ratio": "16:9",
    "num_images": 1,
    "seed": 42
  }
)
```

Image parameters:

| Param | Type | Values | Notes |
|-------|------|--------|-------|
| `prompt` | string | required | |
| `aspect_ratio` | string | `auto`, `21:9`, `16:9`, `3:2`, `4:3`, `5:4`, `1:1`, `4:5`, `3:4`, `2:3`, `9:16`, `4:1`, `1:4`, `8:1`, `1:8` | default `auto` (Nano Banana 2), `1:1` (Pro) |
| `resolution` | string | `0.5K`, `1K`, `2K`, `4K` | default `1K`; `0.5K` is Nano Banana 2 only |
| `num_images` | number | 1-4 | |
| `seed` | number | any integer | reproducibility |
| `image_urls` | string[] | URLs | source images; `/edit` endpoints only |

Image editing (inpainting, outpainting, style transfer) uses `fal-ai/nano-banana-2/edit` (or `fal-ai/nano-banana-pro/edit`): `upload(file_path: "/path/to/image.png")` first, then pass the returned URL in `image_urls` alongside the prompt.

## Video Models

| app_id | Notes |
|--------|-------|
| `bytedance/seedance-2.6/text-to-video`, `.../image-to-video` | ByteDance; native audio, up to 30 s |
| `fal-ai/kling-video/v3/pro/text-to-video`, `.../image-to-video` | native audio generation; the mode suffix is required |
| `fal-ai/veo3`, `fal-ai/veo3/image-to-video` | Google DeepMind; video with generated sound |
| `fal-ai/veo3.1`, `fal-ai/veo3.1/image-to-video` | newer Veo; adds `4k` resolution |

Seedance 1.x (`fal-ai/bytedance/seedance/v1/...`) is marked deprecated on fal.

```
generate(
  app_id: "bytedance/seedance-2.6/text-to-video",
  input_data: {
    "prompt": "a drone flyover of a mountain lake at golden hour, cinematic",
    "duration": "5",
    "aspect_ratio": "16:9"
  }
)
```

Video parameters differ per model:

| Param | Seedance 2.6 | Kling v3 Pro | Veo 3 |
|-------|--------------|--------------|-------|
| `prompt` | string | string | string |
| `duration` | `"auto"`, `"4"`-`"30"` | `"3"`-`"15"` | `"4s"`, `"6s"`, `"8s"` |
| `aspect_ratio` | `auto`, `21:9`, `16:9`, `4:3`, `1:1`, `3:4`, `9:16` | `16:9`, `9:16`, `1:1` (text-to-video) | `16:9`, `9:16` (plus `auto` for image-to-video) |
| `generate_audio` | boolean, default true | boolean, default true | boolean, default true |
| `seed` | not accepted | not accepted | integer |
| source image (image-to-video) | `image_url` | `start_image_url` | `image_url` |

Image-to-video (pass an uploaded image URL plus a motion-focused prompt) gives more controlled results than pure text-to-video.

## Audio Models

ElevenLabs Eleven v3 - text-to-speech:

```
generate(
  app_id: "fal-ai/elevenlabs/tts/eleven-v3",
  input_data: {
    "text": "Hello, welcome to the demo.",
    "voice": "Rachel"
  }
)
```

MMAudio V2 - video-to-audio (soundtrack/SFX matching video content; `duration` in seconds, default 8):

```
generate(
  app_id: "fal-ai/mmaudio-v2",
  input_data: {
    "video_url": "<video_url>",
    "prompt": "ambient forest sounds with birds chirping"
  }
)
```

`fal-ai/csm-1b` and `fal-ai/thinksound` are no longer in the fal catalog.

## Cost Estimation

Check before expensive (especially video) generations:

```
estimate_cost(
  estimate_type: "unit_price",
  endpoints: {
    "fal-ai/nano-banana-pro": { "unit_quantity": 1 }
  }
)
```

## Discovery

```
search(query: "text to video")
find(endpoint_ids: ["bytedance/seedance-2.6/text-to-video"])
models()
```

## Tips

- Fix `seed` (where the model accepts it) while iterating on prompts for comparable results.
- Iterate on the cheap model (`nano-banana-2`), switch to Pro for finals.
- Video prompts: descriptive but concise, focused on motion and scene.
