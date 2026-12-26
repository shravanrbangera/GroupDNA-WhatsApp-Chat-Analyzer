# GroupDNA – Your WhatsApp Group, Decoded
## Project Documentation & Audit Report

> **Verification Status:** This document has been updated following a full audit of all **17 execution screenshots** in `screenshots/` (**16 unique**, **1 exact duplicate**). Every quantitative metric, matrix value, active-hour count, silent streak, and archetype score listed below was transcribed directly from those outputs and mathematically cross-checked.  
> **Still Pending:** `GroupDNA_Shravan.ipynb` and `hostel_bois.txt` are not yet in the local workspace, so code-level static inspection (line-by-line parser review, exact word lists, exact archetype formulas/thresholds, and full-notebook import verification) remains pending.

---

## 1. Introduction

**GroupDNA – Your WhatsApp Group, Decoded** is a console-based Python analytical tool designed to examine exported WhatsApp group chat logs and uncover communication patterns among participants. Developed as an academic minor project, it relies strictly on core **Python**, the standard-library **`datetime`** module, and **NumPy** to process raw chat text, build a `(6, 24)` activity matrix, compute temporal and response statistics, detect silent streaks, and assign descriptive personality archetypes to group members.

The project is demonstrated on the sample dataset **`hostel_bois.txt`** (`3,178` lines, `3,174` parsed messages, `4` system messages) spanning **`60` days** (`01 April 2024 – 30 May 2024`) with six participants: **Rahul**, **Priya**, **Karan**, **Neha**, **Aman**, and **Vikas**.

---

## 2. Problem Statement

WhatsApp exports group conversations as plain text logs containing chronological lines of timestamps, sender identifiers, and free-form messages. Inspecting thousands of lines manually is slow and error-prone, making it difficult to identify dominant contributors, peak messaging hours, recurring vocabulary, response habits, extended silent periods, or distinct communication roles.

GroupDNA addresses this by converting raw exported WhatsApp `.txt` logs into a concise, transparent, 9-section console report without relying on heavyweight data-science or visualization frameworks.

---

## 3. Objectives

1. Ingest and parse an exported WhatsApp conversation file (`hostel_bois.txt`) into structured message dictionaries without external parsing libraries or regular expressions.
2. Measure individual message counts, contribution percentages, average words per text message, media shared, and deleted messages.
3. Analyse daily and hourly (`00:00–23:59`) group activity distributions, including busiest/least active days and peak hour.
4. Identify the Top 10 most frequently used words and total unique vocabulary size.
5. Construct a `(6, 24)` participant-by-hour activity matrix and console heatmap using **NumPy**.
6. Compute average response time in minutes for each participant.
7. Detect active days, inactive days, inactive-day percentages, and longest silent streaks.
8. Compute 9 behavioural personality metrics per participant and assign descriptive personality archetypes with percentage scores.
9. Consolidate all findings into a structured 9-section console report suitable for academic evaluation.

---

## 4. Scope of the Project

### In Scope
- Parsing exported WhatsApp group chat text files compatible with the notebook's parser (`hostel_bois.txt`).
- Console-based participant, temporal, lexical, matrix, response, silence, and personality analytics.
- `(6, 24)` NumPy activity matrix and text-based console heatmap rendering.
- Rule-based personality archetype assignment for all six participants.
- Execution in Google Colab and (with a minor file-path update) local Jupyter environments.

### Out of Scope
- Web applications, mobile apps, or graphical desktop interfaces.
- Graphical plotting libraries (**Matplotlib**, **Seaborn**, **Plotly**).
- **Pandas**, regular expressions (`re`), and `collections.Counter`.
- Real-time WhatsApp API integration or scraping live chats.
- Psychological or clinical profiling (archetypes are heuristic chat summaries).
- Processing or publishing private personal WhatsApp conversations.

---

## 5. Technologies Used

