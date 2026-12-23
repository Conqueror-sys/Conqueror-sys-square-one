# Conqueror-sys-square-one
**Name:** Yajur
**Roll Number:**  260101111

**Task 1 — Chess Player Rating (Elo) Prediction**
I cleaned up the dataset by removing duplicates, handling missing values, and filtering out unrealistic Elo ratings. Then I extracted a few basic features from the move strings—like game length, captures, checks, castling, time controls, and the first few opening moves—and trained two LightGBM models (using MAE loss) to predict White's and Black's ratings separately.
