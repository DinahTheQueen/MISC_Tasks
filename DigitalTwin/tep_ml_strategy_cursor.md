# Tennessee Eastman ML Strategy: Multi-Step Digital Twin + Control Narrative Feedback

## Goal

Build an offline training pipeline that learns a digital twin of the Tennessee Eastman Process and a policy layer that recommends bounded control adjustments.

The system should:

1. Read historical parquet data.
2. Learn plant dynamics via a **one-step World Model** rolled forward recursively.
3. Predict future plant states from `n+1` through approximately **`n+40`** (~2 hours).
4. Recommend control/instrument adjustments **at every simulation timestep** (not once per run).
5. Simulate those adjustments forward through the World Model.
6. Score itself using **Reward Function v2** (World Model, Policy, Control Narrative Evaluator).
7. Iterate on the reward function and keep the best holdout checkpoint.

Core idea:

```text
Current State at n
      ↓
World Model predicts n+1 (one step)
      ↓
Roll forward recursively → n+2, n+3, … n+40
      ↓
Policy recommends ΔXMV at each timestep
      ↓
Predicted adjusted state is rolled forward
      ↓
Compare prediction vs actual historical future
      ↓
Control Narrative Evaluator scores reward
      ↓
Train better World Model / Policy
```

---

## Fix: Dynamic Closed-Loop Recommendations

The RL recommendation must update at **every simulation timestep**.

Do **not** calculate one static recommendation at the beginning of the run.

At each timestep:

1. Read current plant state at timestep `n`.
2. Read current measured variables `XMEAS_*`.
3. Read current manipulated variables `XMV_*`.
4. Run the policy model or mock policy.
5. Generate a new recommended `ΔXMV`.
6. Apply bounded adjustment to the manipulated variables.
7. Run digital twin prediction for `n+1`.
8. Advance the simulation.
9. Recalculate:
   - expected sequence
   - actual sequence
   - drift score
   - confidence
   - reward
   - root cause suggestions
10. Update the dashboard.

The recommendation should be a function of the current state:

```ts
recommendAction(currentState, currentXmv, timestep)
```

This applies to:

- Offline training rollouts
- Dashboard replay / time-travel
- Future online inference

---

## Important Concept

This is not just anomaly detection.

This is a feedback control narrative model.

The model should learn:

```text
When variable X changes,
instrument Y should move,
process variable Z should respond,
and the final process state should improve.
```

Example:

```text
Feed A Valve increases
      ↓
Feed A Flow increases
      ↓
Reactor Pressure changes
      ↓
Separator Level changes
      ↓
Product Rate changes
```

The model should learn whether the actual sequence matched the expected sequence.

---

## Reward Function v2 (Replace Existing Reward Function)

### New Architecture

Separate the project into **three independent models**.

```text
Historical Data
        │
        ▼
World Model (Digital Twin)
Predicts Future Plant State (XMEAS)

        │
        ▼
Policy Network
Predicts Manipulated Variables (ΔXMV)

        │
        ▼
Control Narrative Evaluator
Scores whether predicted control actions produced the expected instrument and process response.
```

Each model should have its own loss function.

---

## Update Prediction Horizon

Do **NOT** train directly to predict `n+300`.

Instead:

Train a highly accurate **one-step World Model**.

```text
state(n)
    ↓
predict state(n+1)
```

Then recursively roll the model forward.

```text
predict n+1
    ↓
predict n+2
    ↓
predict n+3
    ↓
    ...
    ↓
predict n+40
```

Stop rollout at approximately:

```text
n+40
```

(~2 hours)

Future versions may optionally evaluate:

```text
n+80
n+160
n+300
```

These horizons should be **evaluation-only** and should **not** dominate optimization.

---

## Updated Reward Function

Reward should become:

```text
40%  World Model Prediction Accuracy

25%  Near-Term Prediction Accuracy

15%  Control Narrative Match

10%  Policy Action Similarity

5%   Stable Control Actions

5%   Long-Term Stability

- Safety Penalties
```

---

### World Model Score

Predict future plant measurements.

Score:

```text
Predicted XMEAS
    ↓
Actual XMEAS
```

Higher accuracy = higher reward.

---

### Policy Score

Compare predicted manipulated variables against historical operator actions.

