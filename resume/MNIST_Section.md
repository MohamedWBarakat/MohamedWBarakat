# MNIST classification and review thresholds

- Compared four fully connected networks over 10 epochs each using separate training, selection, calibration and test sets. The selected network reached 97.82% accuracy on 10,000 clean test digits.
- Set a 0.90 confidence cutoff on a separate calibration set. The model accepted 9,529 test digits, with 99.38% accuracy among those accepted. The remaining 471 were flagged for review.
- Tested rotation, blur and low contrast. Rotation raised the error rate among accepted predictions from 0.619% to 1.294%.

[Experiment and stress tests](https://github.com/dw733/mnist-classification-evaluation) · [Recorded results](https://github.com/dw733/mnist-classification-evaluation/blob/main/workbench_artifacts/evidence.json)
