# New experiments

The public study targets **Qwen3.5-0.8B**. Keep new experiments separate from the frozen evidence used by the paper.

## Add a feature strategy

`sp_lense.feature_strategies.build_features` is the maintained extension point. Its inputs are PCA scores `(n, k)`, layer-major J-lens scores `(n, 18)` (three layers, six concepts), and activation norms `(n,)` or `(n, 1)`. It returns a finite `(n, d)` array in the original row order and performs no fitting.

```python
import numpy as np
from sp_lense.feature_strategies import build_features

pca = np.array([[1., 2.], [3., 4.]])
jlens = np.arange(36.).reshape(2, 18)
norms = np.array([10., 20.])
x = build_features("centered_jlens_norm", pca, jlens, norms)
print(x.shape)  # (2, 21)
```

To add a strategy, introduce a named branch in `build_features` and a synthetic test under `tests/reproduction/`. Test row order, output shape, expected transformations, and invalid inputs. The centering example is tested for invariance to per-layer offsets. This API is for new experiments; it does not silently change the paper's historical feature transformations.

Fit PCA and other learned transforms on training data only. Select hyperparameters and thresholds using training folds/validation, freeze the choice, and evaluate a fresh holdout once. The published exposed holdout must not be reused as independent confirmation.

## Native experiments

Install the pinned research environment and inspect a plan first:

```sh
sp-lense plan --config configs/qwen35_08b_example.json
```

Model loading, feature extraction, and intervention require explicit native runs and the checkpoint revision in the configuration. The example CLI supports readout and intervention exploration; the recorded study uses its saved classifier gates, axis files, and exact prompts. Do not substitute the example configuration when claiming exact study reproduction. Raw recapture requires rebuilding the recorded environment; cached replay requires no model download.

## Local settings

`.env.example` lists optional device, output-directory, and Hugging Face cache settings. Copy it to `.env` and load it using your shell or environment manager; the CLI reads environment variables and does not automatically parse `.env`. Do not commit credentials. Scientific parameters remain in versioned configurations and frozen artifacts.
