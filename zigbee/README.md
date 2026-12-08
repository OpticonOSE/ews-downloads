# EWS Zigbee Docker quickstart

Reference setup tested on Ubuntu 24.04 LTS in a VMware VM with bridged networking. The [Zigbee container image](https://github.com/orgs/OpticonOSE/packages/container/package/ews-zigbee) supports Linux AMD64 and ARM64. This example uses EWS `1.0.2` and EBS-50 starter templates with Bitstream Vera Sans.

## Requirements

Use a stable LAN IPv4 address. Allow browser access to the VM on TCP 443, outbound access to GHCR and Docker Hub for image pulls, and access from the VM to the Zigbee base station on its configured TCP port (typically 1002).

On a fresh Ubuntu VM, install Docker Engine and Compose v2.

```sh
sudo apt update
sudo apt install -y docker.io docker-compose-v2
sudo systemctl enable --now docker
sudo docker compose version
```

## Start EWS

Copy the entire `zigbee/` folder to the VM and open a terminal in it. For a fresh installation, replace the example IP with the VM's LAN IPv4 address.

```sh
printf 'EWS_IP=192.168.1.25\n' > .env
sudo docker compose up -d
sudo docker compose ps
sudo docker compose cp caddy:/data/caddy/pki/authorities/local/root.crt ./ews-poc-ca.crt
```

If Caddy is still generating its CA, retry the last command shortly. Transfer `ews-poc-ca.crt` over a trusted channel and import it as a trusted root on the computer running the browser. Open `https://<EWS_IP>` and sign in with `ADMIN` / `ADMIN` on the fresh instance. Follow the prompt to create a permanent administrator.

In EWS, select **Base Stations → Manually add Base Station** and enter its IP, model and TCP port. For EBS-50 remote control on port 1002, enable **Allow Remote Connections** (EBS-4x mode) on the base station. Link a label to a demo product and check that it updates.

## Services and volumes

- `ews-init` seeds missing demo products, templates and logos, then exits. `ews` runs the application.
- Caddy serves HTTPS on port 443 with a local CA and proxies requests to EWS on internal HTTP port 8080.
- Back up `ews_data` for settings, templates, local CSV and SQLite data, and activation details. Store any separate license file on persistent storage. Keep `caddy_data` to retain browser trust. `docker compose down` keeps both volumes. Adding `-v` deletes them.

## Settings

| Setting | Default | Purpose |
| --- | --- | --- |
| `EWS_IP` in `.env` | Required | VM LAN IPv4 address for HTTPS. |
| `EWS_IMAGE` in `.env` | `ghcr.io/opticonose/ews-zigbee:1.0.2` | Optional image override for EWS and its init service. |
| `EWS_PERSISTENT_DATA_DIR` | `/home/ews-data` | EWS data mount inside the container. |
| `EWS_HTTP_PORT` | `8080` | Internal EWS HTTP port. Update the proxy upstream too if you change it. |
| `EWS_TLS_OFFLOAD` | `true` | The reverse proxy handles browser HTTPS. |
| `ASPNETCORE_FORWARDEDHEADERS_ENABLED` | `true` | Lets EWS recognize the original HTTPS scheme from the trusted proxy. |

An existing HTTPS reverse proxy can replace Caddy. Keep TLS offload enabled and restrict access to the EWS upstream to the proxy. For direct HTTPS in EWS, use a custom Compose configuration with `EWS_TLS_OFFLOAD=false`, a Kestrel HTTPS endpoint, and a mounted PFX certificate and `/app/certificate.json`.
