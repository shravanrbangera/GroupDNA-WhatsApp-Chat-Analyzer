# GroupDNA – Your WhatsApp Group, Decoded

> A console-based WhatsApp Chat Analyzer built with **Python** and **NumPy** to decode messaging patterns, hourly/daily activity, popular words, response behaviour, silent streaks, and participant personality archetypes from exported WhatsApp group conversations.

---

## Project Overview

**GroupDNA** transforms raw exported WhatsApp chat text files into structured, readable analytical summaries directly in the console. Designed as an academic Python minor project, it intentionally avoids heavyweight data-science and plotting frameworks (such as Pandas, Matplotlib, Seaborn, and Plotly) as well as regular expressions (`re`) and `collections.Counter`, demonstrating foundational data parsing, numerical computation, and matrix-based analysis using core Python, `datetime`, and NumPy.

The project is demonstrated on the sample dataset **`hostel_bois.txt`** (**3,178 lines**, **3,174 parsed messages**, **4 system messages**, **60 days**: `01 April 2024 – 30 May 2024`) featuring six participants: **Rahul**, **Priya**, **Karan**, **Neha**, **Aman**, and **Vikas**.

---

## Problem Statement

WhatsApp group conversations generate thousands of unstructured text lines containing timestamps, sender names, and messages. Manually reading through exported chat logs makes it difficult to answer key analytical questions:

- Who contributes the most (and least) to the conversation?
- Which days and hours see the highest group activity?
- What words appear most frequently in the chat?
- How quickly do participants typically respond to messages?
- When does a participant go silent, and for how long?
- What distinct communication roles emerge among group members?

GroupDNA addresses this problem by parsing exported WhatsApp logs and producing a consolidated console report using lightweight, transparent Python and NumPy logic.

---

## Objectives

1. Parse exported WhatsApp chat `.txt` files into structured message records (`datetime`, `sender`, `message`) without external parsing libraries or regular expressions.
2. Quantify individual message counts, contribution percentages, average word counts, media shared, and deleted messages.
3. Analyse temporal engagement across daily and 24-hour intervals (busiest/least active days and peak hour).
4. Identify the top 10 most frequently used words and total unique vocabulary size.
5. Build a `(6, 24)` participant-by-hour activity matrix and console heatmap using **NumPy**.
6. Measure average response time per participant in minutes.
7. Detect active days, inactive days, inactive-day percentages, and longest silent streaks.
8. Compute 9 behavioural personality metrics per participant and assign one of six **personality archetypes** with percentage scores.
9. Present all insights in a 9-section consolidated console report.

---

## Features

- **Feature 1 — Initialization & Imports:** Imports `numpy` (verified `2.4.6` in Colab) and Python's `datetime`, `timedelta`.
- **Feature 2 — Dataset Loader:** Reads UTF-8 exported WhatsApp chat logs (`hostel_bois.txt`, 3,178 lines).
- **Message Parser:** Separates user messages (3,174), system messages (4), and invalid lines (0) into structured dictionaries (`datetime`, `sender`, `message`).
- **Participant Analysis:** Reports total messages, contribution %, average words (excluding media/deleted messages), media shared, deleted messages, most active participant, and least active participant.
- **Daily & Hourly Activity Analysis:** Prints full 24-hour message distribution (`00:00–23:59`), busiest day, least active day, and busiest hour.
- **Popular Words Analysis:** Lists the Top 10 most frequently used words and total unique word count (`538`).
- **NumPy Activity Matrix & Console Heatmap:** Stores hourly counts per participant in a `(6, 24)` NumPy array (`sum = 3,174`) and renders a text-based intensity heatmap with legend.
- **Average Response Time:** Calculates average response time in minutes for each participant.
- **Participant Silence Analysis:** Reports active days, inactive days, inactive-day %, and longest silent streak across the 60-day analysis window.
- **Personality Metrics (9 Signals):** Computes `average_words`, `night_percentage`, `uppercase_percentage`, `question_percentage`, `exclamation_count`, `caring_count`, `funny_count`, `silent_percentage`, and `average_burst`.
- **Personality Archetype Assignment:** Classifies each member into a group persona with a percentage score.
- **Consolidated 9-Section Final Report:** Combines all results under the *GROUPDNA — YOUR WHATSAPP GROUP, DECODED* banner.

---

## Technologies Used

