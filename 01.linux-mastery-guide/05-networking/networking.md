# Linux Networking

Troubleshoot in layers: interface and address, route, DNS, transport port, then application response. A successful ping alone does not prove that an application port is reachable.

## Addresses, routes, and DNS

```bash
ip -br address                  # interface addresses
ip route                       # routing table and default gateway
ip link                        # interface state
getent hosts example.com       # resolve through configured system name service
resolvectl status              # systemd-resolved status, if used
cat /etc/resolv.conf            # resolver configuration (may be generated)
```

`ip` replaces older `ifconfig` and `route` tools on current Linux. `dig` and `nslookup` provide DNS-specific diagnostics when installed; `dig +short A example.com` queries an A record. Check both the resolver result and the application's configured hostname.

## Connectivity and ports

```bash
ping -c 4 10.0.0.1             # basic ICMP reachability, if allowed
curl -v --connect-timeout 3 https://example.com/health
curl -sS -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8080/health
ss -lntup                      # listening TCP/UDP sockets (some details need root)
ss -tan state established      # established TCP connections
nc -vz host.example 443        # test TCP connection, if netcat installed
```

`curl` distinguishes DNS, connection, TLS, and HTTP failures; preserve `-v` output during diagnosis but redact credentials and tokens before sharing. `ss` is preferred over legacy `netstat`.

## Packet path and firewall

```bash
ip route get 10.20.1.12        # selected route to a destination
traceroute example.com         # path hints; probes may be filtered
sudo nft list ruleset          # inspect nftables rules when applicable
sudo ufw status verbose        # Ubuntu firewall frontend, if enabled
```

Host firewalls, cloud security groups, network ACLs, proxies, and remote firewalls can each block traffic. Confirm the protocol, source, destination, and port at each layer. Do not disable a firewall to test; inspect rules and make a narrow approved change.

## Common checks

- **Name fails, IP works:** inspect DNS resolution, search domains, and resolver configuration.
- **Connection refused:** host is reachable but nothing accepts the port, or a firewall actively rejects it.
- **Timeout:** investigate routing, filtering, overloaded service, or asymmetric network path.
- **Port listens locally but remote clients fail:** confirm bind address and host/cloud firewall rules.
