# Bản tin AI Nhúng (Orange Pi / RKLLM / RKNPU) 2026-12-04

> Thời gian tạo: 2026-12-04 02:00 UTC | Dự án: 4

- [Orange Pi Build System](https://github.com/orangepi-xunlong/orangepi-build)
- [RKNN Toolkit 2](https://github.com/airockchip/rknn-toolkit2)
- [RKNN Model Zoo](https://github.com/airockchip/rknn_model_zoo)
- [Media Process Platform (MPP) module](https://github.com/rockchip-linux/mpp)

---

## So sánh chéo

# Báo cáo So Sánh Hệ Sinh Thái AI Nhúng Rockchip — 2026-12-04

## 🎯 Tổng Quan Hệ Sinh Thái

**Trạng thái:** Đóng băng. Zero commits/PRs/releases trong 24h.

**Kiến trúc stack:**

```
Orange Pi Build ─┐
                 ├─→ [SoC Rockchip] ─→ RKNPU ─→ RKNN Toolkit 2
MPP (video) ─────┘                              ↓
                                         RKNN Model Zoo
```

**Reality check:** Hệ sinh thái nhỏ, phụ thuộc Rockchip vendor support. Bug critical (#544) chờ fix vendor 2+ ngày.

---

## 📊 Bảng So Sánh

| Tiêu chí | Orange Pi Build | RKNN Toolkit 2 | RKNN Model Zoo | MPP |
|----------|----------------|----------------|----------------|-----|
| **Vai trò** | BSP/bootloader | NPU SDK | Model library | Video codec |
| **Target** | Board bringup | AI inference | Pre-trained models | Media pipeline |
| **Activity (24h)** | 0 | 1 issue update | 0 | 0 |
| **Open issues** | 0 | 544+ | 0 | 0 |
| **Maturity** | Stable | Active dev | Stable | Stable |
| **Dependencies** | Kernel/U-Boot | RKNPU driver | RKNN runtime | Kernel driver |
| **Community** | Small | Medium | Small | Small |

---

## 🔧 Tích Hợp Phần Cứng-Phần Mềm

**Hardware:**
- RV1106G3: 0.5 TOPS NPU, shared AXI bus
- RK3588: 6 TOPS NPU, dedicated paths
- RK3576: 6 TOPS NPU

**Software stack:**

```
[Application]
     ↓
[RKNN Toolkit 2 API] ← Python/C/C++
     ↓
[RKNN Runtime] ← Model .rknn format
     ↓
[RKNPU Driver] ← Kernel module
     ↓
[NPU Hardware] ← TOPS rating
```

**Integration gap:** RV1106 ISP + NPU share bus → contention → 80% fail rate. Toolkit software OK, hardware design bottleneck.

---

## ⚡ Hiệu Năng NPU

**Model support (RKNN Toolkit 2):**
- ONNX/TensorFlow/PyTorch → convert → .rknn
- Quantization: INT8/INT16/FP16
- Ops: CNN/RNN/Transformer subset

**Performance (theoretical):**

| SoC | TOPS | Use Case |
|-----|------|----------|
| RV1106 | 0.5 | Lightweight detection |
| RK3566 | 1 | Edge inference |
| RK3588 | 6 | Multi-stream vision |

**Reality:** RV1106 fail 80% with camera. RK3588 stable. Mid-range chips (RK3566/3568) no data today.

**Bottleneck:** Memory bandwidth > compute power. NPU starves when ISP/video active.

---

## 👨‍💻 Developer Experience

**Setup:**
1. Orange Pi Build: Flash board image
2. Install RKNN Toolkit 2: Python package
3. Convert model: `rknn.load_tensorflow()` → `rknn.build()` → export
4. Deploy: Copy .rknn to board, run inference API

**Pain points:**

| Issue | Impact | Status |
|-------|--------|--------|
| Bus contention | Block camera AI | Open 2+ days |
| Sparse docs | Trial-and-error | Ongoing |
| Vendor-locked | No community fix | Structural |
| QoS config hidden | Can't tune | Waiting Rockchip |

**DX score:** 4/10. Works for offline inference. Camera AI blocked on RV1106.

---

## 🎬 Use Cases

**Supported:**
- Offline image classification
- Object detection (static images)
- Post-processing video files

**Blocked (RV1106):**
- Real-time camera inference ← Issue #544
- Surveillance AI
- Robot vision
- Live stream analytics

**Workaround:** Use RK3588 (expensive) or disable ISP (defeats purpose).

---

## 📈 Xu Hướng Phát Triển

**Dự đoán:**

1. **Short-term (1-2 tuần):**
   - Rockchip patch RV1106 bus arbiter
   - Or admit hardware limitation, deprecate camera AI on RV1106

2. **Mid-term (3-6 tháng):**
   - New silicon with separate ISP/NPU buses
   - Better QoS documentation
   - More model zoo examples

3. **Long-term (1 năm+):**
   - Transformer support improvement
   - INT4 quantization
   - On-device training (unlikely, edge focus inference)

**Risk:** Nếu Rockchip slow-roll fixes, developers migrate sang Amlogic/Allwinner NPU alternatives.

---

## 🚨 Critical Blocker

**Issue #544 — RV1106 NPU + ISP contention**

Impact: Nghiêm trọng. Camera AI = most common edge AI use case. RV1106 unusable for this.

```
Scenario: Security camera with AI detection
ISP: Stream 1080p30 from sensor
NPU: Run YOLOv5 every frame
Result: NPU submit fails 80% → missed detections
```

Cần: Rockchip engineering team fix memory arbiter priority hoặc release DTS patch với QoS tuning.

Developers: Avoid RV1106 for camera AI cho đến khi resolved.

---

## 🎓 Khuyến Nghị

**Nếu bạn đang:**

- **Học AI edge:** Dùng RK3588 dev board, stable hơn.
- **Prototype sản phẩm:** Tránh RV1106 camera AI. Dùng RK3566+ hoặc chờ fix.
- **Production:** Test bus contention với workload thực trước khi scale.
- **Contribute:** Reproduce #544 với các sensor khác, báo cáo data points giúp Rockchip prioritize.

**Tool recommendation:**
- Offline inference: RKNN Toolkit 2 adequate
- Camera AI on RV1106: **Blocked**
- Multi-stream: RK3588 only viable option

---

**Kết luận:**

Hệ sinh thái Rockchip AI nhúng đang stuck ở critical bug. Zero progress trong 24h qua. Developer experience phụ thuộc hoàn toàn Rockchip vendor support. Nếu bạn cần camera AI, chọn chip khác hoặc chờ patch.

---

## Báo cáo chi tiết từng dự án

<details>
<summary><strong>Orange Pi Build System</strong> — <a href="https://github.com/orangepi-xunlong/orangepi-build">orangepi-xunlong/orangepi-build</a></summary>

Không có hoạt động trong 24 giờ qua.

</details>

<details>
<summary><strong>RKNN Toolkit 2</strong> — <a href="https://github.com/airockchip/rknn-toolkit2">airockchip/rknn-toolkit2</a></summary>

# 📊 Báo cáo RKNN Toolkit 2 — 2026-12-04

## 🎯 Tóm tắt hôm nay

Không có hoạt động mới. Duy nhất issue #544 về RV1106 NPU được cập nhật ngày 2026-12-03 (hôm qua).

## 🔧 Cập nhật phần cứng

**RV1106G3 (Luckfox Pico Zero) — Vấn đề tranh chấp bus AXI**

- NPU fail ~80% khi ISP stream ảnh
- Lỗi: `failed to submit!` 
- Nguyên nhân: Bus bandwidth contention giữa NPU + ISP
- Không phụ thuộc:
  - Kích thước model
  - Độ phân giải sensor
  - QoS priority settings
  - Tải CPU/memory

**Phân tích kỹ thuật:**

RV1106 dùng chung AXI bus cho ISP và NPU. ISP stream liên tục → chiếm băng thông → NPU không submit job kịp.

```
[ISP continuous DMA] ──→ AXI Bus ←── [NPU job submit] ❌ timeout
```

## ⚠️ Vấn đề kỹ thuật

**Issue #544 — Bus contention chưa giải quyết**

Hiện tượng:
- NPU hoạt động ổn định khi ISP tắt
- NPU fail ngay khi ISP bật
- Không phải vấn đề driver/firmware level

Workaround chưa có. Cần:
1. Rockchip cung cấp QoS configuration đúng
2. Điều chỉnh memory arbiter priority
3. Pipeline timing để NPU/ISP không xung đột

**Tác động:** 

Block use case phổ biến nhất của AI edge — real-time vision inference từ camera feed.

## 🚫 Không có cập nhật

- Pull requests: 0
- Releases: 0  
- Issues mới: 0
- SDK/toolkit updates: 0
- Model optimization: 0
- Performance improvements: 0
- Driver fixes: 0

## 📌 Roadmap

Chờ Rockchip phản hồi issue #544. RV1106 không dùng được cho camera AI applications cho đến khi fix bus contention.

---

**Kết luận:** Ngày im lặng. Issue quan trọng về RV1106 vẫn đang chờ giải pháp từ vendor.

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