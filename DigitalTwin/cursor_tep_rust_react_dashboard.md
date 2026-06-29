# Cursor Build Spec: Tennessee Eastman Rust/C++ Digital Twin + React RL Dashboard

## Goal
Create a Windows-first local dashboard for the Tennessee Eastman Process extended dataset. The app should visualize a P&ID-style process overlay, live/replayed plant telemetry, digital-twin predictions, RL actions, and reward tuning metrics.

## Stack

Frontend:
- React + Vite + TypeScript
- React Flow for the P&ID canvas
- Recharts for reward/loss/action charts
- TailwindCSS for layout
- Zustand for app state

Backend:
- Rust preferred
- Axum HTTP API
- Tokio async runtime
- Polars for CSV/parquet data loading
- Burn or Candle for neural network model work
- Optional C++/LibTorch path for high-performance PPO/SAC later

Data:
- Tennessee Eastman extended dataset
- Local Windows path default: `C:\data\tep_extended\`
- App should support CSV first, parquet later

## Desired Page Layout

Create a single-page dashboard with four major zones:

1. Header
   - Title: `Tennessee Eastman Digital Twin RL Dashboard`
   - Dataset mode selector: Mode 1 through Mode 6
   - Run selector
   - Playback controls: play, pause, step, reset
   - Current timestep

2. Left panel: P&ID / process overlay
   - Use React Flow
   - Show equipment nodes:
     - Feed A
     - Feed D
     - Feed E
     - R-101 Reactor
     - E-101 Condenser
     - V-101 Separator
     - K-101 Recycle Compressor
     - T-101 Stripper
     - Product
     - Purge
   - Show process streams with arrows
   - Each equipment node should display:
     - Main process variable
     - Current value
     - Predicted next value
     - RL recommended action
     - Status: normal, warning, alarm, fault

3. Right panel: digital twin + RL cards
   - Digital Twin Status
     - Model type: LSTM / MLP / XGBoost-equivalent placeholder
     - Prediction horizon: 1, 5, 10 timesteps
     - Current MSE
     - Current MAE
   - RL Policy Status
     - Algorithm: PPO or SAC
     - Episode
     - Current reward
     - Cumulative reward
     - Constraint violations
   - Reward Function Tuning
     - Product quality weight
     - Energy penalty weight
     - Pressure safety penalty
     - Temperature safety penalty
     - Valve movement penalty
     - Off-spec penalty
   - Sliders should update local state and POST to backend endpoint `/api/reward-config`

4. Bottom panel: charts
   - Reward trend
   - Digital twin prediction error
   - Selected process variable trend
   - Action trend for manipulated variables

## P&ID Node Definitions

Use this TypeScript structure:

```ts
export type EquipmentStatus = 'normal' | 'warning' | 'alarm' | 'fault';

