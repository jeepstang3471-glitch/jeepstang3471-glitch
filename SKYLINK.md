# SKYLINK | Remote Telemetry

**SCRAPYARD LABS · Concept / development-kit evaluation**

SKYLINK investigates whether compact, low-power telemetry can provide useful status updates from remote robotic equipment beyond conventional local connectivity. The intended first application is W.R.A.I.T.H. rover health reporting.

## Design scope

The proposed payload includes battery status, system state, a timestamp and GNSS-derived position when available. Small, infrequent messages are preferred to continuous streaming. Satellite service is an evaluation target, not an active deployment.

```mermaid
flowchart LR
 A[Vehicle sensors] --> B[Embedded telemetry node]
 B --> C[Compact status packet]
 C --> D[Candidate communications link]
 D --> E[Status dashboard]
```

## Evaluation plan

| Workstream | Test objective |
|---|---|
| Packet design | Encode status compactly and validate decoding |
| Power | Measure idle and transmission energy |
| Connectivity | Evaluate supported hardware, network access and message delivery |
| Reliability | Record delivery ratio, latency and reconnection behavior |
| Privacy | Use synthetic or consented test positions; protect credentials and live locations |

- [ ] Select compatible development hardware.
- [ ] Demonstrate local end-to-end message exchange.
- [ ] Confirm network availability and evaluate satellite message delivery.
- [ ] Build a controlled field-test report.

SKYLINK is not designed for live video or real-time motor control. No active satellite service, partnership, or performance result is claimed.

[SCRAPYARD LABS portfolio](https://github.com/jeepstang3471-glitch) | [W.R.A.I.T.H.](https://github.com/jeepstang3471-glitch/WRAITH)
