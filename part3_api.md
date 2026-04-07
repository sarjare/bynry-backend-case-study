# Part 3: API Implementation

## Endpoint
GET /api/companies/{company_id}/alerts/low-stock

---

## Approach

1. Fetch inventory for company warehouses
2. Filter products:
   - stock < threshold
   - recent sales present
3. Join supplier data
4. Return structured response

---

## Assumptions

- low_stock_threshold stored in product
- recent sales = last 30 days
- one primary supplier per product

---

## Implementation
@app.route('/api/companies/<int:company_id>/alerts/low-stock', methods=['GET'])
def get_low_stock_alerts(company_id):
    try:
        alerts = []
        inventories = db.session.query(Inventory).join(Product).join(Warehouse)\
            .filter(Warehouse.company_id == company_id).all()
        for inv in inventories:
            product = inv.product
            warehouse = inv.warehouse
            threshold = product.low_stock_threshold or 10
            if not has_recent_sales(product.id):
                continue
            if inv.quantity < threshold:
                supplier = get_supplier(product.id)
                alert = {
                    "product_id": product.id,
                    "product_name": product.name,
                    "sku": product.sku,
                    "warehouse_id": warehouse.id,
                    "warehouse_name": warehouse.name,
                    "current_stock": inv.quantity,
                    "threshold": threshold,
                    "days_until_stockout": estimate_days(product.id),
                    "supplier": supplier
                }
                alerts.append(alert)
        return {
            "alerts": alerts,
            "total_alerts": len(alerts)
        }
    except Exception as e:
        return {"error": str(e)}, 500

Edge Cases
No inventory records
No supplier available
Missing threshold
Zero or negative stock
No recent sales

Improvements
Add caching for performance
Pagination for large datasets
Rate limiting
Better forecasting using ML
