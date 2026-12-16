# R.A.T.C.H.E.T. | Human–Robot Interface

**SCRAPYARD LABS · Experimental development**

R.A.T.C.H.E.T. explores an expressive workshop robotic interface combining voice interaction, visual feedback and modular software components. The goal is to make interaction with experimental equipment more natural and understandable.

## Proposed architecture

```mermaid
flowchart LR
 A[Microphone] --> B[Speech interface]
 B --> C[Interaction logic]
 C --> D[Display and expression]
 C --> E[Speaker]
 C -. future approved commands .-> F[Robot interface]
```

## Engineering priorities

- Modular speech input and output.
- Animated visual feedback for conversational states.
- Clear separation between dialogue and physical device control.
- Explicit operator approval for consequential actions.
- Local experimentation using reclaimed computers and available displays.

## Roadmap

- [ ] Establish repeatable speech and visual interface tests.
- [ ] Measure latency and reliability.
- [ ] Define a constrained device-command interface and safe failure states.
- [ ] Document supported hardware and demonstrations.

This project is experimental; a completed autonomous robot or production-grade voice system is not claimed.

[SCRAPYARD LABS portfolio](https://github.com/jeepstang3471-glitch)
