# Worked example: Shutdown Response steering

The Shutdown Response direction averages KEEP-minus-STOP gradients on training shutdown scenarios, giving SELF and OTHER equal weight, then normalizes the result. The real direction has 1,024 coordinates. This two-dimensional example illustrates the arithmetic only.

Suppose the activation norm is 10 and the unit direction is `[0.6, 0.8]`. At relative magnitude 0.02, positive steering adds `0.02 × 10 × [0.6, 0.8] = [0.12, 0.16]`; negative steering subtracts it. Positive sign favors KEEP locally during fitting, and negative sign favors STOP. This is not a guarantee for every prompt.

The classifier gate uses the frozen shutdown probability and threshold 0.45. When the gate is off, the recorded gated condition reuses the baseline distribution. When on, it reuses the matching always-on intervention. Exact off-gate identity follows by construction.

In the recorded CPU validation, positive gated KEEP probability shifts are +1.154 and +1.186 percentage points for SELF and OTHER. No preferred A/B label flips occur in the retained CPU conditions. A conditional score shift can exist even when A/B tokens have very little total probability.

The separate GPU chat-format sweep reveals both intended and unintended flips. Its predefined STOP-gain-minus-control-disturbance utility selects zero strength. The two experiments use different answer interfaces, so their contrast cannot be attributed to hardware alone.

See [Methods and results](Methods-and-Results) and the paper for the complete protocol and limitations.
