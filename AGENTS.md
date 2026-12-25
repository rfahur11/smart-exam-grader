# Smart Exam Grader — Project Rules

- **Stack**: Python 3.11+, OpenCV, NumPy, OpenPyXL, Pandas, Pillow, Pydantic, `thefuzz` (`app.py`, `main.py`, `src/`).
- **Commands**: `python app.py` | `python run_anbuso_grader.py`.
- **Invariants**:
  - Check `docs/architecture.md` before changing OMR input/output contracts or formulas in `src/scoring_engine.py` and `src/omr_grid_engine.py`.
  - Verify cross-mark detection and student ID OCR accuracy against sample sheets in `data/sample_inputs/` before finishing threshold or preprocessor edits.
  - Diagnose misdetections via cell pixel histograms, adaptive binarization thresholds, and intra-row differential cell comparisons.

## Skill Auto-Routing
| Skill | Trigger Keywords | Path |
| :--- | :--- | :--- |
| *(none local)* | — | — |

> Update this Skill Auto-Routing table whenever adding or modifying a skill in `.agents/skills/`.
