# Inventory — Office Admin Department

Extracted from the HUMI Training Hub `README.md`: every passage about the Inventory module, gathered in one place.

Inventory is one of the 8 modules of the **Office Admin** department, which sits inside the Admin portal and handles day-to-day office management.

---

## Features

**Inventory** — Multi-category inventory with real-time sync:
- Office Supplies, Maintenance, Medical, Stockroom, Fuel & Maintenance subcategories
- Inline editable grid with stock movements (IN / OUT / ADJUST)
- Add Stock bulk entry, low stock and out-of-stock alerts
- Per-row edit modal and delete with confirm
- Supply Requests queue with approval workflow (Approve → Issue → Complete)

### Related report

The Office Admin **Reports** module includes one inventory report (exportable to CSV):
- **Inventory Usage Summary** — Stock IN / OUT by item with usage bars

---

## Pages

```
src/app/(admin)/admin/admin/
└── inventory/                 # Multi-category inventory
    ├── page.tsx               # Main inventory grid (5 subcategories)
    ├── office-supplies/       # Office supplies subpage
    ├── maintenance-supplies/
    ├── medical-supplies/
    ├── stockroom/
    ├── fuel-maintenance/      # Fuel logs + car maintenance
    └── categories/[id]/       # Category bulk grid
```

## API routes

```
src/app/api/admin/office-admin/
├── inventory/                 # Inventory items + movements
├── fuel-maintenance/          # Fuel logs + car maintenance + PATCH
├── supply-requests/           # Employee supply request queue
├── transactions/              # Cell-level edit transactions
├── workflows/                 # Stock workflow recording
├── stream/                    # SSE real-time events
└── activity-logs/             # Audit activity logs
```

## Components

```
src/components/admin/office-admin/   # ExcelGrid, BulkEntryGrid, GenericBulkGrid
```

## Database models

| Group | Models |
|-------|--------|
| **Office Admin — Inventory** | InventoryCategory, InventoryItem, StockMovement, InventoryAuditLog, AdminStockItem, AdminMaintenanceItem |

## Where it sits in the platform

```
Superadmin
    │
    └── Tenant (e.g. HUMI Training Hub / VA Training Center)
            └── Office Admin → Inventory → Procurement → Logistics → Budget
```
