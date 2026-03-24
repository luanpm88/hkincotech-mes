# MES Demo Proposal (Full Flow + Semantic Logic)

---

## 🎯 1. Mục tiêu demo
- Thể hiện MES chạy end-to-end như nhà máy thật
- Có:
  - Kế hoạch sản xuất
  - Luồng công đoạn (workflow)
  - Realtime tracking
  - Công nhân thao tác trực tiếp (POS)

👉 Goal: BOD nhìn vào hiểu ngay “triển khai được”

---

## 🖥 2. Setup trình chiếu

### Layout hiển thị
[ Kế hoạch sản xuất ]   [ Dashboard tổng ]  
[ POS: Rửa kính ]      [ POS: Tráng ]  
[ POS: Cường lực ]     [ POS: QC ]  
[ POS: Đóng gói ]

- 6–7 browser chạy đồng thời
- Mỗi màn hình = 1 node hệ thống
- Sync realtime (WebSocket hoặc polling)

---

## 🏗 3. Flow tổng thể

Plan → Work Order → Routing → Operation → Output → Next Operation

Ví dụ:
PO001 – 1000 kính

Routing:
1. Rửa kính  
2. Tráng coating  
3. Cường lực  
4. QC  
5. Đóng gói  

---

## 🧠 4. FLOW NGỮ NGHĨA (CORE)

### Concept:
- Mỗi sản phẩm = 1 item
- Item có:
  - current_operation
  - status

---

## 🔄 4.1. Khi Start Production

Planner bấm:
[ Start Production ]

System:
- Generate 1000 items
- Set:
  current_operation = "Rửa kính"
  status = "waiting"

👉 POS Rửa kính nhận toàn bộ item

---

## 🟨 4.2. Công đoạn 1: Rửa kính

Worker:

Step 1:
Scan: KINH-0001

Step 2:
[ Bắt đầu ]
→ status = processing
→ start_time = now

Step 3:
[ Hoàn thành ]

System:
- status = done
- end_time = now

→ CHUYỂN STEP:
current_operation = "Tráng coating"
status = "waiting"

→ Emit event:
item_moved_to_next_stage

---

## 🟧 4.3. Công đoạn 2: Tráng

POS tự động nhận item từ Rửa kính

Worker:
Scan → chọn coating → Hoàn thành

System:
current_operation = "Cường lực"

---

## 🟥 4.4. Công đoạn 3: Cường lực

Worker:
Scan → Start → Complete

System:
current_operation = "QC"

---

## 🟪 4.5. Công đoạn 4: QC

Worker:
Scan

Case 1: OK
→ current_operation = "Đóng gói"

Case 2: Lỗi
→ status = failed
→ defect_type = "Trầy"

→ KHÔNG chuyển tiếp
→ Dashboard highlight lỗi

---

## 🟫 4.6. Công đoạn 5: Đóng gói

Worker:
Scan → Đóng gói

System:
status = completed

→ Kết thúc flow

---

## 🔁 4.7. Chain Reaction (Quan trọng)

- Step 1 complete → Step 2 có item ngay
- Step 2 chạy → Step 3 có data
- Step nào chậm → Dashboard báo bottleneck

👉 Toàn bộ hệ thống “chảy liên tục”

---

## 📊 5. Dashboard (Realtime)

Hiển thị:

- Tổng sản lượng
- % hoàn thành
- Số lỗi

Theo công đoạn:
- waiting
- processing
- done

Ví dụ:
Rửa kính: 0 waiting / 2 processing / 200 done  
Tráng: 5 waiting / 3 processing / 150 done  

Highlight:
- Bottleneck → đỏ
- Lỗi → nổi bật

---

## 🟦 6. Planner Screen

Action:
- Tạo kế hoạch
- Start Production
- Pause

Khi Start:
- Generate items
- Push vào công đoạn đầu
- Broadcast realtime

👉 Tất cả POS có data ngay

---

## 🧑‍🏭 7. UX cho công nhân

Nguyên tắc:
- 1 màn hình = 1 hành động
- Không scroll
- Không nhập text

Chỉ:
- Scan
- Tap

UI:
- Button lớn (>= 80px)
- Xanh = OK
- Đỏ = Lỗi

---

## 🎬 8. Kịch bản demo

Step 1:
Tạo PO001 – 1000 kính → Start

👉 POS Rửa kính có data ngay

---

Step 2:
Rửa kính:
Scan → Complete

👉 Dashboard update
👉 Tráng nhận item

---

Step 3:
Tráng:
Complete → Cường lực nhận

---

Step 4:
QC:
- 1 OK
- 1 lỗi

👉 Dashboard show lỗi

---

Step 5:
Đóng gói:
Complete

---

Step 6:
Show Dashboard:
- realtime
- bottleneck
- tracking item

---

## 💡 9. Trick demo

- Preload data
- Delay 1–2s cho “real feel”
- Demo:
  - 1 item chạy xuyên suốt
  - 1 item bị lỗi

---

## 🚀 10. Laravel Implement (Quick Design)

Tables:

production_plans
- id
- name
- quantity
- status

items
- id
- code
- current_operation
- status

operations
- id
- name
- sequence

item_logs
- item_id
- operation
- status
- start_time
- end_time

---

Flow backend:

Start plan:
- create items
- assign operation đầu

Complete operation:
- update log
- move next operation
- broadcast event

---

Realtime:
- Laravel Echo / Pusher
- hoặc polling 2s

---

## ✅ Kết luận

Demo MES chuẩn:
- Flow rõ ràng
- Công đoạn liên kết (chain reaction)
- Realtime
- Có lỗi + xử lý
- Nhìn như nhà máy thật đang chạy