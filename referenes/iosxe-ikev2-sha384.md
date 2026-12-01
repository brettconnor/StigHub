# IOS-XE IKEv2 SHA-384 configuration

Reviewed **30 November 2026** for SRG-NET-000230-VPN-000780.

## Cisco IOS XE guidance

Cisco's [IOS XE 17.x Security and VPN Configuration Guide, “Configuring
Security for VPNs with IPsec”](https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/sec-vpn/b-security-vpn/m_sec-cfg-vpn-ipsec-0.html)
documents SHA-384 as an IKEv2 pseudorandom function and integrity algorithm.
It distinguishes IKE negotiation's PRF/integrity functions from ESP's IPsec
transform-set algorithms.

The project templates use AES-GCM for IKEv2 and ESP. GCM is authenticated
encryption (AEAD), so a separate integrity transform is not configured for
those GCM transforms. The IKEv2 proposal sets `prf sha384`; the ESP
transform remains `esp-gcm 256`. The operational check should confirm the
configured proposal and the negotiated IKE SA on the target device.

For FIPS evidence, use the matching Cisco family/release compliance letter
and NIST CMVP module evidence documented in
[`c8kv-fips-key-management.md`](./c8kv-fips-key-management.md). C8KV
letters are representative only; they do not establish coverage for every
platform or IOS XE release.
