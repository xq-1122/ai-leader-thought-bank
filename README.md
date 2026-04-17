# ai-leader-xiaohongshu

A Claude skill that studies all publicly available content of an AI-space thought leader (growth, GTM, product, marketing, founder, CEO, investor, etc.), builds a reusable knowledge base of their frameworks and tactical quotes, and produces a Xiaohongshu (小红书) long-form post in the user's established writing voice.

## What it does

Given a prompt like "研究一下 [人]" or "study [AI person] and write a Xiaohongshu post", the skill executes a three-phase workflow:

1. **Research**: Searches the person's Substack, LinkedIn, X, podcast appearances, conference talks, and third-party coverage. Builds a structured knowledge base organized by frameworks, tactical takeaways, tactical quotes, and sources.

2. **Select takeaways**: Picks 3 to 5 tactical points that describe a specific action, decision, reframe, or number. Rejects famous-but-empty quotes and life-lesson platitudes.

3. **Write**: Produces a Xiaohongshu post in the user's voice. Natural opening, numbered points with bold headers, verbatim English quotes only in `"..."`, Chinese prose for everything else, no em dashes, no personal commentary.

## Deliverables per invocation

Three files:
- `[Person Name] 小红书.md`: the final post with a `发之前要判断的` verification section at the bottom using a 4-field structure (引用原文 / 来源 / 验证级别 / 建议动作)
- `[Person Name] Knowledge Base.md`: the full research organized by category with every quote labeled Tier 1 verbatim / Tier 2 paraphrased / Tier 3 synthesized
- `[Person Name] Quote Verification.md`: a checklist of every quote used in the post with verification status and source URL

## Install as a Claude skill

### Option 1: Install from .skill package (Cowork, Claude Desktop)

1. Download `ai-leader-xiaohongshu.skill` (the packaged file, zipped from this repo)
2. In Cowork: Settings → Skills → Install skill → select the file
3. In Claude Desktop: drag the `.skill` file into the chat or use the plugin installer

### Option 2: Manual install (Claude Code, local dev)

Copy this folder into your Claude skills directory:

```
~/.claude/skills/ai-leader-xiaohongshu/
```

Or on Cowork:

```
/sessions/<your-session>/mnt/.claude/skills/ai-leader-xiaohongshu/
```

## How to trigger the skill

Once installed, any of these prompts will trigger it automatically:

- 研究一下 HubSpot CMO Kieran Flanagan 的分享
- 学习 Elena Verna 关于 AI 时代 GTM 的观点
- 把 [person] 写成小红书
- 按我的风格写一篇关于 [AI person] 的 post
- think like [person] and write a post in my style
- write a Xiaohongshu post about [AI thought leader]

## Customizing for your own voice

The writing style is captured in `references/writing_style.md` and the benchmark example in `assets/post_template.md`. If you fork this skill for your own voice:

1. Replace the reference example post in `assets/post_template.md` with a post you have written and approved
2. Rewrite `references/writing_style.md` to match your opening conventions, quote rules, English/Chinese mixing rules, and formatting preferences
3. Update the post-level minimums in SKILL.md (character count targets, verbatim quote minimums) to match what you actually want

The 3-phase workflow, the Tier 1/2/3 quote verification protocol, and the 4-field 发之前要判断的 structure are voice-agnostic and can be reused as is.

## Benchmark

On a 2-eval benchmark (Kieran Flanagan + Amanda Natividad) with 10 structural and content assertions per run:

- With skill (iteration 2): 95% pass rate (Amanda 10/10, Kieran 9/10)
- Without skill (baseline): 55% pass rate
- Delta: +40 percentage points

The skill's strongest value-adds are the 3-artifact output structure, the mandatory em-dash check, and the 4-field quote verification section. Cost: ~70% more tokens and time per invocation, which is acceptable for an artifact that is written infrequently.

## Structure

```
ai-leader-xiaohongshu/
├── SKILL.md                          # main workflow and rules
├── references/
│   ├── writing_style.md              # voice, quote rules, format details, depth expectations
│   └── research_protocol.md          # sources to cover, verification tiers
├── assets/
│   └── post_template.md              # structural template + finalized example + reference verification section
└── evals/
    └── evals.json                    # two test cases for benchmarking
```

## License

MIT. Use it, fork it, rewrite it for your own voice.
