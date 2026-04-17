# Research Protocol

How to efficiently gather content on an AI-space thought leader, and how to verify what you find.

## Search strategy

Run web searches in parallel where possible. Start broad, then go deep on the richest sources.

### First pass (broad discovery)
- `[name]` + `substack`
- `[name]` + `linkedin`
- `[name]` + their current company
- `[name]` + `podcast`
- `[name]` + `interview`
- `[name]` + `framework` or `[name] + their signature term` if known

### Second pass (deep on what you found)
- Search each article / podcast title directly to find transcripts or summaries
- For podcast appearances: Lenny's Newsletter often has written summaries with pullquotes. podscan.fm has transcripts. Apple Podcasts often has episode descriptions.
- For Substack content that's behind a paywall: search third-party summaries and Twitter threads quoting the post

### Third pass (tactical specifics)
- Search for recent launches or campaigns by their company (find specific numbers)
- Search for their quoted opinions on competitors or current events
- Search `[name] + "said"` or `[name] + "told"` to find news coverage quoting them

## What to extract from each source

For every article or podcast you read:
- **3-5 direct quotes** that are verbatim (copy-paste accurate)
- **1-2 concrete examples** with numbers (campaigns, prices, dates, results)
- **Any signature frameworks or terms** they introduce or use
- **The source URL** and publication date

Paste these into the knowledge base under the appropriate category.

## Quote verification (critical)

Before adding any quote to the knowledge base or the post, classify it:

### Tier 1: Verbatim confirmed
You have the exact wording from a primary source (their Substack, their tweet, a transcript, a published article, a recorded talk). Mark with `[verbatim: source URL]`.

Safe to use as `"..."` in the post.

### Tier 2: Reported but not primary-verified
A third party quotes them saying X, but you haven't confirmed against the original. Mark with `[reported: source URL]`.

Use in post as a chained rendering ("他在 X 那期提到...") without quotation marks. If Qi wants to use it as a direct quote, flag it for her verification.

### Tier 3: Summary / synthesis
Your own condensation of multiple statements they've made. Mark with `[synthesized]`.

Never use as a direct quote. Render as plain prose.

## Handling access limits

Some sources may be blocked or gated (paywalled Substack, X API limits, etc.). When this happens:

1. Note the block in the knowledge base: `[access limited: original at URL]`
2. Fall back to: third-party summaries, quoted tweets, podcast transcripts, comments from the article
3. Tell Qi explicitly which sources you couldn't reach
4. Do NOT invent or paraphrase content from inaccessible sources — leave the gap and flag it

## Knowledge base structure

Use this template for the knowledge base markdown file:

```markdown
# [Person Name] Knowledge Base

## Who they are
- Current role, company, background
- Trajectory (previous roles, companies)
- Why they matter (impact, reach, signature contributions)

## Signature frameworks
[Each framework as a subsection with the name, what it does, where they've written/spoken about it]

## AI-era takeaways
[Organized by theme: growth, GTM, PMF, retention, pricing, hiring, distribution, etc.]
[For each takeaway: the claim, their specific example, a tactical quote if available]

## Tactical quotes library
[Categorized: on growth, on product, on career, etc.]
[Each quote: the text, the source URL, and the verification tier (verbatim/reported/synthesized)]

## Notable campaigns / moments
[Specific events with numbers: launches, pricing changes, public moves]

## Distinctive phrasing and metaphors
[How they talk: recurring words, analogies, the "voice" of their writing]

## Sources
[Full list with clickable links, grouped by type: own writing / podcasts / third-party]
```

Save this file with the name `[Person Name] Knowledge Base.md`. This is a reusable artifact, not a throwaway scratch file.
