# Website & Landing Page Engineering Rules (Cline Agent)

When creating, redesigning, or optimizing websites, landing pages, or marketing funnels:

1. **SSOT Authority:** Follow `docs/ssot/WEBSITE_STUDIO_STANDARD.md` and `docs/ssot/IMPECCABLE_WEBSITE_AGENT_STANDARD.md`.
2. **Step 0 — Founder Intake Interview Gate (§4.2):**
   - Before drafting design or copy, conduct the mandatory 7-question interview with the founder (pre-filling known parameters from the repository):
     1. Hero offer & measurable value ($100M Offers framework);
     2. Target persona (ICP) and job-to-be-done (JTBD);
     3. Top 3–4 customer fears & hidden sales objections (SPIN methodology);
     4. Proof inventory (real certificates, batch codes, temperature logs — never fabricate);
     5. Target conversion action & low-friction Tripwire;
     6. Commercial economics for dynamic volume/margin calculator;
     7. Anti-attributes (negative design constraints) and 2–3 reference links.
3. **Step 0.1 — Competitor Funnel Deconstruction (§4.1):**
   - Never invent page structure from scratch. Run `python3 scripts/spy_landing.py "<niche>" "<GEO>"` to scrape validated competitor ads active $\ge 30–60$ days in Meta Ads Library.
4. **Persuasion Architecture (Aesthetic Direct-Response):**
   - **Hero with interactive switcher:** Instant dosage/configuration toggle dynamically updating pricing and SKU.
   - **Product physics & fear removal:** Concrete clinical/technical evidence (cold chain 2–8°C, zero albumin, authentic batch codes).
   - **Contrast comparison table:** Head-to-head comparison with market alternatives.
   - **Interactive volume/margin calculator:** Dynamic slider with tier discounts (5%, 10%, 15%) bound directly to CTA invoice/order button.
   - **Social proof & batch verification:** Real certificates and verified tests.
   - **Objection-closing FAQ:** Resolving top 5 customer sales objections (SPIN methodology).
   - **Low-friction tripwire:** Test batch of 1–2 units at wholesale rate.
5. **Anti-Slop Design:**
   - Dark modern aesthetic (`#090B0E` background, `#12161C` surfaces, soft radial ambient glow `filter: blur(80px)`).
   - High-contrast typography: `Space Grotesk` (headings) + `Plus Jakarta Sans` / `Geist` (body) + monospace badges.
   - Negative constraints: No purple-blue gradients, no generic 3-card rows with lightbulb icons, no lorem ipsum.
6. **GEO / AI-SEO:**
   - Provide `/for-llm` in clean Markdown for ChatGPT, Perplexity, and Claude.
   - Configure `robots.txt` allowing `GPTBot`, `PerplexityBot`, and `ClaudeBot`.
