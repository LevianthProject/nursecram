# NurseCram — Interactive Nursing Exam Prep Package

Complete, self-contained interactive study web app and high-yield exam review materials covering all 9 units of your Nursing Foundations, Clinical Diagnostics, IPC/Bioethics/SDGs, and Parasitology lectures.

## Contents of This Package
1. `index.html` — Standalone Duolingo-style interactive web app (works offline in any browser & ready for GitHub Pages):
   - **Learn Path (9 Units):** Step-by-step micro-lessons + Quick High-Yield Cheat Sheets.
   - **Flashcards (44 Cards):** Flip cards with topic filtering, shuffle, and mastery tracking.
   - **Board-Style Case Quiz (31 Clinical Cases):** Immediate rationales & score tracking.
   - **Speed Match Game (6 Rounds):** Rapid concept-to-pearl matching drills.
   - **Original Sources (15 Files):** Embedded Google Drive video/PDF players + full readable lecture notes & transcripts.
   - **Browser-Only Save State:** Automatically saves progress to `localStorage` + `IndexedDB` mirror, with JSON Export/Import backup.
2. `.nojekyll` — Ensures clean static hosting on GitHub Pages.
3. `study-materials/` — Offline Markdown cheat sheets and Anki/Quizlet-ready CSV flashcards:
   - `01_Nursing_Theorists_Complete_Notes.md`
   - `02_Clinical_Diagnostics_HIV_Urine_GI_IPC_Ethics_SDGs.md`
   - `03_Parasitology_Complete_3_Lectures_Notes.md`
   - `04_NurseCram_Flashcards_Anki_Quizlet.csv`

## Quick Deploy to GitHub Pages (2 Minutes)
1. Create a new **Public** repository on GitHub (e.g., `nursecram`).
2. Upload `index.html` and `.nojekyll` to the root of the repository and commit.
3. Go to **Settings → Pages → Build and deployment → Branch**, select **`main`** (`/ (root)`), and click **Save**.
4. Open your live site at `https://<your-username>.github.io/nursecram/`.
