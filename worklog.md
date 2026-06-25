# ViralLens — YouTube Viral Analyzer (worklog)

This file is the shared worklog for the YouTube Viral Analyzer build.
Delivered as a Next.js 16 web app (single `/` route) that replicates the
Chrome-extension popup UX with real AI skills (LLM, VLM, Web-Search).

---
Task ID: 1
Agent: main
Task: Project setup — force dark YouTube theme, shared lib (types, youtube parser, zustand store)

Work Log:
- Inspected package.json, dev.log, existing src layout, skills (LLM/VLM/web-search)
- Will force `dark` class on <html> for YouTube aesthetic; add YouTube palette CSS vars
- Will create src/lib/types.ts, src/lib/youtube.ts, src/lib/store.ts

Stage Summary:
- (in progress)

---
Task ID: 2
Agent: main
Task: Build frontend UI (hero + input, 4-tab analyzer, score ring, viral meter, usage badge, upgrade modal, pricing, sticky footer)

Work Log:
- Created src/components/viral/: score-ring.tsx (ScoreRing/MetricBar/ScoreBadge), viral-meter.tsx, upgrade-modal.tsx (Stripe-style), panel-primitives.tsx, use-analysis.ts hook, site-header.tsx, analyzer.tsx (tabs shell), title/thumbnail/viral/competitors panels
- Rewrote src/app/page.tsx: hero with shared input + samples, analyzer section, features grid, pricing (Free/Pro), sticky footer (mt-auto in min-h-screen flex-col)
- Forced dark theme via className="dark" on <html>; added YouTube palette CSS vars + custom scrollbar in globals.css

Stage Summary:
- Full dark YouTube-themed SPA on single `/` route, all 4 tabs wired to fetch the API, free-tier gating + premium gating implemented client-side via zustand store (persisted to localStorage)

---
Task ID: 3
Agent: main
Task: Build backend API routes (LLM title, VLM thumbnail, viral heuristic, web-search competitors)

Work Log:
- src/lib/ai.ts: getZai/callLLM/callVision/webSearch/extractJson (handles object AND array JSON)/clamp
- src/lib/youtube-server.ts: getVideoMeta (oEmbed, no API key), fetchThumbnailDataUrl (base64 for VLM reliability)
- src/app/api/analyze/title/route.ts — LLM scoring, resolves title via oEmbed when URL given
- src/app/api/analyze/thumbnail/route.ts — VLM via base64 data URL, basic checks free / deep checks returned for premium UI gating
- src/app/api/analyze/viral/route.ts — deterministic seeded velocity model + LLM explanation, VPH vs channel-avg algorithm
- src/app/api/analyze/competitors/route.ts — web_search for real YouTube URLs + LLM stat estimation, AI fallback

Stage Summary:
- All 4 endpoints verified 200 via curl; fixed two bugs: VLM needs base64 (remote URL 400s), and extractJson must handle arrays

---
Task ID: 4
Agent: main
Task: Wire frontend to backend + paywall gating

