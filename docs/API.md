# API Endpoints

Base URL: `/api/v1`

---

## Production Plans

### GET /plans
Danh sach ke hoach san xuat.

**Response:**
```json
{
  "data": [
    {
      "id": 1,
      "name": "PO001",
      "quantity": 1000,
      "status": "draft",
      "progress": { "total": 0, "completed": 0, "failed": 0 }
    }
  ]
}
```

### POST /plans
Tao ke hoach moi.

**Request:**
```json
{
  "name": "PO001",
  "quantity": 1000
}
```

### POST /plans/{id}/start
Start production - generate items, assign vao operation dau tien.

**Business logic:**
1. Validate plan status = `draft`
2. Generate `quantity` items voi code format `KINH-{0001..N}`
3. Set moi item: `current_operation_id` = operation dau (Rua kinh), `status` = `waiting`
4. Tao item_log cho moi item
5. Update plan status = `started`
6. Broadcast event `ProductionStarted`

**Response:**
```json
{
  "data": {
    "id": 1,
    "status": "started",
    "items_created": 1000
  }
}
```

### POST /plans/{id}/pause
Tam dung san xuat.

### GET /plans/{id}/dashboard
Data cho dashboard realtime.

**Response:**
```json
{
  "data": {
    "plan": { "id": 1, "name": "PO001", "quantity": 1000, "status": "started" },
    "progress": { "total": 1000, "completed": 450, "failed": 2, "percent": 45.0 },
    "operations": [
      {
        "id": 1,
        "name": "Rua kinh",
        "sequence": 1,
        "counts": { "waiting": 0, "processing": 2, "done": 998 }
      },
      {
        "id": 2,
        "name": "Trang",
        "sequence": 2,
        "counts": { "waiting": 5, "processing": 3, "done": 540 }
      }
    ],
    "recent_failures": [
      { "item_code": "KINH-0042", "operation": "QC", "defect_type": "Tray", "at": "2026-03-24T10:30:00" }
    ]
  }
}
```

---

## POS (Worker Operations)

### GET /operations/{operation_id}/items?plan_id={plan_id}
Lay danh sach items dang cho/dang xu ly tai cong doan nay.

**Query params:**
- `plan_id` (required) - Filter theo ke hoach
- `status` (optional) - Filter: waiting, processing

**Response:**
```json
{
  "data": [
    { "id": 1, "code": "KINH-0001", "status": "waiting" },
    { "id": 2, "code": "KINH-0002", "status": "processing" }
  ],
  "meta": {
    "waiting_count": 48,
    "processing_count": 2
  }
}
```

### POST /items/{id}/scan
Worker scan item - xac nhan item tai cong doan.

**Response:**
```json
{
  "data": {
    "id": 1,
    "code": "KINH-0001",
    "status": "waiting",
    "current_operation": "Rua kinh"
  }
}
```

### POST /items/{id}/start
Worker bat dau xu ly item.

**Business logic:**
1. Validate item status = `waiting`
2. Update item status = `processing`
3. Update item_log: `started_at` = now
4. Broadcast event `ItemProcessing`

### POST /items/{id}/complete
Worker hoan thanh item tai cong doan hien tai.

**Business logic:**
1. Validate item status = `processing`
2. Update item_log: status = `done`, `completed_at` = now
3. Tim operation tiep theo (sequence + 1)
   - Co next operation: update item `current_operation_id` = next, `status` = `waiting`, tao item_log moi
   - Khong co next (dong goi la cuoi): update item `status` = `completed`
4. Broadcast event `ItemCompleted` hoac `ItemMovedToNextStage`
5. Check neu tat ca items cua plan completed -> update plan status = `completed`

### POST /items/{id}/reject
Worker reject item (chi o QC).

**Request:**
```json
{
  "defect_type": "Tray"
}
```

**Business logic:**
1. Validate item dang o operation QC
2. Validate item status = `processing`
3. Update item status = `failed`
4. Update item_log: status = `failed`, defect_type, `completed_at` = now
5. Broadcast event `ItemRejected`

---

## Broadcasting Events

| Event | Channel | Payload | Trigger |
|-------|---------|---------|---------|
| `ProductionStarted` | `plan.{id}` | plan_id, items_count | POST /plans/{id}/start |
| `ItemProcessing` | `plan.{id}` | item_id, operation_id | POST /items/{id}/start |
| `ItemCompleted` | `plan.{id}` | item_id, from_operation, to_operation | POST /items/{id}/complete |
| `ItemMovedToNextStage` | `plan.{id}` | item_id, operation_id | POST /items/{id}/complete |
| `ItemRejected` | `plan.{id}` | item_id, defect_type | POST /items/{id}/reject |
| `PlanCompleted` | `plan.{id}` | plan_id | auto khi 100% items done |

Frontend listen tren channel `plan.{id}` de update realtime.

---

## Scan by Code (Alternative)

### POST /items/scan
Scan item bang code (thay vi item id).

**Request:**
```json
{
  "code": "KINH-0001"
}
```

**Response:** Tra ve item data + current operation.
Dung cho truong hop worker scan barcode/QR.