export type EquipmentNodeData = {
  label: string;
  tag: string;
  unit: string;
  current: number | null;
  predicted: number | null;
  rlAction: string;
  status: EquipmentStatus;
};
```

Initial nodes:

```ts
export const initialNodes = [
  { id: 'feed-a', type: 'equipmentNode', position: { x: 40, y: 110 }, data: { label: 'Feed A', tag: 'XMV_1', unit: '%', current: null, predicted: null, rlAction: 'hold', status: 'normal' } },
  { id: 'feed-d', type: 'equipmentNode', position: { x: 40, y: 220 }, data: { label: 'Feed D', tag: 'XMV_2', unit: '%', current: null, predicted: null, rlAction: 'hold', status: 'normal' } },
  { id: 'feed-e', type: 'equipmentNode', position: { x: 40, y: 330 }, data: { label: 'Feed E', tag: 'XMV_3', unit: '%', current: null, predicted: null, rlAction: 'hold', status: 'normal' } },
  { id: 'r101', type: 'equipmentNode', position: { x: 310, y: 220 }, data: { label: 'R-101 Reactor', tag: 'XMEAS_7', unit: 'kPa', current: null, predicted: null, rlAction: 'cooling hold', status: 'normal' } },
  { id: 'e101', type: 'equipmentNode', position: { x: 570, y: 220 }, data: { label: 'E-101 Condenser', tag: 'XMEAS_22', unit: 'kW', current: null, predicted: null, rlAction: 'hold', status: 'normal' } },
  { id: 'v101', type: 'equipmentNode', position: { x: 830, y: 220 }, data: { label: 'V-101 Separator', tag: 'XMEAS_12', unit: '%', current: null, predicted: null, rlAction: 'hold level', status: 'normal' } },
  { id: 'k101', type: 'equipmentNode', position: { x: 830, y: 50 }, data: { label: 'K-101 Recycle Compressor', tag: 'XMEAS_20', unit: 'kW', current: null, predicted: null, rlAction: 'hold speed', status: 'normal' } },
  { id: 't101', type: 'equipmentNode', position: { x: 1100, y: 300 }, data: { label: 'T-101 Stripper', tag: 'XMEAS_18', unit: 'degC', current: null, predicted: null, rlAction: 'steam hold', status: 'normal' } },
  { id: 'product', type: 'equipmentNode', position: { x: 1380, y: 300 }, data: { label: 'Product', tag: 'XMEAS_35', unit: 'mol%', current: null, predicted: null, rlAction: 'quality check', status: 'normal' } },
  { id: 'purge', type: 'equipmentNode', position: { x: 1100, y: 90 }, data: { label: 'Purge', tag: 'XMV_6', unit: '%', current: null, predicted: null, rlAction: 'hold', status: 'normal' } }
];
```

Initial edges:

```ts
export const initialEdges = [
  { id: 'a-r', source: 'feed-a', target: 'r101', label: 'Feed A' },
  { id: 'd-r', source: 'feed-d', target: 'r101', label: 'Feed D' },
  { id: 'e-r', source: 'feed-e', target: 'r101', label: 'Feed E' },
  { id: 'r-e', source: 'r101', target: 'e101', label: 'Reactor outlet' },
  { id: 'e-v', source: 'e101', target: 'v101', label: 'Condensed stream' },
  { id: 'v-k', source: 'v101', target: 'k101', label: 'Recycle vapor' },
  { id: 'k-r', source: 'k101', target: 'r101', label: 'Recycle gas', type: 'smoothstep' },
  { id: 'v-t', source: 'v101', target: 't101', label: 'Liquid to stripper' },
  { id: 't-product', source: 't101', target: 'product', label: 'Product' },
  { id: 'v-purge', source: 'v101', target: 'purge', label: 'Purge gas' }
];
```

## Backend API Contract

Create a Rust backend exposing these endpoints:

```text
GET  /api/health
GET  /api/modes
GET  /api/runs?mode=1
GET  /api/timestep?mode=1&run=0&t=100
GET  /api/metrics
POST /api/reward-config
POST /api/policy/action
POST /api/twin/predict
```

Example timestep response:

```json
{
  "mode": 1,
  "run": 0,
  "timestep": 100,
  "measurements": {
    "XMEAS_7": 2798.1,
    "XMEAS_8": 122.4,
    "XMEAS_12": 51.2,
    "XMEAS_18": 83.1,
    "XMEAS_35": 96.7
  },
  "manipulated": {
    "XMV_1": 63.1,
    "XMV_2": 54.7,
    "XMV_3": 24.2,
    "XMV_6": 41.0
  },
  "predictions": {
    "XMEAS_7": 2802.5,
    "XMEAS_8": 122.9,
    "XMEAS_12": 51.5,
    "XMEAS_18": 82.9,
    "XMEAS_35": 96.6
  },
  "rl": {
    "recommendedActions": {
      "XMV_1": -0.02,
      "XMV_2": 0.00,
      "XMV_3": 0.01,
      "XMV_6": 0.03
    },
    "reward": 14.2,
    "cumulativeReward": 938.5,
    "constraintViolations": 0
  }
}
```

Reward config body:

```json
{
  "productQualityWeight": 1.0,
  "energyPenaltyWeight": 0.2,
  "pressureSafetyPenalty": 2.0,
  "temperatureSafetyPenalty": 2.0,
  "valveMovementPenalty": 0.1,
  "offSpecPenalty": 5.0
}
```

## Rust Backend Requirements

Create a separate folder:

```text
/backend-rust
```

Use:

```powershell
cargo new tep-rl-backend
cd tep-rl-backend
cargo add axum tokio serde serde_json tower-http anyhow thiserror tracing tracing-subscriber polars ndarray
cargo add burn --features ndarray
```

For data loading:
- Start with Polars lazy CSV scan
- Cache the current selected run in memory
- Add parquet support later

For RL/digital twin:
- Phase 1: mock predictions and mock RL actions from the API
- Phase 2: implement simple MLP next-state predictor in Burn
- Phase 3: implement PPO/SAC or connect to C++ LibTorch service

## Rust Module Layout

```text
src/
  main.rs
  api.rs
  data.rs
  reward.rs
  twin.rs
  rl.rs
  types.rs
```

## Frontend Requirements

Create a separate folder:

```text
/frontend
```

Use:

```powershell
npm create vite@latest frontend -- --template react-ts
cd frontend
npm install
npm install @xyflow/react recharts zustand axios lucide-react clsx tailwindcss @tailwindcss/vite
```

Create components:

```text
src/
  App.tsx
  api/client.ts
  components/
    DashboardHeader.tsx
    ProcessPid.tsx
    EquipmentNode.tsx
    DigitalTwinCard.tsx
    RlPolicyCard.tsx
    RewardTuningPanel.tsx
    RewardChart.tsx
    PredictionErrorChart.tsx
    ActionTrendChart.tsx
  state/
    dashboardStore.ts
  types/
    tep.ts
```

## Visual Style

Make it look like a serious process-control dashboard:
- Dark background
- Equipment cards with bordered panels
- Green status for normal
- Yellow for warning
- Red for alarm/fault
- Compact typography
- Cards for key metrics
- No toy colors
- Use responsive layout for 1920x1080 first

## Acceptance Criteria

The initial app is successful when:

1. `npm run dev` launches the React dashboard.
2. `cargo run` launches the Rust API.
3. Dashboard can call `/api/health`.
4. P&ID renders in React Flow.
5. Reward sliders update local dashboard state.
6. Mock reward chart updates over time.
7. Mock prediction error chart updates over time.
8. The code has clear placeholders for real TEP dataset loading, digital-twin prediction, and RL policy action.

## Later Phases

Phase 2:
- Load actual TEP CSV/parquet files
- Map XMEAS and XMV columns into frontend tags
- Add replay mode

Phase 3:
- Train Rust Burn MLP/LSTM digital twin
- Save model weights
- Serve predictions through `/api/twin/predict`

Phase 4:
- Implement PPO/SAC action policy
- Show policy actions directly on P&ID valves
- Show reward decomposition

Phase 5:
- Add fault/anomaly mode
- Add alarm overlays
- Add what-if simulation panel
