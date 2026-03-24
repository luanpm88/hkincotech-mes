# Database Schema

## ERD Overview

```
production_plans 1---* items *---1 operations
                      items 1---* item_logs
```

---

## Tables

### production_plans

Ke hoach san xuat. Moi plan = 1 don hang can san xuat.

| Column     | Type         | Description                          |
|------------|--------------|--------------------------------------|
| id         | bigint PK    | Auto increment                       |
| name       | string       | Ten ke hoach (VD: "PO001")           |
| quantity   | integer      | So luong san pham can san xuat       |
| status     | enum         | draft / started / paused / completed |
| created_at | timestamp    |                                      |
| updated_at | timestamp    |                                      |

### operations

Cac cong doan trong routing. Seed 1 lan, it thay doi.

| Column     | Type         | Description                              |
|------------|--------------|------------------------------------------|
| id         | bigint PK    | Auto increment                           |
| name       | string       | Ten cong doan (VD: "Rua kinh")           |
| slug       | string       | Unique slug (VD: "rua-kinh")             |
| sequence   | integer      | Thu tu trong routing (1, 2, 3...)        |
| created_at | timestamp    |                                          |
| updated_at | timestamp    |                                          |

**Default seed data (sequence order):**
1. Rua kinh (`rua-kinh`)
2. Trang coating (`trang`)
3. Cuong luc (`cuong-luc`)
4. QC (`qc`)
5. Dong goi (`dong-goi`)

### items

Moi san pham don vi. Duoc generate khi Start Production.

| Column               | Type         | Description                                  |
|----------------------|--------------|----------------------------------------------|
| id                   | bigint PK    | Auto increment                               |
| production_plan_id   | bigint FK    | -> production_plans.id                        |
| code                 | string       | Ma unique (VD: "KINH-0001")                  |
| current_operation_id | bigint FK    | -> operations.id (cong doan hien tai)        |
| status               | enum         | waiting / processing / done / failed / completed |
| created_at           | timestamp    |                                              |
| updated_at           | timestamp    |                                              |

**Indexes:**
- `production_plan_id` + `current_operation_id` + `status` (query POS screen)
- `code` unique

### item_logs

Lich su xu ly item tai moi cong doan. Moi lan item vao 1 operation = 1 log.

| Column       | Type         | Description                           |
|--------------|--------------|---------------------------------------|
| id           | bigint PK    | Auto increment                        |
| item_id      | bigint FK    | -> items.id                           |
| operation_id | bigint FK    | -> operations.id                      |
| status       | enum         | waiting / processing / done / failed  |
| defect_type  | string null  | Loai loi (chi khi QC failed)          |
| started_at   | timestamp null | Thoi diem bat dau xu ly              |
| completed_at | timestamp null | Thoi diem hoan thanh                 |
| created_at   | timestamp    |                                       |
| updated_at   | timestamp    |                                       |

---

## Status Enums

### PlanStatus
- `draft` - Moi tao, chua start
- `started` - Dang san xuat
- `paused` - Tam dung
- `completed` - Hoan thanh tat ca items

### ItemStatus
- `waiting` - Cho xu ly tai cong doan hien tai
- `processing` - Dang duoc xu ly
- `done` - Hoan thanh cong doan hien tai (truoc khi chuyen)
- `failed` - Bi reject o QC
- `completed` - Da qua het tat ca cong doan (ket thuc flow)

---

## Key Queries

### POS screen: lay items cho 1 cong doan
```sql
SELECT * FROM items
WHERE current_operation_id = :operation_id
  AND status IN ('waiting', 'processing')
  AND production_plan_id = :plan_id
ORDER BY code
```

### Dashboard: dem items theo cong doan + status
```sql
SELECT current_operation_id, status, COUNT(*) as total
FROM items
WHERE production_plan_id = :plan_id
GROUP BY current_operation_id, status
```

### Dashboard: tong tien do
```sql
SELECT
  COUNT(*) as total,
  SUM(CASE WHEN status = 'completed' THEN 1 ELSE 0 END) as done,
  SUM(CASE WHEN status = 'failed' THEN 1 ELSE 0 END) as failed
FROM items
WHERE production_plan_id = :plan_id
```
