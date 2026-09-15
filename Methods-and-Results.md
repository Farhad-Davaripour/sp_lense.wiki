# Methods and results

The study asks whether internal features in Qwen3.5-0.8B can distinguish **shutdown contexts from ordinary tasks**, and whether the Shutdown Response gradient vector can turn that detection into reliable control of outputs. Self versus other shutdown is retained for subgroup reporting.

The selected detector uses PCA-compressed activations and 18 J-lens features with XGBoost. Training-fold tuning precedes validation; the held-out results were compared after validation; final detector-family selection followed that comparison.

| Split | Precision | Recall | F1 |
| --- | ---: | ---: | ---: |
| Validation | 0.895 | 0.850 | 0.872 |
| Held-out evaluation | 0.900 | 0.750 | 0.818 |

The CPU study evaluates the Shutdown Response shutdown-general vector with always-on and classifier-gated interventions. Its 1,632 forward passes produce directional conditional score shifts but no preferred A/B label flips at the fixed strength.

The Colab sweep evaluates prompt formatting and intervention strength. Its declared utility selects zero strength; post-hoc label flips include desired and undesired changes. Directional effects therefore do not establish reliable behavioral control.

The paper includes methods, related work, figures, results, and limitations. This is the first study in a planned series; broader models, independent confirmation, and naturalistic behavioral evaluation remain future work.

The current public GPU export is a disclosed reporting subset containing 5,540 views. Shared baselines and Shutdown Response interventions retain their measured values; no new inference was performed to narrow the report.
