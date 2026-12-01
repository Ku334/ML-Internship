# Week 04 Notes: Machine Learning Basics and Linear Regression

## What is machine learning?

Machine learning lets a computer find patterns in data, instead of me writing the rules by hand.

| Type | What the data looks like | Example |
|---|---|---|
| Supervised learning | every row has the answer (a label) | predict a house price from many houses with known prices |
| Unsupervised learning | no answers, the computer finds structure | group similar cars together |

Predicting a **number** is called **regression**. Predicting a **category** is called classification (Week 5).

## Key terms

| Term | My meaning |
|---|---|
| Features (X) | the clues the model uses (income, location, engine power) |
| Label / target (y) | the answer I want to predict (house value, car price) |
| Training set | the rows the model learns from (about 80%) |
| Test set | rows kept hidden to check the model (about 20%) |
| Overfitting | the model memorizes the training data and fails on new data |
| Underfitting | the model is too simple and misses the pattern |
| Bias | error from a model that is too simple |
| Variance | error from a model that is too flexible, so it changes a lot with different data |

**Why a test set?** It is like an exam: if the student has already seen the questions, a good mark proves nothing.

## The workflow and the scikit-learn pattern

1. Explore the data (EDA) and improve the features.
2. Split the data into training and test sets.
3. Train (fit) the model on the training set.
4. Predict on the test set.
5. Evaluate by comparing the predictions with the real values.

```python
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)

model = LinearRegression()
model.fit(X_train, y_train)          # learn
predictions = model.predict(X_test)  # guess
model.score(X_test, y_test)          # grade (R squared)
```

- `X` needs double brackets (`df[["MedInc"]]`) so it stays a table.
- `random_state=42` keeps the same split every time.

## Linear regression

Linear regression draws the best straight line through the data: **price = intercept + slope x feature**.
"Best" means the line with the smallest total squared error (least squares). I square the errors so positive and negative errors do not cancel and big mistakes count more.

With several features, each coefficient is the change in the prediction for one extra unit of that feature, with the others kept the same.
The features are in different units, so I cannot compare raw coefficients. If I **standardize** the features first (`StandardScaler`), the coefficients become comparable.

## Metrics

I checked them by hand on 5 numbers: actual `10, 20, 30, 40, 50` and predicted `12, 18, 33, 35, 55`. The errors are 2, -2, 3, -5, 5.

| Metric | How it is calculated | Example | Meaning |
|---|---|---|---|
| MAE | average of the absolute errors | 3.4 | on average I am off by this much |
| MSE | average of the squared errors | 13.4 | punishes big mistakes (squared units) |
| RMSE | square root of MSE | 3.66 | like MAE, but big mistakes count more |
| R squared | 1 minus (model error / error of guessing the average) | 0.93 | 1 is perfect, 0 is no better than the average, negative is worse |

A model is only useful if it beats a **baseline**: always predicting the average price.

## Cross-validation

To choose between models or feature sets, I must not use the test set, or the test stops being a fair exam.
**Cross-validation** cuts the training data into 5 parts, trains on 4 and scores on the 5th, and repeats 5 times. The average score is reliable and uses no test data.
In scikit-learn it is one line: `cross_val_score(LinearRegression(), X_train, y_train, cv=5, scoring="r2")`.
I use only the **training part** of the split, and the test set only once, at the end.
Using the same `random_state=42` every time gives the same split, so different feature sets are compared on the same districts.

## EDA and feature engineering

**EDA** (looking at the data) shows what to fix. **Feature engineering** (improving the clues) acts on it. Each idea must come from something I saw.

| Idea | Why |
|---|---|
| Clip extreme values | a few unrepresentative rows pull the line |
| Log of very skewed columns | makes them more even |
| A ratio of two columns (bedroom share) | can say more than either number |
| Distance to the nearest big city | the pattern in the map showed the coast is expensive |

Use fixed limits (not values calculated from the test set), so no test information leaks into the features.

## Overfitting and underfitting

- **Underfitting:** the model is too simple. Both the training score and the test score are poor or moderate.
- **Overfitting:** the model is too flexible and memorizes the noise. The training score is high but the test score is much lower.
- **Check:** compare the training, cross-validation and test scores.

