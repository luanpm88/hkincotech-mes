# MES - Manufacturing Execution System

## Quick Start

1. Doc STORIES.md truoc: `docs/STORIES.md`
2. Laravel app: `cd main && php artisan serve`
3. DB: SQLite (dev), migrate: `php artisan migrate`

## Golden Rules

- `docs/**` la Design Source of Truth - DOC TRUOC KHI CODE
- `docs/STORIES.md` - doc dau tien de hieu du an
- Khi code thay doi anh huong design -> PHAI update docs tuong ung
- Khi them feature moi -> PHAI tao/update doc trong `docs/`

## Project Structure

```
mes/
├── CLAUDE.md                    # Ban dang doc file nay
├── docs/                        # Design documents (Source of Truth)
│   ├── STORIES.md               # User stories, demo flow, kich ban
│   ├── DATABASE.md              # Database schema & relationships
│   ├── API.md                   # API endpoints & contracts
│   └── ARCHITECTURE.md          # Kien truc, patterns, tech decisions
└── main/                        # Laravel 13 application
    ├── app/
    │   ├── Models/              # Eloquent models
    │   ├── Http/Controllers/    # API & web controllers
    │   ├── Services/            # Business logic layer
    │   ├── Events/              # Broadcasting events
    │   └── Enums/               # Status enums
    ├── database/migrations/     # DB migrations
    ├── routes/
    │   ├── web.php              # Web routes (Planner, Dashboard)
    │   └── api.php              # API routes (POS endpoints)
    └── resources/views/         # Blade templates
```

## Tech Stack

- **Backend**: Laravel 13.1 (PHP 8.3)
- **Database**: SQLite (dev) / MySQL or PostgreSQL (prod)
- **Realtime**: Laravel Broadcasting (Echo + Pusher hoac Reverb)
- **Frontend**: Blade + Vanilla JS (hoac Livewire) - giu don gian cho demo

## Domain Concepts

| Concept | Mo ta |
|---------|-------|
| Production Plan | Ke hoach san xuat (VD: PO001 - 1000 kinh) |
| Item | 1 san pham don vi, co `current_operation` + `status` |
| Operation | 1 cong doan trong routing (VD: Rua kinh, Trang, ...) |
| Item Log | Lich su xu ly item tai moi cong doan |

## Core Flow

```
Plan (draft) -> Start Production -> Generate Items
    -> [Rua kinh] -> [Trang] -> [Cuong luc] -> [QC] -> [Dong goi]
    -> completed
```

- Moi item di qua tung operation theo sequence
- Complete operation N -> tu dong chuyen sang operation N+1 (chain reaction)
- QC co the reject -> item dung lai, khong chuyen tiep

## Item Status Lifecycle

```
waiting -> processing -> done -> (chuyen sang operation tiep theo, reset ve waiting)
                      -> failed (chi o QC)

Operation cuoi (Dong goi): done -> completed (ket thuc flow)
```

## Screens

| Screen | Muc dich | User |
|--------|----------|------|
| Planner | Tao plan, start production, pause | Manager |
| Dashboard | Realtime overview, bottleneck, loi | Manager |
| POS (per operation) | Scan + tap de xu ly item | Worker |

## Coding Conventions

- Laravel best practices, RESTful API
- Business logic trong Services, KHONG trong Controllers
- Event-driven cho realtime (Laravel Events + Broadcasting)
- Database migrations cho MOI schema change
- Enums cho status values (khong dung magic strings)
- Form Requests cho validation
- API Resources cho response formatting
- Vietnamese trong business context OK, code bang tieng Anh

## Commands

```bash
cd main
php artisan serve              # Start dev server
php artisan migrate            # Run migrations
php artisan migrate:fresh      # Reset DB + re-migrate
php artisan test               # Run tests
php artisan make:model X -mfc  # Model + migration + factory + controller
```
