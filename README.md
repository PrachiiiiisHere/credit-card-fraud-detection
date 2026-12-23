# Credit Card Fraud Detection

Out of 283,726 card transactions in this dataset, 473 are fraud. That is 0.17%,
so a model that says "not fraud" every time gets 99.83% accuracy and catches
nothing. This notebook is about finding the fraud anyway, without flagging too
many normal customers.

## Result

On the test set, the Random Forest caught 74 of 95 frauds and wrongly flagged
20 of 56,651 normal transactions. That's 78.7% precision and 77.9% recall.

## Steps

1. Dropped 1,081 duplicate rows, so the same transaction can't end up in both
   training and test data.
2. Split 60/20/20 into train, validation and test, with the same fraud rate in
   each.
3. Trained logistic regression and a Random Forest. Average precision on
   validation was 0.788 and 0.877, so I kept the Random Forest.
4. Picked the cut-off on validation data: at least 80% of flags had to be
   correct, and within that, catch as much fraud as possible. It came out at
   0.13, much lower than the default 0.5.
5. Ran the test set once at the end.

## What doesn't work so well

- 21 of the 95 test frauds are still missed.
- Average precision fell from 0.877 on validation to 0.780 on test. Both sets
  have only about 95 frauds, so the scores move a lot. Cross-validation would
  give a steadier number.
- V1 to V28 are anonymised, so I can't say what a flagged transaction actually
  looked like.

## Running it

Open the notebook in Colab and run all cells. The data downloads by itself.
Training takes about 4 minutes.

Data: Credit Card Fraud Detection (Worldline and ULB), on Kaggle.
