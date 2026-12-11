# 🏥 Sunrise 48-Hour AI Challenge (`sunrise-48-hour-ai-challenge`)

An evidence-based operational audit evaluating where Generative AI adds value—and where it introduces clinical, operational, or financial risk—at **Sunrise Multispeciality Hospital** (a 250-bed private hospital in Ludhiana, Punjab). Prepared as a 48-hour Management Trainee assessment for CEO **Dr. Kavita Bedi**.

**Author:** Lakshay dureja (MBA Healthcare Management, Chitkara Business School)  
**Assessment:** Prompt Engineering, AI & ML in Healthcare — Assessment 1

---

## 🎯 Objective & Methodology

Rather than treating AI outputs at face value, every prompt across four hospital use cases was systematically tested, audited against ground-truth data, and refined using structured prompt engineering techniques:

1. **Baseline Testing:** Running ungrounded or zero-shot prompts to observe raw model behavior, hallucinations, and failure modes.
2. **Verification & Error Catching:** Cross-checking citations on PubMed/Google Scholar, auditing clinical safety/cultural fit, testing edge-case complaint classification, and verifying unit economics independently in Google Sheets.
3. **Iterative Prompt Engineering:** Applying **R-T-C-F-C** (Role, Task, Context, Format, Constraints), **Few-Shot calibration**, and **Chain-of-Thought** numerical verification to eliminate errors.

---

## 📋 Summary of the 4 Missions

| Mission | Hospital Scenario | AI Skill Tested | Key Audit Finding |
| :--- | :--- | :--- | :--- |
| **Mission 1: The Trust Test** | Verifying Indian dialysis outcome studies for the Board | Cross-LLM Comparison & Hallucination Audit (ChatGPT, Gemini, Claude) | Ungrounded models fabricate plausible *chimera citations* (real Indian nephrologists + non-existent titles). Live search grounding + PubMed/DOI checks are mandatory. |
| **Mission 2: The Patient Letter** | Bilingual (English & Gurmukhi Punjabi) pre-surgery fasting instructions | Zero-Shot Prompting (`R-T-C-F-C` framework) | Lazy prompts give generic Western advice; `R-T-C-F-C` added local dietary triggers (*chai, lassi, parantha, supari*), BP vs. diabetes medicine rules, and natural Gurmukhi Punjabi. |
| **Mission 3: The Complaint Pile** | Categorizing 10 patient complaints across 5 hospital departments | Zero-Shot vs. Few-Shot Classification | Zero-shot tripped on **Complaint #9** (*"polite receptionist... 7-hour cashless delay"*). Adding 3 edge-case examples boosted accuracy from **80–90% to 100%**. |
| **Mission 4: Dialysis Unit Viability** | Evaluating a 10-machine dialysis unit (₹1.50 Cr CapEx) | Financial Verification & Operational Sensitivity | Verified **546 sessions/month** at 70% occupancy, **₹1.51 lakh/month** operating surplus, **56% break-even occupancy**, and **8.3-year payback**. Verdict: **Go with conditions** (phased machine rollout + scheme tariff cap). |

---

## 📂 Repository Contents

* **`AI_Diary_Sunrise_Hospital.xlsx`** — Complete prompt audit log exported from Google Sheets, documenting every prompt tested, short AI output, errors caught, improved prompts, and 1–5 quality scores across all 4 missions.
* **`CEO_Brief_Dr_Kavita_Bedi.pdf`** — One-page executive memo written in my own words summarizing where AI helped, where it embarrassed us, and the final financial verdict on the dialysis unit.
* **`README.md`** — Project overview, methodology, and mission summary.

---

## 🛡️ Hospital AI Governance Rules Applied

* **Zero Patient Data Exposure:** No real patient names, UHIDs, or identifiable clinical records were entered into any AI tool.
* **Human-in-the-Loop Verification:** Every medical reference, clinical instruction, and financial calculation was independently verified before executive reporting.
