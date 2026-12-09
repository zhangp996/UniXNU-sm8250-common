# UniXNU SM8250 (kona) common support

Shared hardware description and platform code for Qualcomm SM8250 boards in UniXNU.

## Scope

- `dts/sm8250.dtsi` — SoC resources shared by every kona board: GICv3, ARM arch
  and memory-mapped timers, TLMM, the eight kryo CPUs, GENI I2C, UFS host and PHY,
  MDSS with both DSI controllers and PHYs, USB3, PCIe0/PCIe2, CNSS (QCA6390),
  KGSL (Adreno 650) and the GPU GMU.
- `configs/sm8250.config` — kernel switches shared by the SoC.
- `patches/xnu/series` — ordered SoC XNU patches. Empty until the first patch.
- `kits/` — shared platform operations.

Every address and interrupt in `dts/sm8250.dtsi` was read from the flattened
device tree of a real board (OnePlus 8 Pro IN2020, `/sys/firmware/fdt`) and is
recorded with the node name the phone uses, so a value can be re-checked against
the dump in one step.

## Using it

A board opts in through its `feeds.toml` and `board.toml`:

```toml
[[source]]
name = "sm8250"
kind = "soc"
git = "https://github.com/<owner>/UniXNU-sm8250-common"
commit = "<reviewed commit>"
```

```toml
[board]
soc = "SM8250"
soc_source = "sm8250"

[device_tree]
include_dirs = ["soc:dts"]
```

and includes the dtsi from its board DTS with `/include/ "sm8250.dtsi"`.

## Status

Skeleton: resources are described, no driver is adapted yet. See the device
repository for per-subsystem results.
