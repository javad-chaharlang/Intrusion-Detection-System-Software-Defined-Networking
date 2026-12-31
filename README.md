# Network intrusion detection with Grey Wolf Optimization

[Open the research notebook](IDS-GWO-FINAL.ipynb) to inspect a neural classification experiment on NSL-KDD. It covers feature preprocessing, population-based optimization and classification metrics.

## Inspect or reproduce

Use an isolated Python environment and launch Jupyter from this folder.

```bash
python -m pip install jupyter numpy pandas scikit-learn tensorflow matplotlib
jupyter notebook IDS-GWO-FINAL.ipynb
```

1. Check the external CSV locations in `train_url` and `test_url`. The repository does not bundle these data files. Record the dataset version and verify the columns before running the experiment.
2. Review the label mapping and scaling. For a fresh evaluation, fit preprocessing on training data and reuse the fitted transformations for held-out records.
3. Inspect the neural network objective and the wolf population update. Record random seeds and the optimization budget.
4. Compare class-level precision, recall and F1 with the confusion matrix. Keep the final test split separate from model selection.

## Scope

The notebook evaluates classification on tabular records. Claims about live SDN deployment, latency or generalization to another network would require separate evidence. This repository is distinct from the later EAINIDS publication.
