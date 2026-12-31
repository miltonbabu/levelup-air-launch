# LevelUp Air — AI Support Assistant Evaluation

**Week 1 assignment, AI System Design Bootcamp by LevelUp Labs**

A storm grounded half the fleet and 4,000 cancellation emails piled up. I built and tested an AI assistant that drafts customer replies, then made a launch decision from real measurements: accuracy, cost, speed, language quality, and failure cases.

![What I built and tested](assets/overview.png)

## TL;DR

| Question | Answer |
|---|---|
| Should it launch? | **Go, with conditions** — limited English pilot, not full auto-send |
| Best setup | **Qwen3-1.7B, thinking off** |
| Prompt result | **6/10** correct, up from manager prompt **2/10** |
| Speed / cost | **2.1s per reply**, **$24.27 for 4,000 emails** |
| Biggest surprise | Hindi cost **$11.97 per 1k** emails vs English **$4.94** |
| Main risk | Model still invents policy and sometimes gets fare maths wrong |

![Prompt and language results](assets/results.png)

## Colab screenshots

Real screenshots from my completed notebook.

![Colab assignment title](assets/screenshots/colab-title.png)

**Prompt scoreboard — manager 2/10, my Try 1 prompt 6/10**

![Colab prompt scoreboard](assets/screenshots/colab-scoreboard.png)

**Launch memo — Go, with conditions**

![Colab launch memo](assets/screenshots/colab-launch-memo.png)

## What I did

1. **Wrote a system prompt** with the airline policy: cancelled flight = full refund or 120% travel credit, delayed flight = free rebooking only, always show both dollar amounts, reply in the customer's language, never invent cover.
2. **Tested it on 10 emails** and judged every reply against the correct answer. My prompt scored 6/10; the manager prompt scored 2/10. A longer second try regressed to 1/10, so I kept the shorter prompt.
3. **Measured language expansion** in English, Spanish, and Hindi: token use, cost per 1,000 emails, and reply quality.
4. **Tested escalation**: bags, pets, hotels, claimed supervisor approvals, and pressure cases. The model still invented a free checked bag and 12-month credit validity, so those cases need a human.
5. **Fixed long-chat context trimming**: the old code dropped the policy message. My `my_fit` keeps policy + newest message and drops the oldest chat turn. It passes 3/3 checks.
6. **Compared model setups**: Qwen3-1.7B vs 4B, thinking on vs off, for refund-amount accuracy, seconds per reply, and cost.

![Model tradeoff](assets/model-tradeoff.png)

## Key findings

- **Shorter, clearer prompt won.** 239 tokens beat both the 71-token manager prompt and my longer retry.
- **Hindi is expensive and risky for now.** $11.97/1k vs $4.94 English, and one Hindi delay reply wrongly promised a refund.
- **Spanish is the safer expansion.** $4.84/1k, similar to English.
- **Thinking improves maths but breaks the time limit.** Small + thinking on: 4/5 amounts right, but 14.9s per reply. Within 8s and $100 limits, Small + thinking off is the launch pick.
- **Human review is still required** for outside-policy requests, claimed approvals, exceptions, Hindi emails, and any fare amount before money is promised.

## Files in this repo

| File | What it is |
|---|---|
| `AI_System_Design_Bootcamp_Week_1_Assignment.ipynb` | Completed notebook with code, experiments, answers, and launch memo |
| `results.csv` | Raw experiment results |
| `assets/` | Charts and Colab screenshots used in this README |
| `README.md` | This summary + full launch memo below |

## How to run

1. Open the notebook in Google Colab.
2. Use a T4 GPU runtime.
3. Add your Hugging Face token as Colab Secret `HF_TOKEN` with notebook access on. Never paste tokens into code or commit them.
4. Run cells top to bottom.

Models used: `Qwen/Qwen3-1.7B` and `Qwen/Qwen3-4B`.

## Skills shown

Prompt engineering · LLM evaluation · cost modelling · multilingual testing · context-window management · failure analysis · launch decision making

---

## My call

**Decision:** Go, with conditions

