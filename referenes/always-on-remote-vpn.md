# Always On remote-access VPN examples

Reviewed **30 November 2026** for SRG-NET-000230-VPN-002436.

The SRG describes a client-to-gateway remote-computing connection: it
automatically establishes a VPN connection at client startup, reconnects
when the tunnel is lost, and prevents direct internet access when no
authorized VPN connection is active. These are endpoint and remote-access
gateway behaviors, not properties of an on-demand site-to-site tunnel.

## Example solution patterns

- **Windows Always On VPN:** Microsoft distinguishes a Device Tunnel, which
  can connect before user sign-in, from a User Tunnel, which connects after
  sign-in. A managed profile can configure automatic connection and the
  appropriate device/user authentication. To meet the SRG's no-bypass
  condition, pair the tunnel with force-tunnel routing and endpoint
  lockdown/firewall policy that blocks ordinary internet egress while the
  protected tunnel is unavailable.
- **Cisco Secure Client / AnyConnect:** Cisco's client administrator guide
  supports an Always-On profile that automatically establishes and
  re-establishes the remote-access session. Set the connect-failure policy
  to **Closed** so client network access is restricted when the secure
  gateway cannot be reached. Any captive-portal remediation exception must
  be narrowly controlled and must not permit general internet access.

For either pattern, centrally manage and protect the client profile, prevent
users from disabling the required connection, authenticate the device/user
to a supported remote-access gateway, and test startup, reconnect, sleep/
resume, gateway outage, and blocked-internet behavior. Perform the SRG's
separate device-compliance checks before access to DoD resources.

These are examples for an environment that actually provides remote-access
VPN service. They do not establish that the assessed site-to-site-only
Cisco IOS-XE router provides Always On remote-computing VPN.

## Sources

- [Microsoft: About Always On VPN for Windows Server Remote Access](https://learn.microsoft.com/en-us/windows-server/remote/remote-access/overview-always-on-vpn)
- [Microsoft: Configure an Always-On VPN tunnel — Azure VPN Gateway](https://learn.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-howto-always-on-device-tunnel)
- [Cisco: AnyConnect Secure Mobility Client Administrator Guide, Release 4.9 — Configure AnyConnect VPN](https://www.cisco.com/c/en/us/td/docs/security/vpn_client/anyconnect/anyconnect49/administration/guide/b_AnyConnect_Administrator_Guide_4-9/configure_vpn.html)
- [DISA VPN SRG V-264336 / SRG-NET-000230-VPN-002436](https://www.stigviewer.com/stigs/virtual_private_network_vpn_security_requirements_guide_v3/2024-12-19/finding/V-264336)
