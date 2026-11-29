# 31. Interfaces, routing, and DNS

Section 10 covered the basic `ip` commands. This section explains what their output means, how Linux chooses where to send a packet, and how it turns a name into an address.

Changing routes or DNS settings can cut off a remote connection. Test on your own VM, use the console if you have one, and make temporary changes that disappear at reboot.

## Reading interfaces

| Command | What it does | Example |
|---|---|---|
| `ip -br addr` | Shows each interface on one line with its state and addresses | `ip -br addr` |
| `ip -br link` | Shows each interface on one line with its state and MAC address | `ip -br link` |
| `ip -s link show <interface>` | Shows packet and error counters for one interface | `ip -s link show eth0` |

The `state` column says `UP`, `DOWN`, or `UNKNOWN`. `lo` is the loopback interface, which always points back to your own machine (`127.0.0.1`).

## Reading the routing table

Every packet is sent by the most specific matching route. The default route (`default`) catches everything else.

```bash
ip route show
```

A typical line looks like this:

```
default via 192.168.1.1 dev eth0 proto dhcp metric 100
192.168.1.0/24 dev eth0 proto kernel scope link src 192.168.1.20
```

| Part | Meaning |
|---|---|
| `default` | The route for any address not matched elsewhere |
| `via 192.168.1.1` | The gateway that receives the packet |
| `dev eth0` | The interface used to send it |
| `/24` | The network size: 256 addresses in total, 254 usable by hosts |
| `src` | The address your machine uses on that network |

To find out which route a particular destination uses:

```bash
ip route get 8.8.8.8
```

## Adding and removing a temporary route

Routes added with `ip route add` last until reboot.

| Command | What it does | Example |
|---|---|---|
| `sudo ip route add <network> via <gateway>` | Adds a route through a gateway | `sudo ip route add 10.20.0.0/16 via 192.168.1.1` |
| `sudo ip route del <network>` | Removes a route | `sudo ip route del 10.20.0.0/16` |

To keep a route, it has to be set in your network configuration, which depends on your system. On Kali this is usually NetworkManager (see the `nmcli` commands below).

## DNS: turning names into addresses

Your system looks up names in this order, set by `/etc/nsswitch.conf`:

```bash
grep '^hosts' /etc/nsswitch.conf
```

Usually that's `files` (the `/etc/hosts` file) first, then `dns`. Some systems also list `mdns` for local names ending in `.local`. Check what the system actually resolves:

| Command | What it does | Example |
|---|---|---|
| `getent hosts <name>` | Looks up a name the way programs do, including `/etc/hosts` | `getent hosts example.com` |
| `dig +short <name>` | Asks DNS directly and prints only the answer (install with `sudo apt install dnsutils`) | `dig +short example.com` |
| `dig @1.1.1.1 <name>` | Asks a specific DNS server, to compare results | `dig @1.1.1.1 example.com` |
| `cat /etc/resolv.conf` | Shows the DNS servers the system uses | `cat /etc/resolv.conf` |
| `resolvectl status` | Shows DNS servers per interface, when systemd-resolved is used | `resolvectl status` |
| `cat /etc/hosts` | Shows the static name-to-address mappings | `cat /etc/hosts` |

`/etc/resolv.conf` is often managed automatically, so editing it by hand may be undone. Change DNS through your network manager instead.

## NetworkManager commands

Kali usually uses NetworkManager, which sets addresses, routes, and DNS for you.

| Command | What it does | Example |
|---|---|---|
| `nmcli device status` | Lists devices and whether they're connected | `nmcli device status` |
| `nmcli connection show` | Lists saved connections | `nmcli connection show` |
| `nmcli device show <interface> \| grep -E 'IP4\|DNS\|GATEWAY'` | Shows the addresses, gateway, and DNS for one device | `nmcli device show eth0 \| grep -E 'IP4\|DNS\|GATEWAY'` |

## Notes

- Check the default route with `ip route show` before and after any change.
- If a name resolves in `dig` but not in `getent`, the problem is in `/etc/nsswitch.conf` or `/etc/hosts`, not in DNS.
- A local name in `/etc/hosts` overrides DNS, which is useful for testing and easy to forget about.

## Practice

Try the hands-on lab for this section: [Labs/32-interfaces-routing-practice.md](../Labs/32-interfaces-routing-practice.md)