| Category | Technology | Verified Version / Notes |
| :--- | :--- | :--- |
| Programming Language | Python 3 | Core logic, file I/O, parsing, reporting |
| Numerical Computing | NumPy | `2.4.6` (verified in `screenshots/imports.png`) |
| Standard Library | `datetime` (`datetime`, `timedelta`) | Verified in `screenshots/imports.png` |
| Execution Environment | Google Colab / Jupyter Notebook | Executed on Colab (`/content/hostel_bois.txt`) |
| Input Format | Exported WhatsApp Chat (`.txt`, UTF-8) | `hostel_bois.txt` |
| Output Format | Console-based text reports & heatmap | 9-section consolidated summary |

> **Design Constraint:** This project intentionally excludes **Pandas**, **Matplotlib**, **Seaborn**, **Plotly**, `re` (regular expressions), and `collections.Counter` *(verified in the Feature 1 imports screenshot; full source-file check pending local copy of `GroupDNA_Shravan.ipynb`)*.

---

## Project Structure

```text
GroupDNA/
│
├── GroupDNA_Shravan.ipynb              # Main Colab notebook (add locally)
├── hostel_bois.txt                     # Sample WhatsApp dataset (add locally)
├── README.md                           # Project overview & verified results
├── requirements.txt                    # Python dependency (numpy)
├── .gitignore                          # Git ignore rules & privacy notice
│
├── docs/
│   └── project_documentation.md        # 15-section documentation & audit report
│
└── screenshots/                        # Actual Google Colab output screenshots (17 files)
    ├── imports.png
    ├── dataset_overview.png
    ├── message_parser.png
    ├── participant_analysis.png
    ├── hourly_activity_analysis.png
    ├── popular_words.png
    ├── numpy_activity_matrix.png
    ├── activity_heatmap.png
    ├── response_analysis (1).png
    ├── response_analysis (2).png       # NOTE: exact duplicate of activity_heatmap.png
    ├── silence_analysis.png
    ├── personality_metrics1.png
    ├── personality_metrics2.png
    ├── personality_report.png
    ├── final_report_1.png
    ├── final_report_2.png
    └── final_report_3.png
```

