---
layout: post
title: "How I Structure Complex SQL Queries (and Why It Matters)"
date: 2026-04-08
image: /assets/images/11-sql-queries-header.png
categories: [Data Analysis, SQL, Best Practices]
description: "How I structure complex SQL queries for readability and maintainability, from row count checks to CTEs, explicit JOINs and meaningful aliases."
author: Tamas Szabo
tags: [sql, data-analytics, best-practices, tutorial, sql-queries, cte, tableau]
---

# 🗂️ How I Structure Complex SQL Queries (and Why It Matters)

You open a query you wrote three months ago, or worse, one a colleague left behind, and you have no idea what it's doing. It runs. The results look plausible. But working out *why* it does what it does takes longer than rewriting it from scratch.

After 8 years of writing SQL daily, I've settled on a handful of personal rules that keep my queries readable, debuggable and easy to hand off. None of it is complicated, but I rarely see it taught in courses. Here's what I do.

---

## ✅ Before I write a single line: check the row count

This is the first thing I do, every time, and I wish someone had told me about it early in my career.

Before touching the main query, I run this:

```sql
SELECT SUM(1) FROM main_table
```

Then I put the result in a comment right above my query:

```sql
-- Row count: 816,564
```

That number is my sanity check for the whole build. If my final result has 2 million rows, I know right away that something went wrong, most likely a fan-out from a bad join. If I skip this step, I might not catch it until a stakeholder questions the numbers, and by then trust has already taken a hit.

It takes five seconds. Do it every time.

---

## 🔗 I always use explicit JOINs

I'm strict about this one.

Some people connect tables by listing them in the FROM clause and filtering in WHERE:

```sql
-- Please don't do this
SELECT *
FROM orders o, customers c, products p
WHERE o.customer_id = c.id
AND o.product_id = p.id
```

I find this very hard to read. The join logic is buried in the WHERE clause next to the actual filters, so your brain has to separate two different concerns. It's also easy to produce a cartesian product by accident.

Here's how I write the same thing:

```sql
SELECT *
FROM orders o
LEFT JOIN customers c ON o.customer_id = c.id
LEFT JOIN products p ON o.product_id = p.id
WHERE o.status = 'completed'
```

Notice I use **LEFT JOIN**, not plain **JOIN**, and that's deliberate. A regular **JOIN** (also called an *INNER JOIN*) silently drops any row from your main table that has no match in the joined table. That turns your join into an accidental filter, and you may not notice it in the results.

With **LEFT JOIN**, every row from the main table is kept. If there's no match in the joined table, you get a *NULL* instead of a missing row. That's a much safer default, and it makes data gaps visible instead of hiding them.

Join conditions and filters live in separate, predictable places. Anyone reading the query, including future me, can see what's being connected and what's being filtered.

---

## 🏷️ Meaningful table aliases, not alphabet soup

Closely related: if you alias your tables **a**, **b**, **c**, **d**, your colleagues are not thanking you.

With four or five tables, single-letter aliases tell you nothing, and you keep scrolling back up to remember what *b* was. I use short, descriptive abbreviations based on the table name:

```sql
FROM account_identity ai
LEFT JOIN sales_funnel sf ON ai.account_id = sf.account_id
LEFT JOIN product_catalog pc ON sf.product_id = pc.id
```

**ai**, **sf**, **pc**: you don't need to look these up. They carry enough context to be self-explanatory throughout the query. Two or three characters is usually the sweet spot.

---

## 🧱 Build logic in layers with CTEs

Once the foundations are in place, I break complex logic into CTEs (Common Table Expressions): named, temporary result sets you define at the top of a query with the **WITH** keyword and then reference like a regular table.

My rule: **each CTE does exactly one thing.**

Here's where CTEs earn their place. Say I want the customers who placed their first-ever order in 2024, and then how much they spent in total across all years. That takes two distinct logical steps that can't be cleanly collapsed into one query.

```sql
-- Row count: 1,284,901

-- Step 1: Identify customers whose first order was in 2024
WITH first_order_per_customer AS (
    SELECT
        o.customer_id,
        MIN(o.order_date) AS first_order_date
    FROM orders o
    GROUP BY o.customer_id
),

new_customers_2024 AS (
    SELECT foc.customer_id
    FROM first_order_per_customer foc
    WHERE YEAR(foc.first_order_date) = 2024
),

-- Step 2: Calculate lifetime value for those customers
lifetime_value AS (
    SELECT
        o.customer_id,
        SUM(o.amount) AS total_revenue
    FROM orders o
    -- INNER JOIN on purpose: keep only customers whose first order was in 2024
    INNER JOIN new_customers_2024 nc ON o.customer_id = nc.customer_id
    GROUP BY o.customer_id
)

SELECT
    lv.customer_id,
    lv.total_revenue
FROM lifetime_value lv
ORDER BY lv.total_revenue DESC
```

