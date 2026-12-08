# EWS Zigbee Docker quickstart

Reference setup tested on Ubuntu 24.04 LTS in a bridged VMware VM. [EWS Zigbee](https://github.com/orgs/OpticonOSE/packages/container/package/ews-zigbee) supports Linux AMD64 and ARM64. The example templates use Bitstream Vera Sans.

## Requirements

Use a stable LAN IPv4 address. Allow TCP `443` from the browser to the VM and TCP `1002` (or the configured port) from the VM to the base station. Image pulls require access to GHCR and Docker Hub.

Install Docker Engine and Compose v2 on a fresh Ubuntu VM.

```sh
sudo apt update
sudo apt install -y docker.io docker-compose-v2
sudo systemctl enable --now docker
```

## Start EWS

On Ubuntu, run `ip -br -4 addr show scope global` to find the VM's LAN IPv4 address. Use the address on the interface connected to your LAN, skip Docker interfaces such as `docker0`, and omit the prefix length (for example, `/24`).

Copy the `zigbee/` folder to the VM and open a terminal in it. Replace the example address `192.168.1.25` below with the LAN IPv4 address from the command above, then run the block.

```sh
printf 'EWS_IP=192.168.1.25\n' > .env
sudo docker compose up -d
sudo docker compose cp caddy:/data/caddy/pki/authorities/local/root.crt ./ews-poc-ca.crt
```

If needed, retry the certificate copy after a few seconds. Transfer `ews-poc-ca.crt` securely and trust it as a root CA on the browser device. Open `https://<EWS_IP>`, sign in with `ADMIN` / `ADMIN`, and create a permanent administrator when prompted.

Use **Base Stations → Manually add Base Station** to enter the model, IP and TCP port. For EBS-50 on port `1002`, enable **Allow Remote Connections** (EBS-4x mode). Verify the setup by updating one label.

## Storage and settings

`ews-init` seeds the demo data. Caddy serves HTTPS on `443` and forwards traffic to EWS on `8080`. Back up `ews_data` for CSV/SQLite, settings, templates and activation data, and `caddy_data` for the local CA. Keep any separate license file on persistent storage. `docker compose down` keeps the volumes. Adding `-v` deletes them.

| Setting | Default | Purpose |
| --- | --- | --- |
| `EWS_IP` in `.env` | Required | VM LAN IPv4 address. |
| `EWS_IMAGE` in `.env` | Tag in [`compose.yaml`](compose.yaml) | Image override for EWS and `ews-init`. |
| `EWS_PERSISTENT_DATA_DIR` | `/home/ews-data` | EWS data mount inside the container. |
| `EWS_HTTP_PORT` | `8080` | Internal EWS HTTP port. |
| `EWS_TLS_OFFLOAD` | `true` | HTTPS terminates at the reverse proxy. |
| `ASPNETCORE_FORWARDEDHEADERS_ENABLED` | `true` | Preserves the original HTTPS scheme from the proxy. |

An existing HTTPS proxy can replace Caddy. Keep `EWS_TLS_OFFLOAD=true` and restrict access to the internal EWS port to the proxy. For direct HTTPS in EWS, use `EWS_TLS_OFFLOAD=false` with a Kestrel HTTPS endpoint, a PFX certificate and `/app/certificate.json`.
