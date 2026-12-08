# freight_rate_ml_assessment
# Freight Rate Prediction Challenge

See `freight-rate-ml-assessment-1-.pdf` for the assessment instructions.

## What to do

1. Install dependencies with `python -m pip install -r requirements.txt`.
2. Run `python solution.py` to train the final model and generate both prediction files.
3. Validate the deliverables and create the December chart:

```bash
python score.py --predictions validation_predictions.csv --december-predictions december-chart-inputs.csv
```

The scorer validates both files and creates `scorer_results/candidate_december.png`. Input CSV files are in the repository root.

## Submit

- GitHub repository containing your code, dependencies, and run instructions
- `validation_predictions.csv`
- PDF or DOCX report containing your validation, data split approach and `candidate_december.png`
- 2-3 minute Loom link
