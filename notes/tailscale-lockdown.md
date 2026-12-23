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
| Personal devices | AI agent Pi (`tag:agent`) | SSH, HTTPS |
| Personal devices | Container network behind Proxmox | All ports |
| Personal devices | Each other | Nothing |
| Any server | Anything | Nothing |

Personal devices are untagged, so they match `autogroup:member`. Tagged servers
don't, so no rule lets them start a connection.

## Policy

```json
{
  "tagOwners": {
    "tag:pve":    ["autogroup:admin"],
    "tag:server": ["autogroup:admin"],
    "tag:agent":  ["autogroup:admin"]
  },
  "grants": [
    { "src": ["autogroup:member"], "dst": ["tag:pve"],       "ip": ["tcp:22", "tcp:8006"] },
    { "src": ["autogroup:member"], "dst": ["tag:server"],    "ip": ["tcp:22"] },
    { "src": ["autogroup:member"], "dst": ["tag:agent"],     "ip": ["tcp:22", "tcp:443"] },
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

- [ ] Wake on LAN: the Orange Pi listener needs UDP 9 from personal devices, and it has
      to ping the X99 box to check whether it's already on. Allow both together. With
      only UDP 9 open, the ping always fails, and a wake packet would press the power
      button on a running machine.
- [ ] Test the servers that were offline when the rules went in.
- [ ] Add a firewall and a non-admin user on the agent Pi.
