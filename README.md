# E-commerce-DB-Design

- we will begin with the following tables at the initial stage of the project:

<img width="915" height="219" alt="Tables" src="https://github.com/user-attachments/assets/88c8eb7d-2b5d-4c64-b89c-1113d453b683" />

## Database Script

> refer to the attached SQL script for the creation of the tables.

```sql
Create Table Category
(
category_id INT PRIMARY KEY IDENTITY (1,1),
category_name VARCHAR(50) NOT NULL
);

Create Table Product
(
product_id INT PRIMARY KEY IDENTITY (1,1),
category_id INT REFERENCES Category(category_id) NOT NULL,
product_name VARCHAR(50) NOT NULL,
product_desc TEXT,
product_price DECIMAL(10,2) NOT NULL,
stock_quantity INT NOT NULL
);

Create Table Customer
(
customer_id INT PRIMARY KEY IDENTITY(1,1),
first_name VARCHAR(50) NOT NULL,
last_name VARCHAR(50) NOT NULL,
email VARCHAR(50) NOT NULL UNIQUE,
password VARCHAR(255) NOT NULL,
-- depends on business
CONSTRAINT customer_valid_email CHECK (email like '_%@%_'));

-- renamed to avoid reserved keyword `Order`
Create Table Orderr
(
order_id BIGINT PRIMARY KEY IDENTITY(1,1),
customer_id INT REFERENCES Customer(customer_id) NOT NULL,
order_date DATETIMEOFFSET NOT NULL DEFAULT SYSDATETIMEOFFSET(),
total_amount DECIMAL (12,2) NOT NULL CHECK (total_amount >= 0)
);


Create Table Order_details
(
order_details_id BIGINT PRIMARY KEY IDENTITY(1,1),
order_id BIGINT REFERENCES Orderr(order_id) NOT NULL,
product_id INT REFERENCES Product(product_id) NOT NULL,
quantity INT NOT NULL CHECK (quantity >= 0),
unit_price Decimal (10,2) NOT NULL
);

```

## Relationships between tables

- category - product:
  - 1-M (category has many products. each product belongs to a category)

- customer - order:
  - 1-M (customer can place many orders)

- order - orderDetail:
  - 1-M (order has many orderDetails - one per line)

- product - orderDetail:
  - 1-1 (each order detail line refers to a product)

### Notes

- if we want, we may accept NULL values at the Product.category_id column, as the product may not have a category (temporarily).

## ERD diagram

<img width="1054" height="524" alt="ERD" src="https://github.com/user-attachments/assets/831f552e-0ea9-48e7-9840-bd90a968700e" />

## Sample Queries

> the notation :attribute_name is a placeholder for the actual value of the attribute.

- generate a daily report of the total revenue for a specific date

### SQL Query Comparison

The goal is to calculate the total revenue generated on a specific date using Microsoft SQL Server.

#### 1. Approach One: Exact Date Comparison (`=`)

```sql
SELECT
    SUM(o.total_amount) AS total_revenue
FROM Orderr AS o
WHERE o.order_date = '2023-10-11';
```

**Purpose:** Calculate the total revenue for orders whose `order_date` exactly matches the specified date.

**How it works:**
- `SUM()`: Calculates the total revenue.
- `WHERE`: Filters records based on an exact date comparison.

**Limitation:**

If `order_date` is a `DATETIME` column, SQL Server stores both the date and time.

For example:

| order_date | total_amount |
|---|---:|
| 2023-10-11 09:00:00 | 100 |
| 2023-10-11 14:30:00 | 200 |
| 2023-10-11 00:00:00 | 300 |

The query will return only `300` because the comparison is effectively against `2023-10-11 00:00:00`.

Therefore, orders placed at other times during the same day will not be included.

---

#### 2. Approach Two: Date Range Comparison (`>=` and `<`)

```sql
DECLARE @ReportDate DATE = '2023-10-11';

SELECT
    CAST(o.order_date AS DATE) AS OrderDate,
    SUM(o.total_amount) AS DailyRevenue
FROM Orderr AS o
WHERE o.order_date >= @ReportDate
  AND o.order_date < DATEADD(DAY, 1, @ReportDate)
GROUP BY CAST(o.order_date AS DATE);
```

**Purpose:** Calculate the total revenue for a specific calendar day, regardless of the time of each order.

