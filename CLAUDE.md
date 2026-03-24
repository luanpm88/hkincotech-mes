# MES - Manufacturing Execution System

## Project Overview
Hệ thống MES demo cho nhà máy kính - end-to-end production flow với realtime tracking.

## Design Source of Truth
- `docs/**` là design documents - LUÔN đọc trước khi code
- `docs/STORIES.md` là file đầu tiên cần đọc để hiểu dự án
- Khi có thay đổi code ảnh hưởng đến design, PHẢI update docs tương ứng
- Khi thêm feature mới, PHẢI tạo/update doc trong `docs/`

## Tech Stack
- Backend: Laravel (latest) - `./main/`
- Realtime: Laravel Echo / Broadcasting
- Database: MySQL/PostgreSQL

## Project Structure
```
mes/
├── CLAUDE.md          # This file
├── docs/              # Design documents (Source of Truth)
│   └── STORIES.md     # Main story & flow
└── main/              # Laravel application
```

## Key Concepts
- Production Plan → Work Order → Items → Operations (routing)
- Mỗi item có `current_operation` và `status`
- Flow: Plan → Rửa kính → Tráng → Cường lực → QC → Đóng gói
- Chain reaction: complete step N → item tự động chuyển step N+1
- POS screens: 1 màn hình = 1 công đoạn, chỉ Scan + Tap

## Conventions
- Follow Laravel best practices
- RESTful API
- Event-driven architecture cho realtime updates
- Database migrations cho mọi schema change
- Vietnamese comments OK trong business logic
