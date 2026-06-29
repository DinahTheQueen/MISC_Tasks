# Tennessee Eastman Digital Twin - Next Development Steps

## 1. Add Tag Registry (Highest Priority)

Current architecture:

```text
Equipment
```

Target architecture:

```text
Equipment
    ↓
Tags
    ↓
Control Narrative
    ↓
Digital Twin
```

### Example Tag

```json
{
  "tag": "XMEAS_7",
  "name": "Reactor Pressure",
  "unit": "kPa",
  "equipment": "R-101",
  "control_narrative": [
    "Feed A increase raises reactor pressure",
    "Condenser cooling lowers pressure"
  ]
}
```

### Future TEP Mapping

```text
XMEAS_1 → Feed A
XMEAS_2 → Feed D
XMEAS_3 → Feed E
...
XMV_1 → Valve Position
XMV_2 → Feed Control Valve
```

The UI should never reference raw TEP variables directly.

The Tag Registry becomes the abstraction layer between:

```text
TEP Dataset
↓
Tag Registry
↓
Dashboard
```

---

## 2. Add Time Travel Replay

### Purpose

Enable replay of plant history and fault progression.

### Controls

```text
t = 0
t = 100
t = 500
t = 1000
```

### Behavior

Moving the slider should:

* Rewind the entire P&ID
* Replay operator actions
* Replay expected sequence
* Replay actual sequence
* Recalculate drift
* Recalculate root cause suggestions

### Value

This becomes a powerful fault investigation tool.

---

## 3. Add Fault Injection Framework

### Tennessee Eastman Contains 21 Faults

Create a fault manager:

```text
Fault
Severity
Start Time
End Time
```

### Examples

```text
Fault 3
Loss of Feed A

Fault 9
Cooling Water Failure

Fault 15
Valve Stiction
```

### Long-Term Goal

Automatically compare:

```text
Expected Response
vs
Actual Response
```

for every fault scenario.

---

## 4. Add Narrative Confidence

Replace:

```text
MATCH
MISMATCH
```

with:

```text
Confidence 98%
Confidence 87%
Confidence 34%
```

### Reason

Operators tend to trust confidence scoring more than binary pass/fail logic.

---

## 5. Add RL Recommendation Queue

Do not allow direct autonomous actions.

Use recommendation mode.

### Example

```text
RL Suggests:
Increase Feed A 2%

Reason:
Pressure below optimal

Expected Reward:
+5.4
```

### Goal

Keep operator in the loop.

This better reflects real industrial deployments.

---

## 6. Add Equipment Health

Every asset receives:

```text
Health Score
0 - 100
```

### Derived From

* Drift
* Response lag
* Prediction error
* Fault history

### Example

```text
Separator
Health: 91

Reactor
Health: 97

Valve V-12
Health: 62
```

### Long-Term Goal

Convert drift analytics into predictive maintenance.

---

## 7. Add Causality Graph

### Example

```text
Feed A
 ↓
Reactor Pressure
 ↓
Separator Level
 ↓
Production Rate
```

Store this as a directed graph.

### Questions the System Should Answer

```text
Why did production drop?
```

Trace:

```text
Production Rate
↓
Separator Level
↓
Reactor Pressure
↓
Feed A Valve
```

### Goal

Move from monitoring to explanation.

This is where the platform starts behaving like a true digital twin.

---

## 8. Build the Data Pipeline Before Dataset Arrival

### Backend Structure

```text
backend/
├── loaders/
│   └── tep_loader.rs
│
├── models/
│   └── digital_twin.rs
│
├── rl/
│   └── ppo.rs
│
├── api/
│   └── telemetry.rs
│
└── tags/
    └── tag_registry.rs
```

### Initial Flow

```text
load_csv()
    ↓
map_tags()
    ↓
emit_timeseries()
```

Once the Tennessee Eastman dataset arrives, the dashboard should immediately begin consuming telemetry without UI changes.

---

# Highest Value Additions Before Data Arrives

Priority Order:

```text
1. Tag Registry
2. Causality Graph
3. Time Travel Replay
```

These three features transform the project from a dashboard into a digital twin platform.
