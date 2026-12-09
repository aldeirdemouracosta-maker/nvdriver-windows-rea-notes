# Issue text for nvdriver/nvdriver-windows

**Title:** `analysis/`: WDDM DDI offsets in notes disagree with WDK order; 3 struct layouts in dxgk.rs worth checking against nvlddmkm.sys

---

## Summary

While cross-checking `analysis/closed-driver-621/*.md` against `kernel-wddm/src/dxgk.rs` and Microsoft's
documented `DRIVER_INITIALIZATION_DATA` field order (193 fields, 0x608 bytes), I found three wrong
offsets/labels in the notes and three struct layouts in `dxgk.rs` that look inconsistent with the WDK docs.
The notes fixes are in this repo, applied on top of `bbf9af1`:
https://github.com/aldeirdemouracosta-maker/nvdriver-windows-rea-notes-
(`patches/all-commits.mbox.patch`, apply with `git am`). The code items need the reference
`nvlddmkm.sys`, which I don't have, so I'm reporting them rather than patching them.

## What matched

- All 97 named slots in `DriverInitializationData` match the WDK field order, and the struct sums to 0x608.
- 54 escape sizes compared between the notes and `src/common/abi/src/wddm.rs` match (the 2 apparent
  mismatches, `0x01000001` and `0x05000010`, are payload-vs-total-size conventions).
- `DXGK_DEVICE_INFO`, `DXGKRNL_INTERFACE`, `DXGKARG_ESCAPE`, `QUERYADAPTERINFO`, `SETVIDPNSOURCEADDRESS`,
  `SIGNALMONITOREDFENCE` and others match the WDK header/doc order.

## Errors in the notes (fixed in the linked patches)

| Note | Notes said | WDK order / dxgk.rs |
|---|---|---|
| `wddm-vidpn-display.md` `+0x120` (slot 36) | `RecommendFunctionalVidPn` | `QueryCurrentFence` |
| `wddm-vidpn-display.md` `+0x130` (slot 38) | `RecommendMonitorModes` | `RecommendFunctionalVidPn` |
| `wddm-vidmm-vidsch.md` `SignalMonitoredFence` | `+0x430` (slot 134; that slot is `NotifyFocusPresent`) | `+0x480` (slot 144) |
| `wddm-vidmm-vidsch.md` `DxgkCbNotifyInterrupt` / `NotifyDpc` | `+0x60` / `+0x68` | `+0x80` / `+0x88` (`+0x60` is `IsDevicePresent`) |

The trampoline/backing VAs next to the corrected rows were carried over unchanged. Their pairing with
the corrected slot is not re-verified in disassembly.

## Possible issues in `dxgk.rs` (need confirmation against `nvlddmkm.sys`)

The WDK docs give field order but not types, and flatten unions, so these are flagged as suspicious,
not confirmed bugs. Types below are inferred.

1. **`DxgkArgSubmitCommandToHwQueue`.** Docs order: `hHwQueue`, `HwQueueProgressFenceId`,
   `DmaBufferVirtualAddress`, `DmaBufferSize`, `DmaBufferPrivateDataSize`, `pDmaBufferPrivateData`, ...
   That gives fence id `+0x08`, VA `+0x10`, size `+0x18`, private-data size `+0x1c`, private data `+0x20`.
   The Rust struct has VA `+0x08`, size `+0x10`, private-data size `+0x18`, private data `+0x20`,
   fence id `+0x28`. Only `pDmaBufferPrivateData` agrees. The note claims these offsets were verified at
   `0x140e09d77..0x140e09dac`; it would be worth re-checking that disassembly.
2. **`DxgkArgMapCpuHostAperture`.** Docs order: `..., NumberOfPages, pCpuHostAperturePages (+0x10),
   pMemorySegmentPages (+0x18)`. The Rust fields at `+0x10` / `+0x18` are named `p_pages` /
   `p_cpu_host_aperture_pages`, and `dxgk_ddi_map_cpu_host_aperture` reads its first page index from
   the `+0x18` field. The names look swapped relative to the docs.
3. **`DxgkArgUnmapCpuHostAperture`.** Docs order: `NumberOfPages, pCpuHostAperturePages (+0x08),
   SegmentId, PhysicalAdapterIndex`. The Rust struct has `physical_adapter_index` at `+0x04` and no
   `SegmentId`.
4. **`DxgkArgSetRootPageTable`** (lower confidence). Docs list `hContext, Address, NumEntries`; Rust
   splits `Address` into `segment_id` + `segment_offset`. May be a nested struct, so I can't tell.

## Method and limits

- Rust offsets were taken by compiling the `#[repr(C)]` structs in a scratch crate and printing
  `offset_of!`.
- References: Microsoft's documentation for `DRIVER_INITIALIZATION_DATA` and the `DXGKARG_*` structs, and
  an old WDK header copy (ReactOS `d3dkmddi.h` / `dispmprt.h`), which lacks the WDDM 2.4+ structs.
- This confirms slot and field **positions** only. It does not confirm what the stock driver does.

## Suggested next step

Read slots `+0x120`, `+0x130` and `+0x480` of the table at `0x1461f3f70`, and the
`SubmitCommandToHwQueue` / `MapCpuHostAperture` callees in `621.47` `nvlddmkm.sys`, and record the result
in `analysis/closed-driver-621/` with `[A]` evidence tags.
