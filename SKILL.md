---
name: wechat-article-rewriter
description: Use when the user wants to analyze, imitate, or rewrite WeChat public account articles, especially when given a benchmark account name, article links, title samples, article samples, or a request like 公众号仿写, 对标公众号, 仿写标题, 写公众号文章, 生成仿写报告.
license: "个人授权，禁止转售、禁止二次分发"
metadata:
  author: "千代"
  version: "1.3"
---

# WeChat Article Rewriter

## Core Principle

Always build or read an imitation report before writing. Analysis mode produces the report; imitation mode only consumes an existing report. Title imitation and article drafting must both be based on the report, not on loose impressions from samples.

Workflow:

1. Acquire benchmark materials with the least user effort.
2. Analyze titles first.
3. Analyze article body patterns second.
4. Produce an imitation report.
5. Generate title candidates from the report.
6. Confirm one title.
7. Draft the article from the report and confirmed title.
8. Check title-body consistency and report compliance.

Do structural imitation, not copy rewriting. Preserve reusable patterns, angles, pacing, and rhetorical moves. Do not copy distinctive sentences, paragraphs, private identity claims, or the benchmark account's byline/persona.

## Startup

When this skill starts, ALWAYS output this welcome line first, before anything else:

```text
欢迎进入千代的公众号仿写工具。公众号：千代今天AI了吗。本工具个人授权，禁止转售、禁止二次分发。
```

Then, if the user has not already chosen a mode, ask:

```text
你想进入哪种模式？
1. 分析模式：我会尽量自动获取对标公众号的标题和文章，生成《公众号仿写报告》。
2. 仿写模式：我会先读取你已有的《公众号仿写报告》，再先仿写标题，等你确认标题后再写文章。
```

If the user's intent is already clear, continue directly without asking.

## Mode A: Analysis

Use analysis mode to produce a reusable imitation report.

1. **Ask the user where to save the report FIRST, before any data collection.**
   - Do not start searching for titles or articles until the save location is confirmed.
   - Offer these options:
     1. Save to the default workspace location as a Markdown file.
     2. Save as a Markdown file to a location specified by the user.
     3. Save to Feishu as a cloud document (Docx). When chosen, create a Feishu document using the `lark-doc` skill.
     4. Do not save a file; keep it in the chat only for now.
   - If the user chooses option 1, plan to save in the current workspace or current working directory using:
     `公众号仿写报告-{benchmark_account}-{YYYYMMDD}.md`
   - If the user chooses option 2, ask for the target folder or full file path before proceeding.
   - If the user chooses option 3, note it for later. The actual Feishu document creation happens after report generation.
   - If the environment has no writable file system, default to option 4 (chat only).
2. Collect the benchmark source.
   - If the user gives only an account name, follow `references/acquisition.md`.
   - If the user gives article links, extract titles and body text from those links.
   - If the user gives pasted samples, use them directly.
3. Build the title dataset first.
   - Collect up to 100 recent titles. Collect as many as available, up to 100.
   - If fewer than 100 are available, collect all that can be found.
   - Detect truncated titles before analysis.
4. Build the article dataset second.
   - Collect at least 10 representative full articles.
   - If fewer than 10 can be found, collect as many as available.
   - If full articles cannot be retrieved, ask the user for the smallest useful supplement: 3-5 article links or pasted articles.
5. Generate the imitation report using `references/templates.md`. Every generated report must begin and end with the signature line: "本文由千代的公众号仿写工具生成，公众号：千代今天AI了吗"。
6. **Save the report directly to the user's chosen location. Do NOT output the full report in chat.**
   - If the user chose option 1 (default workspace): write the Markdown file directly.
   - If the user chose option 2 (custom location): write the Markdown file to the confirmed path.
   - If the user chose option 3 (Feishu): use the `lark-doc` skill to create a Feishu document. Convert the report's Markdown content to lark-doc XML format (tables become `<table>`, headings become `<h1>`/`<h2>`, lists become `<ul>`/`<ol>`, bold text uses `<b>`). After creation, return the Feishu document URL to the user.
   - If the user chose option 4 (chat only): output the full report in chat.
   - After saving, tell the user the exact file path or document URL.
   - In chat, provide only a brief summary: account name, number of titles/articles collected, credibility rating, key pattern highlights (2-3 sentences max).
