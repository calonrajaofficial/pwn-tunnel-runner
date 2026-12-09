# pwn-tunnel-runner

PoC: prove a **GitHub-hosted Ubuntu runner** can be the WireGuard tunnel host
for **Intigriti PWN** (Tier 2, up to €13.337), which mandates a WireGuard VPN.

## Why

The local VM cannot run a WireGuard tunnel (no kernel module, no
`CAP_NET_ADMIN`, `TUNSETIFF` EPERM — proven three ways, see
`pwn-vpn-setup-2026-12-09.md` in the main workspace), and the user declined
installing WireGuard on their PC. GitHub-hosted runners are full VMs with
sudo, the WireGuard kernel module is in-tree on Ubuntu 24.04, and GitHub's
own docs show a WireGuard overlay example on `ubuntu-latest`. Public repos
get free Actions minutes. So the runner is the zero-cost, no-PC-install host.

## What this repo proves (current state)

`wg-poc.yml` installs WireGuard, generates **throwaway dummy keys**, writes a
**dummy** `wg0.conf` (endpoint `203.0.113.1`, RFC 5737 TEST-NET-3,
unreachable on purpose), runs `wg-quick up wg0`, and fails the job unless
`wg0` is UP. No handshake is expected — interface-UP is the proof.

## What this repo does NOT contain

No real credentials. The real PWN peer config must **never** be committed,
printed, or pasted here. When the host is proven, it goes in as a GitHub
Secret (`WG_CONFIG`, base64 of the `.conf`), the workflow reads it from the
secret, brings the tunnel up, and tests `app.pwn.intigriti.rocks` with the
mandatory header `x-intigriti-username: calonrajaofficial` (max 10 req/s).
The tunnel is torn down at the end of every run (`wg-quick down wg0`).

## Rules

- Testing only inside the PWN environment, only via the VPN, only the
  researcher's own peer and accounts. AI disclosure is mandatory in every
  Intigriti submission. No finding is reported without a final check and a
  specific go-ahead.
