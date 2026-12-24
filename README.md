# 📦 SoccerNet DeLTA & E2E-Spot Models & Evaluation Artifacts

Kho lưu trữ tập trung **kết quả thực nghiệm, log huấn luyện và trọng số mô hình (checkpoints)** cho dự án nghiên cứu [research_soccer_commentator](https://github.com/Uyen211/research_soccer_commentator) (*Automatic Soccer Commentator — Dense Video Captioning on SoccerNet-Caption*).

---

## 🧭 Quy Ước Lưu Trữ (Nhánh `main` vs. GitHub Releases)

Nhằm giữ kho Git gọn nhẹ và dễ đối chiếu số liệu, toàn bộ dữ liệu được tách thành hai tầng:

1. **Nhánh `main` (Lightweight Metrics & Logs):** Chứa toàn bộ tệp nhẹ (`< 5 MB`) gồm cấu hình thí nghiệm, lịch sử huấn luyện (`.json`, `.csv`), biểu đồ mất mát (`.png`), bảng kết quả đánh giá tổng hợp (`*summary*.json`, `*evaluation_results*.json`) và phụ đề demo (`.srt`, `.ass`).
2. **GitHub Releases (Heavy Checkpoints, Submission Zips & Demo Video):** Lưu trữ toàn bộ trọng số mô hình (`.pth.tar`, `.pt`, `.pth`), tệp optimizer resume, gói nộp bài dự đoán 98 trận Test (`.zip`), và video demo hoàn chỉnh (`.mp4`).

---

## 📂 Cấu Trúc Nhánh `main`

| Thư mục | Nội dung chính | Release Tag tương ứng |
| :--- | :--- | :--- |
| `baselines/` | Kết quả đánh giá & training logs của 2 baseline gốc (`temporally_aware_pooling`, `deltalab_baidu`) | `baseline-temporally-aware-pooling`, `baseline-deltalab-baidu` |
| `step0_b0_full/` | Mốc đối chứng `B0_full` (port kiến trúc DeLTA Lab gốc sang đặc trưng E2E-Spot `736-d`) | `step0-b0-full` |
| `step1_branch_a_spotting/` | Bảng xếp hạng & metrics 9 cấu hình Nhánh A (Action Spotting) | `step1-branch-a` |
| `step2_branch_b_captioning/` | Metrics Stage 1 Pretraining & 15 cấu hình Nhánh B (Captioning) | `step2-branch-b-stage1`, `step2-branch-b` |
| `step3_cross_dvc_3x3/` | Kết quả ghép chéo End-to-End DVC & thử nghiệm Event Prompt (`B_top1_C2`) | `step3-cross-dvc` |
| `final_full_50ep/` | Kết quả huấn luyện 50 epochs (phiên bản V1 dùng để chẩn đoán lỗi) | `final-full-50ep` |
| `gap_fill_baseline_v1/` | Kết quả thử nghiệm lấp khoảng trống bình luận V1 & phụ đề | `gap-fill-baseline-v1` |
| **`v2_full_dvc/`** | **Kết quả chính thức Full DVC V2** (Spotting, Oracle Captioning, End-to-End DVC, Gap-Fill V2, Latency & Demo `.srt`/`.ass`) | **`v2-full-dvc`** |

---

## 🏷️ Danh Mục GitHub Releases

| Release Tag | Nội dung trọng số & tệp nặng lưu trữ |
| :--- | :--- |
| **`v2-full-dvc`** | Checkpoints tốt nhất Nhánh A (`3 MB`), Stage 1 (`128 MB`), Nhánh B V2 (`751 MB`), gói `.zip` dự đoán 98 trận Test (Spotting, DVC, Gap-Fill V2) và video demo `demo_match_v2_filled.mp4` (`314 MB`). |
| **`pretrained-e2espot-backbones`** | Trọng số backbone E2E-Spot tiền huấn luyện trên bóng đá (`soccer_rny008gsm_gru_rgb`, `soccer_rny002gsm_gru_rgb`). |
| **`baseline-deltalab-baidu`** | Checkpoints 3 pha của DeLTA Lab gốc trên đặc trưng Baidu `8576-d` (`classifying`, `spotting`, `caption` ~`914 MB`) và `.zip` kết quả Test. |
| **`baseline-temporally-aware-pooling`** | Checkpoints baseline CVPR 2023 NetVLAD++ (`caption_best_model.pth.tar`, `spotting_best_model.pth.tar` ~`404 MB`) và `.zip` kết quả Test. |
| `step0-b0-full` | Checkpoints & `.zip` kết quả của mốc đối chứng `B0_full`. |
| `step1-branch-a` | Toàn bộ 9 checkpoints & optimizer states của thực nghiệm Nhánh A. |
| `step2-branch-b-stage1` / `step2-branch-b` | Toàn bộ checkpoints Stage 1 & 15 cấu hình Nhánh B Stage 2. |
| `step3-cross-dvc` | Checkpoints `B_top1_C2` và các tổ hợp `.zip` ghép chéo End-to-End DVC. |
| `final-full-50ep` / `gap-fill-baseline-v1` | Checkpoints 50 epochs (V1) và video demo / `.zip` Gap-Fill V1. |
| `legacy-archive-models` | Checkpoint lưu trữ thử nghiệm cũ (`event_extractor_draft`). |

---

## 🔗 Liên Kết Dự Án Chính

* **Mã nguồn, Notebooks & Tài liệu phân tích:** [Uyen211/research_soccer_commentator](https://github.com/Uyen211/research_soccer_commentator)
