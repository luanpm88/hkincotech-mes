---
name: MES Project Overview
description: MES demo system for glass factory - Laravel 13 backend, realtime production tracking
type: project
---

MES (Manufacturing Execution System) demo cho nhà máy kính.

**Why:** Demo cho BOD thấy hệ thống triển khai được - end-to-end production flow với realtime tracking.

**How to apply:**
- docs/** là design source of truth - đọc STORIES.md trước khi code
- Khi code thay đổi ảnh hưởng design → update docs
- Laravel 13 app nằm trong ./main/
- Core flow: Plan → Rửa kính → Tráng → Cường lực → QC → Đóng gói
- POS UI: đơn giản, chỉ Scan + Tap, button lớn
