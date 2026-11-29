# Task 2 — Check the Work, Not the Claim

Source: [Practice lab, Task 2](https://agentfactory.panaversity.org/claude-and-chatgpt-2/new-way-of-working/lab/)
Date completed: 2026-11-29

## 1. Objective

Check a total myself, with a program I trust, instead of trusting what the worker (Claude) says. Claude calculates the grand total and supplier-wise totals for `office-orders.csv`; I verify them independently in a spreadsheet, paying special attention to order `O-206`, a return with a negative quantity.

## 2. Original Task / Prompt

Official task text (from the Panaversity Practice lab):

> **Goal:** check a total yourself, with a program you trust, instead of trusting what the worker says.
>
> 1. Start a new conversation in Claude. Attach `office-orders.csv`. Send this brief:
>
> 2. Write down Claude's grand total. If Claude says it cannot run a program on your plan, carry on. Your spreadsheet is the check either way.
>
> 3. Now check it yourself. Open `office-orders.csv` in your spreadsheet app. In Google Sheets, choose File, then Import, then Upload.
>    - In cell F1, the first empty column, type the heading `line total`.
>    - In cell F2, multiply the quantity by the unit price: type `=D2*E2`. Copy the formula down to row 8, the last order.
>    - Under the last line total, add them up with `=SUM(F2:F8)`.
>
> 4. Compare your total with Claude's.
>
> **Check your work.** Your spreadsheet total and Claude's total should be exactly the same, to the cent. If they differ, find the row that causes it before you trust either number.
>
> **What to notice:** Look at order O-206. It is a return, so its quantity is negative. A careless total adds it instead of taking it away. Did Claude handle it? Did Claude's note on its checks mention it?

Prompt sent to Claude (with `office-orders.csv` attached):

```text
Work out the total cost of this week's office orders and the total for each supplier, doing the math with a small program, not in your head. Done when every row of the file is counted once and the supplier totals add up to the grand total (outcome). Use the attached file of this week's office orders (context). Give me a small table, one sentence with the grand total, and a short note on what you checked, what the checks found and anything you could not verify (format). Only report. Do not change the file (constraints).
```

## 3. Implementation

1. Started a new Claude conversation, attached the original `office-orders.csv` (from `resources/brightline-lab-f00/`) and sent the prompt above.
2. Recorded Claude's grand total: 1,706.37.
3. Opened `office-orders.csv` in a spreadsheet app and added column F:
   - `F1` = `line total`
   - `F2` = `=D2*E2`, copied down to `F8`
   - `F9` = `=SUM(F2:F8)`
4. Compared the spreadsheet total with Claude's total.
5. Ran `git status` in the repository to confirm the original CSV was not modified.

Per Claude's own note, it computed each line as quantity × unit price with exact decimal arithmetic and cross-checked with a second calculation in pandas.

## 4. Actual Output

### 4.1 Claude's complete output (verbatim)

> | Supplier | Rows | Total |
> |---|---|---|
> | Acme Paper Co | 2 | 752.00 |
> | Midwest Office Furniture | 1 | 569.97 |
> | Columbus Print Works | 1 | 136.80 |
> | Great Lakes Tools | 2 | 128.00 |
> | Buckeye Cleaning Supply | 1 | 119.60 |
> | **All suppliers** | **7** | **1,706.37** |
>
> The grand total for this week's office orders is 1,706.37.
>
> **What I checked**
> - I worked out each line as quantity × unit price with exact decimal arithmetic, then summed by supplier.
> - The file has 7 data rows, and all 7 are counted once. The supplier row counts (2+1+1+2+1) add up to 7.
> - The supplier totals add up to the grand total, 1,706.37.
> - A second calculation with pandas gave the same supplier totals and grand total.
> - There are no duplicate order IDs, no blank cells, and no supplier names that differ only by spelling or spacing.
>
> **What the checks found**
> - Order O-206 has a quantity of -5 ("Box cutters (returned)"), a credit of -32.00 against Great Lakes Tools. I counted it as a credit because it looks like a return. Without it, the grand total would be 1,738.37 and Great Lakes Tools would be 160.00.
>
> **What I could not verify**
> - The file has no currency, so the figures have no unit.
> - I can't confirm the file covers all of this week's orders, or that the prices match the invoices. I only checked the arithmetic and consistency of what's in it.
>
> I only read the file and did not change it.

### 4.2 My spreadsheet (columns A–F, after adding `line total`)

| order_id | supplier | item | quantity | unit_price | line total |
|---|---|---|---|---|---|
| O-201 | Acme Paper Co | Copy paper (case) | 12 | 38.5 | 462 |
| O-202 | Great Lakes Tools | Box cutters | 25 | 6.4 | 160 |
| O-203 | Buckeye Cleaning Supply | Floor cleaner (gallon) | 8 | 14.95 | 119.6 |
| O-204 | Acme Paper Co | Shipping labels (roll) | 40 | 7.25 | 290 |
| O-205 | Midwest Office Furniture | Desk chair | 3 | 189.99 | 569.97 |
| O-206 | Great Lakes Tools | Box cutters (returned) | -5 | 6.4 | -32 |
| O-207 | Columbus Print Works | Packing slips (box) | 6 | 22.8 | 136.8 |

`F9` (`=SUM(F2:F8)`) = **1706.37**

## 5. Verification

| Check | Claude | Spreadsheet | Result |
|---|---|---|---|
| Grand total | 1,706.37 | 1,706.37 | Match, to the cent |
| O-206 (return, qty -5) | Counted as credit -32.00 | `F7` = -32 | Match |
| Without O-206 | 1,738.37 (Claude's note) | 1706.37 + 32 = 1738.37 | Match |

Supplier subtotals recomputed from the spreadsheet's line-total column (by hand, in the mentor session):

- Acme Paper Co: 462 + 290 = 752.00
- Great Lakes Tools: 160 + (-32) = 128.00
- Buckeye Cleaning Supply: 119.60
- Midwest Office Furniture: 569.97
- Columbus Print Works: 136.80
- Sum of supplier totals: 1,706.37

All five supplier totals match Claude's table.

Original file: `git status` in the repository showed `nothing to commit, working tree clean` after the task, so `resources/brightline-lab-f00/office-orders.csv` was not modified.

## 6. Outcome

Claude's grand total (1,706.37) and my independent spreadsheet total (1,706.37) are exactly the same, and all supplier totals match. Claude handled the return `O-206` correctly as a credit of -32.00 and mentioned it in its checks note. Claude's note is still only its own account of its work; the spreadsheet is what confirmed the result. The original CSV was left unchanged.