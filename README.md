# LLM Sidereal Ephemeris & Historical DST Hallucination Benchmark (DE440s Ground Truth)

An open, reproducible 50-chart astronomical benchmark measuring how frontier LLMs (when prompted directly without a deterministic orbital ephemeris + `IANA tzdata` engine) hallucinate **sidereal planetary longitudes, Ascendants (Lagna), D9 Navamsha placements, Jaimini Darakaraka degrees, and Vimshottari Mahadasha timelines**.

Ground-truth reference coordinates in `de440s_ground_truth_50.csv` are computed deterministically via **NASA JPL DE440s** under **True Chitra Paksha Ayanamsha** (Spica fixed at `180°00'00"`, ~`24°14'` offset in 2026) and **IANA `tzdata`** historical timezone transitions, matching the production engine powering [AskIndu (`askindu.com/en/`)](https://askindu.com/en/).

## Why Raw LLMs Fail at Chart Calculation

Autoregressive language models predict text tokens—they do not integrate Chebyshev orbital polynomials or query county-level historical Daylight Saving Time statutes. Across our 50-case adversarial suite, raw zero-shot LLM chart generation exhibits five structural failure modes:

| Failure Class | Cases | Real Historical / Astronomical Mechanism | Typical Raw-LLM Error Impact |
| :--- | :--- | :--- | :--- |
| **1. US Legislative DST Shifts** | `BM01–BM12` | Pre-2006 Indianapolis observed **no DST** (`UTC-5` in July 2004); pre-2007 US DST began in **April**, not March (`Energy Policy Act of 2005` took effect `2007-03-11`); `1974` winter emergency DST; Arizona (`UTC-7`) vs. Navajo Nation (`UTC-6`). | `1 hour` UTC error → **~15° Ascendant drift** (shifts D1 Lagna up to 1 sign and D9 Navamsha by 4–5 signs). |
| **2. Global DST Anomalies** | `BM13–BM22` | UK `1968–1971` British Standard Time experiment (`UTC+1` in January 1970 London); Sydney `2000` Olympics early DST (`2000-08-27`, `UTC+11` in September); China `1986–1991` summer DST (`UTC+9`). | `1 hour` UTC error → wrong D1 house map and invalid Upapada Lagna (`UL`). |
| **3. Non-Integer Offsets & High Latitudes** | `BM23–BM30` | Kathmandu (`UTC+05:45`), Newfoundland (`UTC-02:30`), Adelaide (`UTC+10:30`), plus oblique ascension at `59°N–61°N` (Stockholm / Anchorage) where Pisces/Aries rise in `<50 minutes`. | Rounding `+05:45` to `+05:30` shifts Lagna `~3.75°` (1+ D9 Navamsha sign). |
| **4. ~24°14' Ayanamsha & Vargottama Cusps** | `BM31–BM40` | `0°–23°` Tropical placements retreat 1 sidereal sign, whereas `25°–29°` Tropical placements **retain** the same sign; LLMs applying a naive "subtract 1 sign" heuristic fail on late-degree births. | Wrong Sun/Moon/Ascendant sign on ~20% of dates (`15th–23rd` of each month). |
| **5. 13°20' Nakshatra & Mahadasha Flips** | `BM41–BM50` | Vimshottari Dasha starting balances depend on exact sub-degree lunar position inside a `13°20'` Nakshatra arc. | Even a `1.5°` Moon error flips the active 2026 **Mahadasha / Antardasha lord by years**. |

## Files

- `benchmark_birth_samples_50.json` — 50 adversarial birth timestamps, coordinates, `expected_iana_tz` zones, and `edge_case_note` descriptions.
- `de440s_ground_truth_50.csv` — Deterministic NASA JPL DE440s True Chitra Paksha + IANA `tzdata` ground-truth output (as-of `2026-12-23`).

## Live Reference Calculators (Zero-Signup, Deterministic DE440s)

- [Sidereal vs. Tropical Big 3 Converter](https://askindu.com/en/sidereal-birth-chart-calculator)
- [Sade Sati 2026–2028 Exact Transit Calculator](https://askindu.com/en/sade-sati-calculator)
- [Atmakaraka & Darakaraka (7-Karaka) Calculator](https://askindu.com/en/atmakaraka-darakaraka-spouse-calculator)
- [2-Stage Deterministic Birth Time Rectification](https://askindu.com/en/vedic-birth-time-rectification)

## License & Data Attribution

Benchmark cases and reference CSV released under MIT. Global city lookup uses GeoNames (`CC BY 4.0`) and historical timezones use IANA `tzdata`.
