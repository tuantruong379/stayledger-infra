# Production node: host-level configuration

The production cluster (context `stayledger`) is a single k3s node, 103.20.96.122, running Ubuntu 24.04 with k3s v1.36.2+k3s1. Kubernetes manifests cannot hold host-level settings, so this file records them. Update it whenever you change the host.

## k3s: `/etc/rancher/k3s/config.yaml`

The unit runs a bare `k3s server` with no CLI flags, so this file holds all of the non-default configuration.

```yaml
kubelet-arg:
  - "image-gc-high-threshold=75"
  - "image-gc-low-threshold=60"
```

Added 2026-12-05. Every deploy pulls a new image, so the disk grew about 7 points a week (74.6% on 2026-12-05, with 39 GiB of images unused). At the default 85% threshold, image GC only starts once the disk is nearly full. With 75/60, the kubelet prunes unused images down to 60%.

On 2026-12-05, `k3s crictl rmi --prune` deleted 452 unused images. Disk usage went from 96G to 78G of 138G (74% to 60%).

- **Check:** `kubectl get --raw /api/v1/nodes/stayledger/proxy/configz` returns `imageGCHighThresholdPercent: 75`.
- **Apply a change:** run `systemctl restart k3s`. The unit uses `KillMode=process`, so containers keep running; only the control plane restarts, for about 20 s.

## Time sync (NTP): blocked upstream

`systemd-timesyncd` is enabled, with servers set in `/etc/systemd/timesyncd.conf.d/stayledger-ntp.conf`. It has never synced, so `node_timex_sync_status` is 0.

The cause is outside the node. The provider drops UDP 123. Two checks on 2026-12-05 showed this:
- tcpdump on `eth0` showed NTP requests leaving and no replies coming back.
- A probe from the node got replies on UDP 53 (8.8.8.8, 1.1.1.1). It timed out on UDP 123 to Cloudflare, Google, Microsoft and the gateway 103.20.97.1.

`ufw` allows all outbound traffic and has an explicit `udp dport 123 accept`.

The clock was within about 1 s of HTTPS `Date` headers after 16 days without sync. Fix: ask the provider to allow outbound UDP 123, or to supply an internal NTP server.
