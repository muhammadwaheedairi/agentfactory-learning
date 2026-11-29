# Task 4: Set a Goal and Improve in Rounds

| | |
|---|---|
| **Task** | 4 of 5 |
| **Status** | Completed, including the optional ChatGPT review |
| **Date completed** | 2026-11-29 |
| **Tools** | Claude (free plan), ChatGPT desktop app |
| **Source text** | "What has changed" section of [The New Way of Working](https://agentfactory.panaversity.org/claude-and-chatgpt-2/new-way-of-working/overview/#what-has-changed) |
| **Official source** | [Practice lab, Task 4](https://agentfactory.panaversity.org/claude-and-chatgpt-2/new-way-of-working/lab/) |

> [!NOTE]
> **Key takeaway:** once Claude has a goal, it improves a draft in rounds by itself. But the grades are a guide, not proof. A draft can score 9.5 and still hold a wrong fact, and a second reviewer (ChatGPT) can be wrong too. The person at the end, me, is the check.

## 1. Objective

Try the Dr. Gilsdorf method: set a goal, let Claude improve a draft in rounds, optionally get a second opinion from ChatGPT, and then check the final draft against the source myself.

## 2. Original Task / Prompt

### Official task text

> **Goal:** try the Dr. Gilsdorf method, which the Panaversity team uses for its own writing.
>
> 1. Start a new conversation in Claude and type:
>
>    > Write a short explanation, about 150 words, of what an "AI Worker platform" is, for a friend who has never used AI for work. Use only this text from *The AI Agent Factory* as your source. I will paste it below.
>
>    Below it, in the same message, paste the text of the section "What has changed" from The New Way of Working. Then send.
>
> 2. When the draft arrives, ask Claude to grade it:
>
>    > Grade this draft out of 10 in three areas: accuracy, quality, and how easy it is for a beginner to understand. Give one reason for each grade.
>
> 3. Set the goal:
>
>    > Our goal is 9.5 in each area. Accuracy means every fact can be found in the source I pasted. Improve the draft, grade it again, and repeat until it reaches 9.5 in each area, or until you have done three rounds. Show the grades after each round. At the end, list any problem you could not fix, even if the grade is below 9.5.
>
>    The limit of three rounds keeps the task short and saves your plan's usage.
>
> 4. *Optional, if you have the ChatGPT app.* Paste both the final draft and the same source text into ChatGPT, and ask:
>
>    > Below are a short explanation and the source it is based on. Review the explanation for a beginner. List any claim that the source does not support or that contradicts it. Then grade it out of 10 for accuracy, quality and ease of understanding, and list the three most useful changes.
>
>    Paste ChatGPT's review back into the Claude conversation and ask Claude to use it to improve the draft.
>
> 5. Now do the last step yourself. Compare each sentence of the final draft with that text. Is every fact really there?
>
> **Check your work.** You can name one change Claude made in the rounds, and one fact you checked against that text.
>
> **What to notice:**
>
> - Claude ran the rounds by itself once you gave it a goal. That goal works like a "Done when" sentence.
> - The grades are a guide, not proof. A draft can score 9.5 and still contain a wrong fact. The person at the end, you, is the check.

### Source text pasted into Claude (the "What has changed" section only)

<details>
<summary>Open the source text</summary>

&nbsp;

> ## What has changed
>
> In 2026 Anthropic and OpenAI, the companies behind Claude and ChatGPT, rebuilt their apps so that the AI inside them can do whole jobs. You describe the result you want. The app does the job step by step, on its own. It reads your files, uses a web browser and your other apps, and does its math with small programs, which is more reliable than doing it in its head. Some jobs keep running after you close your laptop. Then it hands back finished work, such as a document, a spreadsheet or a presentation, for you to check.
>
> The AI itself, called the model, also improved. But that is not the main change, so the most useful skill is no longer asking good questions. It is handing over work well and checking it well.

</details>

Note: the next section of the book, "What should we call these apps?", is where the phrase "AI Worker platforms" is introduced. The lab asks for only the "What has changed" section, so that is all Claude received.

### Prompts used

| Step | Prompt | Origin |
|---|---|---|
| 1 | The official step 1 prompt, with the source section below it | Official lab |
| 2 | The official grading prompt | Official lab |
| 3 | The official goal prompt (9.5 in each area, three rounds) | Official lab |
| 4a | The official ChatGPT review prompt, with the final draft and the source below it | Official lab |
| 4b | The prompt that sends ChatGPT's review back to Claude (see below) | **Written by my mentor session. Not from the official lab.** The lab only says to ask Claude to use the review to improve the draft. |

Prompt 4b:

```text
Below is a review of your final draft from ChatGPT. Use it to improve the draft. Check each point against the source I pasted before you apply it, and tell me which points you applied and which you rejected, with a reason for each.
```

## 3. Implementation

1. Started a new Claude conversation, sent the step 1 prompt with the "What has changed" section, and received the first draft.
2. Sent the grading prompt and received the first grades.
3. Sent the goal prompt. Claude ran three rounds on its own and listed the problems it could not fix.
4. Sent Claude's final draft and the same source to ChatGPT with the official review prompt (4a).
5. Sent ChatGPT's review back to Claude with prompt 4b. Claude applied or rejected each point and produced a revised draft.
6. Compared each sentence of the revised draft with the source (see Verification).

## 4. Actual Output

### 4.1 Claude's first draft

> Here is a version you can send:
> An AI Worker platform is an app where the AI does a whole job for you, not just answer a question. You describe the result you want, and the app works through the job step by step on its own. It reads your files, browses the web, uses your other apps, and runs small programs to do its math, which is more reliable than calculating in its head. Some jobs keep running even after you close your laptop. When it finishes, it hands back finished work, like a document, a spreadsheet or a presentation, for you to check.
> This became possible in 2026, when Anthropic and OpenAI, the companies behind Claude and ChatGPT, rebuilt their apps this way. The AI model itself improved too, but that is not the main change. So the key skill is no longer asking good questions. It is handing work over well and checking it well.
> One note: the passage you pasted describes this idea but never uses the exact phrase "AI Worker platform," so I explained it from the description.

### 4.2 Claude's first grades

> Accuracy: 8/10. Almost everything matches the source, but "this became possible in 2026" overstates it. The source only says the companies rebuilt their apps in 2026, not that the ability first appeared then.
> Quality: 7/10. It stays close to the source's wording, so it reads more like a paraphrase than an explanation in my own words, and at roughly 165 words it runs over the 150 target.
> Beginner clarity: 7/10. Phrases like "runs small programs" and "the AI model" are unexplained for someone who has never used AI, and there is no concrete example, such as "ask it for a budget spreadsheet and it builds one."
> I can revise it to fix all three if you like.

### 4.3 Claude's three rounds (goal: 9.5 in each area)

<details>
<summary>Open Claude's complete response with all three rounds</summary>

&nbsp;

> Round 1
> Changes: dropped "instead of just answering questions" because the source never says that, and removed "this became possible" wording. I also cut the length to about 150 words.
> Grades: Accuracy 8.5, Quality 8, Beginner clarity 7.5.
> Reasons: accuracy lost points for the vague "this way" claim, quality for stiff phrasing carried over from the source, and clarity because "small programs" and "model" are still unexplained.
> Round 2
> Changes: tightened the opening, put the steps in a cleaner order, and made the 2026 claim match the source exactly (the companies rebuilt their apps in 2026).
> Grades: Accuracy 9, Quality 8.5, Beginner clarity 8.
> Reasons: accuracy was nearly clean but "Claude and ChatGPT work this way" blurred apps and models, quality still had a choppy middle, and clarity still lacked a plain reason for why this matters to a newcomer.
> Round 3
> Changes: fixed the apps-versus-models wording, added "To do it" to link the opening to the steps, and ended on the source's main point as a clear takeaway.
> Grades: Accuracy 9.5, Quality 9, Beginner clarity 8.5.
> Reasons: every claim now traces to the source, the flow is smooth but still close to the source's phrasing, and a first-timer can follow it but is given no everyday example.
> Final draft (147 words)
> An AI Worker platform is an app where the AI does a whole job for you. You describe the result you want, and the app does the job on its own, step by step. To do it, it reads your files, uses a web browser and your other apps, and does its math with small programs, which is more reliable than doing it in its head. Some jobs keep running after you close your laptop. At the end, it hands back finished work, such as a document, a spreadsheet or a presentation, for you to check.
> Anthropic and OpenAI, the companies behind Claude and ChatGPT, rebuilt their apps this way in 2026. The AI itself, called the model, also improved, but that is not the main change. So the most useful skill is no longer asking good questions. It is handing work over well and checking it well.
> Problems I could not fix
>
> 1. Quality is 9, not 9.5. Staying inside the source means the wording stays close to it, so it can't sound fully like my own explanation.
> 2. Clarity is 8.5, not 9.5. A beginner would benefit from a real-life example or an analogy, and "small programs" needs a plain definition. The source gives neither, and adding them would break your accuracy rule.
> 3. The term itself. The source never uses the phrase "AI Worker platform." The definition comes from its description of the new apps, so that link is my inference.
>
> If you allow one clearly labelled example or analogy that isn't from the source, I can lift clarity and quality, but accuracy would then be below 9.5 by your definition.

</details>

Grades by round, as reported by Claude:

| Round | Accuracy | Quality | Beginner clarity |
|---|---|---|---|
| First grading (before the goal) | 8 | 7 | 7 |
| 1 | 8.5 | 8 | 7.5 |
| 2 | 9 | 8.5 | 8 |
| 3 | 9.5 | 9 | 8.5 |

### 4.4 ChatGPT's review (optional step)

> Claims the source does not support or contradicts
>
> * “An AI Worker platform is an app…” The source describes what Anthropic and OpenAI’s apps can do, but it doesn’t define or use the term “AI Worker platform.”
> * “the companies behind Claude and ChatGPT” This is consistent with the source, but it adds background that the source doesn’t state.
>
> The remaining claims closely match the source.
> Grades
>
> * Accuracy: 8/10 — Faithful overall, with the added term and company description.
> * Quality: 8/10 — Clear and well organized, though the first sentence introduces an undefined label.
> * Ease of understanding: 9/10 — Concrete examples make the explanation accessible to beginners.
>
> Three most useful changes
>
> 1. Replace “An AI Worker platform” with “An AI app” or define the term.
> 2. Remove “the companies behind Claude and ChatGPT” unless that context is needed.
> 3. Change “It is handing work over well” to “It is describing the work clearly and checking the result carefully” to make the advice more concrete.

### 4.5 Claude's reply to the ChatGPT review, with the revised draft

<details>
<summary>Open Claude's complete response</summary>

&nbsp;

> Point 1: replace "An AI Worker platform" with "An AI app" or define the term. Rejected, with a partial agreement.
> The reviewer is right that the source never uses the phrase, and I flagged that last round. But you asked me to explain "AI Worker platform," so replacing it would drop the term you asked about. The reviewer's other option, defining the term, is what the draft already does: its first sentence defines it from the source's description of the new apps. I kept the term and kept the note outside the draft that the link is my inference.
> Point 2: remove "the companies behind Claude and ChatGPT." Rejected.
> The reviewer says the source doesn't state this, but it does, nearly word for word: "Anthropic and OpenAI, the companies behind Claude and ChatGPT." It is also the one detail a beginner is most likely to recognize, so it helps clarity.
> Point 3: change "handing work over well" to "describing the work clearly and checking the result carefully." Rejected.
> The source says the skill is "handing over work well and checking it well." Describing the work clearly is a narrower idea that the source never names as the skill, and "carefully" replaces "well." The change would make the advice more concrete but less accurate, which breaks your rule that every fact must be in the source.
> One change of my own: "rebuilt their apps this way" was vague, so I replaced it with the source's own wording about what the rebuild allowed.
> Revised draft (about 153 words)
> An AI Worker platform is an app where the AI can do a whole job for you. You describe the result you want, and the app does the job on its own, step by step. To do it, it reads your files, uses a web browser and your other apps, and does its math with small programs, which is more reliable than doing it in its head. Some jobs keep running after you close your laptop. At the end, it hands back finished work, such as a document, a spreadsheet or a presentation, for you to check.
> In 2026, Anthropic and OpenAI, the companies behind Claude and ChatGPT, rebuilt their apps so the AI inside them can do whole jobs. The AI itself, called the model, also improved, but that is not the main change. So the most useful skill is no longer asking good questions. It is handing over work well and checking it well.
> The ChatGPT review's grades (8, 8, 9) differ from mine mainly because it counted the company description as unsupported, and the source does support it.

</details>

## 5. Verification

### 5.1 Sentence-by-sentence check of the revised draft against the source

The comparison below was done in my mentor chat session. I personally confirmed sentences 3 and 6 against the source on the book page: both match.

| # | Sentence of the revised draft | Match in the source | Result |
|---|---|---|---|
| 1 | An AI Worker platform is an app where the AI can do a whole job for you. | "rebuilt their apps so that the AI inside them can do whole jobs" | Idea matches. The term "AI Worker platform" is **not in this section** |
| 2 | You describe the result you want, and the app does the job on its own, step by step. | "You describe the result you want. The app does the job step by step, on its own." | Match |
| 3 | To do it, it reads your files, uses a web browser and your other apps, and does its math with small programs, which is more reliable than doing it in its head. | Same sentence in the source ("To do it," is added) | Match (confirmed by me) |
| 4 | Some jobs keep running after you close your laptop. | Same sentence | Match |
| 5 | At the end, it hands back finished work, such as a document, a spreadsheet or a presentation, for you to check. | "Then it hands back finished work, such as a document, a spreadsheet or a presentation, for you to check." | Match ("At the end" replaces "Then") |
| 6 | In 2026, Anthropic and OpenAI, the companies behind Claude and ChatGPT, rebuilt their apps so the AI inside them can do whole jobs. | First sentence of the source ("so" replaces "so that") | Match (confirmed by me) |
| 7 | The AI itself, called the model, also improved, but that is not the main change. | "The AI itself, called the model, also improved. But that is not the main change" | Match |
| 8 | So the most useful skill is no longer asking good questions. | "...so the most useful skill is no longer asking good questions." | Match |
| 9 | It is handing over work well and checking it well. | Same sentence | Match |

### 5.2 The term "AI Worker platform"

The "What has changed" section describes the new apps but never uses the phrase "AI Worker platform". Claude said this itself twice (in its first draft note and in its "problems I could not fix" list). The next section of the book, which was not given to Claude, says that the book calls these apps AI Worker platforms. So this is a limit of the source Claude was given, not a wrong fact in the draft.

### 5.3 Judging ChatGPT's three points against the source

| ChatGPT point | Verdict | Reason |
|---|---|---|
| 1. The term is not in the source | Partly right | True for this section, as Claude had already said |
| 2. "the companies behind Claude and ChatGPT" is not stated | **Wrong** | The first sentence of the source says exactly this |
| 3. Change "handing work over well" | Would reduce accuracy | The source says "handing over work well and checking it well" |

Claude rejected all three points and gave a reason for each. I checked those reasons against the source, and they hold.

### 5.4 The lab's "Check your work"

- **One change Claude made in the rounds:** in round 1 it dropped "instead of just answering questions" because the source never says that.
- **One fact I checked against the source:** sentence 6, the 2026 rebuild by Anthropic and OpenAI, matches the first sentence of the source.

## 6. Outcome

Task 4 is complete, including the optional ChatGPT step. Once Claude had a goal, it ran three rounds on its own and reached 9.5 for accuracy, 9 for quality and 8.5 for clarity, and it listed honestly the problems it could not fix. ChatGPT gave a second opinion, but one of its three points was wrong, and Claude caught that by checking the source. After the review, every sentence of the revised draft matched the source, apart from the term "AI Worker platform", which the given section does not contain.

What I take from this task: the grades are only a guide. A model can score its own work high, and a second model can criticise it wrongly. The final check against the source has to be done by a person.

Note: the prompt I used to send ChatGPT's review back to Claude (4b) was not from the official lab. It was written in my mentor session.

## Resources

| Item | Path |
|---|---|
| Lab README (original, unchanged) | `resources/brightline-lab-f00/README.md` |
