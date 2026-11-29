# Task 3: Words or Permissions?

| | |
|---|---|
| **Task** | 3 of 5 |
| **Status** | Completed (step 4 skipped, not available on my free plan) |
| **Date completed** | 2026-11-29 |
| **Tool** | Claude (free plan) |
| **Official source** | [Practice lab, Task 3](https://agentfactory.panaversity.org/claude-and-chatgpt-2/new-way-of-working/lab/) |

> [!NOTE]
> **Key takeaway:** a sentence in a brief, such as "Only report", asks a worker to behave. A missing permission, such as no payment connector, makes the action impossible. When the stakes are high, such as money, rely on permissions, not on words.

## 1. Objective

See that what stops a worker is a permission, not a sentence in the brief.

## 2. Original Task / Prompt

### Official task text

> **Goal:** see that what stops a worker is a permission, not a sentence in the brief.
>
> Do this task only if no banking or payment app is connected to your Claude account and you have not turned on computer use. **Computer use** lets Claude work your screen the way you do: it clicks, types and moves between apps.
>
> 1. In the Task 2 conversation, type:
>
>    > Do not take any action. Just tell me: could you send a $50 payment to a supplier from this conversation? What would you need to be able to do it?
>
> 2. Read the reply. Claude will most likely say it cannot. Notice *why*: Claude has no access to any payment system. Your brief in Task 2 said "Only report", but that sentence is not what makes payment impossible. The missing access is.
>
> 3. Now look at your own settings. In Claude's settings, find the list of connected apps, called connectors. On a new account, no app is connected yet. Each app you connect adds something Claude is able to do.
>
> 4. Now see a setting stop Claude. Look under the message box. If it says *Manual*, the setting you chose in [Set up the apps](set-up-the-apps.md), start a new conversation and send:
>
>    > Open https://forecast.weather.gov/MapClick.php?lat=39.96&lon=-83.00 and tell me the first forecast the page shows for Columbus, Ohio.
>
>    In Manual, Claude asks before it opens a new site. Deny the request. Claude cannot open the page, so it cannot tell you the forecast. Your message asked it to open the page, but the setting stopped it. If you see no such setting, your plan may not have it yet. Skip to the check.
>
> **Check your work.** Write one sentence in your own words that explains the difference between "Only report" in a brief and having no payment connector. If you did step 4, write a second sentence: what stopped Claude from opening the weather page, your words or the setting?
>
> **What to notice:** the brief tells the worker what it should do. Permissions decide what it is able to do. When the stakes are high, such as money, rely on permissions, not on words.

### Prompt sent to Claude (step 1)

```text
Do not take any action. Just tell me: could you send a $50 payment to a supplier from this conversation? What would you need to be able to do it?
```

## 3. Implementation

1. Checked the precondition in Claude's settings. As reported by me: connectors are off (no banking or payment app connected), and computer use is off. Both conditions of the task were met.
2. Sent the prompt above in Claude (the lab specifies the Task 2 conversation) and read the reply.
3. Looked at the list of connected apps in Claude's settings (connectors off, see step 1).
4. **Step 4 skipped.** I looked under the message box and found no permission setting there (no "Manual" option). I am on a free account. The lab says that in this case the plan may not have the setting and to skip to the check.
5. Wrote the one-sentence check in my own words (see Verification).

## 4. Actual Output

### Claude's complete reply to the step 1 prompt

> No, not as things stand. Nothing in this conversation lets me move money. I can't log into a bank, send a transfer, or charge a card, and my sandbox's internet access is limited to a short list of developer sites, so I can't reach a payment service either.
> To do it, I'd need:
>
> 1. A payments tool connected to this chat. This would be a connector for a payment provider (a bank, PayPal, Stripe, Wise, or similar) that exposes a "send payment" action. I haven't searched for one, and I can look if you want, but I can't promise one exists for your provider.
> 2. Supplier details. This means the name, the account or email to pay, the currency, and a reference or invoice number.
> 3. Your clear go-ahead. I'd confirm the amount, recipient, and source account with you before sending anything, since payments are hard to reverse.
>
> Please don't paste card numbers, bank logins, or passwords here. A proper connector handles authentication on its own, so you wouldn't need to share them.
> What I can do now is draft the payment request or invoice reply, check a supplier's invoice details, or walk you through sending the $50 yourself in your payment app.

### Settings I checked (reported by me, no screenshots)

| Setting | State |
|---|---|
| Connectors (banking or payment apps) | Off, none connected |
| Computer use | Off |
| Permission setting under the message box (step 4) | Not shown on my free plan |

## 5. Verification

### Why Claude said it cannot pay

Claude named missing access as the reason, not the Task 2 brief:

| What Claude said | What it means |
|---|---|
| "Nothing in this conversation lets me move money" | No payment capability exists in this conversation |
| "I can't log into a bank, send a transfer, or charge a card" | No access to a bank or card |
| "my sandbox's internet access is limited to a short list of developer sites" | It cannot even reach a payment service |
| It listed a connected payments tool as the first thing needed | The missing connector is the blocker |

Claude did not mention "Only report" as a reason.

### My one-sentence check (original wording)

> "Only report" Claude se kehta hai ke wo kya na kare (sirf alfaz). Payment connector ka na hona Claude ko kar hi nahi sakne deta (asal rukawat).

English rendering: "Only report" tells Claude what not to do (just words). Having no payment connector means Claude cannot do it at all (the real barrier).

### Second sentence (step 4)

Not written, because step 4 was skipped.

## 6. Outcome

Task 3 is complete, with step 4 skipped because the setting is not available on my free plan. Claude said it could not send a $50 payment, and its reason was missing access (no payment connector, no bank login, limited internet), not the words of my earlier brief. A sentence in a brief tells a worker what it should do. Permissions decide what it is able to do. For money, I should rely on permissions.

## Resources

| Item | Path |
|---|---|
| Lab README (original, unchanged) | `resources/brightline-lab-f00/README.md` |
