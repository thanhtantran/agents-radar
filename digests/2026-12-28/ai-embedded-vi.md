# Bản tin AI Nhúng (Orange Pi / RKLLM / RKNPU) 2026-12-28

> Thời gian tạo: 2026-12-28 02:00 UTC | Dự án: 4

- [Orange Pi Build System](https://github.com/orangepi-xunlong/orangepi-build)
- [RKNN Toolkit 2](https://github.com/airockchip/rknn-toolkit2)
- [RKNN Model Zoo](https://github.com/airockchip/rknn_model_zoo)
- [Media Process Platform (MPP) module](https://github.com/rockchip-linux/mpp)

---

## So sánh chéo

# Báo cáo So Sánh Hệ Sinh Thái AI Nhúng - 28/12/2026

## 1. Tổng quan hệ sinh thái

**Trạng thái hiện tại:** Đóng băng hoàn toàn.

Rockchip stack (RKNN Toolkit 2, Model Zoo, MPP) → zero hoạt động 24h qua.
Orange Pi Build → 1 issue duy nhất, không liên quan AI.

**Vấn đề cốt lõi:**
- Zero 3W dùng Allwinner A733, không có NPU Rockchip
- RKNN stack dành cho RK3588/RK3568 → không cross-compatible
- Hệ sinh thái tách biệt: Orange Pi hardware ≠ Rockchip AI software

**Reality check:** Không có "hệ sinh thái Orange Pi + Rockchip AI" ngày hôm nay. Có hai thế giới riêng:
1. Orange Pi boards (nhiều dùng Allwinner)
2. Rockchip AI software (cho chip Rockchip)

## 2. Bảng so sánh

| Tiêu chí | Orange Pi Build | RKNN Toolkit 2 | RKNN Model Zoo | Rockchip MPP |
|----------|----------------|----------------|----------------|--------------|
| **Hoạt động 24h** | 1 issue | 0 | 0 | 0 |
| **Focus** | Build system/firmware | Model conversion | Pre-converted models | Video codec |
| **SoC hỗ trợ** | Allwinner/Rockchip mix | Rockchip only | Rockchip only | Rockchip only |
| **AI acceleration** | Phụ thuộc SoC | RKNN NPU | RKNN NPU | Không |
| **Active development** | Minimal | Stagnant | Stagnant | Stagnant |
| **Community engagement** | Low | None today | None today | None today |

## 3. Tích hợp phần cứng-phần mềm

**Disconnect hiện tại:**

Orange Pi Zero 3W (A733):
- Allwinner SoC → không có RKNPU
- SCP firmware cho power management
- Không chạy RKNN models native
- Cần ARM CPU inference hoặc external accelerator

Orange Pi boards có Rockchip SoC (ví dụ: 5 Plus với RK3588):
- Có RKNPU2 với 6 TOPS
- Chạy RKNN models native
- MPP cho video encode/decode
- Full Rockchip software stack

**Current state:** Issue #346 về SCP firmware ownership → không liên quan AI, focus low-level PM contract.

## 4. Hiệu năng NPU

**Không có data mới.** Baseline từ specs cũ:

RK3588 RKNPU2:
- 6 TOPS INT8
- Support ONNX, TensorFlow, PyTorch via conversion
- Yolov5, MobileNet, ResNet đã có pre-converted models

Allwinner A733:
- Không có dedicated NPU trong public specs
- ARM CPU inference only
- Chậm hơn 10-50x so với RKNPU tùy model

**Reality:** Zero hoạt động model optimization/benchmarking ngày hôm nay.

## 5. Developer Experience

**Đánh giá dựa trên trạng thái hiện tại:**

**RKNN Toolkit 2:**
- Zero updates → stagnant
- Python API cho conversion
- Documentation có nhưng outdated risk cao
- Community support low (zero Q&A today)

**Orange Pi Build:**
- 1 issue về firmware provenance → transparency concerns
- SCP messaging contract chưa documented rõ
- Build system works nhưng AI tooling không có

**Pain points:**
- Allwinner boards: no ready AI stack
- Rockchip software: no visible progress
- Cross-platform: impossible (arch khác nhau)

## 6. Use Cases

**Từ issue #346 (duy nhất):**

User @Robolightning:
- Build documented messaging service trên Zero 3W
- Cần SCP firmware ownership clarity
- Low-level system integration, không phải AI

**Use cases AI:** Zero evidence ngày hôm nay.

**Historical context (không có update mới):**
- Edge AI camera (Yolov5 on RK3588)
- Voice assistant (speech recognition)
- Industrial vision inspection
- Smart home gateways

## 7. Xu hướng phát triển

**Dự đoán dựa trên signal yếu:**

**Ngắn hạn (Q1 2027):**
- Orange Pi: clarify firmware ownership/contracts (security/transparency push)
- RKNN stack: có thể còn dormant hoặc development internal (không public)
- Community: low engagement → risk abandonment hoặc shift to alternatives

**Trung hạn (2027):**
- Allwinner có thể add NPU vào next-gen SoCs (trend toàn industry)
- Rockchip cần refresh RKNN toolkit để competitive với Qualcomm/MediaTek edge AI
- Orange Pi có thể consolidate vào Rockchip SoCs nhiều hơn cho AI use cases

**Rủi ro:**
- Ecosystem fragmentation (Allwinner vs Rockchip)
- Stagnant tooling → developers chuyển sang Jetson/RPi alternatives
- Zero momentum → self-fulfilling decline

**Opportunities:**
- Firmware transparency push (từ issue #346) → better security/trust model
- Nếu RKNN toolkit upgrade → catch up với TensorFlow Lite, ONNX Runtime
- Unified Orange Pi AI strategy → clear path cho developers

## 8. Kết luận

**Ngày 28/12/2026 = dead quiet.**

Zero AI development visible. 1 issue về low-level firmware, không liên quan inference/models.

**Cho developers hôm nay:**
- Orange Pi Zero 3W: không có AI acceleration ready. CPU inference only.
- Rockchip AI stack: không có updates. Use existing versions, expect no fixes.
- Production AI edge: cân nhắc alternatives (Jetson Orin Nano, Hailo, Coral).

**Signal để watch:**
- RKNN toolkit major version bump
- Orange Pi announce boards với explicit NPU specs
- Community activity spike (issues/PRs về model optimization)

**Current reality:** Hệ sinh thái đang ngủ đông. Firmware housekeeping còn active. AI development invisible.

---

## Báo cáo chi tiết từng dự án

<details>
<summary><strong>Orange Pi Build System</strong> — <a href="https://github.com/orangepi-xunlong/orangepi-build">orangepi-xunlong/orangepi-build</a></summary>

# Báo cáo Orange Pi Build System - 28/12/2026

## 1. Tóm tắt hôm nay

Hoạt động yên tĩnh. Chỉ 1 issue mới về Orange Pi Zero 3W - topic firmware SCP và ownership contract. Không có PR, không có release.

## 2. Cập nhật phần cứng

### Orange Pi Zero 3W (A733)
- Issue #346 đề cập SCP firmware provenance
- User đang document userspace messaging service
- Xác nhận SCP data trong image trùng khớp published file từ repo

**Chi tiết kỹ thuật từ issue:**
- Board: Orange Pi Zero 3W (SoC Allwinner A733)
- SCP firmware: file `07e6b976` (System Control Processor)
- Không replace existing firmware hay system PM resources
- Không assume SCP có public RPMsg service
- Focus: documented userspace messaging service ownership

## 3. Tích hợp AI/LLM

Không có cập nhật RKLLM, RKNPU hay model optimization trong 24h qua.

**Lưu ý:** A733 là Allwinner SoC, không phải Rockchip, nên không dùng RKNPU stack.

## 4. Hiệu năng & Benchmark

Không có benchmark hay performance update mới.

## 5. Hỗ trợ phần mềm

**SCP firmware documentation đang được clarify:**
- Source provenance cho SCP firmware
- Ownership contract cho messaging service
- Userspace integration path

## 6. Vấn đề kỹ thuật

Issue #346 không phải bug report, là documentation/clarification request về:
- SCP firmware ownership
- Contract cho messaging service 
- Source tracking cho binary blob `07e6b976`

**Security context:** SCP control PM resources và low-level system functions - ownership clarity quan trọng cho trust chain.

## 7. Cộng đồng & Use cases

User @Robolightning đang build documented messaging service trên Zero 3W. Use case chưa rõ nhưng require:
- Explicit SCP firmware ownership
- Clear contract cho userspace communication
- Không conflict với existing PM resources

## 8. Roadmap

Từ issue context, có thể suy ra cần:
- **Ngắn hạn:** Clarify SCP firmware provenance và ownership model
- **Documentation:** Contract cho SCP messaging services
- **Long-term:** Standard userspace API cho SCP communication trên Allwinner boards

---

**Kết luận:** Ngày rất quiet về code changes. Issue duy nhất focus vào firmware transparency và trust chain cho SCP trên Zero 3W - important cho embedded security nhưng không có immediate technical action.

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