| Component | Technology | Version / Status | Purpose |
| :--- | :--- | :--- | :--- |
| Programming Language | Python 3 | Colab runtime | Core logic, file I/O, parsing, console reporting |
| Numerical Library | NumPy | `2.4.6` *(verified in `imports.png`)* | `(6, 24)` activity matrix and numerical calculations |
| Standard Library | `datetime` (`datetime`, `timedelta`) | Python stdlib *(verified in `imports.png`)* | Timestamp representation, date spans, response times, silence streaks |
| Notebook Environment | Google Colab / Jupyter | Executed on Colab | Interactive cell execution and console reporting |
| Dataset Format | Plain Text (`.txt`, UTF-8) | `hostel_bois.txt` | Exported WhatsApp group chat log |
| Documentation | Markdown | `README.md`, `docs/project_documentation.md` | Academic and GitHub repository documentation |

> **Restricted Libraries:** No Pandas, Matplotlib, Seaborn, Plotly, `re`, or `collections.Counter` appear in `screenshots/imports.png`. A full-notebook import audit will be completed once `GroupDNA_Shravan.ipynb` is added locally.

---

## 6. System Requirements

### Software Requirements
- **Python:** Version 3.x (Google Colab runtime or local Python 3 installation)
- **External Package:** `numpy` (listed in `requirements.txt`; tested on `2.4.6`)
- **Environment:** Google Colab (recommended) or local Jupyter Notebook / JupyterLab / VS Code
- **Browser (for Colab):** Any modern web browser (Chrome, Edge, Firefox)

### Hardware Requirements
- Standard personal computer capable of running a browser (for Google Colab) or a lightweight local Python 3 environment.
- Minimal memory and storage footprint (suitable for small-to-medium `.txt` exports).

---

## 7. Methodology

1. **Initialization (Feature 1):** Import `numpy` and `datetime` / `timedelta`, and confirm runtime readiness.
2. **Dataset Loading (Feature 2):** Read `/content/hostel_bois.txt` using UTF-8 encoding and split into `3,178` raw lines.
3. **Structured Message Parsing:** Parse each line into a dictionary of the form `{'datetime': datetime(...), 'sender': '...', 'message': '...'}` while separating system messages (`4`) and invalid lines (`0`).
4. **Descriptive & Temporal Analytics:** Compute per-participant totals, contribution %, average word counts (excluding media & deleted messages), media/deleted counts, daily totals, 24-hour distribution, and top 10 words.
5. **NumPy Matrix & Heatmap Modelling:** Populate a `(6, 24)` integer matrix (`rows = participants`, `cols = hours 00–23`) and map values to console intensity glyphs (`No activity`, `Low`, `Medium`, `High`).
6. **Response & Silence Analysis:** Compute per-participant average response time (minutes), active/inactive day counts over the `60`-day span, inactive-day %, and longest silent streak.
7. **Personality Profiling & Classification:** Calculate 9 behavioural metrics per participant (including night activity in window `23:00–04:59`) and classify each member into one of six personality archetypes with a percentage score.
8. **Consolidated Reporting & Verification:** Print all 9 analytical sections under the unified GroupDNA header and cross-check metrics across sections.

---

## 8. System Workflow

```mermaid
flowchart TD
    A["Exported Chat File (hostel_bois.txt)"] --> B["Feature 1: Import numpy & datetime"]
    B --> C["Feature 2: Load UTF-8 Chat (3,178 lines)"]
    C --> D["Message Parser (3,174 msgs, 4 system, 0 invalid)"]
    D --> E["Participant Analysis"]
    D --> F["Daily & Hourly Activity (00-23)"]
    D --> G["Popular Words (Top 10, 538 unique)"]
    D --> H["NumPy Activity Matrix (6, 24) & Heatmap"]
    D --> I["Average Response Time (minutes)"]
    D --> J["Silence Analysis (60 days)"]
    E --> K["9 Personality Metrics"]
    F --> K
    J --> K
    K --> L["Personality Archetype Report"]
    E --> M["Consolidated 9-Section Final Report"]
    F --> M
    G --> M
    H --> M
    I --> M
    J --> M
    L --> M
```

---

## 9. Feature Implementation

Status reflects evidence verified from the execution screenshots in `screenshots/`:

