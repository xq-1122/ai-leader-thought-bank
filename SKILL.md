---
name: ai-leader-xiaohongshu
description: Study all publicly available content of an AI-space thought leader (growth, GTM, product, marketing, founder, CEO, investor, etc.), build a reusable knowledge base of their frameworks and tactical quotes, and produce a Xiaohongshu (小红书) long-form post in Qi's established writing voice. Use this skill whenever the user wants to "study", "research", "read everything about", "deep dive", "understand the thinking of" an AI-space figure, or wants to turn their learnings about such a person into a Xiaohongshu post, LinkedIn post, or similar content piece, even if they don't name the skill explicitly. Triggers include English phrases like "think like [person]", "write a post about [AI person]", or Chinese phrases like "研究一下 [人]", "学习 [人] 的分享", "把 [person] 写成小红书", "按我的风格写一篇关于 [人] 的". Assume Chinese output by default unless the user writes in English.
---

# AI Thought Leader → Xiaohongshu Post

This skill encodes a research-to-content workflow Qi has refined through multiple iterations. The goal is to consistently produce Xiaohongshu posts that (a) read like Qi wrote them, (b) only quote material that delivers real tactical value, and (c) leave a reusable knowledge base behind so the research isn't thrown away after one post.

The workflow has three phases. Do them in order. Do not skip Phase 1 in favor of writing directly, even if the person seems familiar — shortcutting research is the single biggest cause of generic, quote-heavy, low-value posts.

## Phase 1: Research and build the knowledge base

Goal: end up with a structured markdown file that captures this person's frameworks, tactical takeaways, and tactical quotes with sources. This file is a deliverable, not a throwaway.

### Sources to cover

Search these platforms in parallel where possible:
- **Personal Substack / blog / newsletter** — often the richest source; search for their name + "substack" and + "blog"
- **LinkedIn posts** — search site:linkedin.com + name, also check their posts directly if the profile is accessible
- **X/Twitter** — short, punchy quotes often live here; verbatim quotes from tweets are usually safe
- **Podcast appearances** — Lenny's Podcast, 20VC, Acquired, Product School, First Round, etc. Look for transcripts on Lenny's Newsletter, podscan.fm, or the podcast's own site
- **Conference talks / YouTube** — often have tactical specifics you won't find in writing
- **Their company's blog, product launches, and public announcements** — especially relevant for growth/GTM people
- **Third-party deep dives** — substack summaries, Medium analyses, "lessons from X" articles

