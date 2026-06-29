# Tennessee Eastman P&ID Specification

React Flow canvas for the Tennessee Eastman Process digital-twin dashboard.

## Equipment Nodes

| ID | Label | Tag | Unit |
|----|-------|-----|------|
| feed-a | Feed A | XMV_1 | % |
| feed-d | Feed D | XMV_2 | % |
| feed-e | Feed E | XMV_3 | % |
| r101 | R-101 Reactor | XMEAS_7 | kPa |
| e101 | E-101 Condenser | XMEAS_22 | kW |
| v101 | V-101 Separator | XMEAS_12 | % |
| k101 | K-101 Recycle Compressor | XMEAS_20 | kW |
| t101 | T-101 Stripper | XMEAS_18 | degC |
| product | Product | XMEAS_35 | mol% |
| purge | Purge | XMV_6 | % |

## Process Streams (Edges)

- Feed A → R-101 Reactor
- Feed D → R-101 Reactor
- Feed E → R-101 Reactor
- R-101 Reactor → E-101 Condenser (Reactor outlet)
- E-101 Condenser → V-101 Separator (Condensed stream)
- V-101 Separator → K-101 Recycle Compressor (Recycle vapor)
- K-101 Recycle Compressor → R-101 Reactor (Recycle gas, smoothstep)
- V-101 Separator → T-101 Stripper (Liquid to stripper)
- T-101 Stripper → Product
- V-101 Separator → Purge (Purge gas)

## Node Data Shape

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

## Status Colors

- **normal** — green border/indicator
- **warning** — yellow
- **alarm** / **fault** — red
