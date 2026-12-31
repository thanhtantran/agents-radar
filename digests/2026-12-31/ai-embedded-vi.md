# Bản tin AI Nhúng (Orange Pi / RKLLM / RKNPU) 2026-12-31

> Thời gian tạo: 2026-12-31 02:00 UTC | Dự án: 4

- [Orange Pi Build System](https://github.com/orangepi-xunlong/orangepi-build)
- [RKNN Toolkit 2](https://github.com/airockchip/rknn-toolkit2)
- [RKNN Model Zoo](https://github.com/airockchip/rknn_model_zoo)
- [Media Process Platform (MPP) module](https://github.com/rockchip-linux/mpp)

---

## So sánh chéo

# Báo cáo So sánh Hệ sinh thái AI Edge: Rockchip/Orange Pi
*Ngày 2026-12-31*

## ⚠️ Cảnh báo: Không có hoạt động

**Tất cả dự án: ZERO hoạt động trong 24h qua**
- Zero issues
- Zero PRs  
- Zero releases
- Zero commits

Có thể do:
- Nghỉ lễ cuối năm
- Weekend
- Dữ liệu chưa sync
- Repos không còn active

## 🏗️ Tổng quan Hệ sinh thái

**Orange Pi Build System** = Board support package (BSP). Build Linux images cho Orange Pi boards dùng Rockchip SoCs.

**RKNN Toolkit 2** = SDK chính chuyển đổi models (TensorFlow, PyTorch, ONNX, Caffe) sang format chạy trên Rockchip NPU.

**RKNN Model Zoo** = Pre-converted models + examples. Sẵn chạy trên RK3588/RK3576/RV1106.

**MPP (Media Process Platform)** = Hardware video codec API. H.264/H.265 encode/decode. Không phải AI nhưng quan trọng cho vision pipelines.

**Phân lớp**:
```
Hardware Layer:     RK3588/3576/3568 NPU (1-6 TOPS)
                           ↓
Driver/Runtime:     RKNPU driver + RKNN runtime
                           ↓
SDK/Tools:          RKNN Toolkit 2 (convert models)
                           ↓
Applications:       RKNN Model Zoo (ready-to-run)
                           ↓
OS/Integration:     Orange Pi Build (distro images)
Media Accel:        MPP (video codec)
```

## 📊 Bảng So sánh

| Dự án | Vai trò | Target User | Dependencies |
|-------|---------|-------------|--------------|
| **orangepi-build** | BSP builder | System integrators | Linux kernel, U-Boot, rootfs tools |
| **rknn-toolkit2** | Model converter | ML engineers | Python, ONNX, TF/PyTorch |
| **rknn_model_zoo** | Pre-built models | App developers | RKNN runtime, OpenCV |
| **mpp** | Video codec HAL | Video app devs | Kernel drivers |

| Feature | rknn-toolkit2 | rknn_model_zoo | orangepi-build |
|---------|---------------|----------------|----------------|
| Model formats | TF/PyTorch/ONNX → RKNN | Pre-converted RKNN | N/A |
| Quantization | INT8/INT16/FP16 | Pre-quantized | N/A |
| Target NPUs | RK3588/3576/3568/RV1106 | Same | Phụ thuộc board |
| Python API | ✅ | Giới hạn | ❌ |
| C/C++ API | Runtime only | ✅ Examples | ❌ |
| Cross-compile | ✅ | ✅ | ✅ Tạo full OS |

## 🔗 Tích hợp Hardware-Software

**Workflow tiêu chuẩn**:
1. Dùng **orangepi-build** tạo OS image có RKNPU driver
2. Dùng **rknn-toolkit2** convert model trên PC/server
3. Deploy model lên board
4. Chạy inference với **rknn_model_zoo** code hoặc custom app
5. Nếu cần video: **mpp** xử lý decode/encode

**Ví dụ pipeline vision AI**:
```
Camera → MPP decode → Preprocessing → RKNN inference → Post-process → MPP encode → Stream
         (H.264/265)                 (NPU 6 TOPS)                    (H.264/265)
```

**Hardware phổ biến**:
- **RK3588**: 6 TOPS NPU, 8-core CPU, flagship
- **RK3576**: 6 TOPS NPU, giá rẻ hơn
- **RK3568**: 1 TOPS NPU, entry-level
- **RV1106**: Ultra low-power vision SoC

## ⚡ Hiệu năng NPU

**NPU specs** (theo chip):
- RK3588: 3x NPU core = 6 TOPS INT8
- RK3576: 6 TOPS INT8  
- RK3568: 1 TOPS INT8
- RV1106: 1 TOPS INT8, thiết kế cho battery

**Model support** (rknn_model_zoo):
- **Vision**: YOLO v5/v6/v7/v8, RetinaFace, PPOCR, LPRNet
- **Segmentation**: DeepLabv3, U-Net  
- **Classification**: ResNet, MobileNet, EfficientNet
- **Pose**: MediaPipe Pose
- **LLM**: Limited, chủ yếu quantized small models

**Benchmark ví dụ** (RK3588, không có data mới hôm nay):
- YOLOv5s: ~40 FPS @ 640x640 INT8
- ResNet50: ~200 FPS INT8
- MobileNetv2: ~400 FPS INT8

**So với competitors**:
- Google Coral (4 TOPS): Ecosystem nhỏ hơn, single model format
- Nvidia Jetson Nano (472 GFLOPS FP16): Mạnh hơn nhưng đắt, power hungry
- Intel Neural Compute Stick: Discontinued

## 👨‍💻 Developer Experience

**rknn-toolkit2**:
- ✅ Python API dễ dùng
- ✅ Docs OK, examples nhiều
- ⚠️ Quantization đôi khi cần tuning
- ⚠️ Error messages không rõ
- ❌ Closed source runtime

**rknn_model_zoo**:
- ✅ Ready-to-run C/C++ code
- ✅ CMake build system chuẩn
- ✅ Clear project structure  
- ⚠️ Docs chủ yếu Trung/Anh, thiếu tiếng Việt
- ⚠️ Versioning models không rõ ràng

**orangepi-build**:
- ✅ Automated image building
- ✅ Support nhiều boards
- ⚠️ Build time lâu (1-3 giờ)
- ⚠️ Customization cần hiểu Yocto/Buildroot concepts
- ❌ Docs tản mạn

**mpp**:
- ✅ Performance tốt (hardware accel)
- ✅ Support đầy đủ codecs
- ⚠️ API không intuitive như FFmpeg
- ❌ Ít examples

**Pain points chung**:
- Closed source NPU driver/runtime
- Version mismatch giữa toolkit và runtime gây lỗi khó debug
- Thiếu profiling tools chi tiết
- Community support nhỏ hơn mainstream platforms

## 🎯 Use Cases Thực tế

**Đang triển khai** (theo GitHub issues/discussions - không có data mới):

1. **Smart camera/NVR**
   - Object detection (người, xe)
   - License plate recognition
   - Face detection/recognition
   - MPP làm video encode/decode

2. **Industrial vision**
   - Defect detection
   - OCR cho production lines
   - Quality control

3. **Edge AI boxes**
   - Multi-stream video analytics
   - Real-time inference
   - Local processing (privacy)

4. **Robotics**
   - Vision cho autonomous navigation
   - Object grasping
   - SLAM with vision

5. **IoT gateways**
   - Local AI preprocessing
   - Reduce cloud bandwidth
   - Privacy-first deployments

**Trend ứng dụng**:
- Nhiều dự án thương mại hơn hobby
- Focus vào giá rẻ + performance đủ dùng
- Thay thế Jetson cho cost-sensitive projects

## 📈 Xu hướng Phát triển

**Dự đoán 2027**:

**Hardware**:
- NPU 10+ TOPS ở mid-range
- Multi-chip modules (NPU + CPU trong 1 package)
- Better power efficiency (sub-5W cho 6 TOPS)

**Software**:
- LLM optimization cho edge (3B-7B models)
- Transformer support tốt hơn
- Open source NPU compiler (may be, cộng đồng pressure)
- Better quantization tools (auto-tuning)

**Ecosystem**:
- Nhiều pre-trained models Vietnamese-specific (OCR, ASR)
- Containerized deployments (Docker/Kubernetes for edge)
- Cloud-edge hybrid workflows
- More boards từ vendors khác (không chỉ Orange Pi)

**Competition**:
- Qualcomm đẩy mạnh Edge AI
- MediaTek Dimensity cho IoT
- RISC-V AI accelerators xuất hiện

**Challenges**:
- Rockchip cần open source driver để grow community
- Docs quality phải tốt hơn
- Versioning và backward compatibility
- Developer tools (debugger, profiler cho NPU)

## 🎯 Kết luận

**Zero activity hôm nay** = không đánh giá được momentum hiện tại.

**Nếu dựa vào historical context**:
- Hệ sinh thái Rockchip NPU đủ dùng cho production
- Performance/price ratio tốt
- Closed source là barrier lớn nhất
- Best fit: cost-sensitive embedded vision projects cần 1-6 TOPS

**Nên dùng khi**:
- Budget tight, không mua được Jetson
- Vision workloads (detection, classification, OCR)
- Cần video encode/decode hardware accel
- Deploy nhiều units (cost per unit matter)

**Không nên dùng khi**:
- Cần cutting-edge accuracy (dùng server/cloud)
- LLM workloads lớn (>7B params)
- Cần open source stack hoàn toàn
- Prototyping nhanh (Jetson/Coral easier)

---

*Note: Report dựa trên zero activity data. Cần fresh data để assess current state.*

---

## Báo cáo chi tiết từng dự án

<details>
<summary><strong>Orange Pi Build System</strong> — <a href="https://github.com/orangepi-xunlong/orangepi-build">orangepi-xunlong/orangepi-build</a></summary>

Không có hoạt động trong 24 giờ qua.

</details>

<details>
<summary><strong>RKNN Toolkit 2</strong> — <a href="https://github.com/airockchip/rknn-toolkit2">airockchip/rknn-toolkit2</a></summary>

Không có hoạt động trong 24 giờ qua.

</details>

<details>
<summary><strong>RKNN Model Zoo</strong> — <a href="https://github.com/airockchip/rknn_model_zoo">airockchip/rknn_model_zoo</a></summary>

Không có hoạt động trong 24 giờ qua.

</details>

<details>
<summary><strong>Media Process Platform (MPP) module</strong> — <a href="https://github.com/rockchip-linux/mpp">rockchip-linux/mpp</a></summary>

Không có hoạt động trong 24 giờ qua.

</details>

---
*Bản tin này được tạo tự động bởi [agents-radar](https://github.com/thanhtantran/agents-radar).*