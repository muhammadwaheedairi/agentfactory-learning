# Task 1: Ask a Question, Then Hand Over a Job

| | |
|---|---|
| **Task** | 1 of 5 |
| **Status** | Completed and verified |
| **Tool** | Claude |
| **Input file** | `resources/brightline-lab-f00/payment-policy-v3.md` |
| **Generated file** | `Friday Payment Run Checklist.md` |
| **Official source** | [Practice lab, Task 1](https://agentfactory.panaversity.org/claude-and-chatgpt-2/new-way-of-working/lab/) |

> [!NOTE]
> **Key takeaway:** a question gives general advice. A four-part brief with the company's own policy attached gives finished work, and the "Done when" sentence tells me exactly how to check it.

## 1. Objective

See the difference between asking an AI Worker a general question and handing it a whole job with a four-part brief.

## 2. Original Task / Prompt

### Official task text

> **Goal:** see the difference between asking a question and handing over a whole job.
>
> 1. In Claude, start a new conversation and ask a question:
>
>    > What should a small company check before it pays a supplier's bill?
>
>    Read the answer. It is useful, but it is general advice, and you would still have to turn it into something your team can use.
>
> 2. Start another new conversation. Attach `payment-policy-v3.md`, using the + or paperclip button next to the message box. Then hand over a job with a four-part brief. The words in parentheses label each part. You can leave them in:
>
>    > Make a one-page checklist for the accounting team to use before each payment run. Done when each numbered rule appears once, with its number, and the last line, about who may send payments, appears as a note without a number (outcome). Work from the attached payment policy (context). Make it a document I can edit, one rule per line (format). Do not share it with anyone (constraints).
>
> 3. Wait for the document. Open it.
>
> **Check your work.** Open the policy next to the checklist. Find rules 1 to 6 on the checklist, one by one. Does each rule appear once, with its number? Then look for the policy's last line, about who may send payments. Is it there, as a separate note without a number? This is the "Done when" sentence, and you are the one checking it.

### Prompt 1: the question (conversation 1)

```text
What should a small company check before it pays a supplier's bill?
```

### Prompt 2: the four-part brief (conversation 2, with `payment-policy-v3.md` attached)

```text
Make a one-page checklist for the accounting team to use before each payment run. Done when each numbered rule appears once, with its number, and the last line, about who may send payments, appears as a note without a number (outcome). Work from the attached payment policy (context). Make it a document I can edit, one rule per line (format). Do not share it with anyone (constraints).
```

| Part | What it said |
|---|---|
| Outcome | Done when each numbered rule appears once, with its number, and the last line, about who may send payments, appears as a note without a number |
| Context | Work from the attached payment policy |
| Format | A document I can edit, one rule per line |
| Constraints | Do not share it with anyone |

## 3. Implementation

1. Started a new Claude conversation and asked the general question (Prompt 1). Read the answer.
2. Started a second new conversation and attached the original `payment-policy-v3.md`.
3. Sent the four-part brief (Prompt 2) and waited for the document.
4. Opened the generated document and checked it against the policy (see Verification).

## 4. Actual Output

### 4.1 Conversation 1: general supplier-payment advice

<details>
<summary>Open Claude's complete response (nine checks and a practical shortcut)</summary>

&nbsp;

> Before paying a supplier invoice, a small company should confirm a handful of things. The core idea is a **three-way match**: the invoice should agree with what you ordered and what you actually received.
>
> **1. Did we actually order this?**
>
> Check the invoice against a purchase order or an approved request. If nobody authorized the purchase, don't pay until you know who did and why.
>
> **2. Did we receive it?**
>
> Compare the invoice to the delivery note, goods-received record, or proof the service was done. Confirm quantities, condition, and that nothing is short, damaged, or missing.
>
> **3. Does the invoice match the agreed terms?**
>
> - Prices and rates match the quote or contract
> - Quantities and arithmetic are correct (totals, discounts, tax)
> - Delivery charges or extras weren't added without agreement
>
> **4. Is the invoice valid and complete?**
>
> It should show the supplier's legal name and address, an invoice number and date, a description of the goods or services, and any tax or VAT details and registration number where required. Credit notes or returns you're owed should be netted off.
>
> **5. Is it a duplicate?**
>
> Check you haven't already paid this invoice number, or the same amount under a slightly different reference. Duplicate payments are one of the most common and avoidable errors.
>
> **6. Is it the right time to pay?**
>
> Check the due date and payment terms, and whether any early-payment discount applies. Paying too early hurts cash flow; paying late can damage the relationship or trigger penalties.
>
> **7. Are the bank details trustworthy?**
>
> This is the big fraud risk. If a supplier's bank details change, or a "new" account appears in an email, verify it by phoning a number you already have on file, not one printed on the invoice or in the email. Business email compromise scams rely on exactly this.
>
> **8. Is the right person approving it?**
>
> Ideally the person who ordered or received the goods is not the same person who approves payment and releases the money. In a very small team where that's hard, even having the owner glance at each payment run adds a useful control.
>
> **9. Is it coded and recorded properly?**
>
> Make sure it's allocated to the right expense category and period so your books and tax records are accurate, and keep the invoice and supporting documents on file.
>
> **A practical shortcut for small firms:** keep a simple checklist or a stamp on each invoice (ordered ✔, received ✔, prices ✔, not duplicate ✔, bank details verified ✔, approved by ___). It takes seconds per invoice and catches most problems.

</details>

### 4.2 Conversation 2: the generated checklist

> # Friday Payment Run Checklist
>
> Brightline Wholesale Supply · Payment Policy v3, effective October 1, 2026 (replaces v2). Go through every rule before each Friday payment run.
>
> ## Rules
>
> ☐ 1. Pay only invoices that match a purchase order and a delivery record.
>
> ☐ 2. Hold any invoice the receiving team has marked as disputed, until the dispute is settled.
>
> ☐ 3. Ask a manager to approve any invoice of $10,000 or more before it is paid.
>
> ☐ 4. Ask before paying the first invoice from a new supplier. Someone must confirm the supplier is real.
>
> ☐ 5. If a supplier's bank details have changed, call the supplier on the phone number already on file, never a number in the email, before paying.
>
> ☐ 6. Record each decision (pay, hold or ask) and the rule that led to it.
>
> **Note:** Only the person in charge of payments may send a payment. Nobody else, and no AI Worker, may send one.

## 5. Verification

I checked the generated checklist against the original `payment-policy-v3.md` and the "Done when" sentence from the brief.

| Check | Result |
|---|---|
| Each numbered rule from 1 to 6 appears | Pass |
| Each rule appears once, with its number | Pass |
| The final payment-authority line is included | Pass |
| The final line appears as a separate note | Pass |
| The final note is not numbered as Rule 7 | Pass |

## 6. Outcome

Task 1 is complete. The general question returned useful but general advice that I would still have had to turn into something my team could use. The four-part brief, with the Brightline policy attached, returned a finished, editable checklist that passed every point of its own "Done when" sentence.

Both actual outputs are preserved above for future reference.

## Resources and generated files

| Item | Path |
|---|---|
| Policy (original, unchanged) | `resources/brightline-lab-f00/payment-policy-v3.md` |
| Lab README (original, unchanged) | `resources/brightline-lab-f00/README.md` |
| Generated checklist (original output) | `Friday Payment Run Checklist.md` |
