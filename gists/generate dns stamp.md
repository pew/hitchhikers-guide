---
date created: Sunday, December 27th 2026, 7:57:00 am
date modified: Sunday, December 27th 2026, 7:57:00 am
tags:
  - dns
  - doh
  - dnscrypt
  - unifi
---

# generate a DNS stamp

UniFi Gateway Encrypted DNS need a DNS stamp and not just a DNS over HTTPS endpoint, because it runs `dnscrypt-proxy` underneath.

## Online calculators and tools

You can generate or decode a stamp with these tools:

- [DNSCrypt DNS Stamp Calculator](https://dnscrypt.info/stamps/) (also available at [stamps.dnscrypt.info](https://stamps.dnscrypt.info/)): An official browser tool that generates and decodes DoH, DoT, DoQ, and DNSCrypt stamps locally in your browser
- [DNSCrypt DNS Stamps specification](https://dnscrypt.info/stamps-specifications/): The reference document

## Generate a DoH stamp with Python

To generate a DNS-over-HTTPS (DoH) stamp offline (replace `example.cloudflare-gateway.com` and `/dns-query` with your own):

```shell
python3 -c 'import base64, struct; h, p = b"example.cloudflare-gateway.com", b"/dns-query"; raw = b"\x02" + struct.pack("<Q", 1) + b"\x00\x00" + bytes([len(h)]) + h + bytes([len(p)]) + p; print("sdns://" + base64.urlsafe_b64encode(raw).rstrip(b"=").decode())'
```

That prints:

```text
sdns://AgEAAAAAAAAAAAAeZXhhbXBsZS5jbG91ZGZsYXJlLWdhdGV3YXkuY29tCi9kbnMtcXVlcnk
```

Here are the parts you change for your own endpoint:

- `h`: Set this to your hostname, with `:port` appended if you use a port other than 443.
- `p`: Set this to your URL path, such as `/dns-query` for most or `/abc123` for something custom.
- First `b"\x00"`: This marks an empty IP address. If you need to pin an IP address, replace it with `bytes([len(ip)]) + ip` where `ip = b"1.2.3.4"`.
- Second `b"\x00"`: This marks an empty certificate hash list so the client uses normal TLS certificate validation.

To make sure that the stamp encodes the fields you expect, paste it back into the DNSCrypt DNS Stamp Calculator and inspect the decoded values.

## How to choose the right values

The calculator asks for several fields. Use these rules for each one:

- Protocol: Pick DoH (`0x02`) for `https://.../dns-query` URLs. Pick DoT (`0x03`) for `tls://` and DoQ (`0x04`) for `quic://`. Pick DNSCrypt (`0x01`) only when your provider gives you a DNSCrypt provider name and a public key.
- Host name and Path: Remove `https://` and split the URL at the first slash. For `https://example.cloudflare-gateway.com/dns-query`, enter `example.cloudflare-gateway.com` as the host name and `/dns-query` as the path. Keep a non-standard port on the host name (such as `dns.example.com:8443`), and keep any profile ID in the path (such as `/abc123` for NextDNS).
- IP address: Leave it empty if your client can already resolve the hostname at startup. A hardcoded IP can break DNS lookups if your provider changes addresses. Fill in the provider's IP only if your client has no bootstrap DNS or you want to skip that initial lookup.
- Certificate hash: Leave it empty for standard public resolvers so normal TLS validation applies. Add a SHA-256 hash only for certificate pinning or for a private resolver with a self-signed certificate. If you pin a hash, you must regenerate the stamp before the certificate rotates.

The three checkboxes, DNSSEC (`1`), No logs (`2`), and No filter (`4`), do not turn those features on or off. They are labels that describe how the upstream server behaves. `dnscrypt-proxy` reads them only when it picks resolvers automatically from a public list through `require_dnssec`, `require_nolog`, and `require_nofilter`.

Still set the labels:

- DNSSEC (`1`): Select this if the resolver validates DNSSEC records. Cloudflare Gateway, Cloudflare 1.1.1.1, NextDNS, Quad9, and AdGuard DNS all do.
- No logs (`2`): Select this only if the resolver does not keep query logs. Leave it off for Cloudflare Gateway, NextDNS, or any resolver where you read query logs.
- No filter (`4`): Select this only if the resolver does not block domains. Leave it off for Cloudflare Gateway, NextDNS, or filtered AdGuard profiles.

In the Python script, add the numbers for the labels that apply. Use `1` for DNSSEC only, `3` for DNSSEC and No logs, `7` for all three, or `0` for none.
