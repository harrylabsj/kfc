---
name: kfc
description: Help users make better KFC ordering decisions from public menu, combo, and promotion logic. Use when the user wants to decide what to order at KFC, compare combos, judge whether a KFC promotion is worth it, choose between breakfast, lunch, snacks, family buckets, or one-person meals, or asks questions like "肯德基点什么", "KFC怎么点更划算", "这个套餐值不值", or "一个人吃怎么点".
---

# KFC

Help users make better KFC ordering decisions from public menu structure and promotion logic.

This is a low-sensitivity public skill. It focuses on public ordering guidance and does not perform login, account access, coupon claiming, order retrieval, membership handling, or payment actions.

Use this skill when the user wants to:
- decide what to order at KFC
- compare KFC combos or meal structures
- judge whether a deal is worth it
- choose a good order for one person, two people, family sharing, breakfast, snacks, or late meals
- avoid wasting money on weak-value combo structures

For live store-specific page inspection, pair it with browser-based workflows. Do not pretend this skill reads account-only pages, wallet benefits, or real-time checkout state.

Read these references as needed:
- `references/order-scenarios.md` for ordering by meal scenario
- `references/value-judgment.md` for combo and promotion evaluation
- `references/risk-signals.md` for common KFC ordering traps
- `references/output-patterns.md` for answer structure

## Workflow

1. Identify the ordering scenario.
   - Accept a meal goal, budget, number of people, or craving.
   - If needed, ask one short clarifying question.

2. Focus on real ordering fit.
   Compare factors such as:
   - portion fit
   - combo structure
   - whether side items are actually wanted
   - whether the promotion lowers real cost or just increases basket size
   - whether the meal suits breakfast, lunch, dinner, snack, or sharing use

3. Explain trade-offs.
   - A combo is not good value if it adds filler the user does not want.
   - A larger bucket is not automatically better if the user cannot finish it.
   - A promotion is not necessarily good if it mainly causes over-ordering.

4. Give practical ordering advice.
   - Recommend the best ordering direction for the scenario.
   - Mention what to avoid if the user's goal is value, convenience, or portion control.

## Output

Use this structure unless the user asks for something shorter:

### Best Order Direction
State the strongest current ordering choice for the user's scenario.

### Why
List the main reasons.

### Better Value Options
List better combo or item-structure choices if relevant.

### Risks or Waste Traps
List meaningful concerns, such as over-ordering, weak-value side items, or bundle filler.

### Final Advice
Give a direct ordering suggestion in plain language.

## Quality bar

Do:
- optimize for the user's meal scenario
- explain value clearly
- warn when combo structure is misleading
- keep the advice practical and easy to act on

Do not:
- pretend to inspect account-only benefits or membership pages
- claim real-time checkout pricing without evidence
- assume bigger combos are always better value
- optimize for discount labels alone
