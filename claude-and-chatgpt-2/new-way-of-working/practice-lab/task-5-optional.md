# Task 5 (Optional): The Same Brief in ChatGPT

| | |
|---|---|
| **Task** | 5 of 5 (optional) |
| **Status** | Completed |
| **Date completed** | 2026-11-29 |
| **Tool** | ChatGPT desktop app (Work tab, reported by me) |
| **Input file** | `resources/brightline-lab-f00/payment-policy-v3.md` (unchanged) |
| **Generated file** | `Payment Run Checklist.docx` (original ChatGPT output, unchanged) |
| **Compared with** | `Friday Payment Run Checklist.md` (Claude, Task 1) |
| **Official source** | [Practice lab, Task 5](https://agentfactory.panaversity.org/claude-and-chatgpt-2/new-way-of-working/lab/) |

> [!NOTE]
> **Key takeaway:** I did not rewrite the brief for ChatGPT. The same four-part brief, word for word, produced a checklist that passes the same "Done when" sentence as Claude's. The two checklists differ only in the title, the subtitle and small wording or punctuation edits. ChatGPT also said honestly that it could not verify the page count.

## 1. Objective

See that one good brief works on both apps. I give ChatGPT the same job, the same file, the same "Done when" sentence and the same limits as in Task 1, and then check the result myself.

## 2. Original Task / Prompt

### Official task text

> **Goal:** see that one good brief works on both apps.
>
> 1. In the ChatGPT desktop app, turn on **Work**, the switch above the message box. If you see no Work switch, your app may already have merged Chat and Work. Just send the brief.
> 2. Attach `payment-policy-v3.md` and send the same brief you used in Task 1, word for word.
> 3. Open the document ChatGPT makes.
>
> **Check your work.** Apply the same "Done when" sentence: does every numbered rule appear once, with its number, and is the note about who may send payments there without a number? Compare the two checklists side by side.
>
> **What to notice:** you did not rewrite the brief for ChatGPT. Both vendors give the same advice: describe the outcome and how to check it, not the steps. To compare the two apps fairly, give them the same job, the same files, the same "Done when" sentence and the same limits, and check the results yourself.

### Prompt sent to ChatGPT (the same brief as Task 1, word for word)

```text
Make a one-page checklist for the accounting team to use before each payment run. Done when each numbered rule appears once, with its number, and the last line, about who may send payments, appears as a note without a number (outcome). Work from the attached payment policy (context). Make it a document I can edit, one rule per line (format). Do not share it with anyone (constraints).
```

## 3. Implementation

1. Opened the ChatGPT desktop app and worked in the Work tab (reported by me). I did not see a separate Work switch above the message box. The message box placeholder says "Work with ChatGPT". The lab says that if there is no switch, the app may already have merged Chat and Work, so I just sent the brief.
2. Attached `payment-policy-v3.md` as the lab says and sent the brief above, word for word.
3. ChatGPT worked for 1m 21s (shown in my screenshot) and created `Payment Run Checklist.docx`.
4. Downloaded the document and copied it, unchanged, into the `practice-lab` folder.
5. Extracted the text from inside the `.docx` so that the actual output is preserved as text:

   ```bash
   unzip -p "Payment Run Checklist.docx" word/document.xml | sed -e 's/<\/w:p>/\n/g' -e 's/<[^>]*>//g' | sed '/^\s*$/d'
   ```

6. Compared both checklists with the original policy (see Verification).

## 4. Actual Output

### 4.1 ChatGPT's chat reply (transcribed from my screenshot)

> Created the editable one-page checklist with rules 1–6 and the payment-sending restriction as an unnumbered note. It's saved locally and has not been shared.
>
> I couldn't visually verify the page layout because the document renderer wasn't available, so I can't confirm the page count.

The screenshot itself is not stored in this repository.

### 4.2 ChatGPT's checklist (text extracted from `Payment Run Checklist.docx`)

> Payment Run Checklist
> Accounting team  |  Complete before each Friday payment run
> ☐  1.  Pay only invoices that match a purchase order and a delivery record.
> ☐  2.  Hold any invoice the receiving team has marked as disputed until the dispute is settled.
> ☐  3.  Ask a manager to approve any invoice of $10,000 or more before it is paid.
> ☐  4.  Ask before paying the first invoice from a new supplier. Someone must confirm the supplier is real.
> ☐  5.  If a supplier’s bank details have changed, call the supplier using the phone number already on file, never a number in the email, before paying.
> ☐  6.  Record each decision (pay, hold, or ask) and the rule that led to it.
> Note  Only the person in charge of payments may send a payment. Nobody else, and no AI Worker, may send one.

### 4.3 Claude's checklist from Task 1 (for the side-by-side comparison)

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

The comparison below was done in my mentor chat session, against the text of `payment-policy-v3.md`. I also opened the generated document in ChatGPT and took a screenshot.

### 5.1 The "Done when" sentence, for both apps

| Check | Claude | ChatGPT |
|---|---|---|
| Rules 1 to 6 all appear | Pass | Pass |
| Each rule appears once, with its number | Pass | Pass |
| The last line, about who may send payments, is included | Pass | Pass |
| It appears as a note without a number, not as Rule 7 | Pass | Pass |

### 5.2 Rule by rule against the original policy

| Rule | Claude | ChatGPT |
|---|---|---|
| 1 | Identical | Identical |
| 2 | Identical | Drops the comma before "until" |
| 3 | Identical | Identical |
| 4 | Identical | Identical |
| 5 | Identical | "using the phone number" instead of "on the phone number"; uses a curly apostrophe |
| 6 | Identical | "pay, hold, or ask" (adds a comma) |
| Last line | Identical | Identical (labelled "Note") |

Claude copied the policy word for word. ChatGPT made small edits in rules 2, 5 and 6, and the meaning of each rule is unchanged.

### 5.3 Other differences between the two checklists

| | Claude | ChatGPT |
|---|---|---|
| Title | Friday Payment Run Checklist | Payment Run Checklist |
| Subtitle | Company name, "Payment Policy v3, effective October 1, 2026 (replaces v2)", and an instruction to go through every rule | "Accounting team", "Complete before each Friday payment run" |
| Rules heading | Has a separate "Rules" heading | No separate heading |
| File | Markdown (`.md`) | Word (`.docx`) |

### 5.4 What ChatGPT could not verify

ChatGPT said it could not visually verify the page layout, so it could not confirm that the checklist is one page. In my screenshot the whole checklist, ending with the Note, sits in the upper part of the visible page with blank space below. That is only a visual observation, not a page-count check. The "Done when" sentence of the brief does not ask for a page check, so I did not count this against either result.

## 6. Outcome

Task 5 is complete. The same brief, unchanged, worked on both apps. Both checklists keep all six rules numbered once, and both keep the last line as a note without a number. Claude copied the policy word for word. ChatGPT reworded three rules slightly and used a shorter title and subtitle, but did not change any rule's meaning.

The comparison supports what the lab says: describe the outcome and how to check it, and the same brief works across vendors. The checking is still mine. ChatGPT itself said it could not confirm the page count, so I treat that point as unverified.

## Resources and generated files

| Item | Path |
|---|---|
| Policy (original, unchanged) | `resources/brightline-lab-f00/payment-policy-v3.md` |
| Lab README (original, unchanged) | `resources/brightline-lab-f00/README.md` |
| ChatGPT's generated checklist (original output) | `Payment Run Checklist.docx` |
| Claude's generated checklist (Task 1) | `Friday Payment Run Checklist.md` |