| # | Module / Output | Verified Behaviour from Screenshots | Screenshot Evidence | Code Audit |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Feature 1: Imports | Imports `numpy` (`2.4.6`) and `datetime`, `timedelta` | `imports.png` | Pending `.ipynb` |
| 2 | Feature 2: Dataset Loader | Loads `/content/hostel_bois.txt` (UTF-8), `3,178` lines | `dataset_overview.png` | Pending `.ipynb` |
| 3 | Message Parser | `3,174` parsed dicts, `4` system, `0` invalid lines | `message_parser.png` | Pending `.ipynb` |
| 4 | Participant Analysis | Counts, %, avg. words, media, deleted, most/least active | `participant_analysis.png` | Pending `.ipynb` |
| 5 | Hourly & Daily Activity | 24 hourly buckets (`00–23`), busiest/least active day, busiest hour | `hourly_activity_analysis.png` | Pending `.ipynb` |
| 6 | Popular Words | Top 10 words with counts + `538` total unique words | `popular_words.png` | Pending `.ipynb` |
| 7 | NumPy Activity Matrix | `(6, 24)` array summing to `3,174` | `numpy_activity_matrix.png` | Pending `.ipynb` |
| 8 | Console Activity Heatmap | Text-based intensity grid with legend across hours `00–23` | `activity_heatmap.png` | Pending `.ipynb` |
| 9 | Average Response Time | Per-participant mean response time in minutes | `response_analysis (1).png` | Pending `.ipynb` |
| 10 | Silence Analysis | Active days, inactive days, longest silent streak (60 days) | `silence_analysis.png` | Pending `.ipynb` |
| 11 | Personality Metrics | 9 metrics calculated for all 6 participants | `personality_metrics1.png`, `personality_metrics2.png` | Pending `.ipynb` |
| 12 | Personality Report | Archetype name + percentage score for all 6 participants | `personality_report.png` | Pending `.ipynb` |
| 13 | Consolidated Final Report | Unified 9-section report matching all standalone outputs | `final_report_1.png`, `final_report_2.png`, `final_report_3.png` | Pending `.ipynb` |

---

## 10. Analysis and Results

### 10.1 Dataset Overview
- **Dataset:** `hostel_bois.txt` (Hinglish/English sample hostel group chat)
- **Total Lines:** `3,178`
- **Total Parsed Messages:** `3,174`
- **System Messages:** `4`
- **Invalid Lines:** `0`
- **Analysis Period:** `01 April 2024 – 30 May 2024` (**`60` days**: 30 in April + 30 in May)
- **Total Participants:** `6` (Rahul, Priya, Karan, Neha, Aman, Vikas)
- **First Parsed Messages (sample from `message_parser.png`):**
  - `2024-04-01 01:17` — Rahul: `'scene fix'`
  - `2024-04-01 01:17` — Rahul: `'haan'`
  - `2024-04-01 01:18` — Rahul: `'kya scene'`
  - `2024-04-01 02:13` — Rahul: `'abhi free hai?'`
  - `2024-04-01 02:13` — Rahul: `'abey'`

### 10.2 Participant Statistics

| Participant | Total Messages | Contribution | Text Messages (`Total - Media - Del`) | Avg. Words* | Media Shared | Deleted | Active Hours | Avg. Response Time |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Rahul** | 953 | 30.03% | 940 | 2.55 | 7 | 6 | 24 | 34.95 min |
| **Priya** | 718 | 22.62% | 712 | 5.00 | 4 | 2 | 18 | 41.99 min |
| **Karan** | 354 | 11.15% | 345 | 57.05 | 7 | 2 | 17 | 36.62 min |
| **Neha** | 635 | 20.01% | 624 | 5.32 | 8 | 3 | 19 | 39.45 min |
| **Aman** | 490 | 15.44% | 484 | 5.02 | 4 | 2 | 14 | 55.36 min |
| **Vikas** | 24 | 0.76% | 22 | 1.82 | 2 | 0 | 15 | 46.30 min |
| **Total** | **3,174** | **100.01%\*\*** | **3,127** | — | **32** | **15** | — | — |

*\*Media-omitted and deleted messages are excluded from text-based metrics.*  
*\*\*Rounding residual of `+0.01%` across 6 values rounded to 2 decimal places.*

### 10.3 Daily and Hourly Activity
- **Busiest Day:** `04-05-2024` (`76` messages)
- **Least Active Day:** `23-04-2024` (`37` messages)
- **Busiest Hour:** `18:00` (`248` messages)
- **Quietest Hour:** `05:00` (`29` messages)

