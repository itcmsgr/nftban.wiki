# Forwarded Traffic (`nftban firewall forward`)

> As of v1.235.0; unchanged on main `f98c7852` (2026-11-25). Described from the code:
> `install/nftables/nftables.conf.tpl` (forward chains) and `cli/lib/nftban/lib/nftban_forward.sh`.

Most NFTBan rules protect traffic **to** the host (the input path). Traffic that passes **through**
the host — from containers to the internet, or from the internet to a port published by a container —
takes the forward path. This page covers that path.

---

## When it concerns you

- Containers on the host (Docker CE bridge driver: `docker0`, `br-<12 hex digits>`), or the host
  routes traffic between interfaces.
- If nothing is forwarded on the host, the forward policy has no visible effect.

NFTBan does **not** change `net.ipv4.ip_forward` or IPv6 forwarding; `status` only reports them.

---

## The policy

NFTBan has its own `forward` chain in the `ip nftban` and `ip6 nftban` tables
(`nftables.conf.tpl:549-564` IPv4, `:1039-1054` IPv6), policy **drop**. In order:
1. traffic from a banned source (manual bans and the shared blacklist) is dropped, in both directions;
   a whitelisted source is exempt from the ban, but is not accepted by that;
2. established and related traffic is accepted; invalid traffic is dropped;
3. traffic from an allowed bridge to an allowed uplink interface is accepted (container egress);
4. traffic to a published port (DNAT by another table, for example Docker's) is accepted only from the
   sources you allowed for that port and family;
5. everything else is dropped.

Every NFTBan rule in this chain carries a comment `nftban:fwd:<id>`. A rule without it is **unmanaged**
(not created by NFTBan).

---

## Commands

All are `nftban firewall forward <command>` (`nftban_forward.sh:170-191,365-375`). Changing commands
need root and only change the stored allows in `/etc/nftban/forward.d/forward.conf`; nothing reaches
the firewall until you rebuild.

| Command | Effect |
|---|---|
| `status` | read-only: the policy, stored allows, NFTBan and unmanaged rules in the forward chain per family, forwarding sysctls, other tables' forward-hook chains, bridges, uplink candidates, published ports and whether each is allowed |
| `list` | the stored allows |
| `allow egress <bridge> [--comment TEXT]` | let a recognised Docker bridge reach the uplinks; other bridges are refused (`:168`, `:242-245`) |
| `allow uplink <iface> [--comment TEXT]` | an interface that container traffic may leave by |
| `allow publish <port>/<tcp\|udp> --from <addr\|prefix\|any> --family 4\|6 [--comment TEXT]` | open one published port to one source, per family |
| `remove egress\|uplink\|publish …` | same keys as `allow` |
| `migrate [--confirm <plan id>]` | turn unmanaged forward rules into stored allows; without `--confirm` it only prints the plan and every behaviour difference |

`allow`, `remove` and `migrate --confirm` write `/etc/nftban/forward.d/forward.conf`, and a
rebuild loads the kernel ruleset; run them as root (as of v1.240.0, `/etc/nftban` is
`0750 root:nftban`). Apply stored changes with:

```bash
nftban firewall rebuild --confirm     # as root; rolled back unless you confirm
```

### Example: Docker host

```bash
nftban firewall forward status
nftban firewall forward allow egress docker0                          # as root
nftban firewall forward allow uplink eth0                             # as root
nftban firewall forward allow publish 443/tcp --from any --family 4   # as root
nftban firewall rebuild --confirm                                     # as root
```

Use the interface names that `status` shows for your host.

---

## Unmanaged rules and upgrades

If the forward chain contains rules that NFTBan did not create, rebuild, reset, reload, restore,
takeover, update and a package upgrade **stop** before changing anything, and name the rules
(`nftban_forward.sh:277`; package check `packaging/deb/preinst:669-742`,
`packaging/build_nftban.sh:861`). Run `nftban firewall forward migrate`, review the plan, then
`migrate --confirm <plan id>` and rebuild.

---

## Verify in the kernel

CLI output is a report; the kernel shows what is enforced:

```bash
nft list chain ip nftban forward
nft list chain ip6 nftban forward
nft list set ip nftban fwd_egress_ifaces
nft list set ip nftban fwd_uplink_ifaces
nft list set ip nftban fwd_publish_tcp_ipv4
```

Expect `policy drop`, the `nftban:fwd:` rules above, and your allowed interfaces and ports in the sets.

---

## See also

- [Security Architecture](Security-Architecture)
- [Firewall Anchor Architecture](Firewall-Anchor-Architecture)

---

**Validation:** the privilege of the forward and rebuild commands was read in the v1.240.0 source; not run on a host for this page. Forwarded traffic, IPv4 and IPv6: not yet verified for v1.240.0.
