# WISTLE — Work Instruction & Standard Time = Line Efficiency (UAT build)

Line-balancing, plan-driven capacity planning and line design for LG assembly lines.
This build is for **functional, UI and module testing with sample data**. It runs entirely
in the browser; the Oracle/FastAPI database layer is **not connected** here.

## Open the app
- **Hosted:** open the GitHub Pages link for this repository, or
- **Local:** download the repository and open `index.html` in Chrome or Edge.
  Keep `index.html` in the same folder as the three `.js` files.

Sign in with the pre-filled Production ID and password, Business Unit **Air Conditioner (AC_)**.
(This is a demonstration sign-in only.)

## Test data
Data files are **not** stored in this repository. Each tester uploads them from their own computer on the
Dashboard. The four sample files (one RAC line, `[PA2] IL(P)_RAC04`, six models) are shared separately:

| Dashboard tile | File |
| --- | --- |
| 1. TAKTDATA | `AC_TAKTDATA_Sample.csv` |
| 2. MASTER ST | `AC_MASTER_ST_Sample.csv` |
| 3. GMES Plan | `AC_GMES_Plan_Sample.csv` |
| 4. Task Precedence (optional) | `AC_Task_Precedence_Sample.csv` |

File names must start with `AC_` (the Business Unit chosen at sign-in). Blank upload templates can be
downloaded from the Dashboard (↓ GMES Plan, ↓ Task Precedence).

## Suggested test path
1. **Dashboard** — choose all four files, click **Refresh Data**. Expect 68 stages, 6 models. **Line view** "All 6 models (mix)":
   Total MP 65–69 per model, Line Balancing 80.60 %. Line view "Consolidated (6 models averaged)": 66.67 MP, Line Balancing 78.65 %.
2. **Optimizer** — Refresh Mapping, try manpower changes, task moves, locks, **Execute & Save**, Undo/Redo, Auto-Optimize.
   Use the **model tabs** to switch between models (exact, whole-number manpower per model) and the **Consolidated** tab for all
   models averaged into one line. The table under the tabs compares every model, the Mix and the Consolidated line.
3. **Optimization Audit** — review the change log; export CSV.
4. **Predictive Planner** — set Plan Date From/To = 2026-08-10. Expect Target Takt 9.71 s, minimum MP 58, Operational LBE 81.18 %.
5. **Open in Line Design** — 58 theoretical vs 70 actual workstations, 82.04 % efficiency; open **Edit Rules** in the
   Precedence Master, tick *Any order within stage* on a few stages and watch the result and the precedence diagram update.
   Switch the task source to the precedence file: 68 workstations, 84.45 %.
6. **User Guide & About** — formulas, KPI definitions (section 13).

## Release 2.4 (9 Dec 2026)
- **Model-wise manpower (2.3):** each model keeps its own work content and manpower exactly as uploaded; per-model KPIs and a
  plan-weighted Mix. − / + change a stage by exactly 1 operator (model in view, or all models with the tick-box).
- **Consolidated view (2.4):** first tab in the Optimizer and an option in the Dashboard's Line view; all selected models averaged
  into one line, as in Release 2.1. − / + there change the stage by 1 in every model; typed values go on a model tab.
- Also from 2.1: Yield Rate (capacity / actual), Excel shuffle download and upload with date repair, FREE / ANY and range
  constraints for Auto-Optimize, Model column in the Optimization Audit.

## Not available in this build (needs the WISTLE database service)
- **Fetch from DB**, **Save Run to DB**, **DB Dashboard** — show a "not reachable" message.
- **Precedence Master versions** are saved in the tester's own browser (a warning banner says so), not in Oracle.
- Named sessions (log out → save) are stored in the tester's browser.
