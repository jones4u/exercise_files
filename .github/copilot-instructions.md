# Copilot / AI agent instructions for this repo

This repo is a training/course content collection (not a single app). The guidance below focuses on practical, discovered patterns so an AI can be immediately productive.

1) Big picture
- Two primary folders contain complete training sets: `python-ET-4314028` (this repo) and `python-essential-training-2449125`.
- Most material is Jupyter notebooks and companion `exercise_files/` scripts (see [python-ET-4314028/README.md](python-ET-4314028/README.md#L1) and [python-essential-training-2449125/README.md](python-essential-training-2449125/README.md#L1)).
- There is also an Android example under [python-ET-4314028/BackgroundStopperApp/build.gradle](python-ET-4314028/BackgroundStopperApp/build.gradle#L1). Treat that folder as a separate Gradle/Android project (open in Android Studio or run Gradle there).

2) Where to change code
- Authoritative teaching material: notebooks in `exercise_files/*.ipynb`. Avoid changing notebook outputs (cells' execution outputs) unless updating content intentionally.
- Editable examples and small runnable scripts live in `exercise_files/*.py` (challenge/solution pairs). Example: [python-essential-training-2449125/exercise_files/02_07_challenge.py](python-essential-training-2449125/exercise_files/02_07_challenge.py#L1).

3) Project-specific conventions (observed)
- File naming: leading chapter numbers: `NN_MM_Title.ipynb` and `NN_MM_title.py` for exercises. Keep numbering and names consistent when adding new material.
- Exercise pairs: `*_challenge.py` vs `*_solution.py` (solutions appear in the `python-essential-training-2449125` repo). If adding a solution, place it alongside the challenge and follow existing naming.
- Notebooks are the primary learning artifact; small Python modules use minimal dependencies and inline examples (no heavy packaging).
- Style: existing Python examples use a mix of simple OOP and function examples; method names sometimes use camelCase (e.g., `hitsWall`, `setPos`) — preserve the repo’s existing identifiers when modifying code.

4) Build / run / debug workflows (concrete)
- Run notebooks: start a Jupyter server in the repo root and open notebooks in `exercise_files/`.
```bash
python -m venv .venv
.venv\Scripts\activate   # Windows
pip install jupyter termcolor
jupyter notebook
```
- Run plain scripts: `python exercise_files/02_07_challenge.py` from the appropriate folder.
- Android/Gradle: open `BackgroundStopperApp` in Android Studio or run Gradle in that directory (`gradle build` or use `gradlew` if present).

5) Dependencies & environment
- No centralized `requirements.txt` exists; inspect individual `exercise_files` for runtime imports (e.g., `termcolor`). When in doubt, create an isolated venv and `pip install` the missing package.

6) Integration points & cross-component notes
- The repo mixes teaching artifacts (notebooks, scripts) and an Android example. Keep changes scoped: do not edit the Android Gradle project unless the change is Android-specific.
- Many notebooks reference adjacent `exercise_files` scripts; ensure relative imports remain valid.

7) Editing rules for AI agents (explicit)
- Prefer editing or adding `.py` files under `exercise_files/` rather than modifying notebook cell outputs.
- When modifying a notebook, update the corresponding `exercise_files` script if present.
- Preserve numbering and filenames. If you add new materials, follow the `NN_MM_Description` pattern and update the nearest `README.md` if you add new chapters.

8) Quick examples to reference
- See `exercise_files/02_07_challenge.py` (simple terminal animation, uses `termcolor`) for dependency and style example.
- See `BackgroundStopperApp/build.gradle` to treat that subfolder as a separate Gradle project.

9) If unsure ask the maintainer
- If a requested change affects many notebooks or reorders lessons, ask before changing historic notebook outputs.

---
If any section is unclear or you want more examples (e.g., common import lists or a suggested `requirements.txt`), tell me which area to expand.
