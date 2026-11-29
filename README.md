# E-commerce-DB-Design

- we will begin with the following tables at the initial stage of the project:

![initial tables]<img width="915" height="219" alt="Tables" src="https://github.com/user-attachments/assets/88c8eb7d-2b5d-4c64-b89c-1113d453b683" />
)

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

![ERD diagram](./images/<img width="915" height="219" alt="Tables" src="https://github.com/user-attachments/assets/03c2d9e6-7af8-4c1f-b842-7bdfce83e8d4" />
)

## Sample Queries

> the notation :attribute_name is a placeholder for the actual value of the attribute.

- generate a daily report of the total revenue for a specific date

```sql
SELECT SUM(total_amount) as total_revenue
FROM Orders
WHERE order_date = :date  -- we may use a range query
```

> we may need to truncate the time if needed and use a range query instead of `TRUNC(order_date) = :date` (performace killer)

---

- generate a monthly report of the top-selling products in a given month

```sql
SELECT Product.name as top_selling_product
FROM Order_details JOIN Product
  ON Order_details.product_id = Product.product_id
JOIN Orders
  ON Order_details.order_id = Orders.order_id
WHERE EXTRACT(MONTH FROM Orders.order_date) = :month
GROUP BY Product.product_id
ORDER BY SUM(Order_details.quantity) DESC
LIMIT :limit
```

---

- retrieve a list of customers who have placed orders totaling more than $500 in the past month

- Include customer names and their total order amounts.

```sql
SELECT c.first_name, c.last_name, SUM(o.total_amount) as total_orders_amount
FROM Customer c JOIN Orders o
ON c.customer_id = o.customer_id
-- WHERE o.order_date > NOW() - INTERVAL '1 month'
WHERE o.order_date 
  BETWEEN DATE_TRUNC('month', CURRENT_TIMESTAMP - INTERVAL '1 month') AND DATE_TRUNC('month', CURRENT_TIMESTAMP) -- OR this `where` based on query logic
GROUP BY c.customer_id
HAVING SUM(o.total_amount) > 500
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
SELECT p.product_id, p.name
FROM Product p JOIN Order_details od ON p.product_id = od.product_id
    JOIN Orders o ON od.order_id = o.order_id
WHERE
    p.vendor_id = :vendor_id                    -- same author
    AND p.category_id = :category_id            -- same category
    AND p.product_id != :product_id             -- exclude the Purchsed product
GROUP BY p.product_id, p.name
HAVING COUNT(od.order_id) >= 1000               -- popular products criteria (sold at least a 1000 times)
ORDER BY COUNT(od.order_id) DESC
```

## Questions

- How we can apply a denormalization mechanism on customer and order entities?

- for `Customer`, we can place the `orders_total_amount` within it, and updated with every order addition/deletion.
  - pros: faster queries, less joins
  - cons: more storage, upating the customer table frequently (may not be costly since it will depend on PK find query)
  - we need to make sure it's immune to race-conditions

- for `Orders`, we can place the customer name in it
  - pros: faster queries, less joins if we want to know the customer name
  - cons: more storage, maintainability (if the customer changed his name, this will lead to a lot of updates)
  - can name updates lead to write amplification?
