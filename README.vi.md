<p align="center"><img src="docs/presentation/images/banner-vi.png" alt="Qwen Image 2512 cho DGX Spark: Tạo ảnh từ văn bản bằng Qwen-Image-2512 trên NVIDIA DGX Spark, dùng ảnh dựng sẵn"></p>

# Qwen Image 2512 cho DGX Spark

[English](README.md) · **Tiếng Việt**

Ứng dụng Gradio nhỏ chạy mô hình chính thức [`Qwen/Qwen-Image-2512`](https://huggingface.co/Qwen/Qwen-Image-2512), đóng gói thành container `linux/arm64` CUDA 13 cho **NVIDIA DGX Spark** và được Spark AI Hub sử dụng. Mô hình tải vào Docker volume khi dùng lần đầu, không nằm sẵn trong ảnh.

**Showcase**: [tính năng, luồng xử lý, thành phần](docs/presentation/SHOWCASE.vi.md) · **Bài giới thiệu**: [PowerPoint](docs/presentation/qwen-image-2512-spark-ai-hub-vi.pptx), [PDF](docs/presentation/qwen-image-2512-spark-ai-hub-vi.pdf)

<p align="center"><img src="docs/presentation/images/features-vi.png" alt="Ứng dụng có gì: Từ prompt ra ảnh; Kết quả lặp lại được; Lưu kết quả; Chuyển bớt sang CPU"></p>

## Cách hoạt động

<p align="center"><img src="docs/presentation/images/flow-vi.png" alt="Mở trang → Yêu cầu đầu tiên → Tạo ảnh → Kết quả"></p>

## Thành phần

- Cài wheel PyTorch tương thích CUDA 13 cho ARM64.
- Cài runtime dựa trên diffusers cần thiết cho Qwen Image.
- Chạy ứng dụng Gradio nhỏ để tạo ảnh từ lời nhắc (prompt).

## Chạy nhanh

```bash
docker run --gpus all -p 7860:7860 \
  -v qwen-image-2512-output:/data/output \
  -v qwen-image-2512-hf-cache:/root/.cache/huggingface \
  ghcr.io/hitechcloudvn/qwen-image-2512-spark-ai-hub:latest
```

Lần khởi động đầu tiên sẽ tải mô hình vào volume, vì vậy có thể hơi lâu.
Mở giao diện tại `http://<host>:7860`.

## Biến môi trường

| Biến | Mặc định | Mô tả |
| --- | --- | --- |
| `MODEL_ID` | `Qwen/Qwen-Image-2512` | ID mô hình trên Hugging Face |
| `OUTPUT_DIR` | `/data/output` | Thư mục lưu ảnh kết quả |
| `PORT` | `7860` | Cổng Gradio |
| `ENABLE_CPU_OFFLOAD` | `0` | `1` = offload mô hình sang CPU (tiết kiệm VRAM) |

## Kho mã & hình ảnh

[![CI](https://github.com/hitechcloudvn/qwen-image-2512-spark-ai-hub/actions/workflows/ci.yml/badge.svg)](https://github.com/hitechcloudvn/qwen-image-2512-spark-ai-hub/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/hitechcloudvn/qwen-image-2512-spark-ai-hub)](https://github.com/hitechcloudvn/qwen-image-2512-spark-ai-hub/releases)

- GitHub: <https://github.com/hitechcloudvn/qwen-image-2512-spark-ai-hub>
- GitLab: <https://gitlab.com/hitechcloudvn/qwen-image-2512-spark-ai-hub>
- Ảnh container (GHCR): `ghcr.io/hitechcloudvn/qwen-image-2512-spark-ai-hub`
- Releases: <https://github.com/hitechcloudvn/qwen-image-2512-spark-ai-hub/releases>

## Tài liệu

- [Kiến trúc / Architecture](docs/architecture.md)
- [Triển khai / Deployment](docs/deployment.md)
- [Phát hành / Releasing](docs/releasing.md)
- [Đóng góp / Contributing](CONTRIBUTING.md)
- [Nhật ký thay đổi / Changelog](CHANGELOG.md)

## Dự án gốc và giấy phép

- Mô hình là [Qwen/Qwen-Image-2512](https://huggingface.co/Qwen/Qwen-Image-2512), giấy phép xem ở trang mô hình. `diffusers` được cài từ nhánh main lúc build.
- Lớp đóng gói này: mã nguồn công khai cho mục đích phi thương mại theo Pho Tue Non-Commercial Use License v1.0, xem [LICENSE](LICENSE).

## Tài liệu dự án

[Giấy phép](LICENSE) · [Chính sách bảo mật](SECURITY.md) · [Đóng góp](CONTRIBUTING.md) · [Quy tắc ứng xử](CODE_OF_CONDUCT.md) · [Hỗ trợ](SUPPORT.md) · [Nhật ký thay đổi](CHANGELOG.md)
