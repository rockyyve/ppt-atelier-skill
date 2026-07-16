# ZenMux Provider

Read this file only when the user explicitly chooses ZenMux.

## Provider boundary

Built-in `imagegen` is the normal path. ZenMux is an external service and may receive prompts and, in edit mode, reference images.

Before using ZenMux:

1. Confirm that the user explicitly selected ZenMux or approved this fallback.
2. Confirm prompt upload to ZenMux.
3. Ask separately before uploading any user-provided prototype, slide, brand asset, or other reference image.
4. Read secrets from environment variables only. Never ask the user to paste a key into chat and never store a key in the Skill, prompt sidecars, logs, or output files.
5. Run the local environment check before any network request.

## Environment

- `ZENMUX_API_KEY`: required.
- `ZENMUX_BASE_URL`: optional; defaults to `https://zenmux.ai/api/v1`.
- `ZENMUX_IMAGE_MODEL`: optional; defaults to `openai/gpt-image-2`.
- `ZENMUX_IMAGE_SIZE`: optional; defaults to `1024x1024`.
- `ZENMUX_PROVIDER_CLIENT`: optional; defaults to the REST client.

For a persistent zsh configuration, the user may set these in `~/.zshrc`. Do not edit that file unless the user explicitly asks.

## Local check

From the Skill directory:

```bash
python3 scripts/zenmux_generate_image.py --check
```

This checks the local environment without making a network request.

## Generation

```bash
python3 scripts/zenmux_generate_image.py \
  --prompt-file prompts/design/slide-01.txt \
  --size 3840x2160 \
  --out design/full-page/slide-01.png
```

Use the closest supported 16:9 size if the provider rejects the requested size.

## Reference-image editing

Use only after the user approves upload of every referenced file:

```bash
python3 scripts/zenmux_generate_image.py \
  --image source/prototype.png \
  --prompt-file prompts/design/slide-01.txt \
  --size 3840x2160 \
  --out design/full-page/slide-01.png
```

Without reference-image approval, omit `--image` or add `--generation-only` and describe the required structure in text.

## Transparent assets with gpt-image-2

Do not request model-native transparency from `gpt-image-2`. Generate an isolated asset on a flat chroma-key background, then use the installed imagegen helper:

```bash
python "${CODEX_HOME:-$HOME/.codex}/skills/.system/imagegen/scripts/remove_chroma_key.py" \
  --input assets/slide-01/icon-source.png \
  --out assets/slide-01/icon.png \
  --auto-key border \
  --soft-matte \
  --transparent-threshold 12 \
  --opaque-threshold 220 \
  --despill
```

Validate alpha, transparent corners, subject coverage, and edge fringing before placing the asset in the deck.

## Failure handling

- On missing key or local check failure, use built-in `imagegen` unless the user requires ZenMux.
- On `403`, account, balance, or model-permission errors, record the failure without secrets and fall back to built-in `imagegen` unless the user requires ZenMux.
- Do not silently switch to another image model.
- If reference editing fails and the helper falls back to generation-only, record that the reference image was not used by the successful operation.

