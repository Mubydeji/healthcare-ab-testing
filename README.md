# Comparing two groups of patients

A practice run of the tests used to check whether a health programme works.

**No programme was run.** I split existing patient records into two groups at random and treated one as if it had joined a diet and exercise programme. So the correct answer is "no difference", and that is what the tests found.

## Data

The Pima Indians Diabetes data (UCI, through Kaggle): 768 women, 384 in each group. Both groups had the same share with diabetes (34.9%). Zero values that are not possible were replaced with the middle value of the column.

## Questions

Did the programme group differ in glucose, BMI or share with diabetes?

## Results

| Measure | Test | p-value | Size of difference |
|---|---|---|---|
| Glucose | t-test | 0.188 | d = -0.064 (very small) |
| Glucose | Mann-Whitney | 0.118 | d = -0.064 (very small) |
| BMI | t-test | 0.314 | d = -0.035 (very small) |
| BMI | Mann-Whitney | 0.370 | d = -0.035 (very small) |
| Diabetes | Chi-square | 0.500 | risk ratio 1.00 |

No test found a difference. To spot a small effect (d = 0.2) four times in five, each group needs at least 310 people, and each group here had 384.

## What a real study would need

- Measurements before the programme starts
- Checks again at 3 and 6 months
- People placed in groups at random when they join

## Tools

Python, pandas, NumPy, SciPy, Statsmodels, Matplotlib, Seaborn.

## Author

Mubarak Adesola Adedeji. [LinkedIn](https://linkedin.com/in/mubarak-adedeji-776804273), [GitHub](https://github.com/Mubydeji)

## Licence

MIT. You may use, change and build on this if you give credit.