```text
Historical XMV
    ↓
Predicted XMV
```

Example:

```text
Operator:  XMV_1 = +2%
Model:     XMV_1 = +1.8%
```

Calculate:

```text
Action Imitation Loss
```

The goal is **not** to exactly copy the operator.

The goal is to learn reasonable control behavior from healthy operation.

---

### Control Narrative Score

Evaluate:

```text
Operator Action
    ↓
Expected Instrument Response
    ↓
Expected Process Response
    ↓
Expected End State
```

Compare against predicted plant response.

Score:

```text
Narrative Match: 0.0 → 1.0
```

---

### Horizon Weighting

Replace the previous exponential weighting.

Use weighted checkpoints:

```text
40%   n+1
20%   n+3
15%   n+5
10%   n+10
10%   n+20
5%    n+40
```

Near-term prediction is the primary optimization target.

Long-term prediction verifies stability.

---

### Action Penalty

Penalize:

- Large valve movements
- Large actuator movements
- Oscillation
- Rapid direction changes

Example:

```text
50% → 80% → 20% → 90%
```

Large penalty.

Also penalize:

```text
action_penalty = mean(abs(action_delta))
reversal_penalty = mean(abs(action_delta[t] - action_delta[t-1]))
```

---

### Safety Penalty

Add hard penalties if predicted values violate safe ranges.

Examples:

```text
reactor_pressure > upper_limit
reactor_temperature > upper_limit
separator_level < lower_limit
separator_level > upper_limit
```

Start with:

```text
safety_penalty = 100.0 per violation
```

---

### Reward Components (Combined)

```text
reward =
    0.40 * world_model_score
  + 0.25 * near_term_score
  + 0.15 * narrative_match_score
  + 0.10 * policy_imitation_score
  + 0.05 * stable_action_score
  + 0.05 * long_term_stability_score
  - safety_penalty
```

---

## Dataset Input

The offline script should read parquet files from:

```text
data/processed/
```

Expected structure (per-mode run directories from offline pipeline):

```text
data/
├── processed/
│   ├── mode1/
│   │   ├── run_00000/
│   │   │   ├── part-*.parquet
│   │   │   └── stats.json
│   │   └── ...
│   ├── mode2/
│   └── ...
```

Each parquet file should contain:

- `XMEAS_*` measured variables
- `XMV_*` manipulated variables
- timestamp or row index
- mode id
- run id if available
- fault id if available

---

## Training Target

For each row `n`, create training samples:

```text
input:
    current plant state at n
    current manipulated variables at n
    recent history window (30 timesteps)

target (World Model):
    plant state at n+1

target (recursive rollout eval):
    plant states at checkpoint horizons n+1, n+3, n+5, n+10, n+20, n+40

target (Policy):
    historical operator ΔXMV at n
```

Recommended input window:

```text
history_window = 30
```

Primary rollout horizon:

```text
rollout_horizon = 40
```

Evaluation-only horizons (do not dominate loss):

```text
80, 160, 300
```

Input shape:

```text
[history_window, num_features]
```

One-step target shape:

```text
[num_state_features]
```

---

## Feature Groups

### State Variables

State variables are measured process values.

Examples:

```text
XMEAS_1
XMEAS_2
XMEAS_3
...
XMEAS_41
```

### Action Variables

Action variables are manipulated variables.

Examples:

```text
XMV_1
XMV_2
XMV_3
...
XMV_12
```

### Metadata

Optional:

```text
mode_id
fault_id
run_id
time_index
```

---

## Model Type

### Three-Model Architecture

```text
1. World Model (Digital Twin)   — one-step XMEAS prediction
2. Policy Network               — ΔXMV recommendations
3. Control Narrative Evaluator  — sequence / drift scoring (no gradients required)
```

Recommended first implementation:

```text
LSTM World Model + MLP Policy head
```

Better later:

```text
Transformer encoder
Temporal convolution network
Separate trained checkpoints per model
```

World Model input:

```text
past 30 timesteps of XMEAS + XMV
current XMV at n
```

World Model output:

```text
XMEAS at n+1
```

Policy input:

```text
current state at n (XMEAS + XMV)
timestep index (optional)
```

Policy output:

```text
ΔXMV for each manipulated variable (bounded)
```

Use bounded changes:

