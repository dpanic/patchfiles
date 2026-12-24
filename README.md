# patchfiles

[![Build](https://github.com/dpanic/patchfiles/actions/workflows/release.yml/badge.svg)](https://github.com/dpanic/patchfiles/actions/workflows/release.yml)

One bash file that tunes a freshly installed Ubuntu or Debian machine, and a second one that takes the changes back.

```sh
curl -fsSLO https://github.com/dpanic/patchfiles/releases/latest/download/patch.sh
curl -fsSLO https://github.com/dpanic/patchfiles/releases/latest/download/revert.sh
sudo bash patch.sh limits
```

![Terminal: patch.sh limits raises the open files limit to 2097152, revert.sh limits puts the old file back](docs/demo.gif)

I got the idea when I saw how many config files people write again for every new machine. Patchfiles puts the ones I use into one file you can read, run and undo. It has no agent, no inventory and no dependencies. It does not replace Ansible, Puppet or Terraform: it sets up one server or desktop.

> [!WARNING]
> **`all`, `security` and `sshd` turn off SSH login with a password.** Check that you can log in with a key before you run them, and keep a second session open while you do. `all`, `security`, `networking`, `performance` and `sysctl` turn off IPv6.

## What it changes

| Name | What it sets | Why | Not for you if |
|---|---|---|---|
| `autotune` | At every boot: connection tracking 65,536 entries and open files 262,144 per GB of RAM | Limits that fit the machine, not one number for all | you set these values yourself |
| `limits` | 2,097,152 open files, 65,535 processes, 128 MB stack, for every user and for systemd services | No more "too many open files" | many users share the machine and need low limits |
| `modules` | Loads `tcp_bbr` and `nf_conntrack` at boot | `sysctl` needs both | your kernel is a custom one without them |
| `ring` | Network card buffers at the hardware maximum, from the next boot | Fewer lost packets in short bursts | the card is virtual without such settings: nothing changes |
| `rps` | Spreads incoming packets over all CPUs, only on cards with one queue | One CPU core is no longer the limit | your cards have several queues: nothing changes |
| `scheduler` | I/O scheduler `none` for all SATA, NVMe and SD disks | Flash storage gains nothing from sorting requests | the machine has spinning disks |
| `sshd` | A complete new `sshd_config`: keys only, port 22, IPv4, modern ciphers | Nobody can guess a password that is not accepted | you log in with a password or over IPv6, or use `sshd_config.d` |
| `swap` | Compressed swap in RAM (zram, half of the RAM up to 8 GB), plus a swap file if `/etc/fstab` has no swap | The machine gets slower instead of killing programs when memory runs out | it must never swap |
| `sysctl` | BBR congestion control, 16 MB network buffers, longer queues, shorter keepalive, IPv6 off | Settings for servers with many connections | you need IPv6, or it is a router with connections idle for over 10 minutes |

Every patch is one readable file in [`patches/`](patches).

## Use

Start as root. Take everything, one category, or one name:

```sh
sudo bash patch.sh all
sudo bash patch.sh networking
sudo bash patch.sh sysctl
```

| Category | Names in it |
|---|---|
| `networking` | `autotune` `modules` `ring` `rps` `sysctl` |
| `performance` | `autotune` `limits` `modules` `ring` `rps` `scheduler` `swap` `sysctl` |
| `security` | `sshd` `sysctl` |

Or in one line, without saving the file, from a root shell:

```sh
bash <(curl -fsSL https://github.com/dpanic/patchfiles/releases/latest/download/patch.sh) all
```

`bash patch.sh help` prints the categories and the files. Names are the ones in the tables above: `swap`, not `swap_zram`.

Good to know:

- Reboot after `all`. The network card buffers take effect then, and so do the limits of services that already run.
- `all` runs only on a machine without the marker file `/patchfile`, and every run of `patch.sh` writes that file. If you started with a single name and now want everything, run `sudo rm /patchfile` first.
- On Ubuntu 24.04 and newer, run `sudo systemctl restart ssh` after `sshd`. The script restarts `sshd`, and the service has a different name there.
- Ubuntu 20.04 has no zram package, so `swap` only adds the swap file there.

## Undo

```sh
sudo bash revert.sh all
sudo bash revert.sh sysctl
```

`revert.sh all` works after `patch.sh all`. If you applied single names, revert the same names.

Files that a patch replaced come back from their saved copy, and added blocks are cut out. Kernel values go back at the next reboot. These things stay, remove them by hand if you want them gone:

| After reverting | What stays |
|---|---|
| `autotune` | `/usr/bin/autotune.sh` and the enabled `autotune.service` |
| `scheduler` | `/etc/udev/rules.d/60-scheduler.rules` |
| `swap` | the zram package, `/etc/systemd/zram-generator.conf`, the swap file and its line in `/etc/fstab` |
| `sysctl` | your old `/etc/sysctl.conf` is in `/etc/sysctl.conf.pre-sysctld` |

## Tested on

Release 1.9.0, `patch.sh all` and `revert.sh all`, in containers of Ubuntu 20.04, 22.04, 24.04 and 26.04 and Debian 12 and 13. That covers the files and the services. A container cannot change kernel settings, swap or network cards of its host, so try those on a test machine first.

## Build it yourself

You need Go 1.25.5 or newer.

```sh
git clone https://github.com/dpanic/patchfiles.git
cd patchfiles
go run .
```

This reads `patches/*.yaml` and writes `patch.sh` and `revert.sh` into the same folder. To add your own setting, copy one of the YAML files, change it and build again.

## License

[MIT](LICENSE)

If patchfiles saved you an evening of editing config files, a star helps others find it.
