# Part 1: Code Review & Debugging

## Issues Identified

### 1. No Input Validation
The API directly accesses request data without validation.

**Impact:**
- Missing fields cause server crashes
- Invalid data leads to incorrect records

---

### 2. No Transaction Management
Two separate commits are used.

**Impact:**
- Product may be created but inventory fails → inconsistent data

---

### 3. SKU Uniqueness Not Checked
No validation for duplicate SKUs.

**Impact:**
- Duplicate SKUs break business logic

---

### 4. Incorrect Data Modeling
Product is tied to warehouse_id.

**Impact:**
- Violates requirement: products exist in multiple warehouses

---

### 5. No Error Handling
No rollback mechanism.

**Impact:**
- Partial data persists on failure

---

### 6. Price Handling
No decimal handling.

**Impact:**
- Precision issues in pricing

---

### 7. Inventory Creation Assumption
Always creates inventory.

**Impact:**
- Invalid entries if quantity missing

---

## Fixed Code
python
from decimal import Decimal

@app.route('/api/products', methods=['POST'])
def create_product():
    try:
        data = request.json
        required_fields = ['name', 'sku', 'price']
        for field in required_fields:
            if field not in data:
                return {"error": f"{field} is required"}, 400
        existing = Product.query.filter_by(sku=data['sku']).first()
        if existing:
            return {"error": "SKU already exists"}, 400
        product = Product(
            name=data['name'],
            sku=data['sku'],
            price=Decimal(str(data['price']))
        )
        db.session.add(product)
        db.session.flush()
        if 'warehouse_id' in data and 'initial_quantity' in data:
            inventory = Inventory(
                product_id=product.id,
                warehouse_id=data['warehouse_id'],
                quantity=data['initial_quantity']
            )
            db.session.add(inventory)
        db.session.commit()
        return {"message": "Product created", "product_id": product.id}, 201
    except Exception as e:
        db.session.rollback()
        return {"error": str(e)}, 500


Improvements
Added validation
Ensured atomic transaction
Enforced SKU uniqueness
Improved flexibility for warehouses