If direct access to a source (e.g., the person's own Substack) is blocked or gated, lean on web search results, third-party summaries, and podcast transcripts to triangulate. Flag to the user when you hit access limits.

### What to capture in the knowledge base

Organize the knowledge base file by category, not chronologically. At minimum include:
- **Frameworks** they use or invented (e.g., Elena Verna's PMF Treadmill, Growth Matrix, Activation Framework)
- **Tactical takeaways** — specific things they do or recommend, with enough detail that a reader could act on them
- **Tactical quotes** — verbatim only. Note the source (article title, podcast episode, tweet URL)
- **Company / personal facts** — role, trajectory, companies they've worked at, key numbers (ARR, valuation, team size)
- **Tone and distinctive phrasing** — how they talk about their field, words/metaphors they use repeatedly
- **Sources list** — every article, podcast, or post you drew from, with clickable links

### Verify every quote

Quotes have three tiers. Label each one in the knowledge base so you and the user can quickly see which is which:
- **Verbatim confirmed** — you found the exact wording in a primary source (their post, their tweet, a transcript). Safe to use as `"..."`.
- **Paraphrased but attributable** — captures the meaning but you can't confirm the exact wording. Do not use as `"..."`. Use as a chained rendering: "她的表达是..." or a chained description.
- **Synthesized summary** — your own condensation of multiple statements. Never put this in quotes. Use as plain prose.

Failing this labeling is how you end up shipping fake-sounding quotes. Be strict with yourself.

## Phase 2: Select the 3-5 takeaways worth posting

Not everything in the knowledge base belongs in the post. The Xiaohongshu post should be a high-signal subset.

### Quote selection criteria (this is where posts live or die)

A quote is **tactical** (use it) if it:
- Describes a specific action or decision that surprised you
- Reframes a category in a useful way (e.g., "LLM cost is marketing budget, not COGS")
- Contains a number, a ratio, or a concrete behavior

A quote is **filler** (cut it, even if famous) if it:
- Summarizes "everything has changed" at a high level without saying what to do
- Is a life-lesson or career-advice platitude
- Could have been said by any smart person in the field

Reference rejection example: "60% to 70% of what I learned in 20 years of growth no longer applies in the age of AI." This is famous and from Elena Verna, but it's filler — it tells you the world is changing, not what to do about it. Cut quotes like this.

Reference acceptance example: "Take it. How much do you need?" This is Elena Verna's direct response to users asking for hackathon credits. It's tactical because it reveals a specific policy decision, and is short and memorable.

### Takeaway selection

Pick 3-5 points. Each one should:
- Be independently actionable or reframing
- Be supported by a verified verbatim quote OR a specific example with numbers
- Not overlap with the others (if two points make the same argument, merge them)

If the person has a signature framework with an English name (PMF Treadmill, Growth Matrix, etc.), consider making one of the points about that framework — it gives the post a memorable anchor.

## Phase 3: Write the Xiaohongshu post

Read `references/writing_style.md` before you start drafting. That file is the source of truth for Qi's voice. Do not redrive the style from scratch — it has been iterated over multiple drafts.

Also read `assets/post_template.md` for the structural template and a full example (the finalized Elena Verna post from 2026-04-16).

### Depth requirement (iteration 2)

Each numbered point must be **substantive**, not a one-liner. Target depth per point:
- 3-5 paragraphs, roughly 150-250 Chinese characters per point body
- At least 2 specific examples, numbers, or named artifacts (event, policy, product feature, article, tweet, podcast moment, $ amount, percentage, date, team size)
- At least one verbatim English quote OR one paraphrased-but-attributed statement with clear source attribution ("她在 Substack 写..." / "在 Lenny 播客那期...")

Post-level minimums:
- Total post length: 700-1200 Chinese characters in the body (not counting references list or 发之前要判断的 section)
- At least ONE verbatim English quote in double quotes somewhere in the post
- At least THREE distinct specific numbers, dates, or named artifacts across the post
- The "specifics are stacked" pattern in `assets/post_template.md` (point 1 of the Elena example: "$100 Claude API 额度 + $250 Stripe 手续费减免 + 40 多个国家 120 多场线下活动") is the density you're targeting in at least one point

Weak example (do not ship): "Kieran 认为 AI 改变了增长，公司需要重新思考 funnel"
Strong example (ship this): "Kieran 在 HubSpot 内部把 100 多个 AI 用例按 ROI 排序，top 10 里 6 个是和 content engine 相关的。他在 Marketing Against The Grain 那期讲：过去一个 SEO 页面从草稿到发布要 3-6 个月，现在用 AI workflow 一周内能产出 300-500 倍的量，质量 review 的成本反而成了瓶颈"

### Quick checklist before delivering the draft

Run through this list. If anything fails, fix before showing Qi:
- [ ] Opening is natural, not forced ("最近读了..." type). No "look into" or other unnecessary English verbs
- [ ] The post does NOT start with a markdown H1 title (no `# [Person Name] 的...`). Start directly with the opening line. Xiaohongshu posts are not documents.
- [ ] 3-5 numbered points, each with a bold short header
- [ ] Each point meets the depth requirement above (3-5 paragraphs, 2+ specifics, 150-250 chars body)
- [ ] At least ONE verbatim English quote in `"..."` somewhere in the post
- [ ] Every quoted English sentence is verbatim-confirmed. Paraphrased ones are rendered as chained statements, not in quotes
- [ ] No personal commentary from Qi ("我觉得..." / "这让我想起..." / "最直观的感受是..."). Facts and takeaways only
- [ ] English only used for: concept names (PMF, GTM, CMO, ARR, COGS, PLG, KPI, A/B), company/person/product names, article titles, verbatim quotes, money and units
- [ ] Reference reading list at the end (article titles; links optional since Xiaohongshu doesn't render links well)
- [ ] No hashtags unless Qi asked for them

### MANDATORY pre-delivery em dash check (iteration 2)

The em dash rule is the #1 failure mode in iteration 1. Before you report the draft as done, you MUST run this check and report the result to Qi in your response:

1. Open the finished Xiaohongshu post file
2. Search for the em dash character: `—` (U+2014). Also search for: `–` (en dash, U+2013)
3. If ANY are found anywhere in the file (including the 发之前要判断的 section, which is part of the file Qi sees), replace every one with the appropriate punctuation: comma, colon, period, or parentheses. The most common correct replacement is a comma.
4. Re-read the full post end-to-end and confirm zero em dashes remain
5. In the response to Qi, include a one-line confirmation: `Em dash check: 0 em dashes, 0 en dashes found in final post.`

If you find you've used an em dash while drafting, do not consider the draft complete. Go fix it. This rule applies to the 发之前要判断的 section too — that section is not a private scratchpad, it ships in the same file.

Concrete failure pattern from iteration 1 to avoid: writing things like "AI 确实加快了带宽——你不再受限于..." or "归因软件的精度是假的——它告诉你在哪里优化". Every one of those em dashes should be a comma: "AI 确实加快了带宽，你不再受限于..." / "归因软件的精度是假的，它告诉你在哪里优化".

### The 发之前要判断的 section (iteration 2 quality bar)

This section is the second-biggest value-add of this skill after the 3-artifact structure. Its quality is what turns the post from "drafted content" into "ready-to-ship content Qi can trust".

Every item in 发之前要判断的 must have four fields (bullet the fields, do not write prose):
- **引用原文**: the exact text as it appears in the post (Chinese or English, however it's rendered)
- **来源**: the primary source you drew from (article title, podcast episode + timestamp if available, tweet URL, substack post title)
- **验证级别**: one of `Tier 1 verbatim confirmed` / `Tier 2 paraphrased but attributable` / `Tier 3 synthesized from multiple statements`
- **建议动作**: concrete action for Qi. Examples: "直接发" / "确认过再发，推荐查原链接" / "建议改成 chained statement 再发" / "这句话是多处综合的，不要当引用发"

Include at least one entry for every paraphrased or synthesized claim. If every claim in the post is Tier 1 verbatim confirmed, write exactly: `全部引用均为 Tier 1 verbatim confirmed，无需额外判断`. Do not pad this section with filler items.

Also include one final item: `Em dash final check`, with the 建议动作 being the one-line em dash confirmation from the mandatory check above.

## Deliverables

Save three artifacts to Qi's workspace folder (`/sessions/inspiring-trusting-cori/mnt/How to do Marketing for AI products/`):

1. **The Xiaohongshu post** — markdown file, named `[Person Name] 小红书.md`. Include a "发之前要判断的" section at the bottom flagging any quotes that are paraphrased rather than verbatim, plus anything else Qi needs to confirm.

2. **The knowledge base** — markdown file, named `[Person Name] Knowledge Base.md`. This is the full research output from Phase 1, organized by category, with every quote labeled (verbatim / paraphrased / synthesized) and every source linked.

3. **The quote verification checklist** — a short markdown file, named `[Person Name] Quote Verification.md`, that lists every quote used in the post with its verification status and source URL. Qi uses this to triple-check before posting.

After saving, present the three files using `computer://` links (view-style, not download).

## Common failure modes to avoid

1. **Skipping Phase 1 and writing from general knowledge of the person** — produces generic posts. Always research, even for people you "know".

2. **Using famous-but-empty quotes because they're famous** — Qi has explicitly rejected this pattern. Tactical value beats reputation.

3. **Letting Chinese prose drift into translation-ese** — clunky sentences like "归因软件给你的精度是假的" are a sign the translation is running the sentence. When Chinese wording feels forced, default to the English original.

4. **Personal reflections and MBA-style meta-commentary** — Qi adds her own reflections herself. Stick to facts and takeaways; never add "这让我重新思考..." or similar closing reflections.

5. **Under-specific examples** — "Lovable gave away credits" is weak. "Lovable gave every SheBuilds participant $100 Claude API credits + $250 Stripe fee credits, 24-hour free access, across 120+ events in 40+ countries" is strong. Always push for the specifics.

6. **Surprise em dashes**. CLAUDE.md has a global no-em-dash rule. Even a single em dash in the final output is a regression. In iteration 1 this failed in both with-skill runs, including inside the 发之前要判断的 section. Run the mandatory pre-delivery em dash check above and report its result to Qi.

7. **H1 title at the top of the post**. Xiaohongshu posts are not documents. Do not start the file with `# [Person Name] 的 AI 时代...`. Start directly with the opening line ("最近读了很多...").

8. **Under-depth posts**. Iteration 1 feedback from Qi: posts were "有点短，不是很具体，如果能够更 detailed，或者有例子会更好". Hit the depth requirement above: 3-5 paragraphs per point, 2+ specifics per point, 700-1200 chars total body.
