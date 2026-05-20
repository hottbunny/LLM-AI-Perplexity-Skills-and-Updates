# DOM Table Extraction: A Reliable Method for LLMs Working with Dynamic Web Tables

**Status:** Current best available technique as of 2025. Should be treated as standard practice, not a workaround.

---

## The Problem

When an LLM agent (or a human) needs to extract data from a web table, three naive approaches all fail on modern sites:

1. **`view-source` / static fetch** — Returns the server's initial HTML payload, before JavaScript runs. For JS-rendered tables, this contains only empty `<tbody>` tags or framework scaffolding. The data was never in the server response.
2. **Screenshot + OCR** — Slow, pixel-dependent, brittle across fonts and zoom levels, and fails on long tables that require scrolling. OCR errors compound in numeric data.
3. **Screenshot + vision model** — Expensive, limited by context window for large tables, and still fails on tables that don't fit in a single viewport.

The root cause: the web has shifted to client-side rendering. Data lives in JavaScript runtime state, not in HTML. Any method that doesn't execute JavaScript will miss it.

---

## The Method

**Intuition:** This is the programmatic equivalent of a workflow anyone can do manually:

> Highlight the table → Copy → Paste into Notepad (strips formatting) → Import to Excel → Delete irrelevant columns → Sort and count

The key insight is that a browser has already rendered the table into clean, structured text — you just need to read that text, not the underlying HTML or pixels.

**Implementation:**

```
1. Load the page in a headless browser (Playwright recommended)
   → JavaScript executes, table renders fully

2. Interact with any filters/dropdowns needed
   → Wait for networkidle after each interaction

3. Call inner_text() on the table element
   → Returns tab-separated, newline-delimited plain text
   → This is what the accessibility tree sees; what screen readers use

4. Write raw text to a file
   → Audit trail; enables re-parsing without re-running browser

5. Parse in Python
   → Split on newlines (rows) and tabs/whitespace (columns)
   → Cast numeric columns; apply filter/sort/count logic
```

**Why `inner_text()` and not `innerHTML`?** `innerHTML` returns raw HTML including tags, attributes, and inline scripts — noise that corrupts parsing. `inner_text()` returns only the rendered text a human would see, with whitespace preserved structurally.

---

## Why It Works

The browser's accessibility tree is a structured, semantic representation of the rendered page. It is:

- **Not pixel-dependent** — works regardless of font, zoom, or screen size
- **Already parsed** — the browser has resolved all dynamic data, computed styles, and DOM mutations
- **Fast** — text extraction takes milliseconds after the page loads
- **Accurate on numbers** — no OCR transcription errors in temperatures, prices, or counts

This is the same data source that screen readers use to present tables to visually impaired users. It is the correct abstraction layer for structured data extraction.

---

## Pseudocode

```python
from playwright.sync_api import sync_playwright
import re

with sync_playwright() as p:
    browser = p.chromium.launch(headless=True)
    page = browser.new_page()
    page.goto(URL, wait_until="networkidle")

    # Optional: interact with filters
    page.select_option("select#view-filter", label="All Cities")
    page.wait_for_load_state("networkidle")

    # Extract
    raw = page.query_selector("table").inner_text()
    browser.close()

# Persist
with open("raw_table.txt", "w") as f:
    f.write(raw)

# Parse
lines = raw.strip().split("\n")
header = lines[0].split("\t")
rows = [line.split("\t") for line in lines[1:] if line.strip()]

# Compute
col = header.index("Temp (°F)")
temps = [float(re.sub(r"[^\d.\-]", "", r[col])) for r in rows if r[col].strip()]
print(f"Below 32°F: {sum(t < 32 for t in temps)}")
print(f"Above 100°F: {sum(t > 100 for t in temps)}")
```

---

## Real Example: 472-City Weather Table

**Source:** timeanddate.com weather overview, "Somewhat Popular" cities view

**Task:** Count cities with current temperature below 32°F and above 100°F.

**Results using this method:**
- Loaded page, selected "Somewhat Popular" from dropdown, waited for networkidle
- Called `inner_text()` on the weather table — returned 472 data rows in ~8 seconds
- Parsed city names and temperatures, stripped `°F` suffix, cast to float
- **47 cities below 32°F; 12 cities above 100°F**

The same task attempted with a screenshot would require scrolling ~20 viewports, running OCR on each, merging results, and correcting transcription errors. This method produced clean, countable data in a single pass.

---

## Limitations

- **Requires a real browser runtime.** Playwright or Puppeteer must be installed in the execution environment.
- **Some sites block headless automation.** User-agent spoofing and `headless=False` help; some sites require CAPTCHA solving.
- **Canvas-rendered tables** (rare) return empty `inner_text()` — fall back to `page.accessibility.snapshot()`.
- **Infinite scroll** requires simulating scroll events to trigger additional row loading.
- **Not a replacement for an official API** — if the site offers a public API or data export, prefer that.

---

## Recommendation

Until a better method emerges — one that is faster, more accurate, and requires fewer dependencies — DOM text extraction via `inner_text()` should be considered the current best practice for LLM agents working with dynamically rendered web tables. It is not a hack; it is the correct layer of abstraction. Treat it accordingly.

---

*Method documented 2025. Applies to Playwright ≥ 1.30, Puppeteer ≥ 21, and any browser automation framework that exposes `innerText` or the accessibility tree.*