```text
max_delta_per_step = 0.02
```

Clamp all actions to safe min/max values.

---

## Feedback Control Narrative Loop

For each **simulation timestep** (not once per run):

```text
1. Read current state at n
2. Run policy → recommend ΔXMV
3. Apply bounded adjustment to XMV
4. World Model predicts n+1
5. Advance simulation to n+1
6. Recursively roll forward to n+40 for scoring windows
7. Compare predicted vs actual historical future at checkpoint horizons
8. Control Narrative Evaluator scores sequence match and drift
9. Calculate reward (v2)
10. Update World Model / Policy (per training phase)
11. Update dashboard metrics
```

---

## Holdout Strategy

Score **only** on holdout data.

For each run / dataset:

- Use the **first 80%** of timesteps for training and normalization.
- Hold out the **last 20%** for scoring only.
- Never train on holdout windows.

---

## Training Order

### Phase 1 — World Model Only

Train only the World Model.

Goal:

```text
Accurate one-step prediction: state(n) → state(n+1)
```

Success metric: lowest one-step MSE on holdout.

---

### Phase 2 — Recursive Rollout

Freeze or fine-tune World Model with recursive unrolling.

Goal:

```text
Accurate trajectory to approximately n+40
```

Score at checkpoint horizons: n+1, n+3, n+5, n+10, n+20, n+40.

Future horizons (n+80, n+160, n+300) are eval-only.

---

### Phase 3 — Policy Network

Train the Policy Network.

Goal:

```text
Predict reasonable XMV adjustments similar to healthy operator behavior
```

Loss: Action Imitation + bounded action penalties.

World Model may be frozen during initial policy training.

---

### Phase 4 — Offline Reinforcement Learning

Policy proposes XMV adjustments at each timestep.

World Model predicts the future recursively.

Control Narrative Evaluator scores:

- World Model accuracy
- Policy quality
- Narrative consistency
- Drift
- Safety

Reward updates the Policy (World Model optionally fine-tuned).

Do **not** optimize for autonomous control initially.

Build a reliable Digital Twin first. Then build the Policy. Then train RL against the Digital Twin.

---

## Offline Training Script Requirements

Implementation lives under:

```text
scripts/
├── train_digital_twin.py
├── train_digital_twin.ps1
├── train_digital_twin.config.json
└── ml/
    ├── config.py
    ├── dataset.py
    ├── model.py          ← migrate to world_model.py + policy.py
    ├── reward.py         ← migrate to reward_v2.py
    └── trainer.py        ← phased training orchestrator
```

Outputs:

```text
models/digital_twin/
├── checkpoints/
│   ├── world_model_best.pt
│   ├── policy_best.pt
│   └── best.pt           ← combined or legacy alias
├── training_metrics/
└── prediction_samples/
```

The script should:

1. Load processed parquet run directories.
2. Detect `XMEAS_*` and `XMV_*` columns.
3. Normalize all numeric columns (fit on train split only).
4. Build sliding windows.
5. Hold out last 20% of each run for scoring.
6. Train per phase (World Model → Rollout → Policy → RL).
7. Save model checkpoints.
8. Save prediction samples at checkpoint horizons.
9. Save metrics as JSON.
10. Save reward tuning results.

---

## Sliding Window Logic

For each row `n`:

```text
input_start = n - history_window + 1
input_end = n

one_step_target = n + 1

rollout_targets = n+1, n+3, n+5, n+10, n+20, n+40
```

Only create samples where the full input and target windows exist.

Skip windows that cross:

- different run ids
- different mode ids
- major fault boundary if needed

---

## Metrics To Save

Save training metrics to:

```text
models/digital_twin/training_metrics/digital_twin_metrics.json
```

Include:

```json
{
  "train_loss": [],
  "holdout_score": [],
  "horizon_loss": {
    "n+1": 0.0,
    "n+3": 0.0,
    "n+5": 0.0,
    "n+10": 0.0,
    "n+20": 0.0,
    "n+40": 0.0
  },
  "eval_only_horizons": {
    "n+80": 0.0,
    "n+160": 0.0,
    "n+300": 0.0
  },
  "reward_components": {
    "world_model_score": 0.0,
    "near_term_score": 0.0,
    "narrative_match_score": 0.0,
    "policy_imitation_score": 0.0,
    "stable_action_score": 0.0,
    "long_term_stability_score": 0.0,
    "safety_penalty": 0.0,
    "total_reward": 0.0
  }
}
```

