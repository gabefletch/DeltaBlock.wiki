### For Routers Capable of Running Executables:
Follow instructions at [/nextdns/nextdns/wiki](https://github.com/nextdns/nextdns/wiki)

### via IPv6
1. [Test your IPv6 connectivity](https://test-ipv6.com/) before following these steps.
2. Open the network preferences for your Router. This is usually accessed from your browser via a URL pointing to an IP Address.
3. Locate the DNS settings inside the interface.
4. Remove all addresses (if any), then add `2a07:a8c0::4b:3fba` and `2a07:a8c1::4b:3fba`.
5. Click "Save" or equivalent.
> [!NOTE]
> Some routers might not support the IPv6 notation above. In that case, use:<br>
> `2a07:a8c0:0000:0000:0000:0000:004b:3fba` and `2a07:a8c1:0000:0000:0000:0000:004b:3fba`

### OR via IPv4 (with Linked IP)
1. Open the network preferences for your Router. This is usually accessed from your browser via a URL pointing to an IP Address.
2. Locate the DNS settings inside the interface.
3. Remove all addresses (if any), then add `45.90.28.32` and `45.90.30.32`.
4. Click "Save" or equivalent.
> [!IMPORTANT]
> You also need to find your Router's DNS over HTTPS settings and enter `https://dns.nextdns.io/4b3fba` wherever prompted. Otherwise, you'll be using NextDNS by itself, but not DeltaBlock.

### OR via dnsmasq
Use the following in `dnsmasq.conf`:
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
### OR via Stubby:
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

### OR via pfSense
1. Go to Services → DNS Resolver, and on the tab General Settings, scroll down to the Custom Options box.
2. Enter the following:
```
server:
  forward-zone:
	name: "."
	forward-tls-upstream: yes
	forward-addr: 45.90.28.0#4b3fba.dns.nextdns.io
	forward-addr: 2a07:a8c0::#4b3fba.dns.nextdns.io
	forward-addr: 45.90.30.0#4b3fba.dns.nextdns.io
	forward-addr: 2a07:a8c1::#4b3fba.dns.nextdns.io
```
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
> As a recursive resolver, Unbound chases CNAMEs. This may result in unexpected behavior when used in conjunction with a blocking DNS resolver like NextDNS or DeltaBlock. Please see [/NLnetLabs/unbound/issues/132](https://github.com/NLnetLabs/unbound/issues/132) for more information.

### OR via MikroTik
Run the following:
```
/tool fetch url=https://curl.se/ca/cacert.pem
/certificate import file-name=cacert.pem
/ip dns set servers=""
/ip dns static add name=dns.nextdns.io address=45.90.28.0 type=A
/ip dns static add name=dns.nextdns.io address=45.90.30.0 type=A
/ip dns static add name=dns.nextdns.io address=2a07:a8c0:: type=AAAA
/ip dns static add name=dns.nextdns.io address=2a07:a8c1:: type=AAAA
/ip dns set use-doh-server=“https://dns.nextdns.io/4b3fba” verify-doh-cert=yes
```
### OR via tailscale
Follow instructions at [tailscale.com/kb/1218/nextdns](https://tailscale.com/kb/1218/nextdns) and use `4b3fba` as the Configuration ID for DeltaBlock.