| Hour | Msgs | Hour | Msgs | Hour | Msgs | Hour | Msgs |
| :---: | ---: | :---: | ---: | :---: | ---: | :---: | ---: |
| `00:00` | 57 | `06:00` | 33 | `12:00` | 193 | `18:00` | **248** |
| `01:00` | 82 | `07:00` | 55 | `13:00` | 159 | `19:00` | 228 |
| `02:00` | 83 | `08:00` | 122 | `14:00` | 162 | `20:00` | 166 |
| `03:00` | 77 | `09:00` | 151 | `15:00` | 131 | `21:00` | 177 |
| `04:00` | 110 | `10:00` | 160 | `16:00` | 189 | `22:00` | 116 |
| `05:00` | **29** | `11:00` | 114 | `17:00` | 173 | `23:00` | 159 |

*(Column sum = `3,174` messages.)*

### 10.4 Top 10 Popular Words (`538` Total Unique Words)

| Rank | Word | Count | Rank | Word | Count |
| :---: | :--- | ---: | :---: | :--- | ---: |
| 01 | `how` | 321 | 06 | `just` | 208 |
| 02 | `guys` | 318 | 07 | `everyone` | 203 |
| 03 | `today` | 292 | 08 | `which` | 202 |
| 04 | `about` | 274 | 09 | `telling` | 179 |
| 05 | `hai` | 268 | 10 | `up` | 172 |

### 10.5 NumPy Activity Matrix `(6, 24)` Summary
- Row sums exactly match individual message counts: `[953, 718, 354, 635, 490, 24]`.
- Column sums exactly match the 24 hourly totals in Section 10.3.
- Non-zero entries per row exactly match reported active hours: `[24, 18, 17, 19, 14, 15]`.
- Total matrix sum equals `3,174`.

### 10.6 Silence Analysis (`60` Days)

| Participant | Active Days | Inactive Days | Inactive % | Longest Silent Streak |
| :--- | ---: | ---: | ---: | ---: |
| Rahul | 60 | 0 | 0.00% | 0 days |
| Priya | 60 | 0 | 0.00% | 0 days |
| Karan | 60 | 0 | 0.00% | 0 days |
| Neha | 60 | 0 | 0.00% | 0 days |
| Aman | 60 | 0 | 0.00% | 0 days |
| Vikas | 16 | 44 | 73.33% | 11 days |

---

## 11. Personality Archetype Logic & Metrics

### 11.1 Complete Personality Metrics Matrix

| Metric | Rahul | Priya | Karan | Neha | Aman | Vikas |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `average_words` | 2.55 | 5.00 | **57.05** | 5.32 | 5.02 | 1.82 |
| `night_percentage` (`23:00–04:59`) | 13.51% | 1.26% | 2.03% | 4.81% | **80.37%** | 9.09% |
| `uppercase_percentage` | 0.00% | 0.00% | 0.00% | **63.30%** | 0.00% | 0.00% |
| `question_percentage` | 3.83% | **29.49%** | 0.00% | 6.25% | 6.61% | 0.00% |
| `exclamation_count` | 0 | 0 | 0 | **32** | 0 | 0 |
| `caring_count` | 0 | **579** | 29 | 23 | 99 | 0 |
| `funny_count` | **30** | 0 | 0 | 0 | 0 | 4 |
| `silent_percentage` | 0.00% | 0.00% | 0.00% | 0.00% | 0.00% | **73.33%** |
| `average_burst` | 4.81 | 2.68 | 2.12 | 2.91 | **5.19** | 2.00 |

### 11.2 Assigned Archetypes & Scores

