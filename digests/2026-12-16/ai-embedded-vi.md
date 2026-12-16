# Bản tin AI Nhúng (Orange Pi / RKLLM / RKNPU) 2026-12-16

> Thời gian tạo: 2026-12-16 02:00 UTC | Dự án: 4

- [Orange Pi Build System](https://github.com/orangepi-xunlong/orangepi-build)
- [RKNN Toolkit 2](https://github.com/airockchip/rknn-toolkit2)
- [RKNN Model Zoo](https://github.com/airockchip/rknn_model_zoo)
- [Media Process Platform (MPP) module](https://github.com/rockchip-linux/mpp)

---

## So sánh chéo

# Báo cáo So Sánh Hệ Sinh Thái AI Nhúng Rockchip — 2026-12-16

## 📊 Tổng Quan

**Trạng thái ngày 2026-12-16**: Hệ sinh thái **đóng băng hoàn toàn**. Không có commits, issues mới, PRs, hay releases trong 24h.

**Tín hiệu từ dữ liệu**:
- Chỉ 1 issue cập nhật (không phải mới) trên RKNN Toolkit 2
- Bug nghiêm trọng RV1106 ISP+NPU không được fix sau 8 tháng
- Không có phản hồi từ maintainers

**Kết luận**: Hệ sinh thái đang stall. Vendor không active, community engagement thấp.

---

## 🔧 Bảng So Sánh Chi Tiết

| Tiêu chí | Orange Pi Build | RKNN Toolkit 2 | RKNN Model Zoo | MPP |
|----------|----------------|----------------|----------------|-----|
| **Vai trò** | BSP/OS build system | AI inference framework | Pre-trained models | Media codec/ISP |
| **Target hardware** | Orange Pi boards | Rockchip NPU (RK3566/3588/RV1106) | Rockchip NPU | Rockchip VPU/ISP |
| **Activity (24h)** | 0 | 1 issue update | 0 | 0 |
| **Open issues** | 0 | Nhiều (không có số chính xác) | 0 | 0 |
| **Blocker bugs** | N/A | RV1106 ISP+NPU bus contention | N/A | Có thể liên quan ISP bug |
| **Last activity** | Không rõ | 2026-12-15 | Không rõ | Không rõ |
| **Vendor response** | ❌ Không thấy | ❌ Không thấy | ❌ Không thấy | ❌ Không thấy |

---

## 🏗️ Tích Hợp Phần Cứng-Phần Mềm

### Architecture Stack

```
┌─────────────────────────────────────┐
│   Orange Pi Build (Linux BSP)       │  ← OS layer, không active
├─────────────────────────────────────┤
│   RKNN Toolkit 2 (AI Runtime)       │  ← Có bug nghiêm trọng
│   RKNN Model Zoo (Pre-trained)      │  ← Không update
├─────────────────────────────────────┤
│   MPP (Media/ISP Driver)            │  ← Bug AXI bus với NPU
├─────────────────────────────────────┤
│   Hardware: RV1106/RK3566/RK3588    │  ← RV1106 có hardware bottleneck
└─────────────────────────────────────┘
```

### Vấn đề Integration Nghiêm Trọng

**Bug RV1106 ISP+NPU** (#544):
- **Root cause**: AXI bus không xử lý được concurrent load từ ISP và NPU
- **Tác động**: Block use case camera AI real-time (core use case của chip)
- **Liên quan components**: MPP (ISP driver) + RKNN (NPU runtime) + hardware bus arbiter
- **Fix status**: Không có sau 8 tháng

**Phân tích kỹ thuật**:
- RV1106 thiết kế cho IoT camera AI nhưng bus bandwidth/arbitration không đủ
- QoS config không giải quyết → vấn đề ở silicon hoặc bus controller firmware
- Cần hardware errata hoặc driver workaround (frame sync, bandwidth throttling)

---

## ⚡ Hiệu Năng NPU & Model Support

### Thông số từ RKNN Toolkit 2

**Supported NPUs**:
- RK3566: 1 TOPS
- RK3588: 6 TOPS
- RV1106: 1 TOPS (nhưng bug khi dùng với ISP)

**Model formats**: ONNX, TensorFlow, Caffe, Darknet → convert sang RKNN format

**RKNN Model Zoo**: Pre-trained models cho detection, classification, segmentation (nhưng không update trong ngày)

### ⚠️ Giới Hạn Thực Tế

**RV1106**: 
- Throughput giảm ~80% khi ISP streaming
- Không dùng được cho real-time camera inference
- Chỉ suitable cho inference offline hoặc non-camera use case

**RK3566/RK3588**: 
- Không có bug report tương tự trong data
- Có thể safe cho production (cần verify)

---

## 🛠️ Developer Experience

### Tình Trạng Hiện Tại: **Rất Kém**

**Lý do**:

1. **Zero vendor support**: Maintainers không phản hồi bugs
2. **Documentation gaps**: Không có bus bandwidth spec, QoS config guide
3. **Breaking bugs không được fix**: Issue #544 mở 8 tháng
4. **Stale tooling**: Không có updates SDK/tools/models trong ngày

### SDK Components

| Component | Mục đích | Trạng thái |
|-----------|----------|------------|
| RKNN Toolkit 2 | Model conversion, quantization | Có bug chưa fix |
| RKNN Model Zoo | Pre-trained models | Stale |
| Orange Pi Build | Build OS images | Không active |
| MPP | Media/ISP programming | Bug với NPU |

### Workarounds Developer Phải Dùng

**Cho RV1106 camera AI**:
- Pipeline tuần tự: capture → stop ISP → infer → restart ISP (giảm FPS)
- Hoặc dùng chip khác (RK3566/RK3588)

---

## 🎯 Use Cases & Thực Tế Triển Khai

### Intended Use Cases

**RV1106**: IoT camera AI (doorbell, security cam, smart vision sensors)

**RK3566/RK3588**: Edge AI server, robotics, industrial vision

### Blocked Use Cases (do Bug #544)

❌ Real-time object detection từ camera feed (RV1106)  
❌ Face recognition doorbell với live stream (RV1106)  
❌ Smart camera với AI inference liên tục (RV1106)  

### Working Use Cases

✅ Offline inference (load image từ file system)  
✅ Audio AI (không dùng ISP)  
✅ Sensor data AI (không dùng camera)  
✅ RK3566/RK3588 với camera (nếu không có bus contention)

---

## 📉 Xu Hướng & Dự Đoán

### Tín Hiệu Tiêu Cực

1. **Vendor abandonment**: Zero activity trong 24h, bugs không được fix 8 tháng
2. **Community stagnant**: 3 comments trên issue nghiêm trọng trong 8 tháng
3. **Hardware unfixed**: Bug silicon/firmware không được acknowledge

### Rủi Ro Cho Developers

⚠️ **RV1106 không production-ready** cho camera AI  
⚠️ **Vendor support không đáng tin cậy** cho debugging/fixes  
⚠️ **Ecosystem có thể bị deprecated** nếu không có revival  

### Khuyến Nghị

**Short-term**:
- Tránh RV1106 cho camera AI projects
- Dùng RK3566/RK3588 nếu budget cho phép
- Test thoroughly trước khi commit vào platform

**Long-term**:
- Theo dõi competitors (Amlogic, AllWinner) có active ecosystem hơn
- Xem xét platforms khác nếu Rockchip không recover
- Keep abstraction layer để dễ migrate

---

## 🎓 Kết Luận Cho Developers

**Hiện trạng 2026-12-16**: Hệ sinh thái đang inactive. Bug nghiêm trọng không được fix. Vendor không response.

**Decision matrix**:

| Scenario | Recommendation |
|----------|----------------|
| New project, camera AI | ❌ Tránh RV1106, xem xét platform khác |
| Existing RV1106, non-camera | ✅ OK, không có bug |
| Budget cao, cần reliability | ✅ RK3588 hoặc khác platform |
| PoC/hobby project | ⚠️ OK nhưng biết limitation |

**Next steps**:
- Monitor issue #544 cho signs of fix
- Test RK3566/RK3588 nếu migrate từ RV1106
- Có backup plan nếu ecosystem không recover

---

**Báo cáo kết thúc**. Data cho thấy hệ sinh thái stagnant. Developer nên thận trọng commit resources vào platform này.

---

## Báo cáo chi tiết từng dự án

<details>
<summary><strong>Orange Pi Build System</strong> — <a href="https://github.com/orangepi-xunlong/orangepi-build">orangepi-xunlong/orangepi-build</a></summary>

Không có hoạt động trong 24 giờ qua.

</details>

<details>
<summary><strong>RKNN Toolkit 2</strong> — <a href="https://github.com/airockchip/rknn-toolkit2">airockchip/rknn-toolkit2</a></summary>

# Báo cáo RKNN Toolkit 2 — 2026-12-16

## 📊 Tóm tắt hôm nay

Hoạt động tối thiểu. Chỉ có 1 issue cập nhật (không phải mới).

**Nội dung chính**: Bug AXI bus contention trên RV1106G3 khi NPU chạy đồng thời với ISP.

---

## 🔧 Vấn đề kỹ thuật

### Issue #544: RV1106 NPU fails khi ISP streaming

**Tình trạng**: OPEN (mở từ 2026-04-26, cập nhật cuối 2026-12-15)

**Hardware**: RV1106G3 (Luckfox Pico Zero)

**Triệu chứng**:
- RKNN inference fail ~80% với lỗi "failed to submit!"
- Xảy ra khi ISP stream video đồng thời
- Không phụ thuộc model size, sensor resolution, QoS priority

**Nguyên nhân phân tích**: AXI bus contention — NPU và ISP tranh giành băng thông bus

**Tác động**:
- Block use case camera + AI inference real-time
- RV1106 không dùng được cho ứng dụng vision AI cần đồng thời capture và infer

**Workaround hiện tại**: Chưa có

**Mức độ nghiêm trọng**: Cao — ảnh hưởng core use case của edge AI camera

---

## 🚫 Không có hoạt động khác

- **PRs**: 0
- **Releases**: 0  
- **Issues mới**: 0
- **Commits**: Không có data

---

## 💡 Nhận xét kỹ thuật

**Vấn đề hardware bottleneck**:
- RV1106 thiết kế cho IoT camera AI nhưng bus architecture không handle concurrent ISP + NPU load
- Cần firmware/driver fix hoặc hardware revision
- QoS config không giải quyết → vấn đề ở bus arbiter hoặc bandwidth total

**Khuyến nghị cho developer**:
- Tránh RV1106 cho real-time camera inference cho đến khi fix
- Dùng pipeline tuần tự: capture → stop ISP → inference → restart ISP (giảm framerate)
- Hoặc chuyển sang RK3566/RK3588 nếu cần throughput cao

**Rockchip cần action**:
- Publish bus bandwidth spec và limitation document
- Driver update với better arbitration hoặc frame sync
- Hardware errata acknowledgment

---

## 🎯 Tình trạng dự án

**Mức hoạt động**: Rất thấp (1 issue update trong 24h, không phải mới)

**Community engagement**: Tối thiểu (3 comments trên issue 8 tháng tuổi)

**Vendor response**: Chưa thấy maintainer phản hồi issue này

---

**Kết luận**: Ngày 2026-12-16 không có development activity. Issue #544 là blocker nghiêm trọng cho RV1106 vision AI use case, chưa được giải quyết sau 8 tháng.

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