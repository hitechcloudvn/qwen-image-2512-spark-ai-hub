<p align="center"><img src="docs/presentation/images/banner-en.png" alt="Qwen Image 2512 for DGX Spark: Text to image with Qwen-Image-2512 on NVIDIA DGX Spark, from a prebuilt image"></p>

# Qwen Image 2512 for DGX Spark

**English** · [Tiếng Việt](README.vi.md)

A small Gradio app around the official [`Qwen/Qwen-Image-2512`](https://huggingface.co/Qwen/Qwen-Image-2512) model, packaged as a `linux/arm64` CUDA 13 container for **NVIDIA DGX Spark** and used by the Spark AI Hub. The model is downloaded into a Docker volume on first use, not baked into the image.

**Showcase**: [features, flow, components](docs/presentation/SHOWCASE.md) · **Overview deck**: [PowerPoint](docs/presentation/qwen-image-2512-spark-ai-hub-en.pptx), [PDF](docs/presentation/qwen-image-2512-spark-ai-hub-en.pdf)

<p align="center"><img src="docs/presentation/images/features-en.png" alt="What the app offers: Prompt to image; Repeatable results; Saved output; CPU offload"></p>

## How it works

<p align="center"><img src="docs/presentation/images/flow-en.png" alt="Open the page → First request → Generation → Result"></p>

## Components

- Installs the CUDA 13-compatible ARM64 PyTorch wheels.
- Installs the minimal diffusers-based runtime needed for Qwen Image.
- Runs a small Gradio app for text-to-image generation.

## Quick start

```bash
docker run --gpus all -p 7860:7860 \
  -v qwen-image-2512-output:/data/output \
  -v qwen-image-2512-hf-cache:/root/.cache/huggingface \
  ghcr.io/hitechcloudvn/qwen-image-2512-spark-ai-hub:latest
```

First launch downloads the model into the volume, so initial startup can take a while.
Open the UI at `http://<host>:7860`.

## Environment variables

| Variable | Default | Description |
| --- | --- | --- |
| `MODEL_ID` | `Qwen/Qwen-Image-2512` | Hugging Face model ID |
| `OUTPUT_DIR` | `/data/output` | Directory for generated images |
| `PORT` | `7860` | Gradio port |
| `ENABLE_CPU_OFFLOAD` | `0` | `1` = offload model to CPU (saves VRAM) |

## Repositories & images

[![CI](https://github.com/hitechcloudvn/qwen-image-2512-spark-ai-hub/actions/workflows/ci.yml/badge.svg)](https://github.com/hitechcloudvn/qwen-image-2512-spark-ai-hub/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/hitechcloudvn/qwen-image-2512-spark-ai-hub)](https://github.com/hitechcloudvn/qwen-image-2512-spark-ai-hub/releases)

- GitHub: <https://github.com/hitechcloudvn/qwen-image-2512-spark-ai-hub>
- GitLab: <https://gitlab.com/hitechcloudvn/qwen-image-2512-spark-ai-hub>
- Container image (GHCR): `ghcr.io/hitechcloudvn/qwen-image-2512-spark-ai-hub`
- Releases: <https://github.com/hitechcloudvn/qwen-image-2512-spark-ai-hub/releases>

## Documentation

- [Architecture / Kiến trúc](docs/architecture.md)
- [Deployment / Triển khai](docs/deployment.md)
- [Releasing / Phát hành](docs/releasing.md)
- [Contributing / Đóng góp](CONTRIBUTING.md)
- [Changelog / Nhật ký thay đổi](CHANGELOG.md)

## Upstream and licence

- The model is [Qwen/Qwen-Image-2512](https://huggingface.co/Qwen/Qwen-Image-2512); its licence is on the model page. `diffusers` is installed from its main branch at build time.
- This wrapper: source available for non-commercial use under the Pho Tue Non-Commercial Use License v1.0, see [LICENSE](LICENSE).

## Project documents

[License](LICENSE) · [Security policy](SECURITY.md) · [Contributing](CONTRIBUTING.md) · [Code of conduct](CODE_OF_CONDUCT.md) · [Support](SUPPORT.md) · [Changelog](CHANGELOG.md)
