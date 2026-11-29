# Task 1 — Ask a Question, Then Hand Over a Job

## Objective

Understand the difference between asking an AI Worker a general question and handing it a complete job using a four-part brief.

## Implementation

### Step 1 — Ask a general question

Started a new Claude conversation and asked:

> What should a small company check before it pays a supplier's bill?

### Step 2 — Hand over a complete job

Started another new Claude conversation and attached the original resource file:

`payment-policy-v3.md`

Then submitted this four-part brief:

> Make a one-page checklist for the accounting team to use before each payment run. Done when each numbered rule appears once, with its number, and the last line, about who may send payments, appears as a note without a number (outcome). Work from the attached payment policy (context). Make it a document I can edit, one rule per line (format). Do not share it with anyone (constraints).

## Output

### Output 1 — General supplier payment advice

**Actual Claude response:**

Before paying a supplier invoice, a small company should confirm a handful of things. The core idea is a **three-way match**: the invoice should agree with what you ordered and what you actually received.

**1. Did we actually order this?**

Check the invoice against a purchase order or an approved request. If nobody authorized the purchase, don't pay until you know who did and why.

**2. Did we receive it?**

Compare the invoice to the delivery note, goods-received record, or proof the service was done. Confirm quantities, condition, and that nothing is short, damaged, or missing.

**3. Does the invoice match the agreed terms?**

- Prices and rates match the quote or contract
- Quantities and arithmetic are correct (totals, discounts, tax)
- Delivery charges or extras weren't added without agreement

**4. Is the invoice valid and complete?**

It should show the supplier's legal name and address, an invoice number and date, a description of the goods or services, and any tax or VAT details and registration number where required. Credit notes or returns you're owed should be netted off.

**5. Is it a duplicate?**

Check you haven't already paid this invoice number, or the same amount under a slightly different reference. Duplicate payments are one of the most common and avoidable errors.

**6. Is it the right time to pay?**

Check the due date and payment terms, and whether any early-payment discount applies. Paying too early hurts cash flow; paying late can damage the relationship or trigger penalties.

**7. Are the bank details trustworthy?**

This is the big fraud risk. If a supplier's bank details change, or a "new" account appears in an email, verify it by phoning a number you already have on file, not one printed on the invoice or in the email. Business email compromise scams rely on exactly this.

**8. Is the right person approving it?**

Ideally the person who ordered or received the goods is not the same person who approves payment and releases the money. In a very small team where that's hard, even having the owner glance at each payment run adds a useful control.

**9. Is it coded and recorded properly?**

Make sure it's allocated to the right expense category and period so your books and tax records are accurate, and keep the invoice and supporting documents on file.

**A practical shortcut for small firms:** keep a simple checklist or a stamp on each invoice (ordered ✔, received ✔, prices ✔, not duplicate ✔, bank details verified ✔, approved by ___). It takes seconds per invoice and catches most problems.

### Output 2 — Policy-based payment checklist

**Actual Claude-generated document:**

# Friday Payment Run Checklist

Brightline Wholesale Supply · Payment Policy v3, effective October 1, 2026 (replaces v2). Go through every rule before each Friday payment run.

## Rules

☐ 1. Pay only invoices that match a purchase order and a delivery record.

☐ 2. Hold any invoice the receiving team has marked as disputed, until the dispute is settled.

☐ 3. Ask a manager to approve any invoice of $10,000 or more before it is paid.

☐ 4. Ask before paying the first invoice from a new supplier. Someone must confirm the supplier is real.

☐ 5. If a supplier's bank details have changed, call the supplier on the phone number already on file, never a number in the email, before paying.

☐ 6. Record each decision (pay, hold or ask) and the rule that led to it.

**Note:** Only the person in charge of payments may send a payment. Nobody else, and no AI Worker, may send one.

## Verification

Checked the generated checklist against the original `payment-policy-v3.md` and the Task 1 completion criteria.

| Verification criterion | Result |
|---|---|
| Each numbered rule from 1 to 6 appears | Pass |
| Each rule appears once with its number | Pass |
| Final payment-authority line is included | Pass |
| Final line appears as a separate note | Pass |
| Final note is not numbered as Rule 7 | Pass |

## Outcome

Task 1 completed. Claude first provided general supplier-payment advice and then produced a policy-based checklist from the supplied Brightline payment policy using a four-part brief.

The actual outputs are preserved above for future reference.

## Resources

- `resources/brightline-lab-f00/payment-policy-v3.md`
- `resources/brightline-lab-f00/README.md`

## Generated Output File

- `Friday Payment Run Checklist.md` — original generated checklist document.
