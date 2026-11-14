---
title: "ACID in Practice: More Than “All or Nothing”"
description: >-
  An atomic transaction can still sell the last item twice. Follow one order flow
  to see what ACID guarantees and which decisions still belong in your code.
tags: [databases, system-design, postgresql]
relatedPosts:
  - enter-uuidv7
draft: false
author: mxpadidar
publishedAt: 2026-11-13
heroImage: ../assets/hero-images/acid-in-practice.png
---

Knowing that a transaction is “all or nothing” doesn’t tell us which operations belong together, or what happens when two requests run at the same time.

ACID stands for Atomicity, Consistency, Isolation, and Durability. The definitions help, but the distinction becomes clearer when we follow one operation and ask what can go wrong.

Take two changes in an order flow. We reduce a product’s stock by one and save an order. Those changes belong together because either one alone would leave an incomplete purchase.

## Atomicity keeps the two writes together

Atomicity lets us treat those changes as one unit. We commit them together, making them permanent, or roll them back together, undoing them. If saving the order fails and the transaction rolls back, the stock reduction is undone too.

We choose which operations belong in the transaction. The stock update and order insert must run in the same database transaction for this guarantee to cover both. The database applies the all-or-nothing guarantee to that group. [PostgreSQL transactions](https://www.postgresql.org/docs/current/tutorial-transactions.html)

## Consistency depends on the rules we define

Consistency means a transaction must preserve the rules that make our data valid.

For stock, one rule could be that it must stay at zero or above. A database constraint such as `CHECK (stock >= 0)` rejects changes that would make it negative. Rules that exist only in application code depend on that code being correct. [PostgreSQL constraints](https://www.postgresql.org/docs/current/ddl-constraints.html)

Subtracting the wrong quantity could still satisfy every database constraint. We have to define the rules and write operations that preserve them.

## Isolation matters when two customers want the last item

Isolation deals with transactions running at the same time. The isolation level controls how they can affect one another.

Under PostgreSQL’s default level, Read Committed, two requests can both read a stock value of `1`. Each calculates `1 - 1` in application code, writes `stock = 0`, and saves an order.

Both transactions can commit. We now have two orders and zero stock, even though only one item was available. Each transaction was atomic, and the stock constraint still passed. [PostgreSQL isolation levels](https://www.postgresql.org/docs/current/transaction-iso.html)

For this flow, each request can use `SELECT ... FOR UPDATE` to lock the product row before checking stock. The second request waits for the first transaction to finish, then checks the current value.

At the stronger Serializable level, successful transactions must have the same effect as running them one at a time. The database may reject a conflicting attempt, which the application must be ready to handle by retrying the whole transaction, including its reads and decisions, rather than just the failed statement. [PostgreSQL isolation levels](https://www.postgresql.org/docs/current/transaction-iso.html)

## Durability keeps a committed order after a crash

Durability means committed changes survive a crash.

For a durable commit, PostgreSQL saves enough information in its write-ahead log, or WAL, on disk before reporting success. The table files can be updated later. After a crash, the database can use that log to recover the committed changes. [PostgreSQL write-ahead logging](https://www.postgresql.org/docs/current/wal-intro.html)

## Keep the stock check inside the transaction too

For our order flow, the transaction can look like this in pseudocode. The transaction block commits on success and rolls back on an error.

```text
with transaction():
    product = get_product_for_update(product_id)

    if product.stock < 1:
        raise OutOfStock

    product.stock -= 1
    save_product(product)
    create_order(product)
```

Here, `get_product_for_update` reads the product using `SELECT ... FOR UPDATE`. The row stays locked until the transaction ends. The stock check belongs inside that transaction because it decides whether we should create the order. [PostgreSQL row locks](https://www.postgresql.org/docs/current/explicit-locking.html#LOCKING-ROWS)

If the first customer buys the last item, the second request waits, reads stock as `0`, and raises `OutOfStock` without creating an order. If creating the first order fails instead, its stock reduction rolls back and the waiting request can still buy the item.

This boundary covers the database work, not every action in checkout. Charging a payment provider or publishing a message would not be undone by this database rollback. Those actions need their own failure handling; putting the calls inside the transaction block does not make them part of the database transaction.
