<!--
Copyright: (c) 2026, Richard Lynch
SPDX-License-Identifier: GPL-3.0-or-later
-->

# richard_lynch.workstation

Workstation and device roles: post-install setup and live-state reports for a Bazzite gaming workstation, per-component fan control, Raspberry Pi boot media, image seeding, host setup and fleet reports, bootable USB media, and BIOS flashing media for one ASUS board.

## Roles

| Role | Description |
| ---- | ----------- |
| `asus_tuf_b850m_bios` | BIOS management for the ASUS TUF GAMING B850M-PLUS WIFI7 W |
| `bazzite_workstation` | Post-install setup for a Bazzite gaming workstation |
| `config_fan_control` | Fan control by normalised per-component thermal demand |
| `rpi_boot_media` | Pi 4 boot media: EEPROM order, SSD provisioning, rescue-card sealing |
| `rpi_fleet_report` | Whole-fleet drift report for the Pi nodes |
| `rpi_host_setup` | Per-Pi OS baseline: identity, packages, USB quirks, cgroups |
| `rpi_image_media` | Seed a written Pi card for a fully headless first boot |
| `usb_media` | Inspect, benchmark, verify and write USB install media on macOS |

## Install

```sh
ansible-galaxy collection install richard_lynch.workstation
```

or pin it in `requirements.yml`:

```yaml
collections:
  - name: richard_lynch.workstation
    version: "1.1.0"
```

Requires ansible-core >=2.19.0.

## Development

```sh
make check                          # every check CI runs, in the devcontainer
make ansible-sanity ansible-test    # ansible-test on its own
# build from a fresh clone: a build in a checkout also packs untracked files
dir="$(mktemp -d)" && git clone --quiet . "$dir" && make -C "$dir" ansible-build   # into $dir/ansible/dist
```

CI, the disclosure gate and releases are the Ansible stack of
[template-core](https://github.com/Richard-Lynch/template-core)
([docs/template/ansible.md](docs/template/ansible.md)). A release is a merged pull
request that bumps `version` in `galaxy.yml` and adds the matching
`CHANGELOG.md` section. `export.manifest` lists every tracked path; update it in
the same commit as any file added or removed.

## Licence

GPL-3.0-or-later. See [LICENSE](LICENSE).
