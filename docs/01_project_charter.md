# Day 01 — Project Charter: Palmer Penguins Species Classification

## 1. Six-Point Charter

1. **Question:** Can measured physical body characteristics predict the known penguin species (`Adelie`, `Chinstrap`, `Gentoo`) in the curated Palmer Archipelago dataset?

2. **Unit of Analysis:** One recorded penguin observation (row).

3. **Target (`y`):** `species` — discrete categorical label with 3 classes (`Adelie`, `Chinstrap`, `Gentoo`).

4. **Initial Features (`X`) & Units:**
   - `bill_length_mm` (millimetres)
   - `bill_depth_mm` (millimetres)
   - `flipper_length_mm` (millimetres)
   - `body_mass_g` (grams)
   - *Excluded contextual columns for December:* `island`, `sex`, `year`

5. **Success Criterion:** Outperform a transparent training-derived majority-class baseline on the validation split, evaluated primarily on **macro-F1** and secondarily on **accuracy** plus a full **confusion matrix**. The stratified test partition remains locked until Day 21.

6. **Scientific Limitations:** Small observational sample (n = 344) collected from specific Palmer Archipelago islands (2007–2009) with missing measurements; random within-collection splits do not prove causal biology or external generalization to new locations, instruments, or future years.

## 2. Scientific Conduct Guardrails

- Raw data remain untouched; all missingness audits precede repairs.
- Target-aware EDA, imputation, and scaling are fitted on training data only.
- Held-out test data are evaluated **once** after model selection is frozen.

## 3. Day 01 Practice Check (Complete Before Committing)

- **Task Type:** [YOUR ANSWER]
- **Descriptive Question:** [YOUR ANSWER]