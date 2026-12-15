# Bản tin AI Nhúng (Orange Pi / RKLLM / RKNPU) 2026-12-15

> Thời gian tạo: 2026-12-15 02:00 UTC | Dự án: 4

- [Orange Pi Build System](https://github.com/orangepi-xunlong/orangepi-build)
- [RKNN Toolkit 2](https://github.com/airockchip/rknn-toolkit2)
- [RKNN Model Zoo](https://github.com/airockchip/rknn_model_zoo)
- [Media Process Platform (MPP) module](https://github.com/rockchip-linux/mpp)

---

## So sánh chéo

# Báo cáo So sánh Hệ sinh thái AI Edge — Rockchip/Orange Pi
**Ngày 2026-12-15**

---

## 🌐 Tổng quan hệ sinh thái

**Trạng thái**: Stagnant với blocking issues nghiêm trọng.

**4 projects tracked, 1 active:**
- **RKNN Toolkit 2**: 5 issues, production-breaking bugs
- **Orange Pi Build, RKNN Model Zoo, MPP**: Zero activity

**Vấn đề lõi**: Hardware mới (RK3576, RV1106) ship với software chưa stable. NPU platform có bugs không có workaround.

---

## 📊 Bảng so sánh

| Tiêu chí | Orange Pi Build | RKNN Toolkit 2 | RKNN Model Zoo | MPP |
|----------|----------------|----------------|----------------|-----|
| **Activity 24h** | Không | 5 issues | Không | Không |
| **Platform support** | Build system cho SBC | RK3576, RK3588, RV1106 | Pre-converted models | Media codec |
| **Critical bugs** | N/A | 4 blocking | N/A | N/A |
| **Dependency issues** | N/A | NumPy 2.x incompatible | N/A | N/A |
| **Hardware bugs** | N/A | AXI contention, w4a16 auto-convert | N/A | N/A |
| **Community** | Inactive | Active (25 comments 1 issue) | Inactive | Inactive |
| **Production ready** | Unknown | **No** (3576/1106) | Unknown | Unknown |

---

## ⚙️ Tích hợp phần cứng-phần mềm

### Hardware status

**RK3576** (Mới nhất):
- NPU tự động convert weight → w4a16
- **Loss**: 13 điểm precision vs RK3568
- Không có cách disable
- **Verdict**: Blocking production deployment

**RV1106G3** (Ultra-low-power edge):
- AXI bus shared NPU + ISP
- NPU fail 80% khi camera streaming
- QoS tuning không fix được
- **Verdict**: Không dùng được cho real-time camera AI

**RK3588** (Flagship):
- Memory safety bug trong `rknn_set_io_mem`
- Buffer overflow risk
- Xảy ra với driver 0.9.8 + librknnrt 2.5.0
- **Verdict**: Data corruption risk

### Software stack issues

**RKNN Toolkit 2 v2.3.2:**
- ONNX 1.20.0 incompatible (11 ngày chưa fix)
- NumPy 2.4 incompatible → block Ultralytics YOLO export
- 3 platform-specific bugs chưa có timeline

**Gap lớn**: Hardware ship trước software stable.

---

## 🚀 Hiệu năng NPU

### Model support
- ONNX conversion: Broken với ONNX 1.20.0
- Ultralytics YOLO: Block bởi NumPy dependency
- Pre-trained models: Model Zoo không update

### Precision degradation
**RK3576**:
- Auto w4a16 quantization mất 13 điểm accuracy
- RK3568 không có vấn đề → regression

**Root cause**: Platform firmware/driver tự động convert weight, không expose control flag.

### Throughput
Không có benchmark mới. RV1106 không test được do AXI contention.

---

## 👨‍💻 Developer Experience

### SDK & Tools
**RKNN Toolkit 2:**
- ❌ Dependency hell: NumPy, ONNX version conflicts
- ❌ Platform-specific bugs không document
- ❌ Timeline fix không rõ
- ✅ Community active (25 comments 1 issue)

**Model Zoo:**
- ❌ Zero update
- ❌ Không có models cho hardware mới
- ❌ Không có conversion examples cho new platforms

**Documentation:**
- Không thấy update về known issues
- Memory safety bug không document trong API docs
- w4a16 behavior không document

### Build system
**Orange Pi Build:**
- Zero activity
- Không biết support RK3576/RV1106 chưa

**Verdict**: Painful. Breaking changes không communicate, bugs không có ETA.

---

## 💡 Use Cases (từ issues)

### Active deployments bị block

1. **Ultralytics YOLO trên Rockchip**
   - Export từ YOLO → RKNN fail
   - NumPy 2.4 incompatibility
   - Reported bởi Ultralytics maintainer → high impact

2. **Production trên RK3576**
   - Precision loss 13 điểm không acceptable
   - Không có workaround
   - Nhiều users gặp (10+ reactions)

3. **Camera AI trên RV1106**
   - Real-time inference + ISP fail
   - NPU submissions drop 80%
   - Use case: edge camera với ultra-low power

### Impact
- Edge AI camera: Blocked trên 1106
- Production deployment: Blocked trên 3576
- Model conversion pipeline: Broken với modern toolchain

---

## 📈 Xu hướng phát triển

### Trend hiện tại

**Hardware outpacing software**:
- RK3576, RV1106 ship nhưng software stack immature
- Bugs không có timeline fix
- Zero activity trên Model Zoo, Build System

**Ecosystem fragmentation**:
- Mỗi platform có bugs riêng
- Không có unified testing/validation
- 3576 regression vs 3568 → QA process yếu

**Dependency management crisis**:
- NumPy 2.x breaking change không handle
- ONNX version pinning quá chặt
- Python ecosystem moving faster than RKNN

### Dự đoán 3-6 tháng tới

**Pessimistic scenario** (nếu không có update major):
- RK3576 adoption chậm do precision issue
- RV1106 limited to non-camera use cases
- Developers migrate sang platforms khác (Hailo, Jetson Orin Nano)

**Optimistic scenario** (nếu Rockchip focus fix):
- Firmware update cho RK3576 disable w4a16 auto-convert
- Driver fix cho RV1106 AXI arbitration
- RKNN Toolkit 2 v2.4 với NumPy 2.x support

**Likely outcome**: 2-3 tháng fix critical bugs. Model Zoo và Build System continue stagnant.

### Khuyến nghị cho developers

**Hiện tại**:
- **Avoid** RK3576 cho production (precision loss)
- **Avoid** RV1106 cho camera AI (AXI contention)
- **Pin** NumPy <2.0, ONNX <1.20
- **Use** RK3588 với caution (memory safety bug)

**Wait for**:
- Official statement về RK3576 w4a16 fix
- Driver update cho RV1106
- RKNN Toolkit 2 v2.4+

**Alternative platforms** nếu không đợi được:
- Hailo-8/8L (mature software stack)
- NVIDIA Jetson Orin Nano (heavyweight nhưng stable)
- Google Coral (limited models nhưng zero-config)

---

## ⚠️ Kết luận

**Ecosystem health: Critical.**

Blocking bugs trên 3/4 active platforms. Zero movement trên tooling repos. Hardware-software integration gap growing.

**Production readiness: RK3588 only** (với caveat về memory bug).

**Timeline recovery: Unknown.** Không có public roadmap hay ETA cho fixes.

**Recommendation: Hold** cho new projects. Wait for v2.4 toolkit + firmware updates.

---

## Báo cáo chi tiết từng dự án

<details>
<summary><strong>Orange Pi Build System</strong> — <a href="https://github.com/orangepi-xunlong/orangepi-build">orangepi-xunlong/orangepi-build</a></summary>

Không có hoạt động trong 24 giờ qua.

</details>

<details>
<summary><strong>RKNN Toolkit 2</strong> — <a href="https://github.com/airockchip/rknn-toolkit2">airockchip/rknn-toolkit2</a></summary>

# Báo cáo RKNN Toolkit 2 — 2026-12-15

## 📊 Tóm tắt hôm nay

5 issues hoạt động, không có PR hay release mới. Tập trung vào 3 vấn đề lớn:
- RK3576 tự động chuyển weight sang w4a16 → mất 13 điểm precision
- RV1106 NPU fail khi ISP streaming (AXI bus contention)
- Incompatibility với NumPy 2.x

## 🔧 Cập nhật phần cứng

### RK3576
- **Issue #594**: Platform tự động convert weight → w4a16_weight khi export model
- Precision giảm 13 điểm so với RK3568 (không có vấn đề này)
- Xảy ra ngay cả khi không config quantization
- Team vẫn chưa có fix hay workaround

### RV1106G3 (Luckfox Pico Zero)
- **Issue #544**: NPU fail ~80% khi ISP stream
- Error: "failed to submit!"
- Root cause: AXI bus contention giữa NPU và ISP
- Thử QoS priority tuning không giải quyết được
- Vấn đề xuất hiện với mọi model size và sensor resolution

## 🤖 Tích hợp AI/LLM

Không có update trực tiếp về model optimization hay RKLLM features.

## ⚡ Hiệu năng & Benchmark

**RK3576 precision degradation:**
- w4a16 weight conversion gây mất 13 điểm accuracy
- RK3568 không có vấn đề → regression trên platform mới
- Blocking issue cho production deployment trên 3576

## 🛠️ Hỗ trợ phần mềm

### Compatibility issues
**Issue #477**: rknn-toolkit2 2.3.2 không tương thích ONNX 1.20.0
- Error trong `rknn.api.rknn_log`
- Vẫn chưa có fix official sau 11 ngày

**Issue #596**: Build fail với NumPy 2.4
- TypeError trong `_p_fuse_mul_into_sdpa` 
- Impact: Ultralytics YOLO export (`yolo export format=rknn`) bị block
- Reported bởi Ultralytics maintainer

## 🐛 Vấn đề kỹ thuật

### Critical bugs

**Issue #595**: Memory safety bug trong `rknn_set_io_mem`
- Platform: RK3588, RKNPU driver 0.9.8, librknnrt 2.5.0
- Accept output buffer nhỏ hơn `size_with_stride` → NPU write past buffer
- Chỉ xảy ra khi `rknn_inputs_set` được call trước
- Buffer overflow risk → data corruption/crashes

**Issue #544**: AXI bus contention (RV1106)
- NPU và ISP tranh bus → NPU submissions fail
- Không có workaround hiện tại
- Impact: Không thể chạy inference realtime với camera

**Issue #594**: w4a16 auto-conversion (RK3576)
- Không có cách disable conversion
- Team đang tìm giải pháp

## 👥 Cộng đồng & Use cases

### Active use cases
- Ultralytics YOLO deployment trên Rockchip (#596)
- Production deployment trên RK3576 bị block (#594)
- Edge AI với camera trên RV1106 fail (#544)

### Community feedback
- 10 thumbs up cho ONNX compatibility issue → nhiều người gặp
- Discussion active trên RK3576 weight issue (25 comments)

## 🗺️ Roadmap

**Blocking issues cần fix urgent:**
1. RK3576 w4a16 auto-conversion → precision loss
2. NumPy 2.x compatibility
3. RV1106 AXI bus contention
4. Memory safety trong `rknn_set_io_mem`

**Chưa thấy:**
- Timeline fix
- Workaround official
- Driver/firmware updates cho AXI issue

---

**Trend**: Nhiều platform-specific bugs xuất hiện trên hardware mới (3576, 1106). Software stack chưa stable cho production. NumPy dependency cần update.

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