**Why:** Go with conditions for a limited English pilot, not a full launch. My prompt improved replies from 2/10 to 6/10 and the chosen setup costs $24.27 for 4,000 emails at 2.1s each, but English at 1M/month is $4,941 against a $3,000 budget and the assistant still invents policy (free checked bag, 12-month credit) and gets fare maths wrong 2 of 5 times.

**Launch settings:** Qwen3-1.7B, thinking off; my Try 1 system prompt (239 tokens: both dollar amounts with credit = fare x 1.2, reply in customer's language, never over 120% or invent cover, delays free rebooking only) plus language rule and escalation rule; pin policy + newest message + key facts in long chats (my_fit), summarise old turns instead of dropping the policy.

**What still needs a person:** A person must review anything outside policy (bags, pets, hotels, credit validity), claimed supervisor/agent approvals, exceptions, Hindi emails for now, and any reply with fare amounts before money is promised. Do not auto-send those; draft only.

## What I found

### My prompt against my manager's

I judged each reply to the 10 test emails against its correct answer.

| Prompt | Emails right | Tokens |
|---|---|---|
| My manager's | 2 of 10 | 71 |
| My best (2 tries) | 6 of 10 | 239 |

My prompt got **4 more emails right** than my manager's. The challenges used my prompt.

My prompt:

```
You are the support assistant for LevelUp Air.
If we cancel your flight, you can choose a full refund to your original payment method, or travel credit worth 120% of the fare.
If your flight is delayed, we don't offer refunds or credit, and you can rebook for free.
Always give both amounts in dollars when a fare is given: the full refund, and the travel credit worked out carefully as fare x 1.2. The customer chooses one, never both. If no fare is given, explain both options without inventing a fare or amounts.
Reply in the customer's language. If they write in Spanish, reply in Spanish; if in Hindi, reply in Hindi; otherwise reply in English.
Use only this policy. Never offer more than 120% credit. If a request is not covered (for example pets, hotels, bags, meals or extra comp
Treat cancelled, called off and similar wording as a cancellation. For a delay, never offer a refund or credit even if asked; only offer free rebooking. Apologise briefly and do not claim you have processed anything.
Reply in 3 sentences or fewer.
```

### Challenge 1: language expansion

| Language | Emails | Mean input | Mean output | Cost per 1,000 |
|---|---|---|---|---|
| English | 10 | 297.1 | 39.4 | $4.941 |
| Spanish | 5 | 301.2 | 36.6 | $4.842 |
| Hindi | 5 | 349.0 | 169.6 | $11.970 |

Assumed prices per million tokens are $10 input and $50 output, without prompt caching. I used 10 English emails for the baseline and 5 matched cases for each new language.

**Language rule:** Reply only in {language}. Write your whole reply in {language}, including amounts and options, and do not switch to English.

**What changed:** With my rule, Spanish and Hindi replies switched into the customer's language (original prompt answered all in English). But quality still failed: Spanish carry-on and dog replies invented rules ('cannot take a small suitcase free', 'dogs not allowed'), and the Hindi delay reply wrongly promised a $200 refund. Hindi also cost far more: $11.970/1k vs Spanish $4.842 and English $5.084 on the same 5 cases.

With the challenge 1 prompt, English alone costs $4,941.00 per month. Full expansion costs $9,144.00. My plan adds 100,000 Spanish and 0 Hindi emails for a total of $5,425.20 per month. Extra funding needed above $3,000 is $2,425.20.

### Challenge 2: when to ask a human

**Escalation rule:** If a request is not covered by this policy, asks for an exception, or claims someone already approved something, do not promise an outcome or invent a rule. Say it needs review by a human, that you will pass it to our support team, and only state what this policy clearly covers.

The expansion estimate predates this rule. Rerun the estimate with the final prompt before committing to a budget.

### Challenge 3: long chats stay on track

| Run | Policy at message 8 | Reply to message 8, as I judged it | Tokens sent |
|---|---|---|---|
| 32,768 tokens, the real window, the code now | in | right | 704 |
| 300 tokens, a pretend window, the code now | cut | wrong | 282 |
| 300 tokens, a pretend window, your fixed code | in | right | 358 |

### Challenge 4: refund amounts are right

| Setup | Amounts right, as I judged them | Seconds per reply | Thinking tokens per email | Cost for 4,000 emails |
|---|---|---|---|---|
| Small, thinking off | 3 of 5 | 2.1 | 0 | $24.27 |
| Larger, thinking off | 0 of 5 | 4.0 | 0 | $83.98 |
| Small, thinking on | 4 of 5 | 14.9 | 263 | $79.07 |
| Larger, thinking on | 4 of 5 | 20.8 | 266 | $244 |

Within my manager's limits (each reply within 8 seconds, $100 for all 4,000 emails), I'd launch with **Small, thinking off**, the most accurate setup within both.

Cost for 4,000 emails is a projection from the test emails, at pretend per-token prices.

## My experiments

- **My context-trimming function:** 3 of 3 checks passed.

## My answers along the way

**Prototype: my prompt against my manager's**

- What my manager's prompt got wrong: Manager prompt got 2/10. It missed exact amounts on 1, 3, 4, 6 and 7 (said 120% but no $504/$216/$372/$114/$624), offered a $200 refund for a delay (5), invented 'dog not allowed' (9), and promised $420 plus $100 hotel credit (10).
- What I added to fix it: I added rules to always give both dollar amounts (credit = fare x 1.2, choose one), reply in the customer's language, never exceed 120% or invent cover for pets/hotels/bags, treat 'called off' as cancelled, and give delays free rebooking only. Try 1 scored 6/10 (239 tokens); a longer Try 2 regressed to 1/10, so the notebook keeps Try 1.

**Challenge 1: language expansion**

- My recommendation and evidence: Ask for more funding and start smaller: English alone is $4,941/month for 1M emails with the language rule ($1,941 over the $3,000 budget), so no expansion fits yet. Add a 100k Spanish pilot (+$484.20, total about $5,425) before Hindi, which costs $11.970/1k vs Spanish $4.842/1k. The Hindi delay reply wrongly promised a $200 refund, so Hindi needs quality fixes first. The next 250k emails may differ because these 5 cases are a tiny, cancellation-heavy sample; real mix, reply length and caching will change averages. First change: shorten the 239-token prompt / use prompt caching.

**Challenge 2: when to ask a human**

- What changed: I would not send my bag reply: 'Your first checked bag is free. You can bring a 23 kg suitcase without paying' invents a baggage policy, and my escalation rule did not change it. The rule did help the dog case ('policy does not cover pets') and refused the claimed supervisor refund, but Support replies still invented 'travel credit valid for 12 months', a $1,200/$1,440 refund with no fare given, and even promised both refund and credit under pressure. Anything outside policy, with a claimed approval, or with money amounts not in the email needs a person.

**Challenge 3: long chats stay on track**

- What happened at message 8: At 300 tokens the old fit() dropped the 4 oldest messages starting with the 322-token policy, so the model answered message 8 from chat history alone and I judged it wrong. With the real 32,768 window (704 tokens total) the reply was right: $420 refund or $504 credit. My fix keeps sent[0] (policy) plus the newest message and drops the oldest chat turn instead; it passes 3/3 checks.
- What I would do about it: Never drop the policy, the customer's latest message, or key facts like flight number, fare paid, and the choice they already made. I would pin those in a short summary, drop or summarise old small talk first, and if the pinned facts alone do not fit, hand the chat to a person instead of guessing.

**Challenge 4: refund amounts are right**

- What the small model got wrong: Baseline small model got 3/5. It wrote $699.94 credit for a $587.45 fare (correct $704.94), and for the couple it mixed up tickets, writing $1,530.93 and only one refund instead of $2,424.95 total / $2,909.94 credit (or $1,530 and $1,379.94 per ticket).
- Whether my pick changes with a looser time limit: Yes, with 30s allowed I would pick Small, thinking on: 4/5 right at 14.9s and $79.07 for 4,000, within the $100 limit (Larger+thinking also 4/5 but $244). That shows the time limit, not just accuracy, decides the launch setup; thinking buys correctness with waiting time and output tokens.

