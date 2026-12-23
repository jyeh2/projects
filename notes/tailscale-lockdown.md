# Locking down my Tailscale network

December 2026

Tailscale's default policy lets every device reach every other device. I added a
Raspberry Pi 4B to run an AI agent, so I replaced the default with rules that only
allow the connections I use. Anything not listed is blocked.

## Who can reach what

| From | To | Allowed |
|---|---|---|
| Personal devices | Proxmox host (`tag:pve`) | SSH, web UI (8006) |
| Personal devices | Small servers (`tag:server`) | SSH |
| Personal devices | Wake-on-LAN Pi (`tag:wol`) | SSH, UDP 9 |
| Personal devices | AI agent Pi (`tag:agent`) | SSH, HTTPS |
| Personal devices | Container network behind Proxmox | All ports |
| Personal devices | Each other | Nothing |
| Wake-on-LAN Pi | Proxmox host | Ping only |
| Any server | Anything else | Nothing |

Personal devices are untagged, so they match `autogroup:member`. Tagged servers
don't, so they can't start connections. The one exception is the Wake-on-LAN Pi, which
pings the X99 box before pressing its power button. Without that ping it would assume
the box is off, and a wake packet would press the button on a running machine.

## Policy

```json
{
  "tagOwners": {
    "tag:pve":    ["autogroup:admin"],
    "tag:server": ["autogroup:admin"],
    "tag:agent":  ["autogroup:admin"],
    "tag:wol":    ["autogroup:admin"]
  },
  "grants": [
    { "src": ["autogroup:member"], "dst": ["tag:pve"],       "ip": ["tcp:22", "tcp:8006"] },
    { "src": ["autogroup:member"], "dst": ["tag:server"],    "ip": ["tcp:22"] },
    { "src": ["autogroup:member"], "dst": ["tag:agent"],     "ip": ["tcp:22", "tcp:443"] },
    { "src": ["autogroup:member"], "dst": ["tag:wol"],       "ip": ["tcp:22", "udp:9"] },
    { "src": ["tag:wol"],          "dst": ["tag:pve"],       "ip": ["icmp:*"] },
    { "src": ["autogroup:member"], "dst": ["10.10.10.0/24"], "ip": ["*"] }
  ]
}
```

The full policy also has Tailscale SSH rules in `check` mode, which can ask for a fresh
browser sign-in, auto-approval for the Proxmox subnet route, and deny tests that run
each time the policy is saved.

## Things to remember

- Save the policy before tagging. Tags can't be picked until the policy defines them.
- Tag servers right after saving. Untagged servers can't be reached under these rules.
- Check that it worked from the server side, by trying connections that should fail.
- These rules only cover Tailscale. Devices on the same LAN need a separate firewall.

## To do

- [ ] Test Wake on LAN with the new rules, including the ping while the X99 box is on.
- [ ] Test the servers that were offline when the rules went in.
- [ ] Add a firewall and a non-admin user on the agent Pi.
