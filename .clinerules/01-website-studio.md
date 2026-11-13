# Website & Landing Page Engineering Rules (Cline Agent)

When creating, redesigning, or optimizing websites, landing pages, or marketing funnels:

1. **SSOT Authority:** Follow `docs/ssot/WEBSITE_STUDIO_STANDARD.md` and `docs/ssot/IMPECCABLE_WEBSITE_AGENT_STANDARD.md`.
2. **Step 0 — Competitor Funnel Deconstruction:** Never invent page structure from scratch. Run `python3 scripts/spy_landing.py "<niche>" "<GEO>"` to scrape validated competitor ads active $\ge 30–60$ days in Meta Ads Library.
3. **Persuasion Architecture (Aesthetic Direct-Response):**
   - **Hero with interactive switcher:** Instant dosage/configuration toggle dynamically updating pricing and SKU.
   - **Product physics & fear removal:** Concrete clinical/technical evidence (cold chain 2–8°C, zero albumin, authentic batch codes).
   - **Contrast comparison table:** Head-to-head comparison with market alternatives.
   - **Interactive volume/margin calculator:** Dynamic slider with tier discounts (5%, 10%, 15%) bound directly to CTA invoice/order button.
   - **Social proof & batch verification:** Real certificates and verified tests.
   - **Objection-closing FAQ:** Resolving top 5 customer sales objections (SPIN methodology).
   - **Low-friction tripwire:** Test batch of 1–2 units at wholesale rate.
4. **Anti-Slop Design:**
   - Dark modern aesthetic (`#090B0E` background, `#12161C` surfaces, soft radial ambient glow `filter: blur(80px)`).
   - High-contrast typography: `Space Grotesk` (headings) + `Plus Jakarta Sans` / `Geist` (body) + monospace badges.
   - Negative constraints: No purple-blue gradients, no generic 3-card rows with lightbulb icons, no lorem ipsum.
5. **GEO / AI-SEO:**
   - Provide `/for-llm` in clean Markdown for ChatGPT, Perplexity, and Claude.
   - Configure `robots.txt` allowing `GPTBot`, `PerplexityBot`, and `ClaudeBot`.
