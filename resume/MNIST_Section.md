MNIST Classification Evaluation | TensorFlow, Keras, NumPy

- Compared four networks using equal epochs and batch size, with separate selection, held-out threshold-calibration and test sets; the best model achieved 97.82% accuracy on the unmodified held-out MNIST test set.
- Calibrated a routing threshold on the held-out calibration set: flagged predictions below [THRESHOLD VALUE] for a person before use; measured [AUTO-DECIDED SHARE]% test coverage and [AUTO-DECIDED ACCURACY]% accuracy among auto-decided cases at that cutoff.
- Measured accuracy degradation under rotation, blur and reduced contrast on the held-out MNIST test set.
