# Bản tin AI Nhúng (Orange Pi / RKLLM / RKNPU) 2026-12-06

> Thời gian tạo: 2026-12-06 02:00 UTC | Dự án: 4

- [Orange Pi Build System](https://github.com/orangepi-xunlong/orangepi-build)
- [RKNN Toolkit 2](https://github.com/airockchip/rknn-toolkit2)
- [RKNN Model Zoo](https://github.com/airockchip/rknn_model_zoo)
- [Media Process Platform (MPP) module](https://github.com/rockchip-linux/mpp)

---

## So sánh chéo

# Báo cáo So Sánh Hệ Sinh Thái AI Edge - Rockchip/Orange Pi
**Ngày: 2026-12-06**

## ⚠️ Tình trạng hiện tại

**Không có hoạt động nào trong 24 giờ qua trên tất cả repo.**

Data zero. Không thể phân tích xu hướng, commits, issues, PRs ngày hôm nay.

---

## 1. Tổng Quan Hệ Sinh Thái

### Stack AI Edge Rockchip

```
Hardware Layer: Orange Pi boards (RK3588/RK3576/RK3566)
    ↓
NPU Layer: RKNPU (Neural Processing Unit runtime)
    ↓
Toolkit Layer: RKNN Toolkit 2 (model conversion, quantization)
    ↓
Model Layer: RKNN Model Zoo (pre-optimized models)
    ↓
System Layer: Orange Pi Build (Linux BSP, drivers)
Media Layer: MPP (hardware video encode/decode)
```

**Vai trò:**
- **Orange Pi Build**: Linux distribution, kernel, bootloader cho boards
- **RKNN Toolkit 2**: Convert ONNX/TF/Caffe → RKNN format, optimize cho NPU
- **RKNN Model Zoo**: Ready models (YOLO, ResNet, MobileNet, etc.)
- **MPP**: Hardware-accelerated video codec, kết nối với AI pipeline

---

## 2. Bảng So Sánh

| Tiêu chí | Orange Pi Build | RKNN Toolkit 2 | RKNN Model Zoo | MPP |
|----------|----------------|----------------|----------------|-----|
| **Mục đích** | OS/BSP | AI toolchain | Pre-trained models | Video codec |
| **Target user** | System builder | ML engineer | App developer | Media dev |
| **Language** | Shell/C | Python/C++ | Python | C |
| **NPU support** | Driver level | Full API | Inference only | Indirect (preprocessing) |
| **Learning curve** | High (embedded Linux) | Medium (ML knowledge) | Low (inference API) | Medium (codec API) |
| **Update frequency** | Quarterly | Monthly | Sporadic | Rare |

---

## 3. Tích Hợp Phần Cứng-Phần Mềm

### Pipeline thực tế

```python
# Typical AI camera application flow
1. MPP decode video → YUV frame
2. RKNPU preprocessing (resize, normalize)
3. RKNN inference (YOLO detection)
4. Post-process boxes
5. MPP encode result stream
```

**Điểm mạnh:**
- Zero-copy giữa MPP và RKNPU (share DMA buffer)
- Hardware resize/crop trong MPP trước khi feed NPU
- RK3588: 6 TOPS NPU + 8K video decode cùng lúc

**Điểm yếu:**
- API documentation scattered
- Zero-copy setup phức tạp (phải dùng DRM/DMA-buf)
- Cross-compile nightmare nếu không dùng Orange Pi Build

---

## 4. Hiệu Năng NPU

### Rockchip NPU specs

| SoC | NPU TOPS | INT8 | FP16 | Supported |
|-----|----------|------|------|-----------|
| RK3566 | 1 | ✅ | ❌ | RKNN v1.x |
| RK3576 | 6 | ✅ | ✅ | RKNN v2.x |
| RK3588 | 6 | ✅ | ✅ | RKNN v2.x |

### Model support (RKNN Model Zoo)

**Object Detection:**
- YOLO v5/v7/v8 (best support)
- SSD MobileNet
- RetinaFace

**Classification:**
- ResNet, MobileNet, EfficientNet
- SqueezeNet

**Segmentation:**
- U-Net (limited)
- DeepLab (experimental)

**Giới hạn:**
- Transformer models (BERT, ViT) support kém
- Dynamic shape không hỗ trợ tốt
- Custom operators phải viết plugin C++

### Benchmark ước tính

```
YOLOv5s (640x640, INT8) on RK3588:
  - Inference: ~30ms (~33 FPS)
  - Total pipeline: ~45ms (~22 FPS) with pre/post

MobileNet v2 classification:
  - Inference: ~3ms
```

---

## 5. Developer Experience

### Setup complexity

**Orange Pi Build:**
```bash
# Build entire Linux image
git clone orangepi-build
./build.sh
# Select board, kernel, desktop
# Wait 2-4 hours compile
```
⭐ **1/5** - Phức tạp, compile lâu, documentation thiếu

**RKNN Toolkit 2:**
```python
# Convert model
from rknn.api import RKNN
rknn = RKNN()
rknn.config(target_platform='rk3588')
rknn.load_onnx('model.onnx')
rknn.build(do_quantization=True)
rknn.export_rknn('model.rknn')
```
⭐ **3/5** - API clean, nhưng quantization tuning khó

**RKNN Model Zoo:**
```python
# Run inference
from rknnlite.api import RKNNLite
rknn = RKNNLite()
rknn.load_rknn('yolov5.rknn')
outputs = rknn.inference(inputs=[img])
```
⭐ **4/5** - Dễ nhất, copy-paste examples work

**MPP:**
```c
// Decode video
MppCtx ctx;
mpp_create(&ctx, &mpi);
mpi->control(ctx, MPP_DEC_SET_FRAME_INFO, &frame);
mpi->decode(ctx, packet, &frame);
```
⭐ **2/5** - C API cồng kềnh, examples outdated

### Documentation

- Orange Pi Build: Wiki sparse, rely on Armbian docs
- RKNN Toolkit 2: Chinese docs OK, English poor
- Model Zoo: Examples good, theory missing
- MPP: Doxygen comments only, no tutorials

---

## 6. Use Cases

### Production-ready

✅ **Face detection kiosk**
- RK3588 + RKNN YOLOv5-face
- 1080p 30fps real-time
- Many vendors ship this

✅ **License plate recognition**
- MPP decode stream → RKNN LPR model
- Parking lots, toll booths

✅ **Smart doorbell**
- Low power RK3566
- Person detection trigger recording

### Experimental

⚠️ **LLM inference**
- Llama 2 7B quantized
- Too slow (~2 tokens/sec on RK3588)
- Wait for RKLLM framework (in development)

⚠️ **Multi-object tracking**
- DeepSORT on RKNN
- Performance marginal

❌ **Real-time segmentation**
- Semantic seg too heavy
- Instance seg worse

---

## 7. Xu Hướng Phát Triển

### Q1-Q2 2027 dự đoán

**RKLLM launch:**
- Rockchip announce LLM-specific runtime
- Target: 3-7B parameter models
- INT4 quantization support
- Could enable local voice assistants

**RK3576 adoption:**
- Cheaper than RK3588, same 6 TOPS
- More Orange Pi boards with 3576
- Replace RK3566 in mid-range

**Software maturity:**
- RKNN Toolkit 3.0 (rumored)
- Better transformer support
- Unified docs (Chinese/English parity)

### Ecosystem gaps

**Thiếu:**
- No ROS 2 integration
- Edge TPU/Hailo competitor positioning unclear
- Cloud training → edge deploy workflow chưa smooth
- PyTorch Mobile style framework

**Cần:**
- Docker containers with pre-built toolchain
- Model compression tutorials (pruning + quantization)
- Benchmark suite (MLPerf edge-style)

---

## Kết Luận

**Điểm mạnh:**
- Hardware price/performance tốt (RK3588 ~$150)
- Vertical integration (SoC → tools → models)
- Production deployment đã có cases

**Điểm yếu:**
- Developer experience cần polish
- Documentation fragmented
- Transformer/LLM support yếu (đang improve)

**Recommended entry:**
1. Mua Orange Pi 5 Plus (RK3588)
2. Flash official image (skip Orange Pi Build lần đầu)
3. Chạy RKNN Model Zoo examples
4. Sau đó học RKNN Toolkit 2 để convert model riêng

**Không recommend cho:**
- Research mới (dùng NVIDIA Jetson flexibility hơn)
- Transformer models heavy (wait RKLLM)
- Teams không có Linux embedded experience

---

**Note:** Report này base trên knowledge cutoff và public info. Actual activity ngày 2026-12-06 là zero, không thể phân tích real-time trends.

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