Work Log:
- Each panel calls its /api/analyze/* via useAnalysis hook
- Free tier: 3 analyses/day (zustand persist, daily reset), gating on Title/Thumbnail/Viral
- Competitors: premium-only (LockedState for free)
- Deep thumbnail section: premium-only UI gating
- UpgradeModal: 2-step Stripe-style flow → activatePremium()

Stage Summary:
- End-to-end flow verified in browser: analyze title/thumbnail/viral (free, decrements quota), competitors locked → upgrade → pay → premium activated → competitors + deep thumbnail unlocked

---
Task ID: 5
Agent: main
Task: Lint, dev server, Agent Browser verification

Work Log:
- bun run lint: 0 errors (1 unused eslint directive removed)
- Dev server running on :3000, all routes compile cleanly
- Agent Browser verified: page renders (dark theme), Title analysis (score 45 + tips + rewrite), Thumbnail (VLM score 78, deep gated), Viral (Medium 63%, 1.8x), Competitors locked for free, Upgrade modal → checkout → premium activated, Competitors unlocked (5 real videos + estimates), mobile 390px no overflow, footer no overlap, no console/runtime errors

Stage Summary:
- Browser-verified interactivity achieved. Site is runnable and all core flows work end-to-end with real AI skills (LLM/VLM/web-search).

---
Task ID: 6
Agent: main
Task: Generate a real Manifest V3 Chrome/Brave extension package wired to the Next.js backend

Work Log:
- Added src/middleware.ts (CORS for /api/* — allows chrome-extension:// origin to POST). Verified OPTIONS preflight returns 204 + correct headers; POST returns Access-Control-Allow-Origin: *.
- Created extension/ scaffolding:
  • manifest.json (MV3): popup, background service worker, content script on youtube.com, permissions [activeTab, storage, contextMenus, scripting], host_permissions [youtube.com, localhost:3000], icons 16/48/128
  • popup.html — dark YouTube-themed popup (inline <style>, CSP-safe), 4 tabs, video bar, header w/ quota badge + upgrade, footer
  • popup.js — active-tab detection (parses watch/shorts/live/embed URLs), content-script messaging for accurate title, calls /api/analyze/{title,thumbnail,viral,competitors}, renders SVG score rings / metric bars / viral meter / competitor table, free-tier tracking via chrome.storage.local, demo Pro toggle
  • config.js — window.API_BASE + FREE_DAILY_LIMIT (edit for prod)
  • content.js — listens for getPageInfo message, returns on-page title+channel from watch-metadata/og:title
  • background.js — install defaults + "Analyze with ViralLens" context menu on youtube.com
  • build-icons.mjs — sharp-based icon generator (red rounded square + white flame); generated 16/48/128.png
  • README.md — load-unpacked instructions, config, architecture notes
- Validated: manifest.json parses; all 5 JS files pass `node --check`; lint 0 errors; dev server compiles middleware cleanly; browser re-verified app still renders + title analysis still works + footer no overlap

Stage Summary:
- Complete loadable MV3 extension delivered in extension/. Same backend serves both the web app and the extension popup. CORS middleware enables cross-origin calls. All files syntax-valid. Icons generated.

---
Task ID: 7
Agent: main
Task: Build functional Viral Feed — button that surfaces REAL viral YouTube videos with authentic data

Work Log:
- Added ViralFeedItem / ViralFeedResponse types to src/lib/types.ts
- Created src/app/api/viral-feed/route.ts (GET, nodejs runtime):
  • web_search across 4 YouTube-focused queries (incl. site:youtube.com) to surface real trending videos
  • Extracts + dedupes YouTube video IDs from results
  • Ranks candidates: prefers snippets containing real view counts
  • Fetches authentic title + channel via YouTube oEmbed (parallel, cap 12)
  • Parses authentic views ("1.5M views") + relative dates ("3 days ago") from search snippets via regex
  • LLM enriches: category + viralScore (0-100 from real velocity) + "whyViral" one-liner, grounded in authentic data; graceful fallback
  • Sorts by viralScore then views, returns top 9
- Created src/components/viral/viral-feed.tsx: prominent "Show me viral videos" button, loading skeleton, category filter chips, grid of authentic video cards (thumbnail w/ rank+category+viral score, real title/channel, live-data BadgeCheck on authentic views/dates, "Why viral" insight), refresh, timestamp
- Added Viral Feed section to page.tsx (prominent, between hero and analyzer)
- curl-verified: returns 9 real videos incl. MrBeast "$456,000 Squid Game" 378.0M views ✓authentic, "Last to Leave Circle" 37.0M ✓, FOX 5 viral compilation 843 views + 5 months ago ✓
- Agent Browser verified: button click → real viral videos render, category filter works (Music→3, All→9), refresh re-fetches, live-data badges present, footer no overlap, no console errors

Stage Summary:
- "Show me viral videos" button now surfaces genuine currently-viral YouTube videos with authentic titles, channels, view counts (from Google's web index) and relative dates — verified end-to-end in browser. LLM adds category + viral score + why-viral insight on top of the real data.

---
Task ID: 8
Agent: main
Task: Add "Generate Prompt" feature — click a viral video → generate an accurate creator prompt

Work Log:
- Added VideoPrompt type to src/lib/types.ts
- Created src/app/api/analyze/prompt/route.ts (POST, nodejs runtime):
  • Resolves REAL title + channel via YouTube oEmbed
  • Fetches REAL thumbnail as base64 + runs VLM to describe actual visual elements (subject, text, colors, composition, emotion)
  • LLM synthesizes an accurate creator prompt GROUNDED in real title + real thumbnail description: niche, titleFormula, thumbnailRecipe, hook (15s), contentStructure (6 beats), targetKeywords (10), emotionalTrigger, readyToUsePrompt (120-200 word paste-ready)
  • Graceful fallback if VLM fails
- Created src/components/viral/prompt-modal.tsx: red-gradient header, video context (thumb+title+channel+views+YouTube link), loading spinner, structured sections (niche/trigger chips, title formula in code block, thumbnail recipe, hook, numbered structure, keyword badges), big ready-to-use prompt block with Copy button + toast, scrollable
- Rewired viral-feed.tsx ViralCard: changed <motion.a> → <motion.button> that opens PromptModal; added "Generate Prompt" CTA overlay on thumbnail + action row (Generate Prompt pill + YouTube link with stopPropagation); added PromptModal state + render
- curl-verified: MrBeast "$456,000 Squid Game" → accurate title formula "[$AMOUNT] [POP-CULTURE-REF] In Real Life!", thumbnail recipe derived from real VLM analysis (red/black/white high contrast, costumed participants, mask prop), 6-step structure, 10 keywords, complete ready-to-use prompt
- Agent Browser verified: clicked first viral card → modal opened → "Analyzing real title & thumbnail…" spinner → full accurate prompt rendered (8.9s) → Copy button works (toast "Copied", button→"Copied") → YouTube secondary link correct → footer no overlap → no errors

Stage Summary:
- Clicking any video in the Viral Feed now opens a modal that generates an accurate, ready-to-use creator prompt grounded in the video's REAL title (oEmbed) + REAL thumbnail (VLM vision). Copy-to-clipboard verified. This is the "option where clicking a viral video generates an accurate prompt" the user asked for.
