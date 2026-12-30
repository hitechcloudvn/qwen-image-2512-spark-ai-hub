<p align="center"><img src="images/banner-en.png" alt="Qwen Image 2512 for DGX Spark"></p>

# Qwen Image 2512 for DGX Spark: showcase

**English** · [Tiếng Việt](SHOWCASE.vi.md) · [Back to README](../../README.md)

Text to image with Qwen-Image-2512 on NVIDIA DGX Spark, from a prebuilt image.

Download: [PowerPoint](qwen-image-2512-spark-ai-hub-en.pptx) · [PDF](qwen-image-2512-spark-ai-hub-en.pdf)

## Why a prebuilt image

| Before | With this project |
| --- | --- |
| Building PyTorch images on the device slows the install | The image is built in CI and pulled from GHCR |
| Large models inside an image make every update heavy | Weights stay in a volume, updates only change the app |
| Two people click Generate while the model is loading | A lock makes sure the model is loaded only once |

## What the app offers

<img src="images/features-en.png" alt="Prompt to image; Repeatable results; Saved output; CPU offload">

## What happens when you generate

<img src="images/flow-en.png" alt="Open the page → First request → Generation → Result">

## What is in the repository

| Part | What it does |
| --- | --- |
| app.py | Gradio page, lazy model loading, generation and saving |
| Dockerfile | CUDA 13 arm64 PyTorch wheels and the diffusers runtime |
| docs/ | Architecture, deployment and release guides, in both languages |
| .github/workflows/ | CI, image publishing and releases |

## Start on one machine

1. Run the container with the two volumes
2. Open http://localhost:7860 and enter a prompt
3. Wait for the first model download to finish

```bash
docker run --gpus all -p 7860:7860 \
  -v qwen-image-2512-output:/data/output \
  -v qwen-image-2512-hf-cache:/root/.cache/huggingface \
  ghcr.io/hitechcloudvn/qwen-image-2512-spark-ai-hub:latest
```

## Good to know

- **Slow first image.** The first request downloads the model from Hugging Face
- **CPU fallback is very slow.** Without CUDA the app loads the model in float32 on the CPU
- **No login.** Anyone who can reach port 7860 can generate images

## Deck preview

[<img src="images/deck-en.png" alt="Deck preview">](qwen-image-2512-spark-ai-hub-en.pdf)
