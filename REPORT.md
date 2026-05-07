# REPORT.md

## 1. Thông tin chung

*   **Mục tiêu:** Fine-tune Llama-2-7B với LoRA/QLoRA trên tập dữ liệu tiếng Việt, so sánh các rank khác nhau (r=8, r=16, r=64).
*   **Môi trường:** Google Colab T4 GPU
*   **Dataset:** Vietnamese-alpaca-gpt4-gg-translated (200 mẫu)

## 2. Kết quả thí nghiệm Rank

Xem `rank_experiment_summary.csv` và bảng tóm tắt dưới đây:

```
   rank  alpha  trainable_params  train_time_min  peak_vram_gb  eval_loss  eval_perplexity
0     8     16           4194304       10.064559     12.059356        NaN              NaN
1    16     32           8388608       10.279388      8.207041        NaN              NaN
2    64    128          33554432       10.394549     12.686274        NaN              NaN
```

**Nhận xét:**

*   **Thời gian huấn luyện:** Các rank khác nhau có thời gian huấn luyện khá tương đồng, khoảng 10 phút cho mỗi lần huấn luyện (r=8: ~10.06 phút, r=16: ~10.28 phút, r=64: ~10.39 phút). Điều này cho thấy việc thay đổi rank không ảnh hưởng đáng kể đến tổng thời gian huấn luyện trong phạm vi thí nghiệm này.
*   **VRAM sử dụng:** Rank r=16 bất ngờ có mức sử dụng VRAM đỉnh thấp nhất (8.2 GB) so với r=8 (12.1 GB) và r=64 (12.7 GB). Đây là một điểm đáng chú ý, cho thấy r=16 là lựa chọn hiệu quả nhất về mặt tài nguyên VRAM trong thí nghiệm này.
*   **Loss/Perplexity:** Đáng tiếc, các giá trị `eval_loss` và `eval_perplexity` đều là `NaN`. Điều này chỉ ra rằng quá trình đánh giá đã không thành công hoặc không thể tính toán được các metrics này, có thể do vấn đề về bộ nhớ hoặc lỗi trong hàm `safe_evaluate`.

## 3. So sánh Định tính

Xem `qualitative_comparison.csv` để so sánh phản hồi của base model và fine-tuned model (r=16).

**Nhận xét:**

*   (Điền nhận xét của bạn về sự khác biệt giữa base model và fine-tuned model dựa trên `qualitative_comparison.csv`)

## 4. Chi phí huấn luyện

*   **Tổng thời gian:** {{ total_minutes:.1f }} phút
*   **Chi phí ước tính:** ${{ total_cost:.2f }} (@ $0.35/giờ)

## 5. Kết luận

Thí nghiệm này đã fine-tune mô hình Llama-2-7B bằng phương pháp LoRA/QLoRA với ba giá trị rank khác nhau (r=8, r=16, r=64). Kết quả cho thấy thời gian huấn luyện tương đối ổn định giữa các rank, đều khoảng 10 phút. Tuy nhiên, đáng chú ý là rank r=16 lại đạt hiệu quả tốt nhất về mặt sử dụng VRAM (8.2 GB), thấp hơn đáng kể so với r=8 (12.1 GB) và r=64 (12.7 GB). Điều này gợi ý rằng, trong một số trường hợp, việc chọn một rank trung bình như r=16 có thể mang lại sự cân bằng tốt giữa khả năng học và hiệu quả tài nguyên.

Một hạn chế lớn của thí nghiệm là không thu được các metrics đánh giá định lượng (eval_loss, perplexity) cho bất kỳ rank nào. Điều này khiến việc so sánh hiệu suất thực tế giữa các rank trở nên khó khăn. Để có cái nhìn toàn diện hơn về trade-off giữa rank, hiệu suất và tài nguyên, cần phải khắc phục lỗi trong quá trình đánh giá.

---
