# Admin Question Authoring UI Redesign

**Status:** Draft — Full 67-Case Student Parity  
**Scope:** Redesign of the Admin Question Authoring workspace covering all **8 existing question types** (`MCQ`, `MSQ`, `True/False (Binary)`, `Essay`, `Short Answer`, `Fill in the Blank`, `Hotspot`, `Match the Following`) and **all 67 student-view test cases** from `pt-nursing-design-test-cases`, including the core Case Study grouping flow (shared multi-tab Side View / PDF across Q1–Q3 + progressive `NEW` tab unlock).  
**Note:** New question types and the detailed Case Study flow will be discussed in separate PRDs.

---

## 1. Executive Summary & Goals

Health professions faculty (Nursing, Physical Therapy, Medical Assisting, Pharmacy, Medicine) author rich clinical items mirroring modern licensure exams (NCLEX-NGN, NPTE, CMA/RMA).

**Primary Objectives:**
1. **100% Parity with All 67 Student Rendering Test Cases:** Every student-side capability (formulas, clinical symbols, audio/video with play limits + ADA transcripts, 3-subtype FIB: Open Text / Numeric Dosage / Inline Dropdown Cloze, configurable True/False Binary pairs, Match the Following, Lean Clinical RTE vs Plain Text essays with SOAP/SBAR templates, manual/keyword/list-N short answers, circle/polygon/multi-pin/zoomable ADA hotspots, and Exam-Level Reference PDFs) is authorable without cluttering the default view.
2. **Zero-Training Onboarding for ExamSoft Migrants:** Preserve core ExamSoft muscle memory (single-column default, left-hand `Side View / Attachments` dropzone, rich-text + table + equation toolbars for stems and choices, optional internal title).
3. **Zero-Right-Sidebar Workspace + Non-Destructive Side View Collapse:** Free 100% of horizontal width on 13"–14" laptops; allow authors to collapse the Side View (even when populated) to focus on Tagging, Metrics, or Rubrics without losing tabs.
4. **Seamless Case Study Grouping:** Convert any standalone question into a multi-question Case Study (`Q1`, `Q2`, `Q3`…) in 1 click, sharing a persistent Side View (up to 6 tabs) with per-tab progressive unlock (`Visible from Q2 [NEW]`).

---

## 2. Terminology, ExamSoft Strategy & Multi-Tab Limit (With Proof)

### 2.1 ExamSoft "Keep vs. Override" & Cross-Program Copy
* **ExamSoft Check:** ExamSoft calls split-screen files **Attachments** and places **Tables** and **Equations (WIRIS)** inside the rich-text toolbar—it does not use "EHR Tab" or separate "Table" as a top-level attachment type.
* **Cross-Program Copy:** "EHR Tab" is Nursing-specific. Standardized copy across Nursing, PT, and Medical Assisting:
  * Left Panel Title: **`Side View / Attachments`**
  * Rich-Text Entry Action: **`+ Write Reference Note`** (*"Notes, charts, tables, or clinical data"*). Tables, Formulas, and Clinical Symbols live inside the RTE toolbar.
  * **Best Practice for Left Rich-Text Entry:** Never embed a cramped RTE inside the narrow `264px` empty left rail. Clicking `+ Write Reference Note` expands the left pane **in place** to 45% width with a full RTE and auto-focused cursor.

### 2.2 Multi-Tab Side View Limit: **Max 6 Tabs (Clinical Proof)**
* **Limit:** Hard cap of **6 tabs** (`N / 6 tabs` badge; single-row horizontal scroll tablist—never wraps to 2 rows).
* **Proof Question:** Official **NCLEX-NGN** acute-care charts require **6 distinct, non-overlapping tabs**, each carrying a necessary clinical cue:
  1. `History & Physical` *(baseline EF 30%, **Penicillin anaphylaxis**)*
  2. `Nurses' Notes` *(14:00 acute confusion, rigors, crackles)*
  3. `Vital Signs` *(BP 132/78 → 86/52, HR 88 → 124, Temp 39.1°C)*
  4. `Lab Results` *(WBC 18.6, Lactate 4.4, K⁺ 3.1, Cr 2.2)*
  5. `Diagnostic Results` *(CXR RLL infiltrate + ECG A-Fib RVR)*
  6. `Orders / MAR` *(Piperacillin-Tazobactam IV—contraindicated by Tab 1 PCN allergy)*

---

## 3. Information Architecture & Quality Check UX