In my demonstration with only 40 training cars, a straight line scored 0.40 on the training cars and 0.26 on unseen cars.
A degree 5 curve scored 0.51 on the training cars but **-9.92** on unseen cars, worse than just guessing the average. That is overfitting.

**Bias and variance:** a model with high bias is too simple and gives similar, wrong answers whatever the training data. A model with high variance is so flexible that it changes a lot when the training data changes. I want a model in between.

## Project 1: California house prices

20,640 districts, 8 features, no missing values. The label is the median house value (in units of 100,000 dollars).

**What the EDA showed**
- The price is **capped at 5.0** (992 districts, 4.8%): the real value of the most expensive districts is unknown.
- `AveRooms`, `AveBedrms`, `AveOccup` and `Population` have a few extreme values.
- Income is the strongest clue (correlation 0.69), and the map showed the **coast** is the expensive area.

**Choosing features with 5-fold cross-validation**

| Feature set | CV R squared |
|---|---|
| 8 raw features | 0.611 |
| + clipped extreme values | 0.654 |
| + log of population and occupancy | 0.667 |
| + bedroom share | 0.673 |
| + distance to nearest big city | 0.679 |

**Test set results**

| Model | MAE | RMSE | R squared |
|---|---|---|---|
| Baseline: average | 0.906 | 1.145 | 0.000 |
| 1 feature (income) | 0.630 | 0.842 | 0.459 |
| 8 raw features | 0.533 | 0.746 | 0.576 |
| Final: 10 engineered features | 0.483 | 0.663 | 0.664 |
| Final, predictions limited to 0.15 to 5.0 | 0.472 | 0.651 | 0.676 |

- The typical error is about 48,000 dollars (MAE 0.483), against about 91,000 for the baseline.
- Clipping the extreme values was the biggest single improvement (+0.043). The last two steps added only about +0.006 each, which is the size of the fold-to-fold spread, so they are small gains.
- **What the model learned:** after standardizing, latitude (-0.83), longitude (-0.78) and income (+0.73) matter most. Richer districts, and districts nearer the south-west coast, are predicted to cost more.
- The model **underestimates the capped districts** and overestimates the cheap ones: it is pulled towards the middle.
- A straight line can predict impossible values (31 negative prices, 34 above the cap). Limiting the predictions with `np.clip` fixed that.
- **Overfitting check:** training 0.680, cross-validation 0.679 and test 0.664 are very close, so the model is not overfitted. The scores are only moderate, so it is **underfitted** (high bias, low variance): a straight line cannot follow the patchy effect of location.

**Ideas that did not help**

| Idea | R squared | Verdict |
|---|---|---|
| Predict the log of the price | 0.499 | worse (converting back blew up the biggest predictions) |
| Remove the capped rows from training | 0.659 | no gain, and it loses 808 rows |

## Project 2 (mini project): used car prices

Predicting `selling_price` from my cleaned car data (6,699 cars).

| Model | MAE (rupees) | RMSE (rupees) | R squared |
|---|---|---|---|
| Baseline: average price | 284,162 | 492,598 | 0.000 |
| 1 feature (power) | 213,128 | 339,527 | 0.525 |
| 4 features | 177,459 | 297,811 | 0.634 |
| 4 features, **log price** | 116,771 | 197,493 | 0.839 |

- The plain model predicted a **negative price for 81 cars**.
- Prices change by percentages, so predicting the log price (then `np.exp` to convert back) fitted much better.
- The model still underestimates the most expensive cars.
- The training and test scores are close, so it is not overfitted.

## Lessons from the two projects

- **The same trick can help one dataset and hurt another.** The log of the price improved the car model a lot (0.634 to 0.839) and hurt the house model (0.664 to 0.499). Test every idea on each dataset.
- A capped label hides the real values, so the model underestimates the top end.
- A straight line can predict outside the possible range, so check the predictions and limit them.
- Feature engineering gives gains when it comes from EDA, not from guessing.
- Moderate scores with training and test scores close together mean underfitting, and the next step is a more flexible model.

## Mistakes to avoid
- Never use the test set to train, to choose features or to choose the model.
- Do not trust a good training score alone.
- R squared alone does not tell me how big the mistakes are in real units, so I also look at MAE and RMSE.
- Do not read one coefficient alone when features describe the same thing (such as latitude, longitude and distance to a city).
