# HOMELAB | Reclaimed Computing Infrastructure

**SCRAPYARD LABS · Active experimentation**

The SCRAPYARD LABS homelab repurposes retired small-form-factor and micro desktop computers into a modular environment for robotics, software development and self-hosted experiments. The emphasis is on extending hardware life and learning practical systems engineering.

## Architecture

```mermaid
flowchart LR
 A[Reclaimed PCs] --> B[Virtualization and operating systems]
 B --> C[Development environments]
 B --> D[Experimental services]
 C --> E[Robotics and vision tests]
```

## Engineering focus

- Dell OptiPlex-class reclaimed desktop hardware.
- Linux, Windows and Proxmox virtualization experiments.
- Custom 3D-printed mounting and compact equipment racks.
- Workload isolation, reproducibility and hardware reuse.
- Backup, recovery, resource monitoring and maintenance practices.

## Roadmap

- [x] Multiple computing systems repurposed for development.
- [x] Custom mounting and rack hardware prototyped.
- [ ] Establish consistent inventory and documented recovery procedures.
- [ ] Benchmark representative development workloads and energy use.
- [ ] Document sanitized deployment examples.

Private network topology, device identifiers, IP addresses, credentials and remote-access configurations are intentionally excluded.

[SCRAPYARD LABS portfolio](https://github.com/jeepstang3471-glitch)
