# Benchmark Material Acquisition

Goal: let the user provide as little as possible. Prefer "account name only" input, then search and collect materials automatically.

## Input Ladder

Use the richest available input. If missing, move down the ladder only when necessary.

1. Existing imitation report.
2. Account name plus user-approved benchmark direction.
3. Account archive or aggregation page URL.
4. WeChat article links.
5. Pasted titles and article text.

## Account-Name-Only Workflow

When the user provides only a benchmark account name:

1. Search for indexed account archives.
   - Query examples:
     - `site:jintiankansha.com {account_name}`
     - `jintiankansha.com {account_name}`
     - `{account_name} 今天看啥`
     - `{account_name} 公众号 文章`
     - `{account_name} mp.weixin.qq.com`
2. Prefer archive pages that list many recent titles.
   - Today-viewing style column pages are useful for title lists.
   - Search result snippets can help locate article links, but do not treat snippets as full evidence.
3. Collect a title list first.
   - Target: up to 100 titles. Collect as many as available, up to 100.
   - If fewer than 100 are available, collect all that can be found.
   - There is no minimum threshold; use whatever is available.
   - Preserve title, date, source URL, and whether the title may be truncated.
4. Collect full articles second.
   - Target: at least 10 full articles.
   - If fewer than 10 can be found, collect as many as available.
   - Prefer recent and representative articles covering diverse article types.
5. If access is blocked, ask the user for the smallest manual supplement:
   - 3-5 WeChat article links, or
   - pasted article text, or
   - screenshots/text exports converted to text.

## Truncation Detection

Never analyze a title list blindly. Some aggregation pages truncate long titles.

Mark a title as possibly truncated when:

- It ends with an incomplete English word.
- It reads like an unfinished Chinese clause.
- The final phrase leaves the object, judgment, or comparison missing.
- It appears to be the first sentence of body text rather than a deliberate title.

Do not mark a title as truncated merely because it ends with `...` or `……`; some accounts use ellipses deliberately. Judge semantic completeness.

When titles are truncated:

1. List the affected titles.
2. Try to find the original WeChat article link.
3. If not found, ask the user to provide links for only the affected or most important articles.
4. Exclude unrepaired truncated titles from formula extraction.

## Full Article Extraction

For article links:

1. Extract title, author/account if visible, publish date, and body text.
2. Remove navigation, ads, comments, unrelated recommendations, and platform chrome.
3. Preserve headings, paragraph breaks, quoted sections, and emphasized lines when possible.
4. If the page requires login or fails to load, mark it as unavailable and continue with other samples.

## Evidence Notes

Every imitation report must include a short evidence note:

```text
资料来源：账号名自动搜索 / 聚合页 / 微信原文链接 / 用户粘贴
标题样本：X 条，其中 Y 条用于分析，Z 条疑似截断已排除
正文样本：X 篇
可信度：高 / 中 / 低
```

Use low confidence when fewer than 10 full articles are available or the title list is clearly incomplete.

