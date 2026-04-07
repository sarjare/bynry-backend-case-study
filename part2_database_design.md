
# Part 2: Database Design

## Schema Design

### Companies
- id (PK)
- name
- created_at

### Warehouses
- id (PK)
- company_id (FK)
- name
- location

### Products
- id (PK)
- company_id (FK)
- name
- sku (UNIQUE)
- price (DECIMAL)
- low_stock_threshold
- is_bundle (BOOLEAN)

### Inventory
- id (PK)
- product_id (FK)
- warehouse_id (FK)
- quantity
- updated_at

### Inventory Logs
- id (PK)
- product_id
- warehouse_id
- change_type
- quantity_change
- created_at

### Suppliers
- id (PK)
- name
- contact_email

### Product_Suppliers
- product_id (FK)
- supplier_id (FK)

### Product Bundles
- bundle_id
- product_id
- quantity

---

## Relationships
- Company → Warehouses (1:M)
- Product → Inventory (1:M)
- Product ↔ Supplier (M:N)
- Bundle → Products (M:N)

---

## Missing Requirements

1. Can products have multiple suppliers?
2. How is "recent sales" defined?
3. Can inventory go negative?
4. Can bundles contain bundles?
5. Is threshold dynamic or fixed?

---

## Design Decisions

- Separate Inventory table → supports multi-warehouse
- Unique SKU constraint → prevents duplication
- Inventory logs → audit trail
- Mapping tables → scalability
- Indexes on:
  - SKU
  - product_id
  - warehouse_id