### 3.1 Zero-Right-Sidebar Priority Matrix
| Priority | Element | Context | Placement |
| :--- | :--- | :--- | :--- |
| **P0** | **Authoring Canvas** *(8-Type Switcher, Optional Title, Stem RTE + Media/Formulas/Tables/Symbols, Answer Area, Collapsible Left Side View)* | Bank & Assessment | **Main Workspace** |
| **P0** | **Scoring Logic** *(Points, Partial Credit `+/-`, Shuffle, Bonus)* | **Assessment** *(muted to Default Points in Bank)* | **Bottom Stack #1** |
| **P1** | **Mark as Ready** *(Draft / Ready Switch)* | Bank & Assessment | **Top Bar (Right)** |
| **P1** | **Student Tools Strip** *(Calc, Notes, Highlighter, Strikeout)* | Bank & Assessment | **Bottom Stack #2** |
| **P2** | **Folder Linking** | Bank | **Top Bar Breadcrumb Pill** |
| **P2** | **Tagging & AI Tag Suggestions** | Bank & Assessment | **Bottom Stack #3** (Collapsible) |
| **P2** | **Historical Item Metrics & Distractor Analysis** | Administered items | **Bottom Stack #4** + **Header Nudge** |
| **P3** | **AI Quality Check (5–10 Word Summary)** | Bank & Assessment | **Top Bar Status Pill** + **Hover/Focus Tooltip** → **Slide-Over Drawer** |

### 3.2 Quality Check UX (Hybrid Progressive Disclosure)
* **Non-blocking Warnings:** Top-bar button turns amber (`✨ Quality Issue (1)`). **Hovering or focusing** shows a WCAG 1.4.13 tooltip (hoverable, `Esc`-dismissible, persistent) with the **5–10 word explanation**; clicking opens the AI Quality Drawer.
* **High-Priority / Post-Exam Metric Issues:** Also surfaced as a compact 1-line inline chip in the Question Header so it never pushes the stem down.

### 3.3 Bidirectional Asset Movement Rules (`Move to Side View ↗` & `↙ Move Inline`)
| Asset Type | Stem → Side View | Side View → Stem | UX Behavior |
| :--- | :---: | :---: | :--- |
| **Image** *(ECG, X-ray, clinical photo)* | **Allowed** | **Allowed** | Moves cleanly between inline image block and Image tab. |
| **Table** *(ABG, Vitals, 8-Col ICU Flowsheet)* | **Allowed** | **Allowed** | Moves cleanly between inline table block and Rich Text tab. |
| **Rich Text Note** | **N/A** | **Allowed (Unwrapped)** | Unwraps into **editable** prose inside the stem (never locked in a non-editable box). |
| **Multi-Page PDF** | **Not Allowed** | **Not Allowed** | PDFs attach directly to Side View and stay Side View-only. |
| **Audio / Video Clips** | **Not Allowed** | **N/A** | Inline stem media with play-count lockout & ADA transcript. |
| **Hotspot Target Image** | **Not Allowed** | **Not Allowed** | Locked in the wider Question Pane (38/62 split guardrail). |
| **Single-Tab Close Behavior** | — | Auto-closes Split View | Moving the last tab inline sets `sideView = null`, closes Split View cleanly, and shows a **1-click Undo toast**. |

---

## 4. Universal Rich-Text, Formula, Symbol, Table & Media Capabilities

Available across **Stem**, **Side View Rich Text**, and (where applicable) **Answer Choices / Match Columns**:
1. **Formatting:** Bold, Italic, Underline, Subscript (`x₂`), Superscript (`x²`), Bulleted List.
2. **Clinical Symbols Picker (`Ω Symbols`):** 1-click insertion of `↑`, `↓`, `≥`, `≤`, `±`, `µ`, `°`, `×`, `→`, `∝`, `τ`, `θ`, `K⁺`, `HCO₃⁻`, `PaCO₂`, `SpO₂`.
3. **Formula & Stacked Fraction Editor (`∑ Formula`):** Supports clinical presets (Dosage Calc, IV Drip Rate, Parkland Burn Stacked Fraction, PT Torque, BMI, MAP, ABG Buffer) and custom LaTeX/stacked fractions.
4. **Custom Table Builder (`📊 + Table`):** Create any `Rows × Cols` table (including 8-column ICU hemodynamic flowsheets with horizontal scroll) or insert clinical presets.
5. **Stem Media (`🎬 Media`):** Insert **Diagnostic Images** (with Alt-Text + Isolated Zoom Lightbox), **Clinical Video Clips** (16:9 + Play-Count Limit e.g. `Max 2 plays` + ADA Captions/Transcript), and **Clinical Audio Clips** (auscultation waveform + Play-Count Limit + ADA Transcript).

---

## 5. Complete Authoring Spec for All 8 Existing Question Types (67/67 Case Parity)

