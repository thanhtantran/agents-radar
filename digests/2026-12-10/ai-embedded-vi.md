# Bản tin AI Nhúng (Orange Pi / RKLLM / RKNPU) 2026-12-10

> Thời gian tạo: 2026-12-10 02:00 UTC | Dự án: 4

- [Orange Pi Build System](https://github.com/orangepi-xunlong/orangepi-build)
- [RKNN Toolkit 2](https://github.com/airockchip/rknn-toolkit2)
- [RKNN Model Zoo](https://github.com/airockchip/rknn_model_zoo)
- [Media Process Platform (MPP) module](https://github.com/rockchip-linux/mpp)

---

## So sánh chéo

# 🔥 Hệ sinh thái AI nhúng Rockchip: Báo cáo 2026-12-10

## 1. Tổng quan hệ sinh thái

**Trạng thái:** Stagnant với critical bugs chưa fix.

Rockchip xây stack AI edge 3 tầng:
- **Hardware (Orange Pi):** Boards với NPU RK3576/RK3588
- **Neural Network (RKNN):** Toolkit convert models + runtime
- **Media (MPP):** Video encode/decode cho vision pipeline

**Vấn đề lớn:** Các layer không sync. Hardware sẵn, software rất nhiều lỗi.

---

## 2. Bảng so sánh

| Tiêu chí | Orange Pi Build | RKNN Toolkit 2 | RKNN Model Zoo | MPP |
|----------|----------------|----------------|----------------|-----|
| **Hoạt động 24h** | 0 | 5 issues | 2 issues | 1 issue |
| **Mức độ nghiêm trọng** | N/A | 🔴 Critical | 🟡 High | 🔴 Critical |
| **Bugs chính** | - | Quantization sai, regression 2.5.0 | INT8 fail, batch>1 fail | AVBR bitrate collapse |
| **Hardware target** | RK3xxx | RK3576/3588/3568 | RK3588 | RK3576 |
| **Developer response** | - | Chậm | Rất chậm | Chưa có |
| **Production-ready** | ✅ | ❌ | ❌ | ❌ |

---

## 3. Tích hợp phần cứng-phần mềm

### Hardware có nhưng software không theo kịp

**NPU specs (trên giấy):**
- RK3576: 6 TOPS INT8
- RK3588: 6 TOPS INT8  
- RK3568: Thấp hơn

**Thực tế:**
- RK3576 auto-convert weights về w4a16 → **mất 13 điểm accuracy** (#594)
- RK3576 w4a16 group quantization reuse scale sai → **incorrect inference** (#590)
- RK3588 6-D tensor ops → **silent all-zero output** (#587)

**Pattern:** Mỗi chip có quirks riêng. Code chạy RK3568 fail RK3576. Toolkit không abstract đủ.

### Video pipeline integration

MPP (media) + RKNN (neural) phải chạy song song cho vision use-cases (detect + encode).

**Bug blocking:** AVBR bitrate collapse (#1027) làm streaming quality xuống. Encode sai → không dùng được cho real-time inference output.

**Verdict:** Hardware-software gap lớn. Cần 6+ tháng stabilize software stack.

---

## 4. Hiệu năng NPU

### Benchmarks thiếu, bugs nhiều

Không có benchmark data mới. Issues tập trung vào **correctness** không phải **performance**.

**Model support:**

| Model type | FP32 | INT8 | W4A16 | Batch>1 |
|------------|------|------|-------|---------|
| CNN (YOLO) | ✅ | ✅ | ⚠️ | ❌ |
| Transformer (Whisper) | ⚠️ | ❌ | ❌ | ❌ |
| Generic ONNX | ✅ | ⚠️ | ⚠️ | ⚠️ |

**Giải thích:**
- ✅ Chạy được
- ⚠️ Chạy nhưng có bugs hoặc giới hạn
- ❌ Không chạy hoặc output sai

**Whisper INT8 (#314):** Mọi cách quantize đều fail. FP32 chạy nhưng chậm, không có số liệu cụ thể.

**YOLOv11 batch inference (#307):** Batch=1 OK, batch>1 conversion fail. Throughput bị giới hạn.

**Kết luận NPU:** Chỉ dùng được cho simple CNN models FP32/INT8. Modern architectures (Transformers) chưa support.

---

## 5. Developer Experience

### Toolkit: Nhiều bẫy, ít docs

**RKNN Toolkit 2:**
- Version 2.5.0 có nhiều regression vs 2.3.2
- Không có migration guide
- Auto-quantization xảy ra ngầm, không có opt-out
- Error messages không rõ ràng (REGTASK bit width...)

**Model Zoo:**
- Activity thấp, maintainer response chậm
- Issue #307 không reply sau 2 tháng
- Examples có nhưng không cover edge cases

**MPP:**
- C API, không có Python bindings
- Bug trong core rate control logic → code quality đáng ngờ

**Workarounds từ community:**
```bash
# Whisper: dùng FP32, chấp nhận chậm
# YOLO: batch=1, loop thủ công
# AVBR: switch sang CBR hoặc tăng bitrate
```

**So với competitors:**
- TensorFlow Lite: docs tốt hơn, quantization stable hơn
- ONNX Runtime: dynamic shapes OK
- OpenVINO (Intel): tooling mature hơn nhiều

**Verdict:** DX kém. Phải debug nhiều, pin toolkit versions, tránh features mới.

---

## 6. Use Cases

### Production bị block bởi bugs

**Speech recognition (Whisper on RK3588):**
- Target: Orange Pi 5 Pro, embedded voice assistant
- Blocker: INT8 fail, FP32 power/latency không chấp nhận được
- Status: 🔴 Blocked

**Multi-camera object detection (YOLOv11):**
- Target: RK3588 security cameras
- Blocker: Batch=1 → throughput thấp
- Workaround: Software batching, sacrifice latency
- Status: 🟡 Degraded

**Low-bitrate streaming + AI:**
- Target: RK3576 IoT cameras với edge inference
- Blocker: MPP AVBR bitrate collapse
- Status: 🔴 Blocked

**Working use-cases:**
- Simple YOLO detection batch=1
- CNN classification FP32
- Video transcode (không AI)

**Kết luận:** Chỉ simple cases chạy được. Complex/modern AI workflows blocked.

---

## 7. Xu hướng phát triển

### Dự đoán 6-12 tháng tới

**Nếu Rockchip fix bugs:**
- Q1 2027: Stable quantization cho CNN
- Q2 2027: Whisper INT8 support
- Q3 2027: Batch inference stable

**Nếu không fix (khả năng cao dựa vào response time):**
- Developers chuyển sang alternatives:
  - Jetson Orin Nano (NVIDIA)
  - Hailo-8 (dedicated AI accelerator)
  - Coral TPU (Google)
  - Intel NPUs với OpenVINO

**Gaps cần fill:**
- Transformer quantization mature
- Dynamic shapes support
- Per-chip quirks abstracted away
- Docs + migration guides
- Faster maintainer response

**Signal từ activity:**
- 0 PRs across all repos
- Issues mở nhiều, close ít
- Community tự troubleshoot

**Verdict:** Hệ sinh thái đang stagnant. Không có signs của active development. Risk cao cho production adoption.

---

## 🎯 Khuyến nghị cho developers

**Nếu bắt đầu dự án mới:**
- ❌ Tránh Rockchip cho production AI
- ✅ Prototype OK, nhưng plan migration path

**Nếu đã invest vào RK3xxx:**
- Pin toolkit 2.3.2, không upgrade 2.5.0
- Dùng FP32 cho models quan trọng
- Test kỹ trên hardware target, không tin simulation
- Có backup plan với CPU fallback

**Nếu cần AI edge ngay:**
- Jetson: mature nhất, đắt nhất
- Hailo-8: performance tốt, ecosystem nhỏ
- Coral: chỉ cho TFLite, niche
- Intel NPU: Windows/x86, không ARM

**Timeline:**
- POC: RK3xxx OK
- MVP: Risk trung bình
- Production: ❌ Chờ bugs fix hoặc dùng platform khác

---

## Báo cáo chi tiết từng dự án

<details>
<summary><strong>Orange Pi Build System</strong> — <a href="https://github.com/orangepi-xunlong/orangepi-build">orangepi-xunlong/orangepi-build</a></summary>

Không có hoạt động trong 24 giờ qua.

</details>

<details>
<summary><strong>RKNN Toolkit 2</strong> — <a href="https://github.com/airockchip/rknn-toolkit2">airockchip/rknn-toolkit2</a></summary>

# Báo cáo RKNN Toolkit 2 - 2026-12-10

## 📊 Tóm tắt hôm nay

Hoạt động tập trung vào **5 issues đang mở**, không có PR hay release mới. Chủ yếu là bugs liên quan đến quantization, compatibility giữa các phiên bản toolkit, và hardware-specific issues trên RK3576/RK3588.

## 🔧 Cập nhật phần cứng

### RK3576
- **Issue #594**: Auto-convert weights sang `w4a16_weight` trên RK3576 → mất **13 điểm accuracy**
  - RK3568 không có vấn đề này
  - Team đang tìm workaround hoặc config để disable auto-conversion

### RK3588  
- **Issue #583**: Toolkit 2.5.0 xuất hiện lỗi `REGTASK: The bit width of field value exceeds the limit` với fp16 builds (2.3.2 compile clean)
  - Engine size tăng
  - Non-deterministic output
- **Issue #587**: 6-D broadcast `Mul` compile thành all-zeros khi disable `squeeze_nd_mul` (2.5.0)

## 🤖 Tích hợp AI/LLM

### Quantization Issues
- **W4A16 group32 MatMul bug (#590)**: RK3576 reuse group đầu tiên's scale cho tất cả groups
  - Toolkit 2.5.0
  - Export ONNX MatMul với `quantized_dtype="w4a16"`, `quantized_method="group32"`
  - Chạy như INT4-weight 1×1 Conv nhưng sai logic

### Model Optimization
- RK3576 auto-quantize weights về w4a16 ngay cả khi không config quantization → cần option để force keep original precision

## ⚡ Hiệu năng & Benchmark

Không có benchmark data mới. Issues hiện tại đều liên quan đến **accuracy degradation** thay vì performance:
- RK3576 w4a16 auto-conversion: **-13 accuracy points**
- RK3588 6-D broadcast Mul: **all-zero output** (silent failure)

## 🛠️ Hỗ trợ phần mềm

### Toolkit Version Issues
- **2.3.2 vs 2.5.0**: Breaking changes trong fp16 build path (#583)
- **2.3.2**: Clip op crash với mismatched int32/int64 types (#575)
  - Target: RK3576
  - Trigger: ONNX Clip node với omitted `min` input

### SDK Compatibility
Regression giữa toolkit versions → need stable API contract hoặc migration guide

## 🐛 Vấn đề kỹ thuật

### Critical Bugs

1. **#590 - W4A16 group quantization sai**: Scale reuse bug → incorrect inference results
2. **#587 - 6-D broadcast all-zeros**: Silent failure, không có error/warning
3. **#594 - Forced w4a16 conversion**: Không có opt-out option
4. **#583 - 2.5.0 regression**: REGTASK errors, non-deterministic output
5. **#575 - ONNX load crash**: Type mismatch trong Clip op

### Pattern
- Toolkit 2.5.0 có nhiều regression so với 2.3.2
- Hardware-specific bugs (RK3576 ≠ RK3588 ≠ RK3568)
- Quantization logic chưa ổn định

## 👥 Cộng đồng & Use cases

### User Pain Points
- **Accuracy loss**: Users báo cáo precision drop khi deploy lên hardware
- **Version instability**: Phải pin lại toolkit 2.3.2 thay vì dùng latest
- **Hidden behaviors**: Auto-quantization không document rõ

### Deployment Blockers
- RK3576 w4a16 conversion → production models không đạt accuracy target
- 6-D tensor ops → silent failures trong complex architectures (transformers, diffusion models)

## 🗺️ Roadmap

### Cần ưu tiên

1. **Fix w4a16 group quantization logic** (#590) - blocking inference correctness
2. **Add config để disable auto-weight-conversion** (#594) - blocking RK3576 deployment
3. **Fix 6-D broadcast bug** (#587) - silent failure nguy hiểm
4. **Stabilize 2.5.0 fp16 path** (#583) - regression blocker
5. **Handle optional ONNX inputs correctly** (#575) - compatibility issue

### Khuyến nghị
- Thêm integration tests cho quantization paths
- Document hardware-specific behaviors (per-chip quirks)
- Versioned migration guides giữa toolkit releases
- Warning/error thay vì silent accuracy degradation

---

**Tình trạng**: Toolkit đang có nhiều regression và hardware-specific bugs. Community đang chờ fixes cho quantization issues trước khi upgrade lên 2.5.0.

</details>

<details>
<summary><strong>RKNN Model Zoo</strong> — <a href="https://github.com/airockchip/rknn_model_zoo">airockchip/rknn_model_zoo</a></summary>

# 📊 Báo cáo RKNN Model Zoo - 2026-12-10

## 1. 🎯 Tóm tắt hôm nay

Hoạt động thấp. Chỉ có 2 issues cũ được cập nhật comment. Không có PR, release, hay commits mới.

## 2. 🔧 Cập nhật phần cứng

Không có thông tin mới về hardware.

Từ issues:
- **RK3588** vẫn là target chính (Orange Pi 5 Pro, NPU 6 TOPS)
- Chưa có thông báo về board mới hay driver update

## 3. 🤖 Tích hợp AI/LLM

### Issue #314: Whisper INT8 quantization lỗi trên RK3588

**Vấn đề:**
- FP32 → chạy tốt, transcription đúng
- INT8 → output rỗng hoặc lỗi
- User thử nhiều cách: post-training quantization, QAT, hybrid mode
- Không model nào INT8 chạy được

**Cập nhật 2026-12-09:**
- User @dulimov báo cáo thêm: thử quantize từng layer riêng
- Vẫn không giải quyết được

**Nguyên nhân khả năng cao:**
- Whisper encoder-decoder architecture phức tạp
- Dynamic shapes trong attention mechanism không tương thích INT8
- RKNN Toolkit 2 chưa hỗ trợ đủ ops cho Transformer quantization

### Issue #307: Batch size > 1 fail với YOLOv11

**Vấn đề:**
- YOLOv11, YOLOv8 convert lỗi khi batch_size=2
- batch_size=1 → OK
- TensorFlow models với batch>1 → OK

**Cập nhật 2026-12-09:**
- Chưa có response từ maintainers
- User @emrekaragh chờ fix

**Root cause:**
- ONNX export từ Ultralytics hardcode batch=1 trong static graph
- RKNN Toolkit không reshape được dynamic batch cho YOLO-specific ops

## 4. ⚡ Hiệu năng & Benchmark

Không có benchmark mới.

Từ issue context:
- RK3588 NPU: 6 TOPS INT8
- Whisper FP32 chạy được nhưng chậm (không có số liệu cụ thể)
- YOLOv11 batch=1 performance không được mention

## 5. 🛠️ Hỗ trợ phần mềm

**RKNN Toolkit 2:**
- Version hiện tại: không được nêu rõ trong issues
- Limitations lộ ra:
  - Transformer quantization chưa stable
  - Dynamic batch size support yếu
  - Conversion pipeline cho Ultralytics models còn bugs

**Workarounds từ community:**
- Whisper: giữ FP32, chấp nhận chậm
- YOLO: batch=1, loop inference thay vì batch processing

## 6. ⚠️ Vấn đề kỹ thuật

### Critical bugs chưa fix:

**#314 - Whisper INT8:**
- Severity: High (block production deployment)
- Workaround: dùng FP32, sacrifice performance
- ETA fix: chưa có timeline

**#307 - YOLO batch inference:**
- Severity: Medium (ảnh hưởng throughput)
- Workaround: batch=1 + software batching
- ETA fix: chưa có response

### Pattern nhận biết:

Cả 2 issues đều liên quan **ONNX → RKNN conversion với non-trivial graphs**:
- Dynamic shapes
- Complex ops (attention, batch-dependent operations)
- Modern architectures (Transformer, YOLOv11)

→ RKNN Toolkit 2 chưa mature cho cutting-edge models.

## 7. 👥 Cộng đồng & Use cases

### Real-world deployments blocked:

1. **Speech recognition on edge** (Whisper)
   - Target: Orange Pi 5 Pro
   - Blocker: INT8 quantization
   - Impact: power consumption, latency không chấp nhận được với FP32

2. **Real-time object detection** (YOLOv11)
   - Target: RK3588 boards
   - Blocker: batch inference
   - Impact: throughput thấp, không scale cho multi-camera

### Community activity:
- Low engagement: 0-1 reactions per issue
- Response time từ maintainers: chậm (issue #307 không có reply sau 2 tháng)
- Users tự troubleshoot, chia sẻ workarounds

## 8. 🗺️ Roadmap

**Không có thông tin chính thức.**

**Cần thiết dựa trên issues:**

1. **Short-term:**
   - Fix ONNX opset compatibility cho Ultralytics models
   - Support dynamic batch size trong conversion pipeline
   - Document INT8 quantization limitations cho Transformer models

2. **Mid-term:**
   - Improve quantization-aware training workflow
   - Add Whisper-specific optimization guide
   - Batch inference examples cho YOLO series

3. **Long-term:**
   - Full Transformer quantization support
   - Auto-tuning tool cho quantization hyperparameters
   - Benchmark suite cho speech + vision models

---

## 🔍 Nhận định kỹ thuật

**Trạng thái dự án:** Maintenance mode, low activity.

**Gaps lớn:**
- Modern AI architectures (Transformer-based) support còn experimental
- Quantization tooling chưa production-ready
- Developer experience cần cải thiện (long debug cycles, ít documentation)

**So sánh competitors:**
- TensorFlow Lite: quantization mature hơn
- ONNX Runtime: dynamic shapes support tốt hơn
- OpenVINO: Intel optimization tốt hơn RKNN cho x86

**Recommendation cho users:**
- Whisper: xem xét ONNX Runtime + CPU fallback cho encoder
- YOLO: stick with batch=1, optimize preprocessing pipeline
- Evaluate alternatives: TFLite delegates, ncnn (Tencent)

</details>

<details>
<summary><strong>Media Process Platform (MPP) module</strong> — <a href="https://github.com/rockchip-linux/mpp">rockchip-linux/mpp</a></summary>

# Báo cáo MPP Rockchip - 2026-12-10

## 📊 Tóm tắt hôm nay

Một issue nghiêm trọng về bitrate control trong AVBR mode được báo cáo. Không có PR hay release mới.

## 🔧 Vấn đề kỹ thuật

### Bug nghiêm trọng: Bitrate collapse trong AVBR mode

**Issue #1027** - Platform RK3576 (VEPU510)

**Triệu chứng:**
- AVBR mode (Average Variable Bitrate) bị sụp đổ bitrate ở cảnh low-bitrate
- Target 300kbps nhưng thực tế chỉ đạt ~200kbps
- Quality giảm mạnh, nhiều blocking artifacts

**Root cause:**
```c
// Bug 1: calc_avbr_ratio() dùng sai biến
moving_ratio = local_var  // ❌ Dùng biến local chưa init
// Phải dùng: moving_ratio từ context

// Bug 2: prev_md_prop luôn = 0
prev_md_prop = 0  // ❌ Không được update từ frame trước
// Dẫn đến sai lệch tính toán motion & scene complexity
```

**Ảnh hưởng:**
- HEVC encoding 1280x720@24fps bị ảnh hưởng nặng
- Encoder không phân bổ đúng bits cho các frame
- Scene có nhiều motion bị thiếu bitrate

**Workaround hiện tại:** 
Chưa có. Issue mới mở, chưa có response từ maintainer.

**Mức độ:** 🔴 Critical - Ảnh hưởng production use-case với low-bitrate streaming

---

## 🤖 Tích hợp AI/LLM

Không có update trong ngày.

## ⚡ Hiệu năng & Benchmark

Không có update trong ngày.

## 💻 Hỗ trợ phần mềm

Không có update trong ngày.

## 🎯 Cập nhật phần cứng

RK3576 VEPU510 có vấn đề với rate control logic - cần patch urgent.

## 👥 Cộng đồng & Use cases

User @Puiching-Memory test trên Ubuntu 24.04 aarch64, use-case streaming/transcoding với bitrate thấp (300-500kbps).

## 🗺️ Roadmap

Chờ maintainer response về fix cho AVBR mode. Nếu không fix sớm, user có thể phải switch sang CBR mode hoặc tăng target bitrate.

---

**Kết luận:** Ngày yên tĩnh về activity, nhưng bug được report là critical cho use-case streaming. Cần theo dõi issue #1027 để có fix.

</details>

---
*Bản tin này được tạo tự động bởi [agents-radar](https://github.com/thanhtantran/agents-radar).*