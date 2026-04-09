# Viral Article Rewriter / 爆款文章拆解与改写助手

Claude Code skill for analyzing viral articles and rewriting content in the same style.

## What It Does

1. **6-Dimension Deep Analysis** — Title, opening, structure, ending, viral factors, language style
2. **HTML Visual Report** — Clean, modern report you can share
3. **Style Extraction & Storage** — Saves reusable style templates to `analyzed_style.md`
4. **Style-based Rewriting** — Rewrites any article matching the extracted viral style
5. **Topic Research & Title Generation** — Generates 5-10 title options from keywords

## Usage

```
# Analyze a viral article
"帮我拆解这篇文章 https://mp.weixin.qq.com/s/xxx"

# Rewrite in that style
"帮我把这篇文章改写成刚才那种风格"

# Create from scratch
"我想写一篇关于AI时代职场竞争力的文章"
```

## Analysis Dimensions

| Dimension | What It Checks |
|-----------|---------------|
| Title | Type (suspense/pain/data/contrast/emotion), length, keywords, formula extraction |
| Opening | Style (hook/pain/data/story/quote), word count, template extraction |
| Structure | Organization (pyramid/progressive/contrast/problem-solution), paragraph matrix |
| Ending | Strategy (CTA/thought-provoking/interactive/summary/quote), formula extraction |
| Viral Factors | Emotion triggers, value density, shareability, social currency |
| Language | Sentence length, quote frequency, colloquialism, rhetorical devices |

## Output

- **HTML Report** — Saved as `article-analysis-{timestamp}.html`
- **Style File** — Saved to `references/analyzed_style.md` for reuse
- **Reusable Templates** — Title formulas, opening templates, transition patterns, ending formulas

## Platforms

Optimized for Chinese content platforms: WeChat Official Accounts (公众号), Xiaohongshu (小红书), Zhihu (知乎).

## License

MIT