Each CTE has a name that says exactly what it contains. You can read the query top to bottom like a story: find each customer's first order, isolate those who started in 2024, then sum everything they've ever spent. No nesting, no mental gymnastics.

Two notes on the example. The `INNER JOIN` in `lifetime_value` is deliberate: here I *want* the join to filter, so I say so in a comment instead of hiding a filter behind a `LEFT JOIN`. And `YEAR()` is MySQL/SQL Server syntax; in PostgreSQL, Oracle or BigQuery, use `EXTRACT(YEAR FROM first_order_date)` instead.

---

## 📐 Order your CTEs the way a reader expects

The order of your CTEs matters. I always follow this flow:

<div class="not-prose flex flex-col sm:flex-row gap-3 my-8">
    <div class="flex-1 p-4 bg-[#2a2a2a] border border-[#3c6e71]/30 rounded-2xl text-center">
        <p class="text-[#4a8e91] font-bold text-xs uppercase tracking-widest mb-1">1</p>
        <p class="text-white font-bold text-sm">Source</p>
        <p class="text-[#8a9a9b] text-xs mt-1">Raw or closest-to-source data</p>
    </div>
    <div class="flex-1 p-4 bg-[#2a2a2a] border border-[#3c6e71]/30 rounded-2xl text-center">
        <p class="text-[#4a8e91] font-bold text-xs uppercase tracking-widest mb-1">2</p>
        <p class="text-white font-bold text-sm">Filtered</p>
        <p class="text-[#8a9a9b] text-xs mt-1">Apply business rules and exclusions</p>
    </div>
    <div class="flex-1 p-4 bg-[#2a2a2a] border border-[#3c6e71]/30 rounded-2xl text-center">
        <p class="text-[#4a8e91] font-bold text-xs uppercase tracking-widest mb-1">3</p>
        <p class="text-white font-bold text-sm">Aggregated</p>
        <p class="text-[#8a9a9b] text-xs mt-1">Group, sum, count</p>
    </div>
    <div class="flex-1 p-4 bg-[#2a2a2a] border border-[#3c6e71]/30 rounded-2xl text-center">
        <p class="text-[#4a8e91] font-bold text-xs uppercase tracking-widest mb-1">4</p>
        <p class="text-white font-bold text-sm">Final</p>
        <p class="text-[#8a9a9b] text-xs mt-1">Shape the output</p>
    </div>
</div>

This mirrors how a reader naturally processes logic, and it means anyone can jump into the middle of your query and understand the context without reading the whole thing first.

---

## 💬 Comment the why, not the what

I don't comment every line, because that just adds noise. I do annotate anywhere the business logic isn't obvious from the code:

```sql
-- Excluding test accounts created by the QA team (account_type = 'internal')
-- Revenue capped at contract value to avoid double-counting upsells
```

The code tells you *what* is happening. Comments should tell you *why* a decision was made. That makes a big difference when you, or someone else, revisit the query six months later.

<div class="p-6 bg-[#3c6e71]/5 border-l-4 border-[#3c6e71] rounded-r-2xl my-8">
    <h4 class="text-white font-bold mb-2">A note on over-commenting</h4>
    <p class="text-[#b0bfc0] text-sm">Comments like <code>-- join orders to customers</code> above a JOIN are pure noise. If your table aliases and column names are clear, the code explains itself. Save comments for the decisions that aren't obvious — the business rules, the edge cases, the intentional exclusions.</p>
</div>

---

## 🎯 Putting it all together

None of these habits is groundbreaking on its own. Together they make your SQL look intentional and make it easy for others to build on your work.

Readable SQL is a form of communication. It shows you're thinking about more than getting the right answer: you're thinking about the person who comes after you.

**A query that runs is the minimum. I want mine to still make sense a year from now.**

<div class="not-prose mt-12 p-8 bg-[#3c6e71]/5 border border-[#3c6e71]/20 rounded-3xl text-center space-y-4">
    <h3 class="text-white font-bold text-xl">Want cleaner analytics output?</h3>
    <p class="text-[#b0bfc0] text-sm max-w-md mx-auto">I help companies turn messy data environments into executive-ready dashboards. Fixed scope, fixed price, delivered on time.</p>
    <a href="/work-with-me/" class="inline-block bg-[#3c6e71] hover:bg-[#4a8e91] text-white font-bold px-6 py-3 rounded-xl transition-all text-sm uppercase tracking-widest">
        Work With Me →
    </a>
</div>
