# AGENTS.md — UniXNU-sm8250-common

Shared Qualcomm SM8250 (kona) support for UniXNU device repositories.

## Read first

- `docs/porting/soc-support.md` — when to reuse this repository and what belongs here.
- `docs/porting/device-tree.md` — bindings, address translation, interrupts.
- `docs/porting/drivers.md` — driver order and the board inputs each one needs.

## Rules

- Only SoC-wide resources belong here. Board wiring (panel, touch, enable GPIOs,
  reserved memory, CPU enablement, partition geometry) belongs in the board DTS.
- Every register range and interrupt needs a source: the device's own device tree,
  firmware, or a hardware measurement. Do not invent values.
- A new kernel switch goes to `configs/sm8250.config` with its driver port; record
  the result on the device that verified it.
- Keep `patches/xnu/series` ordered and complete; an empty series file is valid.
