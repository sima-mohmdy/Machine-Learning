# LSTM and GRU for Weather Prediction

## Dataset
- **Dataset:** WeatherAUS
- **Task:** Predicting whether it will rain the next day (`RainTomorrow`)
- **Type:** Binary Classification

## Data Preprocessing
- Handled missing values using SimpleImputer.
- Applied StandardScaler to numerical features.
- Applied OneHotEncoder to categorical features.
- Split the data chronologically into Training (60%), Validation (20%), and Test (20%) sets.
- Created time-series sequences using 3-day, 5-day, and 10-day windows.

## Models
- LSTM with 3-day window
- LSTM with 5-day window
- LSTM with 10-day window
- GRU with 3-day window

## Model Evaluation

Models were evaluated using Precision, Recall, F1-score, and Accuracy.

| Model | Precision | Recall | F1-score | Accuracy |
|---|---:|---:|---:|---:|
| LSTM-3 | 0.37 | 0.67 | 0.48 | 0.67 |
| LSTM-5 | 0.36 | 0.67 | 0.47 | 0.66 |
| LSTM-10 | 0.37 | 0.65 | 0.47 | 0.67 |
| GRU-3 | 0.36 | 0.67 | 0.47 | 0.66 |

## Conclusion
- LSTM-3 achieved the highest F1-score (0.48).
- GRU-3 achieved comparable performance with fewer parameters.
- Increasing the time window did not significantly improve the results.
- Overall, the 3-day LSTM model achieved the best performance among the evaluated models.
