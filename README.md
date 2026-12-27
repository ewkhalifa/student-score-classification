# Student score classification · ISE 291

Our team explored seven subject scores across 2,000 student records. The [notebook](analysis.ipynb) uses principal component analysis to visualize relationships among subjects, then compares three classifiers on a separate task of predicting a student's math score band.

## Results from the adapted notebook

The model uses three math score bands. The predictors exclude the math score itself and personal identifiers. All three classifiers used the same 80/20 split, with 400 records reserved for testing.

| Classifier | Test accuracy |
| --- | ---: |
| Gaussian Naive Bayes | 67.50% |
| Random forest | 66.75% |
| Decision tree | 66.50% |

Only four correct predictions separated the highest and lowest scores on this split. Repeated splits would help establish whether the ranking holds. These figures come from the adapted notebook run, which uses the single supplied dataset.

## Run

From this directory in a Python virtual environment, run `python -m pip install -r requirements.txt` and `jupyter lab analysis.ipynb`. Run all cells in order.

## Data and scope

This team project used 2,000 records. The public notebook excludes the dataset. Supply an authorized `scores.csv` beside the notebook with the following columns.

```csv
gender,part_time_job,absence_days,extracurricular_activities,weekly_self_study_hours,career_aspiration,math_score,history_score,physics_score,chemistry_score,biology_score,english_score,geography_score
```

This adaptation uses one dataset in place of the two named in the original. The supplied data lacks Category, so the PCA charts use gender and extracurricular participation. The model comparison excludes personal identifiers and fits scaling on the training split. Reproducing the original plots and metrics would require the original inputs.
