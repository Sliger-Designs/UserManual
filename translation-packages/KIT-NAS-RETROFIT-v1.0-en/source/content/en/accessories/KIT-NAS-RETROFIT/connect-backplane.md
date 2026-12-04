### 1. Connect the controller

Use internal **SFF-8643 (Mini-SAS HD)** cables at the backplane. Match the other ends to your HBA, RAID card, or motherboard. Data cables are sold separately.

**Facing the front of the racked chassis**, count bays from left to right. Bay 1 is farthest from the power switch and bay 10 is closest. The connector diagram shows the controller and PSU side of the backplane.

The three SFF-8643 ports carry data for the ten drive bays.

### 2. Power both backplane inputs

One 4-pin input powers bays 1–5 and the other powers bays 6–10. Choose one of the included cable options.

- **EPS/CPU:** Connect the Y-cable to an 8-pin EPS/CPU lead. Plug a 4-pin branch into each backplane input.
- **PCIe:** Connect both adapters to 6-pin PCIe leads. Plug one adapter into each backplane input.

Connect the adapters to the PSU harness leads. Never plug them directly into the PSU’s modular sockets.

[Cable diagrams in the Sliger retrofit FAQ](https://sliger.com/faq/Front-Load%20NAS%20Backplane)