**How it works:**
- `DECLARE`: Defines a variable containing the report date.
- `WHERE`: Filters orders within the specified date range.
- `DATEADD()`: Adds one day to the report date to define the exclusive upper boundary.
- `CAST()`: Extracts the date from the `DATETIME` value, ignoring the time.
- `SUM()`: Calculates the total revenue.
- `GROUP BY`: Groups records based on their date.

**Date Range Example:**

- Start: `2023-10-11 00:00:00` (Inclusive).
- End: `2023-10-12 00:00:00` (Exclusive).

This ensures that all orders placed on October 11 are included, regardless of their time.

---

#### 3. Comparison Between Both Approaches

| Criteria | Approach 1: Exact Date (`=`) | Approach 2: Date Range |
|---|---|---|
| Filtering method | Exact equality | Date range |
| Handles DATETIME correctly for a full day | No | Yes |
| Includes all orders during the day | No | Yes |
| Uses `DATEADD()` | No | Yes |
| Uses `CAST()` | No | Yes |
| Uses `GROUP BY` | No | Yes |
| Suitable for daily revenue reports | Limited | Yes |

---

#### 4. Is GROUP BY Necessary in the Second Approach?

**No.** Since the `WHERE` clause already filters records for a single specific date, all matching records belong to the same date group.

Therefore, `GROUP BY` is unnecessary in this particular case.

The query can be simplified to:

```sql
DECLARE @ReportDate DATE = '2023-10-11';

SELECT
    @ReportDate AS OrderDate,
    SUM(o.total_amount) AS DailyRevenue
FROM Orderr AS o
WHERE o.order_date >= @ReportDate
  AND o.order_date < DATEADD(DAY, 1, @ReportDate);
```

This version produces the same intended result without requiring `GROUP BY`.

---

#### 5. When Should We Use GROUP BY?

`GROUP BY` is useful when we need separate aggregate results for multiple groups.

| Business Requirement | GROUP BY |
|---|---|
| Total revenue for all orders | Not required |
| Total revenue for a specific date | Not required |
| Daily revenue for every day | `GROUP BY order_date` |
| Total revenue per customer | `GROUP BY customer_id` |
| Total revenue per product | `GROUP BY product_id` |

---

#### 6. Performance Consideration

The second approach uses:

```sql
WHERE o.order_date >= @ReportDate
  AND o.order_date < DATEADD(DAY, 1, @ReportDate)
```

This approach is generally more index-friendly because it does not apply a function to the filtered column.

It allows SQL Server to potentially use an index on `order_date` more efficiently.

---

#### 7. Conclusion and Recommendation

For generating a daily revenue report for a specific date in Microsoft SQL Server, the **Date Range Approach** is recommended.

**Key Takeaways:**

- Exact date comparison (`=`) can exclude orders when the column contains time information.
- Date range comparison (`>=` and `<`) correctly retrieves all orders within the specified calendar day.
- `GROUP BY` is unnecessary when calculating one total for one specific date.
- `GROUP BY` is essential when calculating separate totals for multiple dates, customers, products, or other categories.

**Recommended Approach:** Use the Date Range query without `GROUP BY` for a single-date revenue report.

```sql
SELECT SUM(total_amount) as total_revenue
FROM Orders
WHERE order_date = :date  -- we may use a range query
```

---

- generate a monthly report of the top-selling products in a given month

```sql
SELECT
    FORMAT(O.order_date, 'yyyy-MM') AS [Month],
    OD.product_id,
    P.product_name,
    SUM(OD.quantity) AS TotalQuantity
FROM OrderDetails OD JOIN [Order] O
ON O.order_id = OD.order_id
JOIN Product P
ON P.product_id = OD.product_id
WHERE O.order_date >= '2023-10-01' AND O.order_date < '2023-11-01'
GROUP BY FORMAT(O.order_date, 'yyyy-MM'), OD.product_id, P.product_name
ORDER BY TotalQuantity DESC;
```

---

- retrieve a list of customers who have placed orders totaling more than $500 in the past month

- Include customer names and their total order amounts.

```sql
DECLARE @StartDate DATE = DATEADD(MONTH, -1, DATEFROMPARTS(YEAR(GETDATE()), MONTH(GETDATE()), 1));
DECLARE @EndDate DATE = DATEFROMPARTS(YEAR(GETDATE()), MONTH(GETDATE()), 1);

SELECT
    CONCAT(C.first_name, ' ', C.last_name) AS CustomerName,
    SUM(O.total_amount) AS TotalOrderAmount
FROM Customers AS C JOIN Orders AS O
ON C.customer_id = O.customer_id
WHERE O.order_date >= @StartDate AND O.order_date < @EndDate
GROUP BY C.customer_id, C.first_name, C.last_name
HAVING SUM(O.total_amount) > 500;
```

