# What drives bad reviews? Root-cause analysis of a noodle product

Which product problem should an operations team investigate first? This project answers that from 324 Amazon reviews of a shirataki "angel hair" noodle, using topic tagging, a Pareto chart and a statistical comparison of unhappy and happy customers.

## Key findings

| Topic | In 1-2 star reviews | In 4-5 star reviews | What it suggests |
|---|---|---|---|
| **Texture** | 67% | 36% | Investigate first: most common, and linked to low ratings |
| **Smell** | 51% | 53% | Often noticed, but does not separate unhappy from happy customers |
| **Taste** | 44% | 65% | Mentioned more by happy customers |
| **Gagging / nausea** | 22% | 2% | Largest gap, but a reaction rather than a product characteristic |

Texture, smell and taste make up 78% of topic mentions in low-rated reviews.

![Pareto chart of topics in low-rated reviews](images/pareto.png)

The Pareto chart alone suggests that smell is the second-biggest problem. Comparing the two groups shows why that would be misleading:

![Topic mentions in low-rated and high-rated reviews](images/low_vs_high.png)

## Method

1. **Clean** the review text and combine each title with its review.
2. **Define dissatisfaction** as 1-2 stars. VADER sentiment was tested but scored 45% of low-rated reviews as positive.
3. **Tag topics** with keyword patterns. A review can have several topics.
4. **Build a Pareto chart** from low-rated reviews only.
5. **Compare** topic rates in low-rated and high-rated reviews with Fisher's exact test, corrected for multiple comparisons.

## Limitations

Keywords show that a topic was mentioned, not whether the comment was positive. The sample is small (98 low-rated reviews of one product), and production data would be needed to confirm a process problem.

## Run it

```bash
git clone https://github.com/Rajat-BA/Operational_Analysis.git
cd Operational_Analysis
pip install -r requirements.txt
jupyter notebook review_analysis.ipynb
```

## Files

- `review_analysis.ipynb`: the full analysis
- `product_reviews.xlsx`: the review data
- `archive/`: the original course version (ADMN 5010, Operational Analytics) and its report summary

**Tools:** Python, pandas, SciPy, scikit-learn, VADER, Matplotlib
