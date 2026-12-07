# Mask audit · A-0002 · decision 3/4

Người dùng: Lo lx-0260 bi tre, doi sang xe khac phu hop giup toi.

## Phần được tính loss (37 / 1194 token)

```text
<tool_call>
{"name": "assign_vehicle", "arguments": {"shipment_id": "LX-0260", "vehicle_id": "XL-89"}}
</tool_call><|im_end|>
```

## Phần bị loại khỏi loss (trích)

```text
"customer_id": "C-002", "origin_hub": "CT1", "dest_city": "Cần Thơ", "status": "in_transit", "cold_chain": 0, "weight_kg": 1800, "promised_date": "2027-03-13", "vehicle_id": "XL-90"}
</tool_response><|im_end|>
<|im_start|>assistant
<tool_call>
{"name": "find_vehicles", "arguments": {"hub": "CT1", "vehicle_type": "truck", "min_capacity_kg": 1800}}
</tool_call><|im_end|>
<|im_start|>user
<tool_response>
[{"vehicle_id": "XL-89", "type": "truck", "capacity_kg": 3000}, {"vehicle_id": "XL-87", "type": "truck", "capacity_kg": 5000}]
</tool_response><|im_end|>
<|im_start|>assistant
<think>

</think>


```

| Kiểm tra | Kết quả |
|---|---|
| Tool result có bị tính loss không | False |
| Prompt lúc inference là prefix của text training | True |
| Số token supervised theo mode | {'decision': 37, 'all-assistant': 106, 'everything': 1194} |
| Render cả trajectory: số lượt có prefix đúng | 1/4 |

## Nhận xét của bạn

Ở chế độ `decision`, loss chỉ áp dụng lên tool-call cuối `assign_vehicle` và token kết thúc, chiếm 37/1194 token (3.1%). Nội dung system, yêu cầu người dùng, các quyết định trước đó và tool result đều được giữ làm context chứ không bị tính loss. Tool result là quan sát do môi trường trả về, không phải câu trả lời do model tạo; tính loss trên phần này có thể khuyến khích model học cách tự tạo quan sát thay vì gọi tool. Chế độ `everything` tính loss trên cả 1194 token, bao gồm tool result, nên không phù hợp cho mục tiêu huấn luyện này. Prompt inference là prefix của text training (`True`), còn kiểm tra gộp trajectory chỉ có 1/4 lượt khớp prefix, phù hợp với lý do lab tách dữ liệu thành từng dòng quyết định.
