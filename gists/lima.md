---
date created: Sunday, December 27th 2026, 2:38:17 pm
date modified: Sunday, December 27th 2026, 2:38:17 pm
tags:
  - lima
  - vm
  - sandbox
  - ai
---

# lima vms / sandboxes

Linux VMs on macOS (and Linux) — [lima-vm.io](https://lima-vm.io).

## basic usage

```shell
brew install lima
limactl start
limactl list
limactl shell default # or just: lima
```

## isolated sandbox vm

```shell
limactl start -y \
  --name=foobar \
  --cpus=2 \
  --memory=2 \
  --disk=20 \
  --plain \
  --vm-type=vz \
  --set='.networkOpts.hostLoopback = false' \
  template:default
```

- `--plain` disables host mounts, port forwarding, containerd, and the guest agent.
- `.networkOpts.hostLoopback = false` blocks guest access to host localhost services (`vz` only, Lima v2.3+).

## ai agents & folder sync

See [lima AI examples](https://lima-vm.io/docs/examples/ai/).

Mount only the current directory writable (omit `:w` for read-only, Lima v2.0+):

```shell
limactl start --mount-only .:w
```

Or sync the current folder on demand with diff review on exit (requires `--mount-none` or `--plain` and `rsync` on host and guest; exclude paths with `--sync-exclude` or `.limasyncignore`):

```shell
limactl start --mount-none template:default
limactl shell --sync . default claude
```

## clean up

```shell
limactl list
limactl stop foobar
limactl delete foobar
limactl delete -f -y foobar # force delete without prompt
limactl prune               # clear cached images
```
