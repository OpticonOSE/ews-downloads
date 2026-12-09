# EWS Zigbee Docker quickstart

Reference setup tested on Ubuntu 24.04 LTS in a bridged VMware VM. [EWS Zigbee](https://github.com/orgs/OpticonOSE/packages/container/package/ews-zigbee) supports Linux AMD64 and ARM64. The example templates use Bitstream Vera Sans.

## Requirements

The VMware example uses bridged networking so the VM gets its own address on the same LAN as the base stations. This lets browsers reach the VM directly and allows LAN broadcast discovery from the VM when the network permits it. The EWS container uses a separate Docker network, so bridging the VM alone does not guarantee discovery from EWS.

The quickstart adds the base station manually by IP. NAT or a routed VM network can also work if EWS can reach the base station on its configured TCP port (typically 1002) and browsers can reach the configured HTTPS endpoint on TCP 443. Allow outbound access to GHCR and Docker Hub for image pulls.

Give the VM a stable IPv4 address, for example with a DHCP reservation. Set `EWS_IP` to that address. Caddy uses it for the HTTPS listener and certificate.

Have a Zigbee base station and a compatible label ready to verify an update.

Install Docker Engine and Compose v2 on a fresh Ubuntu VM.

```sh
sudo apt update
sudo apt install -y docker.io docker-compose-v2
sudo systemctl enable --now docker
```

## Start EWS

Caddy serves HTTPS on the VM's LAN IP and forwards browser requests to EWS over HTTP on the Compose network. It uses `EWS_IP` to bind port `443` and issue a certificate for that address using its local CA.

On Ubuntu, run `ip -br -4 addr show scope global` to find the VM's LAN IPv4 address. Use the address on the interface connected to your LAN, skip Docker interfaces such as `docker0`, and omit the prefix length (for example, `/24`).

Copy the entire `zigbee/` folder to the VM and open a terminal in it. Replace the example address `192.168.1.25` below with the LAN IPv4 address from the command above, then run the block.

```sh
printf 'EWS_IP=192.168.1.25\n' > .env
sudo docker compose up -d
```

If Compose reports `cannot assign requested address`, check that `EWS_IP` matches the VM's LAN address.

### Optional browser trust for Caddy's local CA

EWS starts independently of this step. Import Caddy's local root CA to let the browser verify the default HTTPS certificate and open EWS without a certificate warning. Skip the import if the browser already trusts the CA or if your HTTPS reverse proxy uses a certificate the browser already trusts.

```sh
sudo docker compose cp caddy:/data/caddy/pki/authorities/local/root.crt ./ews-poc-ca.crt
```

If Caddy is still generating its CA, wait briefly and retry the copy. Transfer `ews-poc-ca.crt` over a trusted channel and import it as a trusted root on each computer that needs to open EWS with the default certificate.

### Sign in

Open `https://<EWS_IP>`, sign in with `ADMIN` / `ADMIN`, and create a permanent administrator when prompted.

Use **Base Stations → Manually add Base Station** to enter the model, IP and TCP port. For EBS-50 on port `1002`, enable **Allow Remote Connections** (EBS-4x mode). Verify the setup by updating one label.

## Storage and settings

`ews-init` loads the demo data. Back up both Docker volumes. `ews_data` holds CSV and SQLite data, settings, templates and activation data. `caddy_data` holds the local CA so browsers keep trusting HTTPS when you recreate Caddy. `docker compose down` keeps both volumes. Adding `-v` deletes them.

| Setting | Default | Purpose |
| --- | --- | --- |
| `EWS_IP` in `.env` | Required | VM LAN IPv4 address. |
| `EWS_IMAGE` in `.env` | Tag in [`compose.yaml`](compose.yaml) | Image override for EWS and `ews-init`. |
| `EWS_PERSISTENT_DATA_DIR` | `/home/ews-data` | EWS data mount inside the container. |
| `EWS_HTTP_PORT` | `8080` | Internal EWS HTTP port. |
| `EWS_TLS_OFFLOAD` | `true` | HTTPS terminates at the reverse proxy. |
| `ASPNETCORE_FORWARDEDHEADERS_ENABLED` | `true` | Preserves the original HTTPS scheme from the proxy. |

An existing HTTPS proxy can replace Caddy. Keep `EWS_TLS_OFFLOAD=true` and restrict access to the internal EWS port to the proxy. For direct HTTPS in EWS, use `EWS_TLS_OFFLOAD=false` with a Kestrel HTTPS endpoint, a PFX certificate and `/app/certificate.json`.
