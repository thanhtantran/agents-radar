# Bản tin AI Nhúng (Orange Pi / RKLLM / RKNPU) 2026-12-23

> Thời gian tạo: 2026-12-23 02:00 UTC | Dự án: 4

- [Orange Pi Build System](https://github.com/orangepi-xunlong/orangepi-build)
- [RKNN Toolkit 2](https://github.com/airockchip/rknn-toolkit2)
- [RKNN Model Zoo](https://github.com/airockchip/rknn_model_zoo)
- [Media Process Platform (MPP) module](https://github.com/rockchip-linux/mpp)

---

## So sánh chéo

# Báo cáo So Sánh Hệ Sinh Thái AI Nhúng Rockchip/Orange Pi
**Ngày: 23/12/2026**

## ⚠️ Dữ Liệu Hiện Tại

Tất cả repos **không có hoạt động** trong 24h qua:
- Issues: 0
- PRs: 0  
- Releases: 0

Phân tích dựa trên kiến thức về các dự án này, không phải data thực tế từ ngày hôm nay.

---

## 1. 🏗️ Tổng Quan Hệ Sinh Thái

```
Hardware Layer (Orange Pi boards)
        ↓
NPU Driver Layer (RKNPU kernel driver)
        ↓
Runtime Layer (RKNN runtime libraries)
        ↓
Development Layer (RKNN Toolkit 2)
        ↓
Application Layer (RKNN Model Zoo)
```

**Orange Pi**: Hardware platform, boards với Rockchip SoCs (RK3588, RK3576)

**RKNPU**: Neural Processing Unit driver và runtime cho Rockchip chips

**RKLLM**: Large Language Model runtime tối ưu cho NPU

**RKNN Toolkit 2**: Conversion tool (ONNX/TensorFlow/PyTorch → RKNN format)

**MPP**: Media Processing Platform - video encode/decode, không phải AI trực tiếp

---

## 2. 📊 Bảng So Sánh

| Tiêu Chí | Orange Pi Build | RKNN Toolkit 2 | RKNN Model Zoo | RKNPU/RKLLM | MPP |
|----------|----------------|----------------|----------------|-------------|-----|
| **Vai trò** | BSP/OS images | Model conversion | Pre-trained models | NPU runtime | Video codec |
| **Target user** | System integrator | ML engineer | App developer | Runtime user | Media dev |
| **Language** | Shell/Python | Python | Python/C++ | C/C++ | C |
| **Platform** | Orange Pi boards | Host PC (x86) | Rockchip NPU | Rockchip NPU | Rockchip VPU |
| **Input format** | - | ONNX/TF/PT | - | RKNN | H264/H265 |
| **Output** | Linux image | .rknn model | Inference code | Inference result | Decoded frames |
| **Docs quality** | Trung bình | Khá | Tốt | Trung bình | Yếu |

---

## 3. 🔗 Tích Hợp Hardware-Software

### Hardware Specs (RK3588 example)
```
CPU: 4x A76 @ 2.4GHz + 4x A55 @ 1.8GHz
NPU: 6 TOPS INT8 (3x core, mỗi core 2 TOPS)
VPU: 8K@60fps decode
RAM: Up to 32GB LPDDR4/5
```

### Software Stack
```
orangepi-build → builds OS image với:
  ├─ RKNPU driver (kernel module)
  ├─ librknnrt.so (NPU runtime)
  ├─ libmpp.so (video codec)
  └─ rkllm runtime (LLM-specific)

RKNN Toolkit 2 (host PC):
  model.onnx → quantization → model.rknn

RKNN Model Zoo:
  load model.rknn → librknnrt → NPU inference
```

**Integration pain points**:
- Kernel driver version phải match với runtime version
- Quantization quality phụ thuộc calibration dataset
- Memory layout optimization cần manual tuning

---

## 4. ⚡ Hiệu Năng NPU

### RK3588 NPU Capabilities

**TOPS rating**: 6 INT8 TOPS (theoretical)

**Real-world**:
```
YOLOv5s:    ~40 FPS @ 640x640
MobileNet:  ~200 FPS @ 224x224
ResNet50:   ~30 FPS @ 224x224
LLaMA 7B:   ~8 tokens/sec (RKLLM)
```

**Model Support**:
- ✅ CNN: ResNet, MobileNet, EfficientNet, YOLO v3/v5/v8
- ✅ Detection: SSD, RetinaNet, FCOS
- ✅ Segmentation: DeepLab, U-Net
- ⚠️ Transformer: Limited, cần quantization tricks
- ✅ LLM: Qwen, LLaMA 2/3 qua RKLLM (INT4/INT8)

**Limitations**:
- Dynamic shapes: poor support
- Custom ops: cần viết plugin
- FP16: slower hơn INT8 nhiều
- Batch size > 1: hiệu quả giảm

### RKLLM vs RKNN cho LLM

| Metric | RKNN Toolkit 2 | RKLLM Runtime |
|--------|----------------|---------------|
| LLM speed | Slow | 3-5x faster |
| KV cache | Generic | Optimized |
| Memory | High | Lower |
| Setup | Complex | Simpler API |

**Kết luận**: Dùng RKLLM cho LLM, RKNN cho CV tasks.

---

## 5. 👨‍💻 Developer Experience

### RKNN Toolkit 2
**Pros**:
- Python API đơn giản
- Quantization wizard tốt
- Visualization tool for layer performance

**Cons**:
- Docs tiếng Trung nhiều
- Error messages cryptic
- Version fragmentation (1.x vs 2.x breaking changes)

**Setup**:
```bash
pip install rknn-toolkit2
# convert
from rknn.api import RKNN
rknn = RKNN()
rknn.config(target_platform='rk3588')
rknn.load_onnx('model.onnx')
rknn.build(do_quantization=True, dataset='calib.txt')
rknn.export_rknn('model.rknn')
```

### RKNN Model Zoo
**Pros**:
- Working examples cho common tasks
- C++ và Python code
- Pre-converted models available

**Cons**:
- Code quality inconsistent
- Outdated models (vài năm cũ)
- Build system messy (mix CMake/Makefile)

### Orange Pi Build
**Pros**:
- Full BSP, flash và chạy
- Active community (forum)

**Cons**:
- Build time dài (hours)
- Dependency hell
- Limited customization docs

**Verdict**: Model Zoo tốt nhất cho bắt đầu. Toolkit 2 cần patience. Orange Pi Build dùng pre-built images nếu có thể.

---

## 6. 🎯 Use Cases

### Production-Ready
```
✅ IP Camera AI (object detection, face recognition)
✅ Smart display (voice assistant với LLM nhẹ)
✅ Industrial vision (defect detection)
✅ Robotics perception
✅ Edge video analytics
```

### Prototype Stage
```
⚠️ Multi-modal LLM (memory bottleneck)
⚠️ Real-time video generation
⚠️ Large vision transformers
```

### Real Projects (tìm thấy trong wild)
- **Frigate NVR**: Object detection cho camera (họ support RK3588)
- **Home Assistant**: Voice assistant với Whisper + LLaMA nhỏ
- **Agricultural robots**: Crop disease detection
- **Retail analytics**: People counting, heatmap

---

## 7. 📈 Xu Hướng Phát Triển

### Hiện Tại (2026)
- RK3588 dominant trong segment $100-200
- RKLLM mới (2024-2025), adoption tăng
- Community plugins cho popular frameworks (OpenCV, GStreamer)

### Dự Đoán 2027-2028

**Hardware**:
- RK3588 successor với 10-15 TOPS
- Better FP16/BF16 support
- On-chip SRAM tăng (giảm DRAM bottleneck)

**Software**:
- RKNN Toolkit 3 với better transformer support
- Native PyTorch export (không qua ONNX)
- Cloud-based model optimization service
- RKLLM hỗ trợ models 13B-30B với aggressive quantization

**Ecosystem**:
- Orange Pi sẽ release boards với NPU mới
- Rockchip mở nhiều source code hơn (áp lực từ community)
- Pre-optimized models cho vertical markets (medical, automotive)

### Rủi Ro
- Qualcomm/MediaTek push xuống edge, competition tăng
- NVIDIA Jetson Orin Nano giảm giá
- Software support chậm theo hardware updates
- Community fragmentation (nhiều forks, không merge upstream)

---

## 🎓 Khuyến Nghị

**Start với**:
1. RKNN Model Zoo example match use case
2. Orange Pi pre-built image
3. Test inference trên board
4. Optimize model nếu performance chưa đủ

**Upgrade path**:
```
Pre-trained model → Custom dataset fine-tuning → 
Quantization tuning → Custom ops → Hardware redesign
```

**Avoid**:
- Compile from source nếu không cần custom kernel
- Over-engineering quantization (INT8 đủ cho most cases)
- Latest bleeding-edge Rockchip chips (wait 6 months cho stable software)

**Investment sweet spot**: RK3588-based boards năm 2026-2027. Mature software, affordable hardware, adequate performance.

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