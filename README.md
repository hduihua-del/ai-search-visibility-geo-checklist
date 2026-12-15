# 2026 AI Search Visibility (GEO) Technical Checklist — Shopify, Shopify Plus, Webflow, Next.js, Squarespace & Wix

An open, vendor-neutral technical checklist for verifying whether live AI search retrieval crawlers (`OAI-SearchBot`, `PerplexityBot`, `Claude-SearchBot`) can read your storefront or SaaS site cleanly—aligned with 2026 Google Search Central guidance.

## Quick Verification Checklist

- [ ] **Live Search Retrieval Bots (35%)**: Confirm HTTP 200 for `OAI-SearchBot`, `PerplexityBot`, and `Claude-SearchBot` across `/robots.txt` and Cloudflare/WAF edge rules.
- [ ] **RFC 9309 Protected Paths**: Repeat `Disallow: /admin/`, `/checkouts/`, and private routes inside every dedicated bot block (specific `User-agent` blocks override `User-agent: *`).
- [ ] **Training & Grounding Policy (10%)**: Document explicit directives for all 3 tokens—`GPTBot`, `ClaudeBot`, and the `Google-Extended` product token.
- [ ] **Homepage-Scoped JSON-LD (25%)**: Publish canonical `Organization` JSON-LD plus 1:1 visible HTML Q&A strictly on the homepage (avoid site-wide duplication).
- [ ] **Optional `/llms.txt` Index (10%)**: Serve plain-text UTF-8 `/llms.txt` for third-party AI agents (zero Google Search ranking impact per Google's June 2026 confirmation).
- [ ] **Independent Citations (20%)**: Audit which third-party guides and review sites AI engines cite for your category.

## Platform-Specific Implementation Guides (With Safe Rollback)

- **Webflow**: [Custom Head JSON-LD & Native /llms.txt Blueprint](https://geoauditdesk.com/p/how-to-configure-webflow-chatgpt-search-visibility-custom-head-json-ld)
- **Shopify Plus**: [Shopify Plus robots.txt.liquid & /llms.txt.liquid Guide](https://geoauditdesk.com/p/shopify-plus-robots-txt-liquid-llms-txt-liquid-guide)
- **Squarespace 7.1 & Wix**: [Squarespace & Wix /llms.txt, robots.txt & JSON-LD Guide](https://geoauditdesk.com/p/squarespace-wix-llms-txt-robots-txt-json-ld-guide)
- **Next.js App Router**: [Next.js robots.ts, Homepage JSON-LD & /llms.txt Blueprint](https://geoauditdesk.com/p/how-to-configure-next-js-saas-chatgpt-search-visibility-robots-ts-homepage)
- **Cloudflare WAF**: [Cloudflare AI Crawl Control & OAI-SearchBot Unblocking](https://geoauditdesk.com/p/how-to-configure-cloudflare-ai-crawl-control-oai-searchbot-unblocking)

## Live 30-Second Scanner

Test any live domain across ChatGPT Search, Perplexity & Gemini (free preview, no signup): **[https://app.geoauditdesk.com](https://app.geoauditdesk.com)**
