# r8126_mdi-swap
adding mdi-swap patch into r8126 linux driver v10.018.00

1. Normally, if a Realtek PCIe NIC has MDI swap implemented in the hardware traces, the
   eFuse configuration must be modified with `pgtool`. For users who do not have
   `pgtool` and therefore cannot modify the eFuse configuration, this MDI swap patch can
   be used instead.

2. A new configuration macro, `CONFIG_MDI_SWAP_BY_DRIVER`, has been added to
   `src/Makefile`. In the reference design of the NVIDIA Jetson Thor T5000 platform, the
   RTL8126 MDI traces are wired with MDI swap. To make the driver ready for this platform,
   `CONFIG_MDI_SWAP_BY_DRIVER` is set to `y` by default, so that the MDI swap parameter is
   passed in at build time.

3. After this driver has been integrated into the system, please power off the device and
   then power it back on, so that this version of the driver is correctly loaded on the
   next boot.

4. This driver may not suit all use cases, such as cloud-based upgrades or OTA (remote)
   upgrades that take effect without a reboot. It is expected to work correctly as long as
   the eFuse configuration is left unmodified, no special upgrade flow is required, and the
   instructions above are followed.
