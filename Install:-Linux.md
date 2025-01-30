### via systemd-resolved
Use the following in `/etc/systemd/resolved/.conf`:
```
[Resolve]
DNS=45.90.28.0#4b3fba.dns.nextdns.io
DNS=2a07:a8c0::#4b3fba.dns.nextdns.io
DNS=45.90.30.0#4b3fba.dns.nextdns.io
DNS=2a07:a8c1::#4b3fba.dns.nextdns.io
DNSOverTLS=yes
```
### OR via NextDNS Command-Line Client
1. Run:
```
sh -c "$(curl -sL https://nextdns.io/install)"
```
2. Follow the instructions, and use `4b3fba` as the Configuration ID when prompted.

### OR via dnsmasq
Use the following `dnsmaq.conf`:
```
no-resolv
bogus-priv
strict-order
server=2a07:a8c1::
server=45.90.30.0
server=2a07:a8c0::
server=45.90.28.0
add-cpe-id=4b3fba
```

### OR via Stubby
Use the following in `stubby.yml`:
```
round_robin_upstreams: 1
upstream_recursive_servers:
  - address_data: 45.90.28.0
	tls_auth_name: "4b3fba.dns.nextdns.io"
  - address_data: 2a07:a8c0::0
	tls_auth_name: "4b3fba.dns.nextdns.io"
  - address_data: 45.90.30.0
	tls_auth_name: "4b3fba.dns.nextdns.io"
  - address_data: 2a07:a8c1::0
	tls_auth_name: "4b3fba.dns.nextdns.io"
```
> [!WARNING]
> Make sure Stubby is linked with OpenSSL 1.1.1 or higher as previous versions will not work with NextDNS or DeltaBlock.

### OR via DNSCrypt
Use the following in `dnscrypt-proxy.toml`:
```
server_names = ['NextDNS-4b3fba']

[static]
  [static.'NextDNS-4b3fba']
  stamp = 'sdns://AgEAAAAAAAAAAAAOZG5zLm5leHRkbnMuaW8HLzRiM2ZiYQ'
```
### OR via Knot Resolver
Use the following in `/etc/kresd/custom.conf`:
```
policy.add(policy.all(policy.TLS_FORWARD({
  {'45.90.28.0', hostname='4b3fba.dns.nextdns.io'},
  {'2a07:a8c0::', hostname='4b3fba.dns.nextdns.io'},
  {'45.90.30.0', hostname='4b3fba.dns.nextdns.io'},
  {'2a07:a8c1::', hostname='4b3fba.dns.nextdns.io'}
})))
```

### OR via cloudflared
Use the following in `/usr/local/etc/cloudflared/config.yml`:
```
proxy-dns: true
proxy-dns-upstream:
 - https://dns.nextdns.io/4b3fba
```
### OR via Unbound
Use the following in `unbound.conf`:
```
forward-zone:
  name: "."
  forward-tls-upstream: yes
  forward-addr: 45.90.28.0#4b3fba.dns.nextdns.io
  forward-addr: 2a07:a8c0::#4b3fba.dns.nextdns.io
  forward-addr: 45.90.30.0#4b3fba.dns.nextdns.io
  forward-addr: 2a07:a8c1::#4b3fba.dns.nextdns.io
```
> [!CAUTION]
> As a recursive resolver, Unbound chases CNAMEs. This may result in unexpected behavior when used in conjunction with a blocking DNS resolver like NextDNS and DeltaBlock. Please see [NLnetLabs/unbound/issues/132](https://github.com/NLnetLabs/unbound/issues/132) for more information.