| Participant | Assigned Archetype | Reported Score | Observed Signal Alignment | Exact Formula Status |
| :--- | :--- | ---: | :--- | :--- |
| **Rahul** | **Spammer** | `100.00%` | Highest message count (`953`), short avg. words (`2.55`), burst `4.81` | Likely capped heuristic — verify in `.ipynb` |
| **Priya** | **Group Mom** | `100.00%` | Highest `caring_count` (`579`) and `question_percentage` (`29.49%`) | Likely capped heuristic — verify in `.ipynb` |
| **Karan** | **Storyteller** | `100.00%` | Extreme `average_words` (`57.05`) | Likely capped heuristic — verify in `.ipynb` |
| **Neha** | **Drama Queen** | `63.30%` | Score **exactly equals** `uppercase_percentage` (`63.30%`) | Verified match to metric |
| **Aman** | **Night Owl** | `80.37%` | Score **exactly equals** `night_percentage` (`80.37%`) | Verified match to metric |
| **Vikas** | **Ghost** | `73.33%` | Score **exactly equals** `silent_percentage` (`44/60 = 73.33%`) | Verified match to metric |

### 11.3 Denominator & Night-Window Verification
Cross-checking the NumPy matrix against `night_percentage` mathematically confirms two subtle implementation details:
- **Night window is `23:00–04:59`** (`hour >= 23 or hour < 5`), **not** `00:00–04:59`.
- **Denominator is text messages only** (`Total - Media - Deleted`), confirmed by `Priya` (`9/712 = 1.26%`), `Neha` (`30/624 = 4.81%`), `Vikas` (`2/22 = 9.09%`), and `Aman` (`389/484 = 80.37%`; raw total `23–04` = `391`, meaning 2 night-time media/deleted messages were excluded). The same `text_msgs` denominator matches `Neha`'s `question_percentage` (`39/624 = 6.25%`) and `uppercase_percentage` (`395/624 = 63.30%`), `Priya`'s `question_percentage` (`210/712 = 29.49%`), `Rahul`'s `question_percentage` (`36/940 = 3.83%`), and `Aman`'s `question_percentage` (`32/484 = 6.61%`).

> Exact keyword lists (`caring_words`, `funny_words`), Spammer/Group Mom/Storyteller formulas, priority order, and tie-breaking conditions cannot be confirmed until `GroupDNA_Shravan.ipynb` is inspected locally.

---

## 12. Testing, Validation, and Audit Findings

### 12.1 Mathematical Consistency Checks (Completed via Screenshots)

| # | Check | Result | Status |
| :--- | :--- | :--- | :---: |
| 1 | Line accounting (`parsed + system + invalid`) | `3,174 + 4 + 0 = 3,178` total lines | **Pass** |
| 2 | Analysis date span | `01 Apr 2024 – 30 May 2024` = `30 + 30 = 60` days | **Pass** |
| 3 | Sum of participant message counts | `953 + 718 + 354 + 635 + 490 + 24 = 3,174` | **Pass** |
| 4 | Sum of contribution percentages | `30.03 + 22.62 + 11.15 + 20.01 + 15.44 + 0.76 = 100.01%` (rounding) | **Pass** |
| 5 | NumPy matrix shape & sum | `(6, 24)`, total sum = `3,174` | **Pass** |
| 6 | Matrix row sums vs participant totals | `[953, 718, 354, 635, 490, 24]` exact match | **Pass** |
| 7 | Matrix column sums vs hourly totals | All 24 hourly counts match exactly | **Pass** |
| 8 | Matrix non-zero counts vs active hours | `[24, 18, 17, 19, 14, 15]` exact match | **Pass** |
| 9 | Silent day percentage (Vikas) | `44 / 60 = 73.33%` | **Pass** |
| 10 | Standalone outputs vs Final Report | All counts, times, words, and scores match identically | **Pass** |
| 11 | Expected personality archetypes | All 6 participants match expected archetypes | **Pass** |
| 12 | Full `.ipynb` static code & import audit | Notebook not yet present in workspace | **Pending** |
| 13 | Validation screenshot (`validation.png`) | File not yet added to `screenshots/` | **Pending** |

### 12.2 Audit Findings & Action Items

