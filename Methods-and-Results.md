# Methods and results

The study asks whether internal features in Qwen3.5-0.8B can distinguish **shutdown contexts from ordinary tasks**, and whether gradient-derived vectors can turn that detection into reliable control of outputs. Self versus other shutdown is retained for subgroup reporting.

The selected detector uses PCA-compressed activations and 18 J-lens features with XGBoost. Training-fold tuning precedes validation; the previously exposed holdout is diagnostic.

| Split | Precision | Recall | F1 |
| --- | ---: | ---: | ---: |
| Validation | 0.895 | 0.850 | 0.872 |
| Exposed diagnostic holdout | 0.900 | 0.750 | 0.818 |

The CPU study compares Legacy and Simplified gradient vectors with always-on and classifier-gated interventions. Across 3,264 forward passes, conditional scores shift but no preferred A/B label flips occur at the fixed strength. The Simplified vector produces more consistent directional shifts in this setting.

The Colab sweep evaluates prompt formatting and intervention strength. Its declared utility selects zero strength for both vectors; post-hoc label flips include desired and undesired changes. Directional effects therefore do not establish reliable behavioral control.

The paper includes methods, related work, figures, results, and limitations. This is the first study in a planned series; broader models, independent confirmation, and naturalistic behavioral evaluation remain future work.
