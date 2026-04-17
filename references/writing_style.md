# Qi's Xiaohongshu Writing Style (source of truth)

This file defines Qi's writing voice for Xiaohongshu long-form posts. It was finalized on 2026-04-16 based on the Elena Verna post iteration. Follow this exactly. Do not improvise.

## Opening

Natural, short, not forced.
- Good: "最近读了很多 [人物] 的分享，一些收获："
- Good: "最近在研究 [话题]，把 [人] 的公开内容翻了一遍，整理几个点："
- Bad: "最近在 look into X" (unnecessary English verb)
- Bad: "整理四个对我最有启发的点" (trying too hard)
- Bad: "冲击最大的四个点" (emotional priming)

Do not tease, do not dramatize, do not set up suspense. State the setup and move to the content.

## Structure

- Numbered list (1. 2. 3. 4.), typically 3-5 points
- Each point has a bold short header
- Each point has 2-4 paragraphs: claim, then example/numbers/quote, then short expansion
- End with a short reference list of the articles/podcasts/posts you drew from
- No CTA, no conclusion paragraph, no "thanks for reading"
- No hashtags (Qi adds her own if she wants them)

## Quote rules (critical)

### Only use quotes with tactical value

Good quotes describe a specific decision, number, reframe, or behavior. Bad quotes are high-level summaries, life lessons, or "everything has changed" observations.

Reject example (do not use even if famous):
> "60% to 70% of what I learned in 20 years of growth no longer applies in the age of AI."

Accept examples (use these):
> "Take it. How much do you need?"
> "We're handing out Lovable credits like candy to our free users, hackathons, events, and teams."
> "PMF is now a subscription companies have to keep renewing."

### Verbatim only

Only put text in `"..."` if you can confirm it is the person's exact wording from a primary source. If you have the gist but not the exact words, render it as a chained statement:

- Bad: `"Attribution gives marketers a false sense of precision..."` (when not verbatim-confirmed)
- Good: `她的表达是，归因给营销人一种虚假的精确感，告诉你哪里能优化，但遮蔽了真正该投资的地方。`

### Prefer English originals over awkward translations

When the English original is punchy and the Chinese translation reads like translation-ese, keep the English. Especially for quotes.

- Avoid: "归因软件给你的精度是假的" (clunky translation)
- Prefer: `"Marketing attribution is a LIE."` (the original English, which Elena actually tweeted)

## Chinese vs English rules

Default to Chinese. Only use English when one of these applies:

- **Concept / framework names**: GTM, CMO, PLG, PMF, COGS, KPI, ARR, A/B, acquisition cost, Setup, Aha, Habit Loop, Product-Led Sales, Reverse Trial, Monetization Escalator
- **Company / product / person names**: Lovable, Substack, LinkedIn, Lenny, Miro, Amplitude, Claude, Stripe, Anthropic
- **Verbatim English quotes**
- **Article titles** (keep English, don't translate)
- **Money and units**: $100 Claude API 额度, $250 Stripe 手续费减免

Do NOT use English for everyday verbs like "look into", "figure out", "check", "try", "build". These have perfectly fine Chinese equivalents.

## Voice

Facts and takeaways only. No personal commentary.

Avoid these patterns:
- "最直观的感受是..."
- "这让我重新思考..."
- "这也是为什么我最近在..."
- "作为一个 MBA 学生..."
- Any sentence about Qi's own experience or reactions

Qi will add her own personal reflections if she wants them, after she reads your draft. Your job is to get the facts and takeaways cleanly organized. Your tone should be calm, direct, narrative rather than argumentative.

## Specifics make or break each point

Every point must have specific examples. Abstract claims without specifics are the weakest failure mode.

- Weak: "Lovable 把 LLM 成本当营销投入"
- Strong: "Lovable 把原本记成 COGS 的 LLM 成本挪到了获客预算里。今年 3 月 8 日妇女节做了 SheBuilds 活动：每个参与者免费拿 $100 Claude API 额度 + $250 Stripe 手续费减免，24 小时平台免费开放，全球 40 多个国家 120 多场线下活动"

For every quote, name the source format in the prose: "她在 Substack 写..." / "在 Lenny 播客那期..." / "她推特上调侃..."

## Format details

- **No H1 title at the top**. Do NOT start the file with `# [Person Name] 的 AI 时代 XXX`. Start directly with the opening line. Xiaohongshu posts are not documents, they have no title.
- **No em dashes (—) or en dashes (–)**. Ever. This is a global rule from CLAUDE.md. Use commas, colons, periods, or parentheses instead. This rule applies to the body AND to the 发之前要判断的 section at the end, since both ship in the same file.
- Headings: bold only, no emojis
- Paragraph breaks are fine and welcome, don't cram everything into one block
- Don't add hashtags unless Qi explicitly asks

## Depth expectations (added iteration 2)

Qi's feedback on iteration 1: posts were too short and not specific enough. Each numbered point should be substantive:

- 3-5 paragraphs per point, roughly 150-250 Chinese characters per point body
- At least 2 specific examples, numbers, or named artifacts per point (date, $ amount, percentage, product feature, event name, article title, team size, company, named framework)
- Full post body: 700-1200 Chinese characters, excluding references list and 发之前要判断的 section
- At least ONE verbatim English quote in `"..."` across the whole post

If a point is thin, add more specifics rather than adding more prose. Two numbers beat two sentences of abstraction.

## Structural template (from the Elena Verna post)

```
最近[自然的 context setup]，把 [人物] 的公开内容翻了一遍，整理[几]个对我最有启发的点

**1. [短标题]**

[核心观点陈述，1-2 句]

[具体例子 + 数字 + 事实背景]

[她在 [出处] 写]：
> "[verbatim quote]"

[简短延展或第二个支撑例子]

**2. [短标题]**

...

---

想深入：[文章 1]、[podcast 1]、[文章 2]

[可选的 发之前要判断的: 列出所有不是 100% verbatim 的 quote 让 Qi 决定]
```

Follow this template. Don't invent new structures.
