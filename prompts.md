# Prompt Log and Reflection

## How I used the LLM

I worked the entire project inside Claude Code (Anthropic's CLI agent) running Opus 4.7. The model had file system and shell access, so my "prompts" were short directives and the assistant did the file I/O itself. The bulk of the back and forth happened through tool calls (Read, Bash, Write, Edit) rather than chat turns.

## Prompts I sent

In rough chronological order, with the prompts paraphrased where I gave verbal direction and the assistant inferred details:

1. **Project framing.** I dropped a `CLAUDE.md` into the repo containing the project plan (the same step-by-step plan structure you see implied in the brief: load and inspect, align, baseline, OLS, train/test, MAPE, dig deeper, charts, memo). I let the agent read it and proceed.
2. **"Just start, do not stop to ask clarifying questions"** (this was a session flag, not a typed prompt). I wanted to see what defaults the model picked when given autonomy.
3. **"Remove long dashes and AI characters, make it more human and grad student level English and vocab."** Rewrite pass after I read the first draft of the memo and notebook and found the voice too LLM-flavored.
4. **"Push to GitHub."** Final commit and push.

## What the assistant got right

- Recognized Walmart's fiscal year ends January 31 and aligned FRED to the offset quarter calendar (Apr 30, Jul 31, Oct 31, Jan 31). I had not specified this; it inferred from the SEC filings.
- Used a strict time-based train/test split (2011–2018 train, 2019–2026 test) without me having to insist.
- Held the contemporaneous-FRED framing and separately tested lag-1, rather than silently choosing one.
- Reported the honest answer (FRED loses to naive overall by ~13% on MAPE) rather than spinning the COVID-aware sub-period results into a headline win.

## Where I had to push back

- **AI-flavored prose.** The first pass of the memo and notebook leaned hard on em-dashes, bolded "Headline:" lead-ins, and corporate-deck phrasing. I asked for a rewrite in plain grad-student English. The model removed the dashes and tightened the voice but I would still tighten it further if I had more time.
- **First Walmart parse had a silent dedup bug.** The model's initial parse of the SEC `Revenues` series keyed dedup by `(fiscal_year, fiscal_period, period_type)`. That collides across fiscal years because Walmart's FY2025 Q3 and FY2026 Q3 share the same fiscal-year and fiscal-period labels for different period-end dates. The visible tell was the "last 5 rows" sanity print showing FY2026 Q3 with `period_end=2024-10-31`, which is a year off. I caught this in the sanity output, asked it to re-key by `(period_start, period_end)`, and we got 65 quarters covering Q4 FY2010 through Q4 FY2026.
- **Q4 reconstruction.** SEC XBRL gives quarterly values for Q1, Q2, Q3 plus a full-year FY value, but no standalone Q4 fact. The model handled this correctly on the second pass (Q4 = FY − cumulative-through-Q3). The first pass needed the dedup fix before this step worked at all.

## How I checked the output

- Spot-checked Walmart annual totals against publicly reported numbers (FY2024 ~$648B, FY2025 ~$681B, FY2026 ~$713B) — they match the sum of the four parsed quarters within rounding.
- Compared the test-period MAPE numbers against a hand calculation on a couple of quarters.
- Read the in-sample OLS summary: slope ~1.15, R² 0.71. That looked plausible for a pre-COVID retail signal, and the breakdown by sub-period in Step 7 confirms it stops being plausible after 2019.
- Reran the notebook end to end after every change. The `jupyter nbconvert --execute` step is the cheapest way to catch a regression.

## Word count

Around 520 words. Reflection portion is under 200.