---

- Write a SQL query to search for all **products** with the word "camera" in either the product name or description.

> note that using `LIKE` operator is a bad practice as it's a performance killer, and prevent using indexes if any

```sql
SELECT product_id, name, description, price
FROM Product
WHERE name LIKE '%camera%' OR description LIKE '%camera%'
```

- other techniques maybe used as vector search (aka full-text search)
  - may include word trimming, ...etc
  - may build an inverted index to use instead of a full table scan

- maybe postgreSQL is an exception having the GIN index support.

---

- design a query to suggest popular products in the same category for the same author, excluding the Purchsed product from the recommendations?

```java
-- sample code
List<Product> suggestPopularProducts(Long vendorId, Long categoryId, Long productId);
```

```sql

DECLARE @vendor_id INT = 1;
DECLARE @category_id INT = 2;
DECLARE @product_id INT = 10;

SELECT p.product_id,p.name
FROM Product p JOIN Order_details od
ON p.product_id = od.product_id
JOIN Orders o
ON od.order_id = o.order_id
WHERE
    p.vendor_id = @vendor_id                     -- same author
    AND p.category_id = @category_id             -- same category
    AND p.product_id <> @product_id              -- exclude the Purchsed product
GROUP BY p.product_id,p.name                     
HAVING COUNT(od.order_id) >= 1000                -- popular products criteria (sold at least a 1000 times)
ORDER BY COUNT(od.order_id) DESC;

```

## Questions

- How we can apply a denormalization mechanism on customer and order entities?

- for `Customer`, we can place the `orders_total_amount` within it, and updated with every order addition/deletion.
  - pros: faster queries, less joins
  - cons: more storage, upating the customer table frequently (may not be costly since it will depend on PK find query)
  - we need to make sure it's immune to race-conditions

- for `Orders`, we can place the customer name in it
  - pros: faster queries, less joins if we want to know the customer name

  ## Locking Data in SQL Server

In **Microsoft SQL Server**, you can use `BEGIN TRANSACTION` with locking hints to prevent other transactions from updating the target data until your transaction finishes.

### 1. Lock the `Quantity` field for `ProductID = 211`

SQL Server does not support locking an individual column (field) independently. Locks are applied to resources such as keys, rows, pages, or tables.

The closest practical solution is to lock the row containing that field:

```sql
-- In the Product table
-- Write a transaction query to lock the field quantity with product id = 211 from being updated

BEGIN TRANSACTION;

SELECT Quantity
FROM dbo.Products WITH (UPDLOCK, HOLDLOCK)
WHERE ProductID = 211;

-- Perform your operations here

COMMIT TRANSACTION;
```

- `UPDLOCK`: requests an **Update Lock** when reading the row.
- `HOLDLOCK`: holds the lock until the transaction ends.

> **Important:** This protects the **row**, not just the `Quantity` column. Other transactions cannot update that row while the lock is held.

### 2. Lock the entire row with `ProductID = 211`

```sql
-- In the Product table
-- Write a transaction query to lock row with product id = 211 from being updated

BEGIN TRANSACTION;

SELECT *
FROM dbo.Products WITH (XLOCK, HOLDLOCK)
WHERE ProductID = 211;

-- Perform your operations here

COMMIT TRANSACTION;
```

- `XLOCK`: requests an **Exclusive Lock**.
- `HOLDLOCK`: keeps the lock until the transaction ends.

This prevents other transactions from reading or modifying the locked resource in ways that are incompatible with the Exclusive Lock.

### Comparison

| Lock Hint  | Lock Type                   | Purpose                                              |
|------------|-----------------------------|------------------------------------------------------|
| `UPDLOCK`  | Update Lock                 | Protect the row while preparing to update `Quantity` |
| `XLOCK`    | Exclusive Lock              | Exclusively lock the row                             |
| `HOLDLOCK` | Serializable-style behavior | Hold the lock until the transaction ends             |

> **Important:** These examples assume `ProductID` identifies a single row, typically through a Primary Key or Unique Index. SQL Server's actual lock granularity can vary depending on the execution plan and lock escalation.
  - cons: more storage, maintainability (if the customer changed his name, this will lead to a lot of updates)
  - can name updates lead to write amplification?