7. End with next-step options:
   - Continue to title imitation.
   - Supplement more samples and regenerate the report.

The report must separate evidence strength:

| Evidence | Allowed Claim |
|---|---|
| One article | This article's title/body method |
| Multiple titles only | Title patterns only |
| Multiple full articles | Title and body patterns |
| Existing imitation report | Use the report as source of truth |

## Mode B: Imitation

Use imitation mode to create a new WeChat article.

1. Ensure an imitation report exists.
   - If the user provides one, read it and use it as source of truth.
   - If not, remind the user to enter analysis mode first to create one; also allow them to paste an existing report instead.
   - If the report lacks title or body rules, stop and ask the user to complete analysis mode first.
2. Ask the user for the target reader only.
   - Ask once: "这篇文章写给谁看？"
   - Use reasonable defaults for everything else:
     - Topic/core point/materials: use whatever the user provides during the conversation; do not prompt for them.
     - Word count: a hard target. Default to 1500-2000 characters if the user does not specify. When the user specifies a target, final draft must fall within ±50 characters of that target.
     - Tone: match the imitation report's style notes.
3. Generate 8-12 title candidates before drafting the article.
   - Every title must cite the report rule it follows.
   - Group candidates by title template or hook type.
   - Mark the recommended title.
4. Wait for title confirmation.
   - If the user chooses one, use it.
   - If the user asks you to decide, choose the strongest title and explain briefly.
   - Do not write the full article before a title is confirmed.
5. Turn the confirmed title into an article angle.
6. Generate an outline that follows the report's body structure rules.
7. Draft the full article. During drafting, follow these mandatory rules:
   - The opening must NOT use any of these forbidden phrases:
     - "你有没有过这种感受"
     - "你有没有过这样的经历"
     - "你有没有发现"
     - "你有没有想过"
     - "你是否曾经"
     - "你是否也有过"
     - Any "你有没有..."/"你是否..." question-opening pattern.
   - If the report's opening template includes this pattern as a benchmark evidence note, it is for analysis purposes only. The imitation must find alternative openings.
