# Student outcomes · ISE 291

Explore subject scores, visualize their first two principal components and compare a decision tree, random forest and Gaussian Naive Bayes for predicting three math score bands.

## Run

From this directory in a Python virtual environment, run `python -m pip install -r requirements.txt` and `jupyter lab analysis.ipynb`. Run all cells in order.

## Data and scope

This team project used 2,000 records. The public notebook excludes the dataset. Supply an authorized `scores.csv` beside the notebook with the following columns.

```csv
gender,part_time_job,absence_days,extracurricular_activities,weekly_self_study_hours,career_aspiration,math_score,history_score,physics_score,chemistry_score,biology_score,english_score,geography_score
```

This adaptation uses one dataset in place of the two named in the original. The supplied data lacks Category, so the PCA charts use gender and extracurricular participation. The model comparison excludes personal identifiers and fits scaling on the training split. Reproducing the original plots and metrics would require the original inputs.
