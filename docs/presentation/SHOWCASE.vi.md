<p align="center"><img src="images/banner-vi.png" alt="Qwen Image 2512 cho DGX Spark"></p>

# Showcase: Qwen Image 2512 cho DGX Spark

[English](SHOWCASE.md) · **Tiếng Việt** · [Về README](../../README.vi.md)

Tạo ảnh từ văn bản bằng Qwen-Image-2512 trên NVIDIA DGX Spark, dùng ảnh dựng sẵn.

Tải về: [PowerPoint](qwen-image-2512-spark-ai-hub-vi.pptx) · [PDF](qwen-image-2512-spark-ai-hub-vi.pdf)

## Vì sao dùng ảnh dựng sẵn

| Trước đây | Với dự án này |
| --- | --- |
| Build ảnh PyTorch ngay trên máy làm việc cài đặt rất chậm | Ảnh được build ở CI rồi kéo từ GHCR |
| Nhét mô hình lớn vào ảnh khiến mỗi lần cập nhật rất nặng | Trọng số nằm trong volume, cập nhật chỉ đổi ứng dụng |
| Hai người cùng bấm tạo ảnh khi mô hình đang nạp | Có khoá để mô hình chỉ được nạp một lần |

## Ứng dụng có gì

<img src="images/features-vi.png" alt="Từ prompt ra ảnh; Kết quả lặp lại được; Lưu kết quả; Chuyển bớt sang CPU">

## Khi bấm tạo ảnh thì diễn ra gì

<img src="images/flow-vi.png" alt="Mở trang → Yêu cầu đầu tiên → Tạo ảnh → Kết quả">

## Kho gồm những gì

| Thành phần | Nhiệm vụ |
| --- | --- |
| app.py | Trang Gradio, nạp mô hình khi cần, tạo và lưu ảnh |
| Dockerfile | Wheel PyTorch CUDA 13 cho arm64 và runtime diffusers |
| docs/ | Hướng dẫn kiến trúc, triển khai, phát hành bằng hai ngôn ngữ |
| .github/workflows/ | CI, đẩy ảnh và phát hành |

## Chạy trên một máy

1. Chạy container với hai volume
2. Mở http://localhost:7860 và nhập prompt
3. Đợi tải xong mô hình ở lần đầu

```bash
docker run --gpus all -p 7860:7860 \
  -v qwen-image-2512-output:/data/output \
  -v qwen-image-2512-hf-cache:/root/.cache/huggingface \
  ghcr.io/hitechcloudvn/qwen-image-2512-spark-ai-hub:latest
```

## Điều cần biết

- **Ảnh đầu tiên lâu.** Yêu cầu đầu tiên phải tải mô hình từ Hugging Face
- **Chạy bằng CPU rất chậm.** Không có CUDA thì ứng dụng nạp mô hình float32 trên CPU
- **Không có đăng nhập.** Ai truy cập được cổng 7860 đều tạo ảnh được

## Xem trước bài giới thiệu

[<img src="images/deck-vi.png" alt="Xem trước bài giới thiệu">](qwen-image-2512-spark-ai-hub-vi.pdf)