> **Note:** `GroupDNA_Shravan.ipynb`, `hostel_bois.txt`, and `validation.png` are not yet in this folder. See the [audit notes in project_documentation.md](docs/project_documentation.md#12-testing-validation-and-audit-findings) for details, including the duplicate `response_analysis (2).png` screenshot.

---

## How the Project Works

1. **Initialize Libraries:** Imports `numpy` and `datetime` / `timedelta`.
2. **Load Dataset:** Reads `/content/hostel_bois.txt` (in Colab) as UTF-8 text and splits into lines (`3,178`).
3. **Parse Messages:** Extracts `datetime`, `sender`, and `message` into a list of dictionaries while counting system messages (`4`) and invalid lines (`0`).
4. **Aggregate Statistics:** Computes participant counts, contributions, average word counts (excluding media & deleted messages), media/deleted counts, daily/hourly totals, and top 10 words.
5. **Build NumPy Matrix:** Populates a `(6, 24)` NumPy array of participant × hour message counts and renders a console heatmap.
6. **Compute Response & Silence Metrics:** Derives average response time (minutes), active/inactive days over 60 days, and longest silent streak.
7. **Compute Personality Metrics & Assign Archetypes:** Evaluates 9 behavioural signals per participant (including night activity for hours `23:00–04:59`) and assigns each member an archetype and score.
8. **Print Consolidated Report:** Displays all 9 analytical sections together in the console.

---

## Installation Instructions (Local Environment)

1. **Clone the repository** (once published):
   ```bash
   git clone <YOUR_GITHUB_REPO_URL>
   cd GroupDNA-WhatsApp-Chat-Analyzer
   ```

2. **Create and activate a virtual environment** (recommended):
   ```bash
   python -m venv .venv
   # Windows (PowerShell)
   .venv\Scripts\Activate.ps1
   # macOS / Linux
   source .venv/bin/activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Place project files & update the dataset path:**
   Put `GroupDNA_Shravan.ipynb` and `hostel_bois.txt` in the project root directory. In Feature 2 (`dataset_overview.png`), `file_path` is currently hardcoded to `"/content/hostel_bois.txt"` for Google Colab—update it to `"hostel_bois.txt"` when running locally.

5. **Run the notebook:**
   Open `GroupDNA_Shravan.ipynb` in Jupyter Notebook, JupyterLab, or VS Code and run all cells sequentially.

---

## How to Run the Project in Google Colab

1. Open [Google Colab](https://colab.research.google.com/).
2. Select **File → Upload notebook** and upload `GroupDNA_Shravan.ipynb`.
3. Open the **Files** pane (folder icon on the left sidebar).
4. Upload `hostel_bois.txt` to session storage so it sits at `/content/hostel_bois.txt`.
5. Click **Runtime → Run all** to execute all cells in order and inspect the console output.

---

## Verified Analysis Results (`hostel_bois.txt`)

All figures below are transcribed directly from the execution screenshots in `screenshots/` and mathematically cross-checked.

### 1. Dataset Overview

| Metric | Value |
| :--- | :--- |
| Total Dataset Lines | `3,178` |
| Total Parsed Messages | `3,174` |
| System Messages | `4` |
| Invalid Lines | `0` |
| Total Participants | `6` |
| Analysis Period | `01 April 2024 – 30 May 2024` |
| Total Days | `60` |
| Total Unique Words | `538` |
| NumPy Activity Matrix Shape | `(6, 24)` (`sum = 3,174`) |

### 2. Participant Statistics

| Participant | Messages | Contribution | Avg. Words* | Media Shared | Deleted | Active Hours | Avg. Response Time |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Rahul** | 953 | 30.03% | 2.55 | 7 | 6 | 24 | 34.95 min |
| **Priya** | 718 | 22.62% | 5.00 | 4 | 2 | 18 | 41.99 min |
| **Karan** | 354 | 11.15% | 57.05 | 7 | 2 | 17 | 36.62 min |
| **Neha** | 635 | 20.01% | 5.32 | 8 | 3 | 19 | 39.45 min |
| **Aman** | 490 | 15.44% | 5.02 | 4 | 2 | 14 | 55.36 min |
| **Vikas** | 24 | 0.76% | 1.82 | 2 | 0 | 15 | 46.30 min |
| **Total** | **3,174** | **100.01%\*\*** | — | **32** | **15** | — | — |

*\*Average words (and percentage-based personality signals) are computed over text messages excluding media-omitted and deleted messages (`3,127` total).*  
*\*\*Sum exceeds 100.00% by 0.01% due to rounding each participant's percentage to two decimal places.*

- **Most Active Participant:** Rahul (`953` messages, `30.03%`)
- **Least Active Participant:** Vikas (`24` messages, `0.76%`)
- **Busiest Day:** `04-05-2024` (`76` messages)
- **Least Active Day:** `23-04-2024` (`37` messages)
- **Busiest Hour:** `18:00` (`248` messages)

### 3. Top 10 Popular Words

| Rank | Word | Count | Rank | Word | Count |
| :---: | :--- | ---: | :---: | :--- | ---: |
| 1 | `how` | 321 | 6 | `just` | 208 |
| 2 | `guys` | 318 | 7 | `everyone` | 203 |
| 3 | `today` | 292 | 8 | `which` | 202 |
| 4 | `about` | 274 | 9 | `telling` | 179 |
| 5 | `hai` | 268 | 10 | `up` | 172 |

### 4. Silence Analysis (60-Day Period)

| Participant | Active Days | Inactive Days | Inactive % | Longest Silent Streak |
| :--- | ---: | ---: | ---: | ---: |
| Rahul, Priya, Karan, Neha, Aman | 60 | 0 | 0.00% | 0 days |
| **Vikas** | **16** | **44** | **73.33%** | **11 days** |

---

## Personality Archetypes

GroupDNA computes 9 behavioural metrics and assigns each participant one of six descriptive archetypes:

| Participant | Assigned Archetype | Score | Key Defining Signals Observed |
| :--- | :--- | ---: | :--- |
| **Rahul** | **Spammer** | `100.00%` | Highest volume (`953` msgs, `30.03%`), short texts (`2.55` avg. words), `4.81` avg. burst, `30` funny count |
| **Priya** | **Group Mom** | `100.00%` | Highest caring count (`579`) and highest question rate (`29.49%`) |
| **Karan** | **Storyteller** | `100.00%` | Longest messages by far (`57.05` avg. words; over 10× the next highest) |
| **Neha** | **Drama Queen** | `63.30%` | Highest uppercase rate (`63.30%`) and only member with exclamation marks (`32`) |
| **Aman** | **Night Owl** | `80.37%` | `80.37%` of text messages sent during `23:00–04:59` (active in only 14 distinct hours) |
| **Vikas** | **Ghost** | `73.33%` | Lowest volume (`24` msgs, `0.76%`), `44/60` inactive days (`73.33%`), `11`-day silent streak |

> **Audit Note:** Scores for Rahul, Priya, and Karan appear capped at `100.00%`, while Neha (`63.30%`), Aman (`80.37%`), and Vikas (`73.33%`) match `uppercase_percentage`, `night_percentage`, and `silent_percentage` respectively. Exact scoring formulas and tie-breakers should be verified directly in `GroupDNA_Shravan.ipynb`.

---

## Output Screenshots

| Stage | Screenshot |
| :--- | :--- |
| Imports & NumPy Version | ![Imports](screenshots/imports.png) |
| Dataset Overview | ![Dataset Overview](screenshots/dataset_overview.png) |
| Message Parser | ![Message Parser](screenshots/message_parser.png) |
| Participant Analysis | ![Participant Analysis](screenshots/participant_analysis.png) |
| Hourly Activity Analysis | ![Hourly Activity](screenshots/hourly_activity_analysis.png) |
| Popular Words | ![Popular Words](screenshots/popular_words.png) |
| NumPy Activity Matrix | ![NumPy Matrix](screenshots/numpy_activity_matrix.png) |
| Activity Heatmap | ![Activity Heatmap](screenshots/activity_heatmap.png) |
| Average Response Time | ![Response Analysis](screenshots/response_analysis%20(1).png) |
| Silence Analysis | ![Silence Analysis](screenshots/silence_analysis.png) |
| Personality Metrics (Part 1) | ![Personality Metrics 1](screenshots/personality_metrics1.png) |
| Personality Metrics (Part 2) | ![Personality Metrics 2](screenshots/personality_metrics2.png) |
| Personality Report | ![Personality Report](screenshots/personality_report.png) |
| Final Report (Part 1) | ![Final Report 1](screenshots/final_report_1.png) |
| Final Report (Part 2) | ![Final Report 2](screenshots/final_report_2.png) |
| Final Report (Part 3) | ![Final Report 3](screenshots/final_report_3.png) |

---

## Project Constraints

- **Console-only output:** No GUI, web dashboard, or graphical chart library is used.
- **Restricted library stack:** Built solely with core Python, `datetime`, and NumPy (no Pandas, Matplotlib, Seaborn, Plotly, `re`, or `collections.Counter`).
- **Colab-specific dataset path:** Hardcoded `/content/hostel_bois.txt` requires adjustment for local runs.
- **No stopword filtering:** Common English/Hinglish words (`how`, `about`, `hai`, `just`, `which`, `up`) appear in the Top 10 popular words.
- **Input format sensitivity:** Requires WhatsApp `.txt` chat exports matching the parser's timestamp layout.
- **Sample data privacy:** Only synthetic or approved sample datasets (`hostel_bois.txt`) may be published publicly; never upload private WhatsApp chats.
- **Rule-based classification:** Personality archetypes are heuristic chat indicators, not formal psychological assessments.

---

## Future Enhancements

- Use a relative path (`"hostel_bois.txt"`) with Colab auto-detection or fallback so the notebook runs seamlessly locally and on Colab.
- Add English and Hinglish stopword filtering to improve Top 10 popular-word insights.
- Include `longest_silent_streak` and active/inactive day counts in Section 8 of the final consolidated report.
- Standardize decimal and `%` formatting across standalone cells and the final report (e.g., `5.00` vs `5.0`, `30.03%` vs `30.03 %`).
- Replace or fix the heatmap's first legend glyph (`No activity`) with a clean ASCII `.` symbol across all fonts/terminals.
- Add support for Android/iOS and 12-hour/24-hour export formats plus automated unit/validation tests (`validation.png`).
- Support exporting analytical summaries to CSV or JSON in an optional extension.

---

## Conclusion

**GroupDNA – Your WhatsApp Group, Decoded** demonstrates how core Python, `datetime`, and NumPy can decode unstructured exported WhatsApp group chats into rich, mathematically consistent behavioural analytics. Across `3,174` parsed messages spanning `60` days, the project cleanly identifies messaging patterns, peak activity hours, popular vocabulary, a `(6, 24)` NumPy activity matrix and heatmap, response times, silent streaks, and six accurately assigned participant personality archetypes.

---

## Author

- **Name:** `[Your Full Name]`
- **Program / Course:** `[Your Course / Semester / Subject]`
- **Institution:** `[Your College / University Name]`
- **Email:** `[Your Email Address]`
- **GitHub:** `[Your GitHub Profile URL]`
- **LinkedIn:** `[Your LinkedIn Profile URL]`

---

*Privacy Notice: Do not commit private WhatsApp conversations to version control. Ensure `hostel_bois.txt` is approved for public distribution before publishing this repository.*
