## rpi-cloud-init-mods

This repository provides custom configuration files for **cloud-init** and **netplan** on Raspberry Pi OS images.

By packaging these settings separately, updates can be applied without rebuilding the entire OS image. If you no longer want them, you can simply uninstall this package to revert the changes.

### Included configuration files

* **`usr/lib/netplan/00-network-manager-all.yaml`** — Sets NetworkManager as the default netplan renderer for all network interfaces.
* **`etc/cloud/cloud.cfg.d/99-raspberrypi.cfg`** — Contains Raspberry Pi–specific cloud-init configuration.
