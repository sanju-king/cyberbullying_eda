# Cyberbullying / Toxicity Dataset: EDA

Exploratory data analysis of online comments labelled for toxicity.

## Data (not included)
Put `toxicity_parsed_dataset.csv` in this folder. The script expects these columns:
`Text`, `ed_label_0`, `ed_label_1`, `oh_label`.

## What the script does
- Loads and inspects the data
- Adds features: comment length, word count, uppercase count, special-character count
- Handles missing values, duplicates, and outliers (IQR rule)
- Checks label balance
- Plots: label distribution, comment-length histogram, toxicity vs length box plot, correlation heatmap
- Builds pivot tables of average length and word count by label

## Run
```bash
pip install -r requirements.txt
python cyberbullying_eda.py
```
