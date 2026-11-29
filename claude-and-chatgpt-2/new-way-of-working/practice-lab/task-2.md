# Task 2: Check the Work, Not the Claim

| | |
|---|---|
| **Task** | 2 of 5 |
| **Status** | Completed and verified |
| **Date completed** | 2026-11-29 |
| **Tools** | Claude, and a spreadsheet app |
| **Input file** | `resources/brightline-lab-f00/office-orders.csv` (unchanged) |
| **Official source** | [Practice lab, Task 2](https://agentfactory.panaversity.org/claude-and-chatgpt-2/new-way-of-working/lab/) |

> [!NOTE]
> **Key takeaway:** Claude's note about its own checks helps, but it is still Claude's account of its own work. The spreadsheet is the check. Claude's grand total and mine matched to the cent: **1,706.37**.

## 1. Objective

Check a total myself, with a program I trust, instead of trusting what the worker says. Claude calculates the grand total and the supplier totals for `office-orders.csv` with a small program. I then calculate the same totals independently in a spreadsheet and compare. Order `O-206` needs special attention, because it is a return with a negative quantity.

## 2. Original Task / Prompt

### Official task text

> **Goal:** check a total yourself, with a program you trust, instead of trusting what the worker says.
>
> 1. Start a new conversation in Claude. Attach `office-orders.csv`. Send this brief:
>
>    > Work out the total cost of this week's office orders and the total for each supplier, doing the math with a small program, not in your head. Done when every row of the file is counted once and the supplier totals add up to the grand total (outcome). Use the attached file of this week's office orders (context). Give me a small table, one sentence with the grand total, and a short note on what you checked, what the checks found and anything you could not verify (format). Only report. Do not change the file (constraints).
>
> 2. Write down Claude's grand total. If Claude says it cannot run a program on your plan, carry on. Your spreadsheet is the check either way.
>
> 3. Now check it yourself. Open `office-orders.csv` in your spreadsheet app. In Google Sheets, choose File, then Import, then Upload.
>    - In cell F1, the first empty column, type the heading `line total`.
>    - In cell F2, multiply the quantity by the unit price: type `=D2*E2`. Copy the formula down to row 8, the last order. You can drag the small square at the corner of the cell.
>    - Under the last line total, add them up with `=SUM(F2:F8)`.
>
> 4. Compare your total with Claude's.
>
> **Check your work.** Your spreadsheet total and Claude's total should be exactly the same, to the cent. If they differ, find the row that causes it before you trust either number.
>
> **What to notice:**
>
> - Look at order O-206. It is a return, so its quantity is negative. A careless total adds it instead of taking it away. Did Claude handle it? Did Claude's note on its checks mention it?
> - Claude said what it checked. That note helps, but it is still Claude's account of its own work. Your spreadsheet is the check. In this book, totals are always checked with a program you trust.

### Prompt sent to Claude (with `office-orders.csv` attached)

```text
Work out the total cost of this week's office orders and the total for each supplier, doing the math with a small program, not in your head. Done when every row of the file is counted once and the supplier totals add up to the grand total (outcome). Use the attached file of this week's office orders (context). Give me a small table, one sentence with the grand total, and a short note on what you checked, what the checks found and anything you could not verify (format). Only report. Do not change the file (constraints).
```

| Part | What it said |
|---|---|
| Outcome | Every row counted once, and the supplier totals add up to the grand total |
| Context | The attached file of this week's office orders |
| Format | A small table, one grand-total sentence, and a short note on what was checked, what the checks found and what could not be verified |
| Constraints | Only report. Do not change the file |

## 3. Implementation

1. Started a new Claude conversation, attached the original `office-orders.csv` and sent the prompt above.
2. Wrote down Claude's grand total: **1,706.37**.
3. Opened `office-orders.csv` in a spreadsheet app and added a column:
   - `F1` = `line total`
   - `F2` = `=D2*E2`, copied down to `F8`
   - `F9` = `=SUM(F2:F8)`
4. Compared my spreadsheet total with Claude's total.
5. Ran `git status` in the repository to check that the original CSV had not changed.

Claude's own note says it worked out each line as quantity times unit price with exact decimal arithmetic, and cross-checked with a second calculation in pandas.

## 4. Actual Output

### 4.1 Claude's complete output

<details open>
<summary>Claude's response, exactly as received</summary>

&nbsp;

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

</details>

### 4.2 My spreadsheet (columns A to F, after adding `line total`)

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

### 5.1 Grand total

| Check | Claude | My spreadsheet | Result |
|---|---|---|---|
| Grand total | 1,706.37 | 1,706.37 | Match, to the cent |
| Return `O-206` (quantity -5) | Counted as a credit of -32.00 | `F7` = -32 | Match |
| Total without `O-206` | 1,738.37 (from Claude's note) | 1,706.37 + 32 = 1,738.37 | Match |

### 5.2 Supplier totals

The spreadsheet column is calculated from my `line total` column.

| Supplier | Claude | From my spreadsheet | Result |
|---|---|---|---|
| Acme Paper Co | 752.00 | 462 + 290 = 752.00 | Match |
| Midwest Office Furniture | 569.97 | 569.97 | Match |
| Columbus Print Works | 136.80 | 136.80 | Match |
| Great Lakes Tools | 128.00 | 160 + (-32) = 128.00 | Match |
| Buckeye Cleaning Supply | 119.60 | 119.60 | Match |
| **All suppliers** | **1,706.37** | **1,706.37** | **Match** |

### 5.3 The original file

After the task, `git status` in the repository showed `nothing to commit, working tree clean`. So the repository copy of `resources/brightline-lab-f00/office-orders.csv` was not modified.

## 6. Outcome

Task 2 is complete. Claude's grand total (1,706.37) and my independent spreadsheet total (1,706.37) are exactly the same, and all five supplier totals match.

On the point the lab asked me to notice: Claude handled the return `O-206` correctly, as a credit of -32.00, and mentioned it in its note on what the checks found. Claude also said honestly what it could not verify: the currency, whether the file covers every order, and whether the prices match the invoices.

Claude's note about its own checks is useful, but it is still Claude's account of its own work. The spreadsheet is what confirmed the result.

## Resources

| Item | Path |
|---|---|
| Input file (original, unchanged) | `resources/brightline-lab-f00/office-orders.csv` |
| Lab README (original, unchanged) | `resources/brightline-lab-f00/README.md` |
