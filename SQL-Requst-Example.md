```sql
SELECT
    p.date AS product_date,
    SUM(p.quantity * COALESCE(pl.price, (
        SELECT
            pl2.price
        FROM
            price_log pl2
        WHERE
            pl2.product_id = p.product_id
        AND
            pl2.date <= p.date
        ORDER BY
            pl2.date DESC
        LIMIT 1
    ))) AS total_value
FROM
    products p
LEFT JOIN
    price_log pl
ON
    p.product_id = pl.product_id
AND
    p.date = pl.date
WHERE
    p.date BETWEEN '2020-01-01' AND '2020-01-10'
GROUP BY
    p.date
ORDER BY
    p.date;

```
![image](https://github.com/user-attachments/assets/ca850a80-d36e-497c-a8f1-d5d3cbd7e018)

