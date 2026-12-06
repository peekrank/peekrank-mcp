# PeekRank

PeekRank is an SEO and AI visibility workspace. Its server (`peekrank`) gives you the user's projects (a site plus the
keywords it tracks on Google every week), saved research runs, AI visibility (whether ChatGPT, Gemini, Google AI Mode
and Perplexity name the brand) and spend.

- Just connected or an empty workspace: call `get_started` first.
- Free tools read data PeekRank already stored: use them first, starting with `get_seo_snapshot`.
- Billed tools fetch fresh data and are paid from the workspace's PeekRank balance. Each tool's description gives its
  cost: tell the user and ask before running one, and pass `max_cost_usd`.
- Ask the user before adding keywords or prompts to track, archiving, or anything that changes who can see the data.
- Positions: 1 is the top of Google, `null` is outside the top 100, a positive change means it moved up.

Skills in this extension: `seo-weekly-review`, `keyword-research`, `ai-visibility-check`, `competitor-gap`.
