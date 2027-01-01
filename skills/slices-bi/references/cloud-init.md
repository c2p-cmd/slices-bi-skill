# cloud-init on SLICES

## A small example

```yaml
#cloud-config
package_update: true
packages: [git, tmux]
write_files:
  - path: /usr/local/sbin/setup.sh
    permissions: "0755"
    content: |
      #!/bin/bash
      set -euxo pipefail
      # install things here
      touch /var/lib/setup.done
runcmd:
  - /usr/local/sbin/setup.sh > /var/log/setup.log 2>&1
```

- The first line must be exactly `#cloud-config`, or the file is not read as configuration.
- It runs as root, without a terminal: use `apt-get install -y` and
  `export DEBIAN_FRONTEND=noninteractive`.
- Put longer setups in one script with `set -euxo pipefail`. Then it stops at the first error
  and the log shows the failing command.
- Create a marker file as the last step, and check it after `--wait` returns. Do not take
  the end of `--wait` as proof that your script succeeded.
- No passwords or tokens in the file: it stays readable on the machine.
- It runs at first boot only. After changing the file, create a new machine, or copy the script
  over and run it by hand while testing.

## Check and debug

Before creating the machine (needs cloud-init installed locally):

```bash
cloud-init schema --config-file setup.yaml
```

On the machine:

```bash
cloud-init status --long
ls /var/lib/setup.done
sudo tail -n 50 /var/log/setup.log /var/log/cloud-init-output.log
```

## GPU machines

`assets/gpu-cloud-init.yaml` installs the NVIDIA driver, Docker and the NVIDIA container toolkit.
It is shortened from a file (with Ollama added) that worked on Ubuntu 24.04.3 with an RTX PRO 4500.
The shortened version itself has not been run on a machine.

- Recent cards (RTX 50, RTX PRO Blackwell) need the **open** kernel modules: driver packages
  with `-open` in the name. The GTX 980 and GTX 1080 need the packages without `-open`
  (not tested here).
- The `nouveau` driver must be unloaded first. With that, no reboot was needed.
- To let users run Docker without `sudo`, cover `/users/*` as well as `/home/*`. Membership
  of the `docker` group equals root access.
- Publish containers on `127.0.0.1` and open them through an SSH tunnel. Docker's published
  ports also bypass `ufw`.
- Do downloads (models, container images) in the same script, so the machine is ready when
  `--wait` ends.
