---
name: slices-bi
description: Create, reach and release VMs and bare metal machines (including GPU servers) on the SLICES research infrastructure with the `slices bi` command line tool, and set them up automatically with cloud-init. Use this whenever someone mentions SLICES, SLICES-RI, `slices bi`, SLICES Basic Infrastructure, the Ghent or Sophia SLICES sites, or wants a test VM, bare metal server or GPU machine there, even if they only ask why SSH, a cloud-init file or a reservation on such a machine does not work.
---

# SLICES Basic Infrastructure (BI)

`slices bi` reserves VMs and bare metal machines for a limited time. cloud-init installs
software on them at first boot, so a machine can be ready to use without logging in.

Checked with slices-cli 2026.1.4 and slices-cli-bi 2.2.1 on 1 Jan 2027. Flavors, images and
options change: run the matching `list` or `--help` command before relying on a name below.

## How it fits together

project -> experiment -> resources (VMs or bare metal machines)

- Every resource belongs to an experiment, and an experiment to a project.
- An **infrastructure** is one pool of machines. Known ones: `be-gent1-bi-vm1` (Ghent VMs),
  `be-gent1-bi-baremetal1` (Ghent bare metal), `fr-sophia2-bi-vm1` and `fr-sophia2-bi-vm2`
  (Sophia VMs). List them with `slices bi infrastructure list`.
- A **flavor** is the machine size or type. An **image** is the operating system. Both differ
  per infrastructure.

## Before you start

If `slices` is missing, see [references/install.md](references/install.md).

```bash
slices auth login              # the user signs in themselves
slices projects list
slices projects use <project>
slices pubkey list             # SSH keys; add one with `slices pubkey register`
slices experiments list
slices experiments create <experiment> --duration 1d
export SLICES_EXPERIMENT=<experiment>   # replaces --experiment, except in destroy
```

## Be a fair user

Machines are shared, and popular GPU types are often all taken.

- Creating a machine takes it away from others. Confirm the type, count and duration with the
  user unless they already gave them.
- Use a short `--duration` (default 3h) and extend it if needed.
- Offer to release machines as soon as the work is done.
- `destroy` removes the machine and its data. Copy results off first, and get the user's OK.

## Create a machine

`--infra-id` belongs to `bi`, so it goes **before** `create`. Without it, the CLI uses
`bi-orchestrator`.

```bash
# See what exists and what is free
slices bi --infra-id be-gent1-bi-vm1 flavor list
slices bi --infra-id be-gent1-bi-vm1 image list
slices bi machine count                     # free bare metal machines per type

# Four VMs, named node0 to node3
slices bi --infra-id be-gent1-bi-vm1 create node --count 4 --flavor small \
  --image "Ubuntu 24.04.3" --duration 3h --wait

# One GPU machine, set up by cloud-init
slices bi --infra-id be-gent1-bi-baremetal1 create gpu --flavor pcgen08-gpu4500 \
  --image "Ubuntu 24.04.3" --duration 3h --user-data gpu-cloud-init.yaml --wait
```

- Name the flavor and image explicitly, so the result does not depend on changing defaults.
- With `--count`, names get a number from 0 (`node0`). Without it, the name is used as is (`gpu`).
- Ghent VM sizes: `small` 2 CPUs/4 GB, `medium` 4/8, `large` 4/16, `xlarge` 8/32. GPU types look
  like `pcgen07-gpu1080` or `pcgen08-gpu5090`.
- The GPU setup file is for recent cards. For a GTX 980 or 1080, change the driver package as
  its comment says.
- `--wait` also waits for cloud-init. Bare metal took about 5 minutes to start; driver installs
  and model downloads add to that. It does not prove that your script succeeded, so check its
  marker file: `slices bi ssh gpu -- ls /var/lib/gpu-setup.done`.
- `--public-ipv4` gives a VM an address that outside networks can reach, and no firewall was
  active on the Ubuntu image. Add one before starting services. `--private-ipv4` requests a
  private address.
- Different types in one go: `slices bi create-from-file`; read its `--help` first.

## Use it

```bash
slices bi list                              # whole experiment, all sites; -f json for scripts
slices bi ssh node0                         # log in; uses the SLICES jump host when needed
slices bi ssh node0 -- 'nproc; free -h'     # run a command
slices bi ssh node0 -- -N -L 8080:localhost:8080    # open a port of the machine on the laptop
slices bi ssh node0 --no-exec --show ssh_config     # lines for an SSH config file
slices bi scp ./results.csv node0:          # copy files, in either direction
```

The tunnel command stays open until Ctrl-C. Services only need to listen on the machine's own
`localhost`; for containers, use `-p 127.0.0.1:8080:8080`.

Login names differ: `ubuntu` on the Ghent Ubuntu VMs, the SLICES account name on bare metal.
Bare metal home folders are in `/users/<name>`, not `/home`, which breaks scripts that loop
over `/home/*`.

## Extend and release

```bash
slices bi --infra-id be-gent1-bi-vm1 extend node0 --duration 3h   # counted from now, not added to the old end
slices bi --infra-id be-gent1-bi-vm1 destroy node0 --experiment <experiment>   # no confirmation
```

- `destroy` with names deletes at once, and `SLICES_EXPERIMENT` does not work for it.
- `--yes-all-of-them` deletes every resource of the experiment on that infrastructure,
  including other members'. Prefer listing the names.
- `extend` and `destroy` work on one infrastructure at a time, so pass the `--infra-id` the
  resource was created with.
- For "delete everything except X", list first, show the exact names, and get one OK. The list
  does not show who created a machine, and experiments can have several members.
- Afterwards, check with `slices bi list` that only the intended machines are left.

## cloud-init

Pass a file with `--user-data`. It runs once, as root, at first boot. For writing or debugging
one, read [references/cloud-init.md](references/cloud-init.md). For a GPU machine with the NVIDIA
driver and Docker, start from [assets/gpu-cloud-init.yaml](assets/gpu-cloud-init.yaml).

## If something does not work

| Problem | Likely cause and fix |
|---|---|
| `--infra-id` is not accepted | It must come before `create`: `slices bi --infra-id ... create` |
| `No such command 'delete'` | The command is `destroy` |
| No bare metal available | Pick another type from `slices bi machine count` |
| Flavor or image not found | Names differ per infrastructure: list them with the same `--infra-id` |
| SSH to a public address times out after several quick connections | Seen in Ghent, gone after some minutes; probably a connection limit. Reuse one connection (`ControlMaster auto`) |
| Jump host says `administratively prohibited` | It refused to forward to public VM addresses. Connect directly, or jump through another machine of the experiment |
| Machine is up but software is missing | cloud-init probably failed: see the reference file |

## Network between machines

In Ghent, VMs with public addresses and a bare metal machine with a private one reached each
other directly in both directions, without address translation. Other combinations (private VMs,
Ghent to Sophia) were not tested, so check before designing around them: `ping`, then
`nc -zv <address> <port>` with something listening.