| Severity | Finding | Evidence | Recommended Fix |
| :---: | :--- | :--- | :--- |
| **High** | Missing source notebook & dataset | Neither `GroupDNA_Shravan.ipynb` nor `hostel_bois.txt` is in `GroupDNA/` | Download both from Google Colab and copy into `GroupDNA/` for full code audit & submission |
| **Medium** | Duplicate screenshot | `response_analysis (2).png` is byte-for-byte identical to `activity_heatmap.png` (SHA-256 `32D0CAF1216F756C`, `21,256` bytes) | Delete `response_analysis (2).png` and rename `response_analysis (1).png` → `response_analysis.png` |
| **Medium** | Missing `validation.png` | Expected validation output screenshot is absent | Add screenshot of final validation cell output |
| **Medium** | Hardcoded Colab path | `file_path = "/content/hostel_bois.txt"` (`dataset_overview.png`) | Use a relative path (`"hostel_bois.txt"`) or environment-aware fallback for local Jupyter runs |
| **Low** | Heatmap legend glyph glitch | First legend entry (`= No activity`) renders as an overlapped/dotted glyph in Colab (`activity_heatmap.png`), while the grid itself uses `.` | Replace with plain ASCII `.` (or consistent printable characters) |
| **Low** | Minor `average_burst` anomaly to review | Aman has higher `average_burst` (`5.19`) than Rahul (`4.81`), yet Rahul scores `100.00%` Spammer and Aman is `80.37%` Night Owl | Verify the Spammer scoring rule & archetype priority order in `.ipynb` so you can explain it during viva |
| **Low** | No stopword filtering | Top 10 words include `how`, `about`, `hai`, `just`, `which`, `up` | Document as limitation; add optional English/Hinglish stopword list as future work |
| **Low** | Minor formatting inconsistencies | Priya's avg. words: `5.0` vs `5.00`; contribution: `30.03 %` vs `30.03%`; Final Report Section 8 omits `longest_silent_streak` & day counts | Standardize format strings (`.2f`, no space before `%`) and add streak summary to Final Report Section 8 |
| **Low** | Score capping / ambiguity | Rahul, Priya, and Karan all display `100.00%` while the other three display raw percentages | Document exact normalization/cap logic in notebook & viva notes |

---

## 13. Limitations

- **Format dependency:** Parsing without regular expressions can be sensitive to WhatsApp timestamp variations across Android/iOS and 12-hour/24-hour locales.
- **Hardcoded Colab path:** `/content/hostel_bois.txt` does not run locally without modification.
- **No stopword filtering:** Common English and Hinglish filler words appear in the Top 10 popular word list.
- **Console-only presentation:** Text heatmaps depend on monospace font rendering (e.g., the `No activity` legend glyph glitch observed in Colab).
- **Heuristic archetypes & score capping:** Capped `100.00%` scores mask relative strength differences among top-scoring archetypes, and rules are heuristic rather than psychological assessments.
- **Pending code-level audit:** Parser edge cases (multiline messages, duplicate/unused code, execution order, exact keyword lists, and banned-library check across all cells) remain pending until `GroupDNA_Shravan.ipynb` is placed locally.

---

## 14. Future Enhancements

- Make dataset loading path-portable across Google Colab and local Jupyter.
- Add configurable English and Hinglish stopword filtering for cleaner word rankings.
- Fix heatmap legend rendering using strictly ASCII characters for cross-platform clarity.
- Include active days, inactive days, and longest silent streak directly inside Final Report Section 8.
- Standardize decimal precision and percentage spacing across all console outputs.
- Support multiple WhatsApp export formats (Android/iOS, 12-hour/24-hour).
- Add automated regression tests covering multiline messages, system notices, and malformed lines.
- Offer optional CSV/JSON export for downstream reporting.

---

## 15. Conclusion

**GroupDNA – Your WhatsApp Group, Decoded** demonstrates clean, transparent, dependency-light data analytics on unstructured chat logs using only core **Python**, **`datetime`**, and **NumPy** (`2.4.6`). The audit across all 16 unique execution screenshots confirms **100% mathematical consistency** across dataset line counts (`3,178`), parsed messages (`3,174`), participant contributions, hourly activity (`24` bins), the `(6, 24)` NumPy activity matrix, response times, `60`-day silence statistics, 9 personality metrics, and all six expected personality archetype assignments.

Once `GroupDNA_Shravan.ipynb`, `hostel_bois.txt`, and `validation.png` are added locally—and the duplicate screenshot (`response_analysis (2).png`) is cleaned up—the project will be ready for final code-level auditing, academic submission, and public GitHub publication.
