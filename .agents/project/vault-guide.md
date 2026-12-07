# Obsidian Vault Guide (GDM)

Detailed reference for `vault/` structure, task registration, session workflows, and automatic knowledge harvesting.

## Directory Structure

| Folder | Purpose |
|---|---|
| `00-home/` | `index.md` (navigation hub) + `текущие приоритеты.md` (current status and metrics) |
| `atlas/` | Architecture: mathematical model, numerical methods, code structure |
| `knowledge/physics/` | Reservoir physics, PVT, relative permeabilities |
| `knowledge/numerics/` | Numerical schemes, linear/nonlinear solvers, convergence |
| `knowledge/decisions/` | Architectural and scientific decisions + WHY |
| `knowledge/debugging/` | Bugs, analytical discrepancies, root causes, fixes |
| `knowledge/validation/` | Test cases, Buckley–Leverett / ECLIPSE comparisons |
| `knowledge/literature/` | Annotated papers and books |
| `knowledge/glossary.md` | Bilingual 5-column domain glossary |
| `plans/` | Exhaustive implementation plans: `<id> <slug>.md` (created by `plan-task`) |
| `roadmap/` | Six task registries (`BUG`, `DEBT`, `FEAT`, `VAL`, `TOOL`, `RES`) and strategy notes |
| `reviews/` | Formal reviews and audits: `YYYY-MM-DD_<topic>.md` |
| `issues/` | GitHub issue texts and local probe scripts: `vault/issues/<id>/` |
| `sessions/` | Session summaries: `YYYY-MM-DD <slug>.md` |
| `inbox/` | Unprocessed ideas and notes |

## Six Task Registries (`vault/roadmap/`)

| File | Prefix | Scope |
|---|---|---|
| `известные баги.md` | `BUG-NNN` | Defective behavior, crashes, numerical/physical errors |
| `технический долг.md` | `DEBT-NNN` | Code quality, refactoring targets, performance debt, dead code |
| `планируемые фичи.md` | `FEAT-NNN` | New capabilities, physical models, solver extensions |
| `валидационные кейсы.md` | `VAL-NNN` | Verification against analytical solutions, MRST, ECLIPSE |
| `инструменты проекта.md` | `TOOL-NNN` | AI-agent infrastructure strictly: `AGENTS.md`, `.agents/skills/`, hooks, verification/guard scripts |
| `исследования и эксперименты.md` | `RES-NNN` | Hypothesis testing, numerical experiments, benchmarks |

### Registration Rules

1. Read the target registry file first to verify current numbering and entry format ("Как добавить..." at the bottom).
2. Never invent categories – classify all code-review/audit findings directly into `BUG` / `DEBT` / `FEAT` / `VAL` / `TOOL` / `RES`.
3. Detailed root-cause analysis and reproduction go to `vault/knowledge/debugging/`; keep roadmap entries concise with a wikilink.
4. **Single source of truth for IDs:** before assigning a new ID, verify uniqueness across all files (`vault/roadmap/*.md`, `vault/plans/`, git branches).
5. Check for duplicate IDs after editing registries (must return empty):
   ```powershell
   Select-String -Path "vault/roadmap/*.md" -Pattern '^### (BUG|DEBT|FEAT|VAL|RES|TOOL)-\d+' | ForEach-Object { $_.Matches[0].Value } | Group-Object | Where-Object Count -gt 1
   ```
6. Once an ID appears in file names, branches, or issues, it is immutable.

## Session Start & End

- **Session start:** read `vault/00-home/index.md` and `vault/00-home/текущие приоритеты.md`. Load relevant notes from `vault/knowledge/physics/`, `numerics/`, or `validation/` depending on the task. Do not read `vault/sessions/` at startup unless explicitly requested.
- **Session end (when user says "сохрани сессию"):**
  1. Create a session note in `vault/sessions/YYYY-MM-DD <slug>.md`.
  2. Update `vault/00-home/текущие приоритеты.md`.
  3. Record any architectural/scientific decision in `vault/knowledge/decisions/`.
  4. Record any resolved bug in `vault/knowledge/debugging/`.
  5. Update `vault/00-home/index.md` if new notes were created.

## Note Conventions & Automatic Harvesting

- **Naming:** use complete assertions, not generic categories (e.g., `давление решается неявно а насыщенность явно IMPES.md`).
- **Links & metadata:** use `[[wikilinks]]` and YAML frontmatter with `tags` and `date`. Documentation language: Russian.
- **Automatic harvesting (create notes without asking permission):**
  - Algorithm/library/format decision → `vault/knowledge/decisions/`
  - Bug or analytical discrepancy resolved → `vault/knowledge/debugging/`
  - New module implemented and tested → update `vault/atlas/`
  - Useful paper or formula found → `vault/knowledge/literature/`
  - Physical fact or assumption established → `vault/knowledge/physics/`
  - Numerical scheme or solver behavior documented → `vault/knowledge/numerics/`
  - Analytical or benchmark test verified → `vault/knowledge/validation/`
  - Skill or tooling updated → `vault/knowledge/decisions/`
