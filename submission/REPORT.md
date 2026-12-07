# LAB 21 · Báo cáo

Nhóm: cá nhân · Máy: Google Colab T4 · Adapter: live do người học train trên Colab
Đường: LogiX · Model: `Qwen/Qwen3-0.6B`
Repo: `wadiobao/K5-L34-Track3-Day21-DuongQuangBao-2A202603362-LoRA-SFT-Lab-Student` · Thành viên và đóng góp: xem `TEAM.md`
Link adapter: [Google Drive](https://drive.google.com/drive/folders/16NSq7K5UnD6ITxXE4PLDZ0ee_ex-gD-F) · Link GGUF: chưa có trong thư mục Drive đã kiểm tra · Công cụ AI đã dùng: trợ lý AI Copilot

## 1 · Mask audit

Với mẫu `A-0002`, decision 3/4, chế độ `decision` chỉ tính loss trên tool-call `assign_vehicle` và token kết thúc: 37/1194 token (3.1%). Tool result và phần hội thoại trước được giữ làm context; tool result không mang loss vì đó là quan sát từ môi trường, không phải đầu ra cần dạy model tạo ra. Kiểm tra xác nhận prompt inference là prefix của training text. Chế độ `everything` tính loss trên toàn bộ 1194 token, kể cả tool result, nên không phù hợp làm cấu hình huấn luyện.

## 2 · Train

Đã train adapter trên Colab T4 với LoRA `r=16`, `α=32`, `all-linear`, learning rate `2e-4`, 1 epoch. Dataset sau lọc và khử trùng tạo 1,040 decision rows; thời gian train là 682.5 giây (11.4 phút), supervised share 3.08%. Loss phản ánh độ khớp trên dữ liệu train, không chứng minh model giải đúng task; kết luận dựa trên đánh giá dev ở CP3.

## 3 · Base vs adapted trên cùng dev task IDs (`k = 3`)

Đánh giá trên cùng 30 task tool và 30 task SQL; prompt tốt nhất của base là few-shot.

| | prompt | pass^k | tokens / solved |
|---|---|---:|---:|
| base (prompt tốt nhất) | few | 0.3333 | 10,280 |
| adapted | zero | 0.9667 | 3,046 |
| regression SQL | few; base → adapted | 0.1333 → 0.1333 | 2,164 → 2,183 |

Trên 30 task dev được đo, adapted vượt base few-shot ở contract tool: pass^k tăng từ 0.3333 (0.33 khi làm tròn 2 chữ số) lên 0.9667 (0.97 khi làm tròn 2 chữ số), đồng thời token/task giải được giảm từ 10,280 xuống 3,046. Regression SQL không đổi về pass^k (0.1333); token/task giải được tăng nhẹ từ 2,164 lên 2,183.

## 4 · Export

Đánh giá round-trip trên cùng 30 task tool, `k = 3`:

| file | MB | pass^k |
|---|---:|---:|
| trước export (HF) | — | 0.9667 |
| `n21-f16.gguf` | 1198.2 | 1.0000 |
| `n21-Q8_0.gguf` | 639.4 | 1.0000 |
| `n21-Q4_K_M.gguf` | 396.7 | 0.8333 |

Kết quả export xác nhận các bản GGUF được chạy trên cùng task IDs và chat template có trong GGUF. Trên slice này, F16 và Q8_0 không giảm pass^k so với HF; Q4_K_M giảm từ 0.9667 xuống 0.8333. Thư mục Drive ở trên hiện chứa adapter nhưng không có file GGUF; cần tải GGUF lên Drive và thêm link nếu còn muốn cung cấp artifact đó.

## 5 · Điều chúng tôi chưa chắc

CP3/CP4 dùng 30 task mỗi contract, `k=3`; kết quả có thể thay đổi theo task slice, seed và sampling. Kết quả round-trip chỉ đánh giá slice 30 task, không khẳng định tương tự trên toàn bộ dev set. GGUF được đánh giá nhưng chưa được lưu trong thư mục Drive đã chia sẻ.
