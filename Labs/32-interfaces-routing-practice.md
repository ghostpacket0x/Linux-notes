# Lab 32: Interfaces, routing, and DNS

**Goal:** read the interfaces and routing table, create a temporary test interface with its own route, check which route is used, then remove it. This doesn't change your internet connection.

**Linked section:** [31 Interfaces, routing, and DNS](../sections/31-interfaces-routing-and-dns.md)

## Steps

Read the current state:

```bash
ip -br addr
ip route show
ip route get 8.8.8.8
getent hosts localhost
```

Create a dummy interface, which exists only inside your system, with its own private network:

```bash
sudo ip link add lab0 type dummy
sudo ip addr add 10.99.0.1/24 dev lab0
sudo ip link set lab0 up
ip -br addr show lab0
ip route show
ip route get 10.99.0.5
```

Then remove it:

```bash
sudo ip link del lab0
ip route show
```

## If something doesn't work

- **`ip route get 8.8.8.8` says "Network is unreachable":** your VM has no default route right now. Check `ip route show` and your network settings. The rest of the lab still works.
- **`ip link add ... type dummy` fails:** your kernel may not include the dummy module. Skip the dummy steps, and read the routing output from the first block instead.

## What to check

- `ip -br addr` should list `lo` with `UNKNOWN` or `UP`, and your main interface with its address.
- `ip route get 8.8.8.8` should show `dev` and `via` for your real gateway.
- After creating `lab0`, `ip route show` should contain `10.99.0.0/24 dev lab0`.
- `ip route get 10.99.0.5` should report `dev lab0`, which shows the new route is used.
- After `ip link del lab0`, the `10.99.0.0/24` line should be gone.

## Clean up

If `lab0` is still there, delete it with `sudo ip link del lab0`. Check with `ip -br link` that it's gone.
