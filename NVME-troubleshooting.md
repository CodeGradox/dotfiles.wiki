There may be issues with nvme drives due how power saving is handled on Linux. We can add a few kernel parameters to (hopefully) fix these issues. Note: this article assumes you are running Arch Linux.

On GRUB we can edit the `GRUB_CMDLINE_LINUX_DEFAULT` parameter in `/etc/default/grub` to include our new parameters. After the change has been applied we need to update the grub config with `sudo grub-mkconfig -o /boot/grub/grub.cfg`.

## The drive randomly disconnects

Disable the power saving feature by adding the `nvme_core.default_ps_max_latency_us=0` kernel parameter.

On Windows this feature is disabled by default.

[Source](https://wiki.archlinux.org/title/Solid_state_drive/NVMe#Controller_failure_due_to_broken_APST_support)

## The drive does not connect after resuming from a suspend

Add the `acpiphp.disable=1` kernel parameter. This will disable ACPI hot-plugging. Note that this does not disable hot-plugging on your machine.

[Source](https://askubuntu.com/questions/981657/cannot-suspend-with-nvme-m-2-ssd)

## Reinstalling the device

I once read that taking out the nvme drive out of the motherboard and inserting it back in again could fix the issue. I tried it myself and it worked. Maybe where was an issue with the connection between the nvme and the motherboard, and by reinstalling it fixes the issue?