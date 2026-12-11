# Bản tin AI Nhúng (Orange Pi / RKLLM / RKNPU) 2026-12-11

> Thời gian tạo: 2026-12-11 02:00 UTC | Dự án: 4

- [Orange Pi Build System](https://github.com/orangepi-xunlong/orangepi-build)
- [RKNN Toolkit 2](https://github.com/airockchip/rknn-toolkit2)
- [RKNN Model Zoo](https://github.com/airockchip/rknn_model_zoo)
- [Media Process Platform (MPP) module](https://github.com/rockchip-linux/mpp)

---

## So sánh chéo

# So sánh Hệ sinh thái AI Edge Rockchip - 11/12/2026

## 🎯 Tổng quan

Rockchip đang có vấn đề lớn với chuyển đổi thế hệ chip. RK3576 (mới nhất) gặp regression nghiêm trọng so với RK3568 (cũ hơn).

**Trạng thái tổng thể:**
- Orange Pi Build: đứng yên
- RKNN Toolkit 2: 2 bug nghiêm trọng, không fix
- RKNN Model Zoo: không hoạt động
- MPP: 1 bug mới, encoder thiếu tính năng

Ngày im lặng. Chỉ có issues, không có solutions.

## 📊 Bảng so sánh

| Tiêu chí | RK3568 | RK3576 | Toolkit 2.3.2 | Toolkit 2.4.0+ |
|----------|--------|--------|---------------|----------------|
| **NPU precision** | ✅ Full precision | ⚠️ Force w4a16 | Stable | Thiếu aarch64 |
| **Accuracy** | Baseline | -13 điểm | x86_64 only | x86_64 only |
| **H.265 GDR** | Chưa test | ❌ Không hoạt động | N/A | N/A |
| **Dev environment** | OK | Regressed | Cross-compile only | Cross-compile only |
| **Production ready** | ✅ Vâng | ⚠️ Accuracy loss | ✅ Vâng | ❌ Không |

## 🔗 Tích hợp phần cứng-phần mềm

**Pipeline bị gãy ở 2 điểm:**

1. **NPU quantization (RK3576)**
   - Hardware: RKNPU2 mới hơn
   - Software: toolkit 2.3.2 force w4a16_weight
   - Vấn đề: không có control flag, không có documentation
   - Kết quả: mất accuracy không lý do

2. **Video encoder (RK3576)**
   - Hardware: VEPU510
   - Software: MPP HAL chưa implement intra refresh
   - API accept config, hardware path bỏ qua
   - Kết quả: silent failure

**Pattern chung:** chip mới ra nhưng software stack chưa sẵn sàng. Test coverage yếu.

## ⚡ Hiệu năng NPU

**Model deployment:**
- RK3568: ổn định, accuracy như mong đợi
- RK3576: nhanh hơn (NPU mới) nhưng mất 13 điểm accuracy
- Không có benchmark chính thức cho quantization impact

**Memory/speed trade-off:**
- w4a16: weights 4-bit, activations 16-bit
- Lý thuyết: 4x giảm model size, nhanh hơn
- Thực tế: RK3576 không cho option tắt, accuracy drop không acceptable

**Không có workaround.** RK3568 vẫn là lựa chọn ổn định cho production.

## 👨‍💻 Developer Experience

**Toolkit:**
- ⛔ **Critical:** không build được native trên ARM boards từ version 2.4.0
- Workflow: phải cross-compile từ x86_64 machine
- Chậm iteration, debug khó khăn

**Documentation:**
- Thiếu giải thích về w4a16_weight auto-conversion
- Không có migration guide RK3568 → RK3576
- Precision trade-offs không document

**Community support:**
- Issues detail tốt, reproduction steps đầy đủ
- Zero response từ maintainers trong 24h
- Cộng đồng tự tìm workaround, không thành công

**Điểm số:** 3/10. Regression nghiêm trọng, thiếu transparency.

## 🎯 Use Cases bị block

**Computer vision (RK3576):**
- Object detection models: accuracy drop không acceptable
- Trade-off giữa speed và accuracy không control được
- Phải dùng RK3568 hoặc chờ fix

**Video streaming (RK3576):**
- Real-time streaming với packet loss: không có GDR
- Latency-sensitive apps: phải dùng IDR (latency spike)
- Wireless transmission: error resilience kém

**Edge AI development:**
- Native ARM development: bị block từ toolkit 2.4.0+
- Prototyping trên actual hardware: phải setup cross-compile
- Iteration speed: chậm đi nhiều lần

## 📈 Xu hướng

**Hiện tại:**
- Rockchip đẩy RK3576 nhưng software chưa ready
- Toolkit regressions cho thấy QA process yếu
- Community phát hiện bugs, vendors không phản ứng nhanh

**Dự đoán 3-6 tháng tới:**

**Nếu fix nhanh:**
- RK3576 trở thành platform chính cho edge AI
- Toolkit 2.5+ stable với aarch64 support
- Documentation bắt kịp hardware features

**Nếu không fix:**
- RK3568 vẫn là go-to platform cho production
- Community fork toolkit hoặc chuyển sang alternatives
- Adoption chậm, trust giảm

**Rủi ro lớn:** competitors (Amlogic, Allwinner) catch up trong lúc Rockchip stumble.

## 🎬 Khuyến nghị

**Cho production apps:**
- Dùng RK3568 + toolkit 2.3.2 + x86_64 build machine
- Đừng upgrade lên RK3576 cho đến khi accuracy issues solved
- Test kỹ trước khi deploy bất kỳ toolkit version mới nào

**Cho prototyping:**
- Setup cross-compile toolchain từ đầu
- Budget thêm time cho iteration chậm
- Monitor GitHub issues cho updates

**Cho vendors:**
- Fix #594 (w4a16) và #593 (aarch64) urgent
- Add regression tests cho accuracy và architecture support
- Document precision trade-offs và hardware limitations rõ ràng

---

**Bottom line:** Ecosystem có potential nhưng execution kém. RK3576 chưa sẵn sàng. Đợi patches hoặc ở lại RK3568.

---

## Báo cáo chi tiết từng dự án

<details>
<summary><strong>Orange Pi Build System</strong> — <a href="https://github.com/orangepi-xunlong/orangepi-build">orangepi-xunlong/orangepi-build</a></summary>

Không có hoạt động trong 24 giờ qua.

</details>

<details>
<summary><strong>RKNN Toolkit 2</strong> — <a href="https://github.com/airockchip/rknn-toolkit2">airockchip/rknn-toolkit2</a></summary>

# Báo cáo RKNN Toolkit 2 - Ngày 11/12/2026

## 🎯 Tóm tắt hôm nay

Hoạt động tập trung vào 2 issues chính:
- RK3576: vấn đề chuyển đổi trọng số tự động sang w4a16
- Thiếu hỗ trợ aarch64 cho toolkit versions mới

Không có PR hay release mới.

## 🔧 Cập nhật phần cứng

**RK3576 platform**
- Issue #594: toolkit tự động convert weights sang w4a16_weight format
- Gây mất mát 13 điểm accuracy so với GPU
- RK3568 không có vấn đề này - dùng full precision weights

## 🤖 Tích hợp AI/LLM

**Vấn đề quantization tự động**
- RK3576: toolkit 2.3.2 force w4a16_weight storage ngay cả khi không yêu cầu quantization
- w4a16 = weights 4-bit, activations 16-bit
- Trade-off giữa memory/speed vs accuracy
- RK3568 giữ nguyên precision

**Thread discussion (19 comments):**
- Cộng đồng đang tìm workaround
- Chờ response từ team phát triển về optimization plan

## 📊 Hiệu năng & Benchmark

**Accuracy loss trên RK3576:**
- Non-quantized model: vẫn mất 13 điểm accuracy
- Root cause: forced w4a16_weight conversion
- RK3568: no degradation với cùng config

## 🛠️ Hỗ trợ phần mềm

**Architecture support gap:**
- Issue #593: versions 2.4.0 và 2.5.1b0 chỉ có x86_64 wheels
- Thiếu aarch64 package
- Block việc native development trên ARM boards

**Version hiện tại:**
- 2.3.2: stable với x86_64
- 2.4.0, 2.5.1b0: x86_64 only

## ⚠️ Vấn đề kỹ thuật

**Critical: RK3576 precision loss (#594)**
- **Impact:** 13-point accuracy drop
- **Cause:** automatic w4a16_weight conversion
- **Status:** OPEN, chờ team response
- **Workaround:** chưa có

**Missing aarch64 support (#593)**
- **Impact:** không build được trên ARM dev environment
- **Affected versions:** 2.4.0+
- **Status:** OPEN, chưa có timeline

## 👥 Cộng đồng & Use cases

**Active users:**
- @LivingTom: production deployment gặp accuracy issues
- @meixu0: cần native ARM development

**Pain points:**
- RK3576 adopters gặp regression vs RK3568
- Cross-compilation workflow phức tạp do thiếu aarch64 wheels

## 🗺️ Roadmap

**Cần từ team:**
1. Fix hoặc config option cho w4a16_weight auto-conversion trên RK3576
2. aarch64 wheels cho versions 2.4.0+
3. Documentation về precision trade-offs giữa các RK platforms

**Chờ clarification:**
- RK3576 w4a16 là design decision hay bug?
- Timeline cho aarch64 support restoration
- Migration guide từ RK3568 sang RK3576 với accuracy considerations

---

**Độ ưu tiên:** Issue #594 critical cho production users. Issue #593 blocking developer workflow.

</details>

<details>
<summary><strong>RKNN Model Zoo</strong> — <a href="https://github.com/airockchip/rknn_model_zoo">airockchip/rknn_model_zoo</a></summary>

Không có hoạt động trong 24 giờ qua.

</details>

<details>
<summary><strong>Media Process Platform (MPP) module</strong> — <a href="https://github.com/rockchip-linux/mpp">rockchip-linux/mpp</a></summary>

# Báo cáo MPP Module - 2026-12-11

## 📊 Tóm tắt hôm nay

Hoạt động thấp. 1 issue mới về bug H.265 encoder trên RK3576. Không có PR hay release.

## 🔧 Cập nhật phần cứng

**RK3576 (VEPU510):**
- Bug xác nhận: encoder thiếu implementation cho intra refresh
- VEPU510 chưa support GDR (Gradual Decoder Refresh) thực sự
- Hardware limitation, không phải config sai

## 🤖 Tích hợp AI/LLM

Không có update.

## ⚡ Hiệu năng & Benchmark

Không có update.

## 🛠️ Hỗ trợ phần mềm

Không có update.

## 🐛 Vấn đề kỹ thuật

**Issue #1028 - H.265 Intra Refresh không hoạt động trên RK3576:**

**Hiện tượng:**
- Set `rc:refresh_en=1`, `refresh_mode=0`, `refresh_num=1` → API trả về success
- Get config confirm settings applied
- Bitstream không có periodic IDR (chỉ frame đầu là I-frame)
- Không có intra refresh CTU nào trong P-frames
- VUI `general_progressive_source_flag` vẫn set sai

**Root cause:**
- `hal_h265e_vepu510.c` chưa implement intra refresh logic
- Code accept config nhưng hardware path không xử lý
- Silent failure - không warning, không fallback

**Impact:**
- Không thể dùng GDR trên RK3576
- Use cases cần low-latency refresh (streaming, error resilience) bị block
- Phải dùng IDR hoặc không có refresh

**Workaround hiện tại:**
Không có. Cần fix trong HAL layer.

## 👥 Cộng đồng & Use cases

**Use case bị ảnh hưởng:**
- Real-time streaming với packet loss
- Low-latency video conferencing
- Wireless video transmission cần error resilience không có latency spike

User @Puiching-Memory test kỹ, cung cấp detail tốt về behavior.

## 🗺️ Roadmap

**Cần làm:**
- Implement intra refresh trong `hal_h265e_vepu510.c`
- Add validation reject unsupported configs với warning rõ ràng
- Document hardware limitations của VEPU510
- Test coverage cho encoder configs

**Timeline:** Chưa rõ. Issue mới, chưa có response từ maintainer.

---

**Link tham khảo:**
- Issue #1028: https://github.com/rockchip-linux/mpp/issues/1028

</details>

---
*Bản tin này được tạo tự động bởi [agents-radar](https://github.com/thanhtantran/agents-radar).*