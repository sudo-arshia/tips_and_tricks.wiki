Sure, let's start with a complicated MySQL query. Here's an example:

```sql
SELECT customers.name, orders.order_id, order_details.product_id
FROM customers
INNER JOIN orders ON customers.customer_id = orders.customer_id
INNER JOIN order_details ON orders.order_id = order_details.order_id
WHERE customers.customer_id IN 
    (SELECT customer_id FROM orders WHERE order_date BETWEEN '2023-01-01' AND '2023-06-30')
AND order_details.product_id IN
    (SELECT product_id FROM products WHERE product_category = 'Electronics')
ORDER BY orders.order_id DESC;
```

This query retrieves customers' names, order IDs, and product IDs from three tables: customers, orders, and order_details for customers who have ordered in the first half of 2023 and for products that belong to the 'Electronics' category. However, the query is unoptimized, and it's primarily due to the usage of subqueries in WHERE clauses which are processed for each row, causing the query to run slowly.

Now, let's optimize the query:

**Step 1:** Replace `IN` subqueries with `JOIN` operations. 

```sql
SELECT customers.name, orders.order_id, order_details.product_id
FROM customers
INNER JOIN orders ON customers.customer_id = orders.customer_id
INNER JOIN order_details ON orders.order_id = order_details.order_id
INNER JOIN products ON order_details.product_id = products.product_id
WHERE orders.order_date BETWEEN '2023-01-01' AND '2023-06-30'
AND products.product_category = 'Electronics'
ORDER BY orders.order_id DESC;
```
Here, we removed the subqueries and replaced them with `JOIN` operations, which generally perform better.

**Step 2:** Use indexes where applicable. 

- If you haven't done so already, create indexes on `customer_id` in the `orders` table, `order_id` in the `order_details` table, and `product_id` in the `products` table.
- Also, index on `order_date` in the `orders` table and `product_category` in the `products` table would help to speed up the WHERE clauses.

**Step 3:** Limit the data retrieved by the SELECT clause.

- If you're not using all the columns retrieved by the query, eliminate unnecessary ones. In this example, we'll assume all columns are necessary and keep them as is.

**Step 4:** Filter early with WHERE clauses. 

- Ensure that the conditions that will eliminate the most data are evaluated first. In this case, the dates range is likely to reduce the result set size significantly, so keeping it first would be optimal.

The resulting optimized query:

```sql
SELECT customers.name, orders.order_id, order_details.product_id
FROM customers
INNER JOIN orders ON customers.customer_id = orders.customer_id
AND orders.order_date BETWEEN '2023-01-01' AND '2023-06-30'
INNER JOIN order_details ON orders.order_id = order_details.order_id
INNER JOIN products ON order_details.product_id = products.product_id
AND products.product_category = 'Electronics'
ORDER BY orders.order_id DESC;
```

Remember that your RDBMS (Relational Database Management System) will have a query optimizer that rearranges the operations, so the actual execution plan may be different from the order specified in the query.

Also note, the creation of indexes can also come with a performance cost, particularly in write-heavy systems. Indexes require additional storage and also slow down the performance of insert, update, and delete operations because every time data is changed, any indexes on the affected tables need to be updated as well. You'll need to find a balance between read performance (which benefits from indexes) and write performance (which can be slowed down by too many indexes).