| # | Question Type | Authoring Controls Covered | Student Cases Covered |
| :---: | :--- | :--- | :--- |
| **1** | **MCQ** | Rich-text / formula / symbol / image choices (focus-activated mini-toolbar), auto `2×2 Grid` vs `1-Col Stacked` preview, stem video/audio/zoomable image. | `TC-MCQ-01` – `TC-MCQ-17` (17/17) |
| **2** | **MSQ (SATA)** | Rich-text / formula / symbol / image choices, NCLEX-NGN `+/-` partial credit scoring, optional **Constrained Selection Count (`Select N` hard cap)**. | `TC-MSQ-01` – `TC-MSQ-07` (7/7) |
| **3** | **Fill in the Blank (FIB)** | **3 clean subtypes** per blank: **Open Text** (comma-separated synonyms), **Numeric / Dosage** (value, `±` tolerance, fixed **Unit Suffix**, **Joint Commission Leading/Trailing-Zero Rules**), and **Inline Dropdown Cloze** (NGN options + key). | `TC-FIB-01, 02, 04, 05, 07, 08` (6/6) |
| **4** | **True / False (Binary)** | Configurable **Binary Label Presets** (`True / False` default, `Yes / No`, `Indicated / Contraindicated`, `Safe / Unsafe`, `Expected / Unexpected`, `Appropriate / Inappropriate`, or `Custom Labels…`, non-shuffled) + optional **Modified Binary** toggle (*"Require student justification when negative option is selected"* + rubric). | `TC-TF-01` – `TC-TF-04` (4/4) |
| **5** | **Essay** | **Student Editor Mode** (`Plain Text` vs `Lean Clinical RTE`), **Spellcheck (`ON/OFF`)**, **Word/Character Limit** (soft warning vs hard cap), **Pre-Populated Starter Template** (`SOAP Note`, `SBAR`, custom), **Student File Upload** (`PDF/PNG/JPG` + size limit), Model Answer / Rubric. | `TC-ESSAY-01` – `TC-ESSAY-06` (6/6) |
| **6** | **Match the Following** | **Interaction Mode** (`Inline Dropdown` vs `Drag-and-Drop / Click-to-Pair Cards`), **Reusable Responses (Many-to-One)** toggle, rich-text/formula/symbol/image support on **both** Premise & Response columns, **Extra Unpaired Distractors (`M > N`)**. | `TC-MATCH-01` – `TC-MATCH-09` (9/9) |
| **7** | **Short Answer** | **Grading Mode Selector:** `Auto-Graded (Exact / Synonyms)`, `Auto-Graded (Required Keywords / Wildcard)`, `Manually Graded (1–3 Sentence Rationale + Rubric)`, `Structured Multi-Part (List N Items + Deduplication)`. | `TC-SA-01` – `TC-SA-05` (5/5) |
| **8** | **Hotspot** | **Upload Target Image**, **Target Mode** (`Hidden Circle`, `Hidden Polygon`, `Visible Pre-Defined Regions`), interactive target drawing on stage, **Pin Count (`Drop N Pins`)**, **High-Zoom Pan (`1x–3x`)** toggle, **ADA / Section 508 Alt-Text & Landmark Description**, locked to Question Pane (`38/62` split guardrail). | `TC-HOTSPOT-01` – `TC-HOTSPOT-06` (6/6) |
| — | **Cross-Type Stress** | Asymmetric option lengths, multi-line strikethrough + NGN badges, 8-col scrollable tables, unbroken chemical strings + wide equations, panoramic 5.5:1 & portrait 1:2.8 zoomable images, responsive reflow. | `STRESS-01` – `STRESS-07` (7/7) |

---

## 6. Case Study Grouping (Core Flow)

* **1-Click Conversion:** Selecting **`◫ Convert to Case Study`** inside the Question Type menu switches the header badge to **`Case Study · N Items`** without changing the workspace layout.
* **Persistent Shared Side View:** The Left Side View (up to 6 tabs, mixing Rich Text notes/tables and multi-page PDFs) stays pinned across `Q1 → Q2 → Q3`.
* **Mixed-Type Question Strip:** A compact question switcher strip (`[Q1: MCQ] [Q2: MSQ] [Q3: Match] [+ Add Question]`) sits at the top of the right-hand Question Pane.
* **Progressive Tab Unlock (`NEW` Badge):** In Case Study mode, each Side View tab includes a **`Visible from: Q1 (All) / Q2 [NEW] / Q3 [NEW]`** selector. In Student Preview, stepping from Q1 to Q2 dynamically reveals the newly unlocked tab with a **`NEW`** badge.
* *(Detailed Case Study workflows and new question types will be covered in separate PRDs.)*
