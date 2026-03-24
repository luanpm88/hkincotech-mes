# Architecture & Technical Decisions

## Overview

```
Browser (Planner/Dashboard/POS)
    |
    v
Laravel Routes (web.php / api.php)
    |
    v
Controllers (thin - validate + delegate)
    |
    v
Services (business logic)
    |
    ├── Eloquent Models (data access)
    └── Events -> Broadcasting (realtime)
```

---

## Layer Responsibilities

### Controllers
- Nhan request, validate input (Form Requests)
- Goi Service
- Tra ve response (API Resources)
- KHONG chua business logic

### Services
- Toan bo business logic nam day
- `ProductionPlanService` - tao plan, start, pause
- `ItemProcessingService` - scan, start, complete, reject
- `DashboardService` - aggregate data cho dashboard
- Dispatch events

### Models
- Eloquent relationships
- Scopes cho common queries
- Accessors/Mutators
- KHONG chua business logic

### Events
- Moi action quan trong = 1 event
- Events implement `ShouldBroadcast`
- Frontend listen qua Laravel Echo

---

## Key Services

### ProductionPlanService

```
startProduction(Plan $plan)
  1. Validate plan.status == draft
  2. DB::transaction
     - Generate items (bulk insert)
     - Create item_logs (bulk insert)
     - Update plan.status = started
  3. Broadcast ProductionStarted
```

### ItemProcessingService

```
startProcessing(Item $item)
  1. Validate item.status == waiting
  2. Update item + item_log
  3. Broadcast ItemProcessing

completeProcessing(Item $item)
  1. Validate item.status == processing
  2. DB::transaction
     - Close current item_log
     - Find next operation
     - If next: move item, create new item_log
     - If last: mark item completed
  3. Broadcast ItemCompleted / ItemMovedToNextStage
  4. Check plan completion

rejectItem(Item $item, string $defectType)
  1. Validate item at QC operation
  2. Validate item.status == processing
  3. Update item.status = failed
  4. Update item_log with defect
  5. Broadcast ItemRejected
```

---

## Realtime Strategy

### Option A: Laravel Reverb (recommended cho demo)
- Native Laravel WebSocket server
- Zero external dependency
- `php artisan reverb:start`

### Option B: Polling (fallback don gian)
- Frontend poll GET /plans/{id}/dashboard moi 2s
- Don gian, khong can setup WebSocket
- OK cho demo

### Implementation
- Dung Laravel Events + `ShouldBroadcast` interface
- Channel: `plan.{planId}` (private channel)
- Frontend: Laravel Echo subscribe to channel

---

## File Organization (Target)

```
main/app/
├── Enums/
│   ├── PlanStatus.php           # draft, started, paused, completed
│   └── ItemStatus.php           # waiting, processing, done, failed, completed
├── Events/
│   ├── ProductionStarted.php
│   ├── ItemProcessing.php
│   ├── ItemCompleted.php
│   ├── ItemMovedToNextStage.php
│   ├── ItemRejected.php
│   └── PlanCompleted.php
├── Http/
│   ├── Controllers/
│   │   ├── PlanController.php
│   │   ├── DashboardController.php
│   │   ├── PosController.php
│   │   └── ItemController.php
│   ├── Requests/
│   │   ├── CreatePlanRequest.php
│   │   └── RejectItemRequest.php
│   └── Resources/
│       ├── PlanResource.php
│       ├── ItemResource.php
│       └── DashboardResource.php
├── Models/
│   ├── ProductionPlan.php
│   ├── Item.php
│   ├── Operation.php
│   └── ItemLog.php
└── Services/
    ├── ProductionPlanService.php
    ├── ItemProcessingService.php
    └── DashboardService.php
```

---

## Database Considerations

- Bulk insert items khi start production (1000+ records) -> dung `insert()` thay vi tao tung record
- Item code generate: `KINH-` + str_pad(sequence, 4, '0', STR_PAD_LEFT)
- Index: `items(production_plan_id, current_operation_id, status)` cho POS query
- SQLite cho dev, chuyen MySQL/PostgreSQL khi deploy

---

## Demo Tips (Technical)

- Seed operations table 1 lan (5 cong doan co dinh)
- Co the seed 1 plan voi data san de demo nhanh
- POS screen filter theo `operation_id` -> moi tab browser = 1 operation
- Dashboard auto-refresh hoac WebSocket
- Delay 1-2s artificial cho "real feel" (optional, frontend side)
