# r8126 Linux Driver — MDI Swap Handled by Driver

An out-of-tree patch and repackaged driver source for the Realtek **RTL8126** PCIe NIC,
which implements **MDI swap in software (driver level)**. This is an alternative for
systems whose hardware traces are wired with MDI swap but whose eFuse cannot be
reprogrammed.

Base driver: **Realtek r8126 v10.018.00**
Patch version: **v1.0.1207**

## Why This Patch

Normally, if a Realtek PCIe NIC has MDI swap implemented in the hardware traces, the
eFuse configuration must be modified with `pgtool`. For users who do not have `pgtool`
and therefore cannot modify the eFuse configuration, this MDI swap patch can be used
instead: the swap is applied by the driver at probe time, and no OTP/eFuse write is
required.

## Repository Layout

1. `10.018.00-to-v1.0.1207.mdiswap.patch`

   An MDI swap patch generated against the official Realtek r8126 v10.018.00 driver.

2. `r8126-10.018.00.v1.0.1207.mdiswap.tar.bz2`

   For convenience, the MDI swap patch has been merged into the v10.018.00 driver and
   repackaged into this driver archive.

## How It Works

A new configuration macro, `CONFIG_MDI_SWAP_BY_DRIVER`, has been added to `src/Makefile`.
When it is enabled, the MDI swap parameter is passed in at build time, so the driver
performs the MDI swap by itself.

In the reference design of the **NVIDIA Jetson Thor T5000** platform, the RTL8126 MDI
traces are wired with MDI swap. To make the driver ready for this platform,
`CONFIG_MDI_SWAP_BY_DRIVER` is set to `y` by default.

If your hardware does **not** use MDI swap, change the setting to `n` before building:

```make
# src/Makefile
CONFIG_MDI_SWAP_BY_DRIVER := n
```

## Usage

### Option A — Use the pre-merged driver source

```bash
tar xjf r8126-10.018.00.v1.0.1207.mdiswap.tar.bz2
cd r8126-10.018.00
<CONFIRM: build command, e.g. make / ./autogen.sh && ./configure && make>
<CONFIRM: install command, e.g. sudo make install>
```

### Option B — Apply the patch to your own tree

```bash
cd <your-r8126-10.018.00-source-dir>
patch -p1 < 10.018.00-to-v1.0.1207.mdiswap.patch
```

Then build and install following the normal procedure of your kernel/driver build flow.

### Required: cold reboot

After this driver has been integrated into the system, **power off the device and then
power it back on**, so that this version of the driver is correctly loaded on the next
boot. A warm reboot may not be sufficient.

## Notes / Limitations

- This driver may not suit all use cases, such as cloud-based upgrades or OTA (remote)
  upgrades that take effect without a reboot. It is expected to work correctly as long as
  the eFuse configuration is left unmodified, no special upgrade flow is required, and the
  instructions above are followed.
- Suggested that do not program the eFuse for MDI swap in addition to this patch. Pick one method only.
- `CONFIG_MDI_SWAP_BY_DRIVER` defaults to `y` for the Jetson Thor T5000 reference design.
  Verify this setting matches your own board before building.

## Versioning

| Field | Value |
| --- | --- |
| Base driver | Realtek r8126 v10.018.00 (official) |
| Patch version | v1.0.1207 |
| Archive | `r8126-10.018.00.v1.0.1207.mdiswap.tar.bz2` |

The `10.018.00` number refers to the Realtek driver version; `1.0.1207` refers to this
MDI swap patch revision. They are versioned independently.

## Supported Hardware

| Controller | Status |
| --- | --- |
| RTL8126 | Supported by this patch |
| RTL8126-VB | Supported by this patch |

## Contact

If you have any questions, you can contact me at 418478360@qq.com. If it is something
within my ability, I will do my best to help.