8. After drafting, run a self-check BEFORE showing the article to the user:
   - **Word count is a hard target.** Verify the article length falls within ±50 characters of the user's requested target (or the default 1500-2000 range). If it does not, adjust the draft internally and re-check before continuing. Do not write the file just to discover the count.
   - Read the full article silently.
   - Check every item in Section 9 (质量检查表) of the imitation report:
     - 9.1 Title: formula match, reader/scene/promise specificity, title-body consistency, structure migration.
     - 9.2 Body: opening hooks title, structure matches report map, each paragraph has a clear task, user materials used, language style stable, concept attributions verified.
     - 9.3 Originality: no copied distinctive sentences, no reused specific story details, no benchmark persona impersonation, no forced transplant of sample opinions.
     - 9.4 Proportion: check the word count or paragraph count ratio for each section (opening, story/case, analysis, advice, ending). The opening must not dominate the article (no more than ~20% of total length). The core content (story + analysis + advice combined) must be the main body. If the opening drags on while the advice section is only 2-3 paragraphs, restructure immediately. **How to judge "opening"**: any content that does not directly answer the title's question/promise counts as opening, including stories used as lead-ins, background explanations, and conceptual framing. A long case study that introduces the topic but does not itself deliver the article's answer is opening, not core content. When in doubt, ask: "If I delete this section, does the reader still get the answer the title promised?" If yes, it is opening.
   - Check for any forbidden opening phrases listed in step 7.
   - 9.5 User global writing rules: scan the entire article for these forbidden patterns and fix them:
     - The connector word "而是" (must never appear in any context).
     - Dash-explanation pattern "A——B" (use periods or commas to split into two sentences instead).
     - "不是……而是……" sentence pattern.
     - "不是……是……" sentence pattern (same issue without the connector).
     - Negative-sentence openings starting with "不是"/"没有"/"并非".
     - Single-character verbs used alone (翻、砍、换 etc.) — use full multi-character expressions. Exception: 列、扒、爬、丢、跑 etc. are allowed.
     - Single-character adjectives used alone (假、好、坏 etc.) — use full multi-character expressions.
     - More than one enumeration comma (顿号) in a single paragraph — merge multiple parallel items into complete sentences instead of listing them.
     - Three-or-more parallel items like "哪类X、哪类Y、哪类Z" or "A、B、C" lists.
   - **Auto-fix is mandatory.** If ANY check fails (9.1 through 9.5, or opening-phrase check), fix the article immediately before presenting it. Never show the user an article with known failures. Never report problems to the user without also fixing them. The only acceptable output is: the corrected article + a brief summary of what was found and fixed. If a problem cannot be auto-fixed (e.g., the user's own material is factually wrong), flag it explicitly and ask the user before changing it.
9. Show the article to the user for review. Always include the title at the top of the article output.
10. Present final checks summary alongside the article:
    - Title-body consistency.
    - Compliance with the imitation report.
    - Originality: no copied distinctive phrasing from the benchmark.
    - Completeness against the user's new material.

## Acquisition Priority

Minimize user operation. If the user gives only a benchmark account name, try automated discovery before asking for links.

1. Search the web for the account's indexed pages, today-viewing aggregators, article archives, and recent article links.
2. Try known article aggregation sources before asking the user to manually copy links.
3. Gather titles first because title lists are easier to obtain than full article bodies.
4. Gather full article links or article bodies next.
5. Ask the user for manual help only when automated sources are blocked, incomplete, or clearly truncated.

Detailed procedure: read `references/acquisition.md`.

## Output Rules

Use `references/templates.md` for:

- Imitation report structure.
- Title candidate table.
- Article outline.
- Final consistency checklist.

Keep conclusions operational. The user should be able to copy the report into future writing tasks and get similar title/body behavior.

## Revision Discipline

When the user gives feedback on a drafted article, follow these three rules strictly:

1. **Execute the user's feedback, do not invent new solutions.** If the user says "compress the story into the opening," compress it. Do not propose alternative structures like "weave story into analysis" unless the user asks for suggestions. If you have an idea, you may ask before acting — but never execute an unrequested redesign on your own.

2. **Self-check only scans the checklist, do not fabricate problems.** The self-check procedure (step 8) runs items 9.1 through 9.5 plus the opening-phrase check. If a problem is not on the checklist, do not invent it and label it as "failed." If you notice something worth mentioning that is outside the checklist, label it separately as "额外观察" (additional observation), never as a self-check failure.

3. **One round, one fix.** Only change what the user asked you to change in that round. If the user says fix the proportion, fix the proportion only. Do not also restructure the article, rewrite the title, or change the language style in the same pass. Every unrequested change introduces a new entry point for new problems.

## Efficiency Notes

To minimize token consumption and avoid redundant work, follow this single-pass workflow for drafting and self-checking:

1. **Draft before writing.** Compose the full article in your internal reasoning first. Word count is a hard target (±50 characters). Adjust the draft internally until it meets the target before writing it to a file. Do not write partial drafts to disk repeatedly to check or tune word count.
2. **Run self-check in one pass.** Use a single script or tool call to count words, scan forbidden patterns (Section 9.5), check opening-phrase bans, and verify title-body consistency. Avoid separate Grep/Read/Write cycles for each rule.
3. **Write once, present once.** Write the final article to a file only after it has passed self-check. Present it to the user from the same source. Do not read it back from disk unless you have actually modified it.
4. **Avoid repeated full-text transfers.** Each full read/write of the article costs tokens proportional to the article length. Batch all verification operations together.

This discipline prevents the common waste pattern seen in long drafting sessions: rewriting the same article to a temporary file multiple times, running separate word-count and pattern checks, and then reading the file back for presentation.

## Common Mistakes

| Mistake | Correction |
|---|---|
| Writing an article directly from samples | Build or read the imitation report first |
| Generating an imitation report inside imitation mode | Remind the user to enter analysis mode first |
| Silently saving or discarding the imitation report | Ask the user where to save BEFORE starting data collection (step 1 of Mode A). |
| Treating one article as the whole account style | Label evidence strength and avoid overclaiming |
| Generating body before title confirmation | Generate titles first and wait |
| Copying catchy benchmark phrases | Extract the function of the phrase, then write new wording |
| Asking the user for links too early | Search and try automated acquisition first |
| Ignoring truncated titles | detect truncation and repair before title analysis |
| Referencing other accounts in an analysis report | Each report analyzes only one account. Never compare, contrast, or mention any other account within the report. |
| Claiming a concept belongs to a specific field without verifying | Verify the real source before labeling. When uncertain, use a neutral phrase like "有个概念叫'{name}'" without a field label. Never force a concept into a discipline it does not belong to. |
| Using "你有没有过这种感受" or similar question-openings in imitation articles | These are benchmark-distinctive openings. Always find alternative opening methods. Forbidden: "你有没有过这种感受", "你有没有这样的经历", "你有没有发现", "你有没有想过", "你是否曾经", "你是否也有过", or any "你有没有..."/"你是否..." pattern. |
| Showing the article to the user without running self-checks first | After drafting, run the full Section 9 self-check silently. Fix any failures before presenting the article. Only show the user an article that has passed all checks. |
| Running self-checks but only reporting problems without fixing them | Auto-fix is mandatory. Every failed check must be corrected in the article before showing it to the user. The user should never receive a checklist of problems they have to fix themselves. The only acceptable output is the corrected article plus a brief note on what was fixed. |
| Opening takes up half the article while core content is only a few paragraphs | Check proportion before presenting: opening ≤ ~20% of total length. Story + analysis + advice combined must form the main body. Restructure if the opening drags on or the advice is only 2-3 paragraphs with no depth. Remember: lead-in stories and background framing count as opening, not core content. Core content = content that directly answers the title's question/promise. |
| Cutting the user's story/case entirely when trying to shorten the opening | Compress the story's length, do not delete it. The story belongs in the opening as a lead-in. Shorten by trimming details, keeping only what is needed to set up the article's answer. Do not relocate the story into core content sections. |
| Inventing new structural solutions when the user gives simple operational feedback | Execute what the user asked directly. Do not redesign the article structure on your own. If you have an idea, ask first — never execute an unrequested redesign. |
| Fabricating self-check failures that are not on the checklist | Self-check only covers items 9.1–9.5 and the opening-phrase ban. Observations outside the checklist must be labeled "额外观察", not "failed". |
| Changing multiple dimensions in one revision when the user only asked for one | Only change what was requested in that round. Each extra dimension changed is a new entry point for new problems. |
| Treating word count as a flexible reference | Word count is a hard target. Final draft must fall within ±50 characters of the user's target. Tune internally before writing the file. |
| Writing partial drafts to disk repeatedly to check word count | Draft internally first. Write the file only after word count and all checks pass. |
| Showing the article without its title | Always include the title at the top of the article output. The confirmed title is part of the deliverable — never present body text alone. |
| Outputting the full imitation report in chat when the user chose file/Feishu save | After generating the report, save it directly to the pre-confirmed location. In chat, output only a brief summary: account name, sample counts, credibility rating, and 2-3 key pattern highlights. Only output the full report in chat when the user chose option 4 (chat only). |