---

## Prediction Samples To Save

Save sample predictions to:

```text
models/digital_twin/prediction_samples/sample_predictions.json
```

Format:

```json
{
  "sample_id": 1,
  "mode_id": 1,
  "run_id": 0,
  "start_timestep": 1000,
  "predictions": [
    {
      "horizon": 1,
      "variable": "XMEAS_7",
      "predicted": 2842.5,
      "actual": 2843.1,
      "error": 0.6
    }
  ],
  "recommended_delta_xmv": {
    "XMV_1": 0.018
  }
}
```

---

## Reward Tuning Output

Save reward tuning to:

```text
models/digital_twin/training_metrics/reward_tuning.json
```

Include multiple reward function settings:

```json
[
  {
    "world_model_weight": 0.40,
    "near_term_weight": 0.25,
    "narrative_weight": 0.15,
    "policy_imitation_weight": 0.10,
    "stable_action_weight": 0.05,
    "long_term_stability_weight": 0.05,
    "safety_weight": 10.0,
    "holdout_score": 0.0
  }
]
```

---

## Reward Tuning Strategy

Tune component weights while keeping the default v2 ratios as baseline.

```text
world_model_weight:     0.30 – 0.50
near_term_weight:       0.15 – 0.30
narrative_weight:       0.10 – 0.20
policy_imitation_weight: 0.05 – 0.15
stable_action_weight:   0.03 – 0.08
long_term_stability_weight: 0.03 – 0.08
safety_weight:          10.0, 50.0, 100.0
```

Choose the setting with:

```text
lowest weighted prediction loss at n+1 and n+3
highest narrative match score
lowest safety violations
smoothest action profile
best policy imitation on healthy runs
```

Always select the best checkpoint by **holdout score only**.

---

## Dashboard Integration

The offline script should export JSON files that the React dashboard can read.

Dashboard should show:

1. Digital twin prediction error by checkpoint horizon (n+1 … n+40).
2. Reward tuning comparison.
3. Best reward function / phase checkpoint.
4. Predicted vs actual traces.
5. **Per-timestep** recommended control adjustments (`recommendAction` output).
6. Narrative verification score.
7. Drift score by equipment.
8. Safety violations.
9. Confidence and root cause suggestions (recalculated each timestep).

Simulation replay must call `recommendAction(currentState, currentXmv, timestep)` on every advance — not once at run start.

---

## Initial Success Criteria

Version 1 should answer:

```text
Given the last 30 timesteps,

Can the World Model accurately predict the next timestep?

Can recursive rollout accurately predict approximately 2 hours into the future?

Can the Policy recommend manipulated variable adjustments similar to healthy operator behavior?

Do those adjustments improve the predicted future?

Does the expected control narrative match the predicted process response?
```

Do not optimize for autonomous control initially.

Build a reliable Digital Twin first.

Then build the Policy.

Then train Reinforcement Learning against the Digital Twin.

---

## Development Order (Summary)

### Phase 1: World Model

```text
Load parquet
Normalize data (train split only)
Create windows
Train one-step model
Validate n+1 on holdout
```

### Phase 2: Recursive Rollout

```text
Roll World Model forward to n+40
Score checkpoint horizons
Eval-only: n+80, n+160, n+300
```

### Phase 3: Policy Model

```text
recommendAction(currentState, currentXmv, timestep)
Bounded ΔXMV
Action imitation vs historical operator
Per-timestep closed loop in dashboard
```

### Phase 4: Offline RL

```text
World Model as simulator
Policy trained against Reward v2
Control Narrative Evaluator scoring
Compare against historical operator actions
```

### Phase 5: Dashboard Playback

```text
Replay historical plant state timestep-by-timestep
Show predicted future at each step
Show recommended adjustment at each step
Show actual future
Show reward, drift, confidence, root cause
```

---

## Do Not Overcomplicate First Version

First version should not be a full autonomous plant controller.

First version should answer the success criteria above — accurate one-step and ~2-hour rollout, reasonable policy imitation, and narrative consistency.

That is enough for version